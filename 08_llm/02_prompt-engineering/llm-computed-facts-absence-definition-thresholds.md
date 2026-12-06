---
title: 코드가 계산한 신호를 LLM에 넘기는 법 — 부재 명시·정의·조건 가격
domain: llm
category: prompt-engineering
tags: [llm, prompt-engineering, grounding, hallucination, small-llm, technical-analysis, divergence]
level: intermediate
status: published
created: 2026-12-07
updated: 2026-12-07
velog: false
related: ["llm-wiki:llm-계산결과-전달-부재명시-정의-조건가격", "llm-wiki:2026-12-07-predict-trade-차트상담-다이버전스-보강", "commit c14340d", "[[small-llm-answer-skeleton-external-feedback]]", "[[self-grading-circularity-blind-judge]]"]
---

# 코드가 계산한 신호를 LLM에 넘기는 법 — 부재 명시·정의·조건 가격

스터디 목적으로 정리. 차트 지표(RSI 다이버전스 등)를 코드로 계산하고, 그 결과를 LLM이 설명하게 하는 구조에서 생기는 오류와 대응.

## 핵심 개념

### 1. 결과만 주면 모델이 빈칸을 메운다
코드는 정확히 계산했는데, 프롬프트에 **결과 목록만** 넣으면 모델(특히 10B대 로컬 모델)은 빠진 정보를 일반 지식으로 채운다. 사례(14B 로컬 모델, 같은 질문 3개):

| 프롬프트에 없던 것 | 모델이 한 실수 |
|---|---|
| 0건일 때 표시 (섹션 자체를 생략) | "계산했는데 없음"과 "계산 안 함"을 구분 못 함 |
| 용어 정의 | "다이버전스 없음"은 맞게 말하고, 이어서 정의를 거꾸로 설명 |
| 판단이 바뀌는 가격 | 무효 조건을 다른 지표의 레벨로 지어냄 |
| 상태를 나타내는 쉬운 말 | "아직 확인 전인 후보"를 "유효하지 않다"로 옮김 |

### 2. 같이 넣을 네 가지
1. **부재 명시**: `최근 20봉 안에 끝난 다이버전스 없음 ('있다'고 말하지 말 것)`
2. **정의 한 줄**: `일반 상승 = 가격 저점↓·지표 저점↑ / 히든 상승 = 가격 저점↑·지표 저점↓ …`
3. **조건 가격 미리 계산**: `확인: 106.0 위 마감 · 무효: 93.0 아래 마감` + "아래 숫자만 인용"
4. **상태 단어를 판단 그대로**: `유효한 후보(아직 확인 전)` / `유효·확인됨` / `무효(더 이상 근거 아님)`

추가 후 같은 3문항에서 사실 오류 3 → 0 (표본이 작아 경향으로만 볼 것).

### 3. 다이버전스 상태 정의 (예시)
두 번째 피벗 이후 **마감봉 종가** 기준. 상승 다이버전스(저점 비교):
- 종가가 두 번째 저점 아래 → **무효** (확인보다 우선)
- 종가가 두 저점 사이 최고가 위 → **확인**
- 둘 다 아님 → **후보**

하락 다이버전스는 대칭.

### 4. 검증은 두 층으로
- **구현 검증**: 같은 정의를 별도 코드로 다시 구현해 결과 집합을 비교(이번엔 28개 조합 중 데이터 충분한 24개 일치). 정의가 좋은지는 검증하지 않는다는 점을 같이 적는다.
- **전달 검증**: 실제 엔드포인트에 질문하고 답을 정답과 대조. 자기 점검기로 채점하면 후하게 나온다.

### 5. 다른 시스템이 이미 그 출력을 읽고 있으면
사전등록 실험 등이 기존 출력 목록을 입력으로 쓰고 있으면, 표시 개선은 **필드를 덧붙이는 방식**으로만 한다. 목록 자체를 바꾸면 실험 도중 입력이 바뀐다.

## 예제 코드

```python
def render(divs: list[dict], recent: int = 20) -> list[str]:
    definition = ("정의: 일반 상승=가격 저점↓·지표 저점↑ / 일반 하락=가격 고점↑·지표 고점↓ / "
                  "히든 상승=가격 저점↑·지표 저점↓ / 히든 하락=가격 고점↓·지표 고점↑")
    if not divs:
        return [f"최근 {recent}봉 안에 끝난 다이버전스 없음 ('있다'고 말하지 말 것)", definition]
    out = [definition + " · 무효/확인 가격은 아래 숫자만 인용"]
    for d in divs:
        bull = d["bias"] == "bullish"
        inval = f"{d['price_2']} {'아래' if bull else '위'} 마감"
        if d["state"] == "invalidated":
            state = "무효(더 이상 근거 아님)"
        elif d["state"] == "confirmed":
            state = f"유효·확인됨 · 무효: {inval}"
        else:
            state = (f"유효한 후보(아직 확인 전) — 확인: {d['confirm_level']} "
                     f"{'위' if bull else '아래'} 마감 · 무효: {inval}")
        out.append(f"{d['name']} · {d['indicator']} · {d['bars_since']}봉 전 · {state}")
    return out
```

```python
def state_after_second_pivot(closes_after, p2_price, confirm_level, bullish):
    if not closes_after:
        return "pending"
    if bullish:
        if min(closes_after) < p2_price:
            return "invalidated"
        return "confirmed" if max(closes_after) > confirm_level else "pending"
    if max(closes_after) > p2_price:
        return "invalidated"
    return "confirmed" if min(closes_after) < confirm_level else "pending"
```

## 면접 예상 질문

- Q. 코드가 정확히 계산한 값을 줬는데도 LLM이 틀리는 이유는?
  A. 결과만 주면 모델은 정의·조건·부재 여부를 스스로 추론해 채운다. 작은 모델일수록 일반 지식으로 메우다 틀린다. 정의·조건 가격·0건 표시를 같이 줘서 추론할 자리를 없앤다.
- Q. "없음"을 왜 굳이 적나?
  A. 섹션이 비어 있으면 "계산했는데 없음"과 "입력이 빠짐"을 구분할 수 없어, 모델이 근거 없이 있다고 말할 여지가 생긴다.
- Q. 이런 개선이 효과 있었는지 어떻게 확인하나?
  A. 정답을 별도 구현으로 만들고, 실제 서비스 경로의 답을 그 정답과 대조한다. 자기 점검 로직으로 채점하면 같은 맹점을 공유해 과대평가된다.
- Q. 기존 출력을 다른 실험이 쓰고 있을 때 표시를 어떻게 바꾸나?
  A. 기존 필드·목록은 그대로 두고 새 필드를 덧붙인다. 입력이 중간에 바뀌면 실험 결과를 해석할 수 없다.
