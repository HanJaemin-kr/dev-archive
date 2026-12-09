---
title: rdbms 인덱스
domain: database
category: rdbms
generated: true
---

# 04_database/01_rdbms 인덱스

<!-- AUTO:BEGIN — build_index.py가 생성/관리합니다. 직접 편집하지 말고 `python scripts/build_index.py`로 재생성하세요. -->

## 노트

| 노트 | 요약 |
|------|------|
| [[04_database/01_rdbms/db-migration-mysql-to-postgresql|MySQL → PostgreSQL 이전 — 차이점과 무중단 이전 방법]] | 복제본에서 시험 — 운영 DB 를 덤프해 시험 환경에서만 작업한다. |
| [[04_database/01_rdbms/db-open-source-license|DB 오픈소스 라이선스 — MySQL·MariaDB·PostgreSQL 을 제품에 넣을 때]] | 실행·사용은 제한 없음(상업적 사용 포함). |
| [[04_database/01_rdbms/index|인덱스 (Index)]] | 특정 컬럼 값으로 행을 빠르게 찾기 위한 자료구조. |
| [[04_database/01_rdbms/metadata-lock|MySQL 메타데이터 락 (MDL)]] | MySQL 5.5+는 트랜잭션이 테이블에 접근하면 그 테이블의 메타데이터 락(MDL) 을 잡고 트랜잭션이 끝날 때까지 유지한다… |
| [[04_database/01_rdbms/normalization|정규화 (Normalization)]] | 데이터 중복 제거 |
| [[04_database/01_rdbms/sql|SQL]] | LEFT JOIN에서 테이블 순서만 바꾼 것과 동일 |
| [[04_database/01_rdbms/transaction|트랜잭션 (Transaction)]] | 하나의 논리적 작업 단위로 묶인 SQL 집합. 전부 성공하거나 전부 실패해야 한다. |

<!-- AUTO:END -->
