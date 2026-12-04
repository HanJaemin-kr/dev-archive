---
title: Shadow 실험 판정 설계 — 마감·독립 표본·축소 게이트 기준
domain: ai
category: evaluation
tags: [ai, evaluation, shadow, experiment, statistics, multiple-testing]
level: intermediate
status: published
created: 2026-12-04
updated: 2026-12-04
velog: false
related: ["jaemin-llm-wiki: 2026-12-04-predict-trade-잔여코드-정리-마감지난-shadow-retire", "jaemin-llm-wiki: shadow-first-측정우선-게이트", "PredicTrade 3d4cbab", "PredicTrade c537056"]
---

# Shadow 실험 판정 설계 — 마감·독립 표본·축소 게이트 기준

## 핵심 개념
Shadow 실험 = 결정에는 쓰지 않고 "적용했다면"을 기록만 하는 실험. 스터디 프로젝트(코인 자동매매)에서 마감 지난 실험 11개를 한 번에 판정하며 정리한 원칙.

1. **마감일은 판정 실행과 묶어야 한다.** 레지스트리에 마감을 적어도 그날 누가 판정을 돌리지 않으면 실험은 무기한 돈다(2.5개월 방치 사례). 마감 = 캘린더 항목 + 판정 스크립트 + 판정 결과(승격/종료/연장 사유) 세트.
2. **판정 결과는 셋 중 하나로 닫는다:** promote(사람 승인 + 소규모 시범), retire(표본 충분 + 효과 없음), insufficient_retire(마감에 표본 부족). "조금만 더 보자"는 기준 완화와 같다.
3. **독립 표본을 센다.** 같은 신호가 여러 번 기록되면(예: 진행 중인 주봉을 매 주기 재평가) 행 수는 많아도 서로 겹친 결과다. 주봉 신호 수백 행이 실제로는 독립 주 6~12개였다. 표본 기준(min_n)은 겹침 제거 후 수에 적용한다.
4. **축소(scale-down) 게이트는 "축소 대상이 손실이었나"로 판정한다.** 발화 횟수가 많아도 축소했을 거래가 평균 이익(+0.45~0.61%)이면 승격 시 승자를 깎는다. 비교는 대상 코호트의 실현 결과 vs 나머지.
5. **보류(HOLD) 계측은 "진입했다면" 수익으로 판단.** 모든 보류 사유에서 가상 수익이 음수면 보류 로직은 올바른 보수이고 기준 완화 근거가 없다. 이때 비용 가정이 실제보다 낮으면(8bp vs 42bp) 결론은 더 강해진다.
6. **다중 검정.** 수백~수천 셀을 동시에 보면 우연 통과가 생긴다 → 전체 후보군 기준 BH(FDR) + 디플레이션 샤프(DSR)를 오프라인 일괄 적용. 셀 단위 즉석 판정 금지.
7. **꺼진 실험의 잔여 기록을 끊는다.** 꺼진 게이트가 "pass/disabled" 행을 계속 남기면 "예전엔 작동했는데 지금 조용하다"류 점검 도구가 오탐한다.

## 예제 코드
```python
def independent_count(events, horizon):
    """같은 (key) 안에서 앞 신호의 지평 안에 있는 신호는 제외하고 센다."""
    last_end, n = {}, 0
    for e in sorted(events, key=lambda e: e["ts"]):
        k = (e["symbol"], e["tf"], e["side"])
        if e["ts"] >= last_end.get(k, float("-inf")):
            n += 1
            last_end[k] = e["ts"] + horizon[e["tf"]]
    return n

def judge_scale_gate(flagged_pnl, min_n=20, bar=-0.5):
    """축소 게이트: 축소 대상 평균이 bar(%) 이하로 손실이어야 승격 후보."""
    if len(flagged_pnl) < min_n:
        return "insufficient"
    avg = sum(flagged_pnl) / len(flagged_pnl)
    return "promote_candidate" if avg <= bar else "retire"
```

## 면접 예상 질문
- shadow 실험의 표본 수가 충분해 보이는데 결론을 믿기 어려운 경우는? (겹친 신호·자기상관)
- 축소형 리스크 게이트의 효과는 어떤 지표로 판정해야 하나?
- 수천 개 셀을 동시에 검정할 때 거짓 발견을 어떻게 통제하나? (BH-FDR, DSR)
- 마감 시 표본이 부족한 실험은 연장해야 하나 종료해야 하나?
