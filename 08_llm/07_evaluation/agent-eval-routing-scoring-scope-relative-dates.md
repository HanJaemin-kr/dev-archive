---
title: 평가 점수로 모델을 배정할 때 — 채점 범위 맹점·상대 날짜·군더더기 동작
domain: llm
category: evaluation
tags: [llm, evaluation, agents, tool-calling, routing, small-llm, date-parsing]
level: intermediate
status: published
created: 2026-12-11
updated: 2026-12-11
velog: false
related: ["llm-wiki:llm-에이전트-평가-채점범위-맹점-상대날짜", "llm-wiki:2026-12-08-worklog-dashboard-UX개편-개수통일-사람-대기상태-운영배포", "commit 8665c6a", "[[llm-computed-facts-absence-definition-thresholds]]", "[[small-llm-answer-skeleton-external-feedback]]", "[[self-grading-circularity-blind-judge]]"]
---

# 평가 점수로 모델을 배정할 때 — 채점 범위 맹점·상대 날짜·군더더기 동작

스터디 목적으로 정리. 할 일 관리 비서에서 "요청 종류별 평가 점수가 기준 이상이면 로컬 모델, 아니면 클라우드 모델"로 자동 배정하는 구조를 만들며 본 것.

## 핵심 개념

### 1. 구조: 제안 → 검증 → 확인 → 실행
모델은 `{reply, actions}` JSON으로 **제안만** 한다. 서버가 동작마다 검증하고, 사람이 체크한 것만 실행한다. 평가는 같은 경로(`ask`)에 가상 현황을 넣어 제안 동작을 기대값과 비교한다.

점수(케이스당 0~1): 동작 종류 0.4 + 대상 id 0.4 + 날짜 0.2, 기대 밖 동작 하나당 −0.25. 기대 동작이 없는 케이스(질문)는 **쓰기 동작이 없으면 1점**.

### 2. 채점 범위 맹점
질문 케이스는 "아무것도 안 바꿨나"만 본다. 그래서 14B 로컬 모델이 질문 종류 100점 → 자동 배정 → 실제 데이터에서 "다음 주 마감"에 이번 주 항목을 답했고, 응답도 44초(가상 현황 10개 vs 실제 58개).

- 배정 기준 점수는 **그 종류에서 무엇을 채점했는지**와 함께 본다. 채점이 결과 품질을 못 보는 종류는 점수와 무관하게 강한 모델로 고정한다.
- 평가 현황의 크기·분포를 실제와 비슷하게 맞춘다. 작은 현황에서는 속도와 정확도가 과대평가된다.

### 3. 상대 날짜는 모델에게 계산시키지 않는다
프롬프트에 "앞으로 14일 날짜=요일 표"를 넣어도 14B 모델은 '다음 주 월요일'을 일요일로, '금요일'을 다음 주 수요일로 고르는 등 30건 중 5건을 틀렸다(대형 모델은 같은 표로 정확).

요청 문장에서 표현을 정규식으로 찾아 코드가 날짜를 계산하고, 프롬프트에 "요청 속 날짜: '다음 주 월요일' = 2026-12-14(월)" 한 줄로 넣자 5건 모두 해결됐다.

주의할 정의(팀마다 다를 수 있으니 명시):
- 주의 시작 = 월요일.
- 요일만 말하면 오늘 포함 가장 가까운 그 요일.
- 'N일'이 이미 지났으면 다음 달.

### 4. 소형 모델의 '친절한 군더더기'
'완료 처리' 요청에 완료 동작 + 같은 대상 상태를 '확인 대기'로 바꾸는 동작을 덧붙였다. 실행 순서상 완료가 풀린다. 사람은 체크 화면에서 놓치기 쉬우므로, 같은 묶음 안의 **모순 동작은 검증 단계에서 제거**한다.

결과: 14B 로컬 96.2 → 100점(30건), 평균 1.2초. 대형 모델 기준선 96.7점 · 3.4초.

## 예제 코드

```python
import re
from datetime import date, timedelta

WD = "월화수목금토일"
WEEK = {"이번 주": 0, "다음 주": 1, "다다음 주": 2}
PAT = re.compile(r"(?P<week>다다음 주|다음 주|이번 주)?\s*(?P<wd>[월화수목금토일])요일")

def resolve(text: str, today: date) -> list[tuple[str, str]]:
    out = []
    for m in PAT.finditer(text):
        wd = WD.index(m["wd"])
        if m["week"]:  # 주 지정: 그 주 월요일 + 요일
            monday = today - timedelta(days=today.weekday()) + timedelta(weeks=WEEK[m["week"]])
            d = monday + timedelta(days=wd)
        else:          # 요일만: 오늘 포함 가장 가까운 그 요일
            d = today + timedelta(days=(wd - today.weekday()) % 7)
        out.append((m.group(0), d.isoformat()))
    return out

# resolve("다음 주 월요일로 미뤄줘", date(2026, 12, 9)) -> [("다음 주 월요일", "2026-12-14")]

def tidy(actions):
    """같은 묶음에서 완료한 대상의 상태 변경은 뺀다."""
    done = {a["args"]["id"] for a in actions if a["type"] == "complete_task"}
    out = []
    for a in actions:
        if a["type"] == "update_task" and a["args"].get("id") in done and "status" in a["args"]:
            rest = {k: v for k, v in a["args"].items() if k != "status"}
            if len(rest) <= 1:
                continue
            a = {**a, "args": rest}
        out.append(a)
    return out
```

## 면접 예상 질문

- 평가 점수로 모델 라우팅을 할 때 어떤 점수를 믿으면 안 되나? → 채점 기준이 결과 품질을 보지 않는 항목(예: '부작용 없음'만 확인하는 질문 케이스). 채점 범위를 라우팅 기준과 함께 관리.
- 로컬 모델에 상대 날짜를 맡기지 않는 이유와 대안은? → 표를 줘도 오프바이원이 잦음. 결정적 계산(코드)으로 풀고 결과를 주입, 모델은 선택·문장화만.
- 도구 호출 에이전트에서 사람 확인 단계가 있어도 서버 검증이 필요한 이유는? → 사람은 다수 동작 중 모순(완료 후 재오픈)을 놓친다. 실행 직전 재검증·모순 제거·되돌리기 기록을 둔다.
