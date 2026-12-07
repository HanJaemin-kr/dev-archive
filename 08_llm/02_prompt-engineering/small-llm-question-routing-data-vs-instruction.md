---
title: 소형 LLM 상담 — 질문 의도 라우팅과 '데이터 줄에는 사실만'
domain: llm
category: prompt-engineering
tags: [llm, prompt-engineering, small-llm, intent-routing, grounding, evaluation]
level: intermediate
status: published
created: 2026-12-07
updated: 2026-12-07
velog: false
related: ["llm-wiki:2026-12-07-predict-trade-에이전트-질문의도-기법선택-48문항", "llm-wiki:llm-프롬프트-데이터줄-금지문-베끼기-이름이-위치를-이김", "commit 2b34304", "commit 8e8bd0f", "commit b3b148f", "[[llm-computed-facts-absence-definition-thresholds]]", "[[small-llm-answer-skeleton-external-feedback]]", "[[self-grading-circularity-blind-judge]]"]
---

# 소형 LLM 상담 — 질문 의도 라우팅과 '데이터 줄에는 사실만'

로컬 14B 모델로 만든 분석 상담 봇이 "가격 얼마야?"에도 차트 분석을 붙이고, 무엇을 물어도 같은 틀로 답했다. 고정 48문항으로 재고 고친 과정에서 얻은, 다른 시스템에도 쓸 수 있는 내용만 정리한다.

## 핵심 개념

### 1. 모델을 부르기 전에 질문을 나눈다

| 질문 | 처리 | 이유 |
|---|---|---|
| 값 하나를 묻는 사실 질문(가격·잔고) | 코드가 조회해 바로 답 | 모델이 낄 이유가 없다. 0.1초, 틀릴 일 없음 |
| 사실처럼 보이는 판단 질문("더 오를까?") | 분석 | 사실 단어 + 판단 단어가 같이 있으면 분석 |
| 기법 하나("RSI 어때?") | 그 기법의 값·차트만 | 다른 분석을 섞지 않게 |
| 원인("왜 빠졌어?") | 흐름·청산·심리 데이터 | 지지·저항 나열이 답이 아니다 |

규칙은 보수적으로: **애매하면 분석으로 보낸다.** 사실로 잘못 보내면 답이 빈약해지고, 분석으로 잘못 보내면 느릴 뿐이다.

약한 단어 함정: "얼마"만 보고 가격 질문으로 판단하면 "수수료 얼마야?"에 시세를 답한다. 더 구체적인 단어가 잡히면 약한 단어는 버린다.

### 2. 세기·정의·전제 확인은 코드가 문장으로 준다

소형 모델이 자주 틀리는 세 가지는 지시로 고쳐지지 않았다.

- **세기**: "4개 중 몇 개가 상승인가" → 코드가 세서 "상승 1개, 하락 2개" 문장으로.
- **정의**: 용어 뜻을 바꿔 말하다 틀림 → 용어별 고정 문장.
- **전제**: "왜 빠졌어?"인데 실제로는 올랐음 → 코드가 "질문과 달리 +6.8% 올랐다" 줄을 넣음.

### 3. 모델이 옮겨 적을 자리에는 답에 나와도 되는 문장만

| 넣은 것 | 일어난 일 | 고친 방법 |
|---|---|---|
| 값 옆에 "~라고 하지 말 것" | 그 금지문이 답에 그대로 나옴 | 사실 문장으로 바꾸고 지시는 블록 밖으로 |
| 예시 문구 | 실제 값과 무관하게 예시를 씀 | 예시를 빼고 실제 값으로 문장을 만듦 |
| 낡은 이름("저항선") + 최신 필드(`side: support`) | 이름을 믿음 | 이름 자체를 지금 상태로 바꿈 |
| 이 질문과 상관없는 안내 줄 | 그 안내를 따라 한 줄 더 붙임 | 질문 종류에 따라 그 줄을 뺌 |

정리하면 **가까운 문장이 먼 지시를 이기고, 이름이 필드를 이긴다.**

### 4. 재고 → 고치고 → 다시 잰다

