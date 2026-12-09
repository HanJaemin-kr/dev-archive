---
title: DB 오픈소스 라이선스 — MySQL·MariaDB·PostgreSQL 을 제품에 넣을 때
domain: database
category: rdbms
tags: [database, rdbms, license, gpl, mysql, mariadb, postgresql, open-source]
level: intermediate
status: published
created: 2026-12-09
updated: 2026-12-09
velog: false
related: ["[[db-migration-mysql-to-postgresql]]", "[[normalization]]"]
---

# DB 오픈소스 라이선스 — MySQL·MariaDB·PostgreSQL 을 제품에 넣을 때

> 스터디 노트. 법률 자문이 아니라 라이선스 문서를 읽고 정리한 일반 해석이다. 실제 판매 전에는 법무 검토가 필요하다.

## 핵심 개념

### 1. 세 DB 의 라이선스
| | MySQL Community | MariaDB | PostgreSQL |
|---|---|---|---|
| 서버 | GPLv2 (+OpenSSL 링크 허가) | GPLv2 | PostgreSQL License (MIT/BSD 계열) |
| 공식 클라이언트 라이브러리 | GPL (FOSS 예외는 오픈소스 앱 전용) | LGPL | 자유 |
| 소유 | Oracle — 상용 이중 라이선스 판매 | 재단·회사 | 커뮤니티 |

### 2. GPLv2 가 실제로 요구하는 것
- **실행·사용은 제한 없음**(상업적 사용 포함).
- 의무는 **배포할 때만**: 라이선스 전문·저작권 고지 + 소스 제공(또는 3년간 소스 제공 서면 약속). 받은 사람의 수정·재배포를 막으면 안 된다.
- 수정해서 배포하면 수정분도 GPL.
- **단순히 함께 묶는 것(aggregation)은 GPL 을 퍼뜨리지 않는다** — 같은 이미지에 DB 와 앱이 있어도 별개 프로그램.
- 네트워크로 서비스만 하는 것(SaaS)은 배포가 아니다(GPLv2 에는 AGPL 같은 네트워크 조항이 없다).

| 상황 | GPL DB 사용 시 의무 |
|---|---|
| 자체 서버에서 서비스만 제공(SaaS) | 없음 |
| 고객 서버에 설치하는 제품에 DB 포함 / 이미지·장비 납품 | 고지 + 소스 입수처 안내(수정 안 한 공식 버전이면 간단) |
| DB 소스를 고쳐서 배포 | 수정분 공개 |
| GPL 클라이언트 라이브러리를 앱에 링크 | 앱까지 GPL 이 번진다는 해석이 있음 → 피한다 |

### 3. "MySQL 넣어서 팔면 안 된다"는 말의 정체
- GPL 조문 자체는 판매를 막지 않는다.
- 하지만 **저작권자인 Oracle 의 공식 입장**이 "상용 소프트웨어를 MySQL 과 결합해 배포하면서 소스를 공개하지 않으려면 상용 라이선스 계약이 필요"다. "결합"을 넓게 해석하므로, 조문상 다툴 여지가 있어도 **분쟁 자체가 리스크**다.
- 그래서 납품형 제품은 MySQL 대신 MariaDB 나 PostgreSQL 을 많이 고른다.

### 4. 선택 기준
| 우선순위 | 선택 | 이유 |
|---|---|---|
| 1 | PostgreSQL | 라이선스 질문 자체가 없다. 단, MySQL 에서 옮기는 비용이 크다 |
| 2 | MariaDB | MySQL 과 거의 호환(이전 비용 작음), 이중 라이선스 압박 없음, 커넥터 LGPL. 서버는 여전히 GPL → 고지 의무 |
| 3 | MySQL | SaaS 로만 쓰면 문제없음. 납품형이면 상용 라이선스 검토 |

### 5. 앱 쪽에서 볼 것
- 드라이버: Node `mysql2`(MIT), Python `PyMySQL`(MIT) 처럼 **GPL 이 아닌 재구현 드라이버**로 네트워크 접속하면 앱은 별개 프로그램.
- DB 보다 더 자주 걸리는 것: **상용 라이선스 프론트 라이브러리**(차트 등), **라이선스가 바뀐 소프트웨어**(예: Redis 7.4 부터 비오픈 라이선스 → 7.2 고정 또는 Valkey).
- 소프트웨어 인증·조달 심사에 대비해 **SBOM(의존성 라이선스 목록)** 을 만들어 둔다.

## 예제 코드

### 의존성 라이선스 목록 뽑기
```bash
# Node 프로젝트
npx license-checker --summary
npx license-checker --onlyAllow "MIT;ISC;BSD-2-Clause;BSD-3-Clause;Apache-2.0" --production

# Python 프로젝트
pip install pip-licenses
pip-licenses --format=markdown --order=license
```

### 설치형 제품에 넣는 오픈소스 고지 예시 (THIRD_PARTY_NOTICES)
```text
This product includes MariaDB Server 11.4 (GPLv2).
Source code: https://mariadb.org/download/ (exact version: 11.4.x, unmodified)
License text: licenses/GPL-2.0.txt
```

## 면접 예상 질문
1. **GPL 소프트웨어를 상업적으로 팔 수 있나?** 있다. 사용·판매는 자유이고, 배포할 때 소스 제공·고지 의무가 생긴다.
2. **SaaS 로 GPL DB 를 쓰면 소스를 공개해야 하나?** GPLv2 는 아니다(배포가 아님). AGPL 이면 네트워크 사용자에게도 소스를 제공해야 한다.
3. **MySQL 과 MariaDB 라이선스 차이는?** 서버는 둘 다 GPLv2. 차이는 소유자의 상용 라이선스 정책과 클라이언트 라이브러리(GPL vs LGPL).
4. **제품에 DB 를 넣는다면 무엇을 고르나?** 라이선스만 보면 PostgreSQL. 기존 MySQL 코드가 많으면 MariaDB 가 이전 비용이 작다.
