---
title: LLM 심사자는 먼저 나온 답을 편애한다 — 양방향 심사와 골든 스냅샷
domain: llm
category: evaluation
tags: [llm, evaluation, llm-as-a-judge, position-bias, golden-test, refactoring]
level: intermediate
status: published
created: 2026-12-06
updated: 2026-12-06
velog: false
related: ["llm-wiki:2026-12-06-predict-trade-하네스정리-양방향블라인드-손익체결가", "small-llm-answer-skeleton-external-feedback", "self-grading-circularity-blind-judge", "commit bd7bae0"]
---

# LLM 심사자는 먼저 나온 답을 편애한다 — 양방향 심사와 골든 스냅샷

스터디 목적으로 정리. LLM으로 두 답을 비교 심사할 때의 위치 편향, 그리고 LLM 파이프라인을 안전하게 구조 정리하는 방법.

## 핵심 개념

### 1. 위치 편향은 결론을 뒤집을 만큼 크다
- 같은 두 답 묶음(24문항)을 같은 심사자에게 A/B 순서만 바꿔 보여 줬더니 16:8 → 10:14. 순서에 따라 승자가 바뀐 문항이 24개 중 6개.
- 문헌도 같은 현상을 보고한다(MT-Bench 2306.05685, 2406.07791 — 품질 차이가 작을수록 위치 일관성이 떨어진다).

### 2. 처방: 양방향 심사 + 엄격한 합치기
- 같은 쌍을 A/B, B/A 두 번 심사한다.
- 두 번 다 이긴 쪽만 승, 엇갈리면 무승부. 그 뒤 무승부를 뺀 부호검정으로 유의성을 본다.
- 결과 예: 단방향으로는 16:8(완승처럼 보임) → 합치면 10:8 무6, p=0.82(대등).
- 자기 답을 자기가 심사하지 않게 심사자를 교차 배정하는 것과 함께 쓴다(자기 선호 편향).

### 3. 파이프라인 구조 정리는 골든 스냅샷부터
- LLM 호출 앞뒤로 단계가 많은 함수(검색 → 프롬프트 → 호출 → 언어 재시도 → 고쳐쓰기 → 후처리)를 단계로 나누기 전에,
  외부 의존(검색·DB·모델)을 고정 가짜로 바꾸고 **모델에 보내는 프롬프트·호출 인자·최종 응답**을 스냅샷으로 저장한다.
- 정리 후 같은 입력에서 글자 단위로 같아야 통과. 의도한 변경이면 스냅샷을 명시적으로 갱신한다.
- 단계마다 작동 여부·소요 시간을 기록하면, 정리 직후부터 "어느 단계가 느린가"(예: 검색 3.3초)가 바로 보인다.

## 예제 코드

```python
from math import comb

def merge_both_orders(ab: dict, ba: dict) -> dict:
    """ab/ba: 문항 id -> 승자('A측 모델 이름' 등). 두 번 다 같은 승자일 때만 승."""
    win = {}
    for qid in ab.keys() & ba.keys():
        w = ab[qid] if ab[qid] == ba[qid] else "tie"
        win[w] = win.get(w, 0) + 1
    return win

def sign_test_p(wins_a: int, wins_b: int) -> float:
    n, k = wins_a + wins_b, min(wins_a, wins_b)
    return min(1.0, 2 * sum(comb(n, i) for i in range(k + 1)) / 2 ** n) if n else 1.0

# 골든 스냅샷: 모델 호출을 가짜로 바꿔 인자를 모은다
calls = []
async def fake_complete(backend, system, user, **kw):
    calls.append({"backend": backend, "system": system, "user": user, "kw": dict(sorted(kw.items()))})
    return FakeResult(text="고정 답")
```

## 면접 예상 질문
- LLM-as-a-judge로 두 모델을 비교할 때 어떤 편향이 있고, 각각 어떻게 줄이나?
- 단방향 심사에서 16:8이 나왔다. 이걸 "확실히 낫다"고 말해도 되나? 무엇을 더 해야 하나?
- 프롬프트가 얽힌 LLM 파이프라인을 리팩터링할 때 동작이 안 바뀌었다는 걸 어떻게 보장하나?