- 범주별 문항을 미리 고정하고(여기서는 12범주 × 4), 문항마다 기대 경로·기대 자료·있어야 할 내용을 적어 둔다.
- 기계 채점은 내가 만든 기준이라 후하다. 이름을 가린 교차 심사를 함께 둔다([[self-grading-circularity-blind-judge]]).
- 비교 심사는 두 답을 **같은 시점의 데이터**로 받아야 한다. 데이터가 달라지면 그 차이로 감점된다.
- 점검기에 걸린 문장은 직접 읽는다. 마지막에 남은 1건은 답이 아니라 점검기가 틀린 것이었다.

결과(참고): 48문항 통과 28 → 48, 근거와 대조되지 않는 숫자 답당 0.23 → 0.00. 대형 모델과의 블라인드 비교에서 군더더기는 줄었지만 결론의 타당성은 여전히 절반 수준 — 이 방법은 "맞는 도구를 고르고 틀린 정의를 말하지 않게" 할 뿐 추론력을 올리지는 않는다.

## 예제 코드

```python
import re

FACT = {"price": r"가격|시세|얼마", "balance": r"잔고|자산", "fee": r"수수료|펀딩"}
STRONG = {"balance", "fee"}                      # 이게 잡히면 약한 '얼마'는 버린다
ANALYSIS = r"왜|어때|할까|될까|전망|지지|저항|차트"

def classify(q: str) -> dict:
    facts = [k for k, pat in FACT.items() if re.search(pat, q)]
    if any(f in STRONG for f in facts):
        facts = [f for f in facts if f != "price" or re.search(r"가격|시세", q)]
    if facts and not re.search(ANALYSIS, q) and len(q) <= 60:
        return {"kind": "quick", "facts": facts}  # 코드가 답한다
    return {"kind": "analysis"}                   # 애매하면 분석

def trend_block(tfs: dict[str, str]) -> str:
    """옮겨 적힐 줄에는 사실만, 지시는 블록 끝에."""
    up = sum(v == "up" for v in tfs.values()); down = sum(v == "down" for v in tfs.values())
    lines = [f"- {tf}: {v}" for tf, v in tfs.items()]
    lines.append(f"- 개수: 상승 {up}개, 하락 {down}개")
    lines.append("- 가격이 선 하나를 넘는 것만으로는 추세 전환이 아니다")   # 금지문이 아니라 사실 문장
    return "\n".join(lines) + "\n위 내용으로 답하세요. 이 안내 문장은 답에 옮기지 않습니다.\n"

def role_label(name: str, level: float, price: float) -> str:
    """이름에 역할이 들어 있으면 지금 위치에 맞춰 바꾼다."""
    if "저항" in name and level < price:
        return name.replace("저항 ", "") + "(돌파됨 — 지금은 지지 역할)"
    if "지지" in name and level > price:
        return name.replace("지지 ", "") + "(이탈됨 — 지금은 저항 역할)"
    return name
```

## 면접 예상 질문

- **모든 질문을 LLM에 보내지 않고 앞에서 나누는 이유는?** 값 하나를 묻는 질문은 조회가 정답이고, 모델을 거치면 느리고 틀릴 여지만 생긴다. 분류가 애매하면 비용이 작은 쪽(분석)으로 보낸다.
- **프롬프트에 "~하지 마라"를 넣었는데 그 문장이 답에 나왔다. 왜?** 모델은 데이터 근처의 문장을 재료로 쓴다. 금지문을 값 옆에 두면 재료가 된다. 사실 문장으로 바꾸고 지시는 데이터 밖에 둔다.
- **필드로 최신 상태를 줬는데 모델이 옛 이름을 따른다. 어떻게?** 이름을 바꾼다. 서로 어긋나는 두 신호를 주면 사람이 읽기 쉬운 쪽(이름)을 따른다.
- **자기가 만든 채점 기준이 100%가 됐다. 믿어도 되나?** 아니다. 기준은 고친 것만 확인한다. 이름을 가린 교차 심사, 같은 시점 데이터, 걸린 문장 직접 읽기를 함께 한다.
