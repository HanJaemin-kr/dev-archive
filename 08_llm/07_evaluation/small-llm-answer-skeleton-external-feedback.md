---
title: 작은 LLM이 큰 모델에 지는 이유는 '칸을 안 채워서' — 답 골격 + 외부 값 + 외부 점검
domain: llm
category: evaluation
tags: [llm, evaluation, llm-as-a-judge, prompt-engineering, self-correction, small-model]
level: intermediate
status: published
created: 2026-12-06
updated: 2026-12-06
velog: false
related: ["llm-wiki:2026-12-06-predict-trade-로컬llm-vs-claude-codex-분석품질", "self-grading-circularity-blind-judge", "commit 4d37c93", "commit 83a2068"]
---

# 작은 LLM이 큰 모델에 지는 이유는 '칸을 안 채워서' — 답 골격 + 외부 값 + 외부 점검

스터디 목적으로 정리. 로컬 14B 모델과 대형 상용 모델을 같은 질문으로 비교하고, 격차를 좁힌 방법.

## 핵심 개념

### 1. 비교는 교차 블라인드 심사로
- 두 답의 작성자를 가리고 A/B 위치를 무작위로 섞는다(위치 편향).
- **자기 답을 자기가 심사하지 않게** 심사자를 교차 배정한다(자기 선호 편향, arXiv 2410.21819).
- 루브릭(항목별 0~2점)과 "더 쓸모 있는 답" 쌍대 판정을 함께 받으면, 왜 졌는지까지 보인다.

### 2. 진 이유를 쪼개 보면 사실 오류가 아니었다
- 사실(위치) 오류는 작은 모델이 대등 이상이었다.
- 진 이유는 ① 복합 질문의 일부 누락 ② "무엇이 일어나면 판단을 바꾸는지"(무효화·반대 시나리오) 미기재.
- 즉 능력보다 **출력 칸을 강제받지 않은 것**이 문제.

### 3. 처방 세 가지 (문헌과 일치)
1. **답 골격을 질문 바로 뒤에**: 질문 종류별 필수 항목 체크리스트. 긴 프롬프트에서는 질문에서 먼 지시가 잘 안 지켜진다(Lost in the Middle, 2307.03172).
2. **외부 값을 끼워 넣기**: 조건 가격처럼 계산 가능한 값은 서버가 미리 계산해 주고, 모델은 해석 문장만 쓴다(Self-Ask 2210.03350, CRITIC 2305.11738 계열).
3. **외부 점검 → 1회 재작성 → 줄 때만 채택**: 결정론 점검기가 빠진 칸을 지적하고 재작성. 외부 피드백 없는 자기 수정은 효과가 없거나 악화된다(Huang et al. 2310.01798).

### 4. 숫자를 말할 때의 통계
- 12문항 쌍대 비교에서 9:3은 부호검정 p≈0.15(유의 아님), 0:12는 p≈0.0005.
- 60:40 차이를 검출하려면 쌍대 판정이 대략 100~200개 필요(Adding Error Bars to Evals, 2411.00640).

### 5. 증류(LoRA)에 대한 기대치
- 강한 모델 답 수백~수천 건으로 형식·습관은 옮겨지지만 사실성·추론 격차는 거의 못 메운다(2305.15717).
- 그래서 점검기는 증류 뒤에도 유지한다.

## 예제 코드

```python
import re

CONDITION = re.compile(r"(이탈|돌파|깨지|회복)[가-힣]{0,4}(면|다면|할 경우)|무효|판단(을|이)?\s*(바꾸|바뀌)")

def coverage_issues(kind: str, text: str) -> list[str]:
    gaps = []
    if kind == "long_short":
        if "롱" not in text: gaps.append("롱 근거 없음")
        if "숏" not in text: gaps.append("숏 근거 없음")
    if not CONDITION.search(text):
        gaps.append("판단이 바뀌는 조건 없음")
    return gaps

def accept_rewrite(before_pos, before_gaps, after_pos, after_gaps) -> bool:
    # 사실 지적은 늘면 안 되고, 전체 지적은 줄어야 채택
    return after_pos <= before_pos and after_pos + after_gaps < before_pos + before_gaps
```

결과(스터디 실험, 12문항): 대형 모델 상대 0:12 → 4:8, 무효화 점수 0.3~0.7 → 1.6~2.0(2점 만점). 소표본이라 "격차를 좁혔다"까지만 말할 수 있다.

## 면접 예상 질문
- 작은 모델과 큰 모델을 공정하게 비교하려면 심사를 어떻게 설계하나? (블라인드, 위치 무작위, 교차 심사, 루브릭+쌍대)
- LLM에게 "스스로 검토해서 고쳐"라고 시키면 왜 안 되나? 어떤 조건에서 고쳐쓰기가 효과가 있나?
- 12문항에서 8:4 승리를 "더 낫다"고 말할 수 있나? 몇 문항이 필요한가?
- 강한 모델 답으로 LoRA 증류하면 무엇이 좋아지고 무엇은 안 좋아지나?
