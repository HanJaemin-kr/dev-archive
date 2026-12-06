---
title: 고친 점검기로 효과를 채점하면 안 되는 이유 — 블라인드 A/B 심사
domain: llm
category: evaluation
tags: [llm, evaluation, llm-as-a-judge, guardrail, blind-review, measurement]
level: intermediate
status: published
created: 2026-12-06
updated: 2026-12-06
velog: false
related: ["llm-wiki:자기점검기-채점-순환-블라인드심사", "llm-wiki:2026-12-06-predict-trade-로컬llm-차트상담-레벨오독-수리", "commit c73b7a5", "commit 2e866d8"]
---

# 고친 점검기로 효과를 채점하면 안 되는 이유 — 블라인드 A/B 심사

스터디 목적으로 정리. 규칙 기반 가드레일로 LLM 출력을 고친 뒤, 개선 효과를 정직하게 재는 방법.

## 핵심 개념

### 1. 가드레일 + 고쳐쓰기 패턴
- 결정론 점검기(정규식·규칙)가 출력에서 오류 후보를 찾는다 → 모델에게 "이 부분을 고쳐라"로 한 번 재생성 → **지적 수가 줄었을 때만 채택**.
- 비용은 오탐 시 호출 1회뿐이라 실무에서 쓰기 좋다.

### 2. 순환 채점(self-grading circularity)
- 채택 조건이 "점검기 지적 감소"이므로, 같은 점검기로 채점하면 점수는 거의 0으로 수렴한다.
- 점검기가 **모르는 표현**의 오류는 그대로 남는데 점수에는 안 보인다.
- 사례(차트 상담, 24문항): 자기 점검기 6→1, 이름 가린 독립 심사 13→6. 남은 오류는 점검기 패턴 밖 표현이었다.

### 3. 블라인드 A/B 심사(LLM-as-a-Judge)
- 같은 문항의 개선 전·후 답을 **seed 고정 무작위로 A/B**에 배치 → 위치 편향·자기 선호 차단.
- 심사자에게 **정답 근거(기준 데이터)**를 주고 "무엇을 오류로 셀지"를 좁게 정의 → 문체·전망 차이는 세지 않게.
- 출력은 JSON(`errors`, `examples`)으로 받아 집계, 인용(example)으로 사람이 검토 가능하게.
- 심사자도 회차마다 흔들린다 → 1~2개 차이는 잡음. 중요한 결정은 반복 또는 사람 검토.

### 4. 기준선은 같은 채점 기준으로
- 채점 코드(예: 숫자 일치 허용오차)를 바꿨다면 **기준선 결과도 다시 채점**해야 한다. 안 그러면 "17→0" 같은 가짜 개선이 생긴다(재채점하니 6→0).
- 출력을 저장해 두면 모델 재호출 없이 재채점할 수 있다(답과 채점 분리).

### 5. 입력 데이터가 오류를 유도하는지도 본다
- 모델이 틀린 말을 "옮기는" 경우가 있다: 컨텍스트의 라벨(예: 지지/저항)이 오래된 기준값으로 계산돼 실시간 상태와 어긋나 있었다. 라벨을 현재 기준으로 다시 계산하자 오류가 더 줄었다.

## 예제 코드

```python
import random, json, re

def judge_pair(qid, ans_before, ans_after, truth, call_judge, rng):
    swap = rng.random() < 0.5
    A, B = (ans_after, ans_before) if swap else (ans_before, ans_after)
    prompt = f"정답:\n{truth}\n\n[A]\n{A}\n\n[B]\n{B}\n\n" \
             'JSON만: {"A":{"errors":0,"examples":[]},"B":{...}}'
    j = json.loads(re.search(r"\{.*\}", call_judge(prompt), re.S).group(0))
    a, b = (j["B"], j["A"]) if swap else (j["A"], j["B"])   # 섞기 원복
    return {"id": qid, "before": a, "after": b}

rng = random.Random(7)   # 재현 가능하게 seed 고정
```

## 면접 예상 질문

- 가드레일로 오류를 고친 뒤 개선율을 같은 가드레일로 쟀다. 무엇이 문제인가?
  - 채택 조건과 채점 기준이 같아 순환이 생긴다. 가드레일 밖 오류는 측정되지 않아 개선이 과장된다.
- LLM-as-a-Judge의 편향을 줄이는 방법은?
  - A/B 순서 무작위화, 출처(어느 버전인지) 가리기, 정답 근거 제공, 오류 정의를 좁게, 반복·사람 샘플 검토.
- 평가 지표 코드를 중간에 바꿨을 때 할 일은?
  - 저장된 기준선 출력을 새 기준으로 재채점. 출력과 채점을 분리해 두면 비용이 거의 없다.
