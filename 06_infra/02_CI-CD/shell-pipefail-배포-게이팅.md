---
title: 셸 파이프와 && — 테스트 실패인데 배포가 진행되는 이유
domain: infra
category: CI-CD
tags: [infra, ci-cd, bash, shell, pipefail]
level: beginner
status: published
created: 2026-12-04
updated: 2026-12-04
velog: false
related: ["jaemin-llm-wiki: 2026-12-04-predict-trade-잔여코드-정리-마감지난-shadow-retire", "PredicTrade c537056"]
---

# 셸 파이프와 && — 테스트 실패인데 배포가 진행되는 이유

## 핵심 개념
- 파이프라인 `a | b`의 종료 코드는 기본적으로 **마지막 명령 `b`의 종료 코드**다.
- 그래서 `pytest -q | tail -5 && deploy` 는 pytest가 실패해도 `tail`이 성공(0)하므로 `deploy`가 실행된다.
- 해결 방법:
  1. `set -o pipefail` — 파이프 안의 어느 명령이라도 실패하면 파이프 전체가 실패.
  2. 출력 줄이기가 필요하면 파일로 받고 종료 코드를 따로 확인: `pytest -q > out.txt; rc=$?; tail -5 out.txt; [ $rc -eq 0 ] && deploy`.
  3. bash 전용: `${PIPESTATUS[0]}` 로 파이프 첫 명령의 종료 코드를 읽는다.
- 스터디 사례: 테스트 기대값을 바꾸지 않은 채 설정 기본값을 바꿨는데, `pytest | tail && docker compose up` 이 그대로 재배포됐다. 변경 자체는 문제없었지만 게이트가 없었던 것과 같다.

## 예제 코드
```bash
# 잘못된 게이팅
pytest -q | tail -3 && echo "deploy"      # pytest 실패해도 deploy 출력

# 올바른 게이팅 1
set -o pipefail
pytest -q | tail -3 && echo "deploy"      # pytest 실패 시 deploy 안 함

# 올바른 게이팅 2 (PIPESTATUS)
pytest -q | tail -3
if [ "${PIPESTATUS[0]}" -eq 0 ]; then echo "deploy"; fi
```
- CI 러너(GitHub Actions의 `bash` 셸)는 기본으로 `-eo pipefail`을 켜지만, 로컬·임의 스크립트는 켜지 않는다.

## 면접 예상 질문
- `cmd1 | cmd2` 의 종료 코드는 무엇으로 결정되나? `pipefail`은 무엇을 바꾸나?
- `set -e` 만으로 파이프 중간 실패를 잡을 수 있나? (없다 — 파이프의 종료 코드가 마지막 명령 기준이므로)
- `PIPESTATUS`는 언제 쓰나?
