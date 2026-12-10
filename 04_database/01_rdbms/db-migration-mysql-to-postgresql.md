---
title: DB 전환 — MySQL 에서 PostgreSQL 로 (라이선스 판단부터 무중단 전환까지)
domain: database
category: rdbms
tags: [database, rdbms, mysql, postgresql, migration, license, gpl, orm, cdc, binlog]
level: advanced
status: published
created: 2026-12-09
updated: 2026-12-10
velog: false
related: ["[[normalization]]", "[[transaction]]", "[[metadata-lock]]"]
---

# DB 전환 — MySQL 에서 PostgreSQL 로 (라이선스 판단부터 무중단 전환까지)

> 스터디 노트. 운영 중인 서비스의 DB 를 MySQL 에서 PostgreSQL 로 바꾸는 전 과정을 한 흐름으로 정리했다. 라이선스 부분은 법률 자문이 아니라 공개된 라이선스 문서를 읽은 일반 해석이다. 예시의 DB·표·컬럼 이름(`shop`, `orders`, `events` …)은 설명용으로 지어낸 것이다.

## 전체 흐름

```
0. 왜 바꾸나(라이선스·기능) ─▶ 1. 시험 환경 ─▶ 2. 스키마 기준 정하기 ─▶ 3. 타입·값 변환 규칙
   ─▶ 4. 초기 복사 ─▶ 5. 앱 코드 겸용화 ─▶ 6. 동작 비교 ─▶ 7. 실시간 복제(CDC)
   ─▶ 8. 대조·검증 ─▶ 9. 빠지기 쉬운 것 점검 ─▶ 10. 단계적 전환·되돌리기
```
원칙: **기존 DB 는 끝까지 정본**이고, 새 DB 는 따라오기만 한다. 언제든 멈추고 되돌릴 수 있어야 한다.

---

## 0. 왜 바꾸나 — DB 라이선스

### 세 DB 의 라이선스
| | MySQL Community | MariaDB | PostgreSQL |
|---|---|---|---|
| 서버 | GPLv2 (+OpenSSL 링크 허가) | GPLv2 | PostgreSQL License (MIT/BSD 계열) |
| 공식 클라이언트 라이브러리 | GPL (FOSS 예외는 오픈소스 앱 전용) | LGPL | 자유 |
| 소유 | Oracle — 상용 이중 라이선스 판매 | 재단·회사 | 커뮤니티 |

### GPLv2 가 실제로 요구하는 것
- 실행·사용은 제한이 없다(상업적 사용 포함).
- 의무는 **배포할 때만** 생긴다: 라이선스 전문·저작권 고지 + 소스 제공(또는 3년간 소스 제공 서면 약속).
- 수정해서 배포하면 수정분도 GPL.
- 단순히 함께 묶는 것(aggregation)은 GPL 을 퍼뜨리지 않는다 — 같은 이미지에 DB 와 앱이 있어도 별개 프로그램.
- 네트워크 서비스만 하는 것(SaaS)은 배포가 아니다(GPLv2 에는 AGPL 같은 네트워크 조항이 없다).

| 상황 | GPL DB 사용 시 의무 |
|---|---|
| 자체 서버에서 서비스만 제공 | 없음 |
| 고객 서버에 설치하는 제품·장비에 DB 포함 | 고지 + 소스 입수처 안내 |
| DB 소스를 고쳐서 배포 | 수정분 공개 |
| GPL 클라이언트 라이브러리를 앱에 링크 | 앱까지 GPL 이 번진다는 해석이 있음 → 피한다 |

### "MySQL 넣어서 팔면 안 된다"는 말의 정체
- GPL 조문 자체는 판매를 막지 않는다.
- 하지만 저작권자인 Oracle 의 공식 입장은 "상용 소프트웨어를 MySQL 과 결합해 배포하면서 소스를 공개하지 않으려면 상용 라이선스가 필요"다. "결합"을 넓게 해석하므로 **분쟁 가능성 자체가 리스크**다.
- 그래서 설치·납품형 제품은 MariaDB 나 PostgreSQL 을 많이 고른다.

| 우선순위 | 선택 | 이유 |
|---|---|---|
| 1 | PostgreSQL | 라이선스 질문이 없다. 대신 MySQL 에서 옮기는 비용이 크다 → 이 글의 나머지 |
| 2 | MariaDB | MySQL 과 거의 호환, 커넥터 LGPL. 서버는 GPL 이라 고지 의무 |
| 3 | MySQL | SaaS 로만 쓰면 문제없음. 납품형이면 상용 라이선스 검토 |

앱 쪽 점검: Node `mysql2`(MIT)·Python `PyMySQL`(MIT) 같은 GPL 이 아닌 드라이버를 쓰는지, 상용 라이선스 프론트 라이브러리나 라이선스가 바뀐 소프트웨어(예: Redis 7.4 이후)가 섞여 있지 않은지 SBOM 으로 확인한다.
```bash
npx license-checker --onlyAllow "MIT;ISC;BSD-2-Clause;BSD-3-Clause;Apache-2.0" --production
pip-licenses --format=markdown --order=license
```

---

## 1. 시험 환경
- 운영 DB 를 덤프해 **복제본에서만** 작업한다. 운영 DB 에는 마지막 단계(복제 계정 추가) 전까지 아무것도 하지 않는다.
- 새 DB 는 운영 서버 옆에 두더라도 **포트를 외부에 열지 않고**(루프백 또는 내부 네트워크만), 데이터 디렉터리는 용량이 넉넉한 별도 디스크에 bind mount 로 둔다. PostgreSQL 은 같은 데이터도 MySQL 보다 크게 잡힌다(행 헤더, 복사 중 쌓이는 WAL).

## 2. 스키마 기준 정하기
- 자동 변환 도구(pgloader 등)는 빠르지만 **타입 해석이 ORM 과 다를 수 있다**. 예: MySQL 8 은 `tinyint(1)` 의 표시 폭을 없애서, boolean 으로 쓰던 컬럼이 정수형으로 옮겨진다 → ORM 은 boolean 을 기대하는데 DB 는 정수.
- ORM 을 쓰면 **ORM 모델(엔티티)로 대상 스키마를 생성**하는 편이 앱과 어긋나지 않는다.
- 그 전에 할 일: **엔티티와 실제 DB 구조를 대조해 맞춘다.** 손으로 고친 컬럼, 엔티티에 없는 인덱스, 길이가 다른 문자열 컬럼이 오래된 서비스에는 꽤 쌓여 있다.
- MySQL 기능 중 PostgreSQL 에 없는 것은 대체물을 스키마에 넣는다.
  - `ON UPDATE CURRENT_TIMESTAMP` → `BEFORE UPDATE` 트리거
  - `AUTO_INCREMENT` → `identity`/시퀀스
  - `ENUM`·`SET` → `CHECK` 제약이나 텍스트
  - 대소문자 무시 콜레이션 → `citext` 또는 ICU 비결정 콜레이션

```sql
CREATE OR REPLACE FUNCTION set_on_update_ts() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE col text;
BEGIN
  FOREACH col IN ARRAY TG_ARGV LOOP
    NEW := jsonb_populate_record(NEW, jsonb_build_object(col, LOCALTIMESTAMP));
  END LOOP;
  RETURN NEW;
END $$;
CREATE TRIGGER trg_on_update_ts BEFORE UPDATE ON settings
  FOR EACH ROW EXECUTE FUNCTION set_on_update_ts('updated_at');
```

## 3. 타입·값 변환 규칙
MySQL 이 허용하던 값을 PostgreSQL 이 거부하는 경우가 많다. 변환 규칙을 **함수 하나로 만들어 초기 복사와 실시간 복제가 같이 쓰게** 한다. 둘이 다르면 복사한 행과 나중에 들어온 행의 모양이 달라진다.

| MySQL 값 | PostgreSQL 저장 | 이유·주의 |
|---|---|---|
| `tinyint(1)`, `bit(1)` → boolean 컬럼 | `bool(int(v))`, bit 는 `b'\x00'` = false | 대상 타입을 보고 판단 |
| JSON | JSON 텍스트 | binlog 라이브러리에 따라 bytes 키를 가진 dict 로 온다 → 먼저 문자열로 풀기 |
| `0000-00-00` 날짜 | NULL | 0월 0일은 존재하지 않는 날짜라 파싱할 수 없다. `0001-01-01`·`1970-01-01` 같은 대체값은 정렬·기간 조회에 진짜 날짜처럼 섞이고, `-infinity` 는 앱(JS Date, ORM)이 다루지 못한다 |
| 문자열이 bytes 로 옴 | UTF-8 디코드 | `bytea` 컬럼만 그대로 |
| Decimal/float → 정수 컬럼 | 정수로 | |
| `TIME` (timedelta) | 문자열 또는 `interval` | |
| `SET` | 구분자로 이은 문자열 | |
| 계산(generated) 컬럼 | 넣지 않음 | 대상이 직접 계산 |
| 대상에 없는 컬럼 | 건너뜀 | **조용히 빠지므로 반드시 따로 점검**(9절) |

`0000-00-00` 은 MySQL 의 `sql_mode` 에 `STRICT_TRANS_TABLES` + `NO_ZERO_DATE`·`NO_ZERO_IN_DATE` 가 켜져 있으면 새로 생기지 않는다(MySQL 5.7 이후 기본값). 이 설정을 켜기 전에 들어간 옛 행에만 남아 있을 수 있다.

```python
def conv(v, pgtype):
    if v is None: return None
    if pgtype == 'boolean':
        return v not in (b'\x00', b'') if isinstance(v, (bytes, bytearray)) else bool(int(v))
    if pgtype in ('json', 'jsonb'):
        if isinstance(v, (bytes, bytearray)): v = v.decode('utf-8', 'replace')
        return v if isinstance(v, str) else json.dumps(plain(v), ensure_ascii=False, default=str)
    if isinstance(v, str) and v.startswith('0000-00-00'): return None
    if isinstance(v, (bytes, bytearray)) and pgtype != 'bytea': return v.decode('utf-8', 'replace')
    if pgtype in ('integer', 'bigint', 'smallint') and isinstance(v, (Decimal, float)): return int(v)
    if isinstance(v, timedelta): return str(v)
    if isinstance(v, set): return ','.join(sorted(v))
    return v
```

## 4. 초기 복사
- **스트리밍**: 서버 쪽 커서(PyMySQL `SSCursor`)로 읽어 PostgreSQL `COPY` 로 흘려 보낸다. 전체를 메모리에 올리지 않는다.
- **컬럼 교집합**: 양쪽 `information_schema.columns` 를 읽어 공통 컬럼만, generated 제외.
- **시퀀스 맞추기**: 복사 후 `SELECT setval(pg_get_serial_sequence('orders','id'), max(id)) FROM orders;`
- 끝나면 `VACUUM ANALYZE` 로 통계를 만든다(안 하면 첫 쿼리 계획이 나쁘다).
- 결과 요약 파일을 쓰는 스크립트라면 출력 디렉터리를 읽기 전용으로 마운트하지 않았는지 확인 — 복사는 다 끝났는데 마지막 쓰기에서 실패한다.

```python
with my.cursor(pymysql.cursors.SSCursor) as src, pg.cursor().copy(
        f'COPY "{t}" ({", ".join(q(c) for c in cols)}) FROM STDIN') as cp:
    src.execute(f'SELECT {", ".join(f"`{c}`" for c in cols)} FROM `{t}`')
    for row in src:
        cp.write_row([conv(v, pgtypes[c]) for c, v in zip(cols, row)])
```

## 5. 앱 코드 겸용화
전환 기간에는 같은 코드가 두 DB 에서 돌아야 한다. ORM 쿼리는 대부분 그대로 되지만 직접 쓴 SQL 은 고쳐야 한다. **한 문법(MySQL)으로 두고 실행 직전에 변환하는 계층**을 두면 코드 변경이 줄어든다.

| MySQL | PostgreSQL |
|---|---|
| `?` 자리표시자, `IN (?)` 배열 펼침 | `$1..$n`, 배열은 `= ANY($1)` |
| 백틱 식별자 | 큰따옴표, 따옴표 없는 이름은 소문자로 접힘 |
| `LAST_INSERT_ID`, affectedRows | `INSERT … RETURNING`, 명령 태그의 행 수 |
| `UNIX_TIMESTAMP` / `FROM_UNIXTIME` | `EXTRACT(EPOCH FROM …)` / `to_timestamp()` + `AT TIME ZONE` |
| `DATE_FORMAT`, `IF()`, `IFNULL` | `to_char`, `CASE`, `COALESCE` |
| `ON DUPLICATE KEY UPDATE`, `INSERT IGNORE` | `ON CONFLICT (유니크 컬럼) DO UPDATE / DO NOTHING` |
| `GET_LOCK` | `pg_try_advisory_lock` |
| 오류 번호 1062 / 1451 / 1213 | SQLSTATE 23505 / 23503 / 40P01 |
| 비엄격 모드는 잘못된 값을 경고로 넘김 | 잘못된 입력은 항상 오류 → 입력 검증을 앞단에 |
| 같은 문장 안 중복 키 upsert 시 마지막 값 | `ON CONFLICT DO UPDATE` 가 같은 키를 두 번 만나면 오류 |
| 문장 오류 후에도 트랜잭션 계속 | 한 문장 실패 시 트랜잭션 전체 abort → SAVEPOINT |

```ts
export function toPostgres(sql: string, params: any[] = []) {
  let out = '', i = 0, p = 0; const outParams: any[] = [];
  while (i < sql.length) {
    const ch = sql[i];
    if (ch === "'") { let j = i + 1; while (j < sql.length && !(sql[j] === "'" && sql[j + 1] !== "'")) j += sql[j] === "'" ? 2 : 1; out += sql.slice(i, j + 1); i = j + 1; continue; }
    if (ch === '`') { const j = sql.indexOf('`', i + 1); out += `"${sql.slice(i + 1, j)}"`; i = j + 1; continue; }
    if (ch === '?') {
      const v = params[p++];
      out += Array.isArray(v) ? (v.length ? v.map((x) => (outParams.push(x), `$${outParams.length}`)).join(', ') : 'NULL')
                              : (outParams.push(v), `$${outParams.length}`);
      i++; continue;
    }
    out += ch; i++;
  }
  return { sql: out, params: outParams };
}
```

## 6. 동작 비교
같은 데이터로 **세 벌**을 띄운다: ① 기존 코드 + MySQL ② 겸용 코드 + MySQL ③ 겸용 코드 + PostgreSQL.
- ①↔② 비교: 겸용 계층이 기존 동작을 깨지 않았는지(회귀).
- ②↔③ 비교: DB 차이로 달라지는 곳.
- 같은 요청(조회 API 전체)의 상태 코드·응답 크기·본문 해시를 비교한다. ③에서만 실패하는 것은 대부분 입력 엄격성(빈 문자열을 숫자로, 잘못된 날짜 등)이다.

## 7. 실시간 복제(CDC)
**앱이 두 DB 에 직접 쓰는 이중 쓰기는 피한다** — 한쪽만 성공, 자동 증가 id 갈라짐, 지연 증가. 대신 기존 DB 의 변경 로그(binlog)를 읽어 새 DB 에 적용한다.

- 기성 도구: pg_chameleon(MySQL binlog → PostgreSQL), Debezium(Kafka Connect). 대상 스키마를 직접 설계했다면 binlog 라이브러리로 가벼운 복제기를 만드는 선택지도 있다.
- MySQL 쪽 조건: `log_bin=ON`, `binlog_format=ROW`, `binlog_row_image=FULL`, 충분한 binlog 보관 기간, 복제 전용 계정(`REPLICATION SLAVE`, `REPLICATION CLIENT`, 대상 DB `SELECT`). 계정은 접속 가능한 대역을 내부망으로 제한한다.
- 원칙
  1. INSERT/UPDATE → 기본키 기준 upsert, DELETE → 기본키 삭제 → **멱등**.
  2. 적용 세션에서 트리거·FK 검사를 끈다(`SET session_replication_role = replica`) → `updated_at` 같은 값을 원본 그대로.
  3. **잠금 없는 초기 복사**: 복사 직전 binlog 위치 기록 → 전체 복사 → 기록한 위치부터 재적용. 멱등이라 겹쳐도 수렴한다.
  4. 재적용 중 "삭제 후 새 id 로 재생성"된 행은 보조 유니크 키 충돌이 날 수 있다 → 같은 키의 다른 PK 행을 정리하고 재시도.
  5. 진행 위치(checkpoint)는 트랜잭션 끝마다 **대상 DB 에** 저장 → 재시작하면 이어서.
  6. DDL 은 자동 적용하지 않고 기록·알림. 표 구조 캐시는 DDL 이벤트를 보면 다시 읽는다.
  7. 변환 규칙은 3절의 함수를 그대로 쓴다.
- 컨테이너로 띄울 때: 컨테이너에서 호스트의 공개 포트로 나가는 연결은 방화벽에 막히는 경우가 많다 → 원본 DB 컨테이너가 있는 Docker 네트워크에 붙어 컨테이너 이름으로 접속한다.
- 라이브러리: `python-mysql-replication` 0.45 계열은 `distutils` 에 의존해 Python 3.12 에서 import 실패, 1.0 계열은 컬럼 이름에 `binlog_row_metadata=FULL` 필요. `python:*-slim` 이미지는 tzdata 가 없어 `TZ=Asia/Seoul` 이 UTC 로 동작 → POSIX 표기(`TZ=KST-9`).

```python
stream = BinLogStreamReader(connection_settings=MYSQL, server_id=4321, blocking=True, resume_stream=True,
                            log_file=f, log_pos=p, only_schemas=DBS,
                            only_events=[WriteRowsEvent, UpdateRowsEvent, DeleteRowsEvent, XidEvent, RotateEvent, QueryEvent])
for ev in stream:
    if isinstance(ev, XidEvent):                       # 트랜잭션 끝: 대상 커밋 후 위치 저장
        commit_targets(); save_checkpoint(cur_file, stream.log_pos); continue
    if isinstance(ev, QueryEvent):                     # DDL 은 기록만
        if is_ddl(ev.query): log_ddl(ev); reload_meta(ev.schema)
        continue
    tgt = targets[ev.schema]
    for r in ev.rows:
        if isinstance(ev, DeleteRowsEvent): tgt.delete(ev.table, r['values'])
        else: tgt.upsert(ev.table, r.get('after_values', r.get('values')))  # ON CONFLICT (pk) DO UPDATE
```

## 8. 대조·검증
- **지연(lag)**: 복제기가 마지막 이벤트 시각과 현재 시각 차이를 주기적으로 남긴다. 원본의 `SHOW MASTER STATUS` 위치와 checkpoint 를 비교한다.
- **행 수**: 모든 표 `COUNT(*)` 비교. 단, 계속 쓰이는 표는 양쪽을 세는 순간이 달라 몇 건씩 어긋난다 → **고정 범위로 센다.**
  ```sql
  -- 원본에서 기준을 잡고 양쪽에 같은 조건으로
  SELECT max(id) - 1000 FROM events;              -- 예: 기준 X
  SELECT count(*) FROM events WHERE id <= X;      -- MySQL·PostgreSQL 양쪽
  ```
- **값**: 행 수가 같아도 값이 같다는 보장은 없다. 최근 범위의 행을 정렬해 해시(체크섬)로 비교한다. 문자열 표현이 DB 마다 다르므로(boolean, 날짜 형식, JSON 공백) 비교용 정규화를 같이 한다.
- **DDL 기록**: 원본에 구조 변경이 있었는지 확인.

## 9. 빠지기 쉬운 것
1. **엔티티 없는 표** — 엔티티 기준으로 스키마를 만들면, ORM 을 안 거치는 표가 통째로 빠지고 복제기도 조용히 건너뛴다. 백업 표(`orders_bak_…`), 마이그레이션 이력, 옛 시스템 표, **수동 DDL 로 만든 기능 표** 등이다. 마지막 것은 전환하는 순간 기능이 깨진다.
   ```sql
   -- 양쪽 information_schema 에서 (스키마, 표, 컬럼) 목록을 뽑아 차집합
   SELECT table_schema, table_name, column_name FROM information_schema.columns
   WHERE table_schema IN ('shop', 'crm');
   ```
   표 목록 차이와 공통 표의 컬럼 차이를 양방향으로 보고, 원본에만 있는 표는 행 수·마지막 수정 시각(`information_schema.tables.update_time`)으로 분류한다(백업 / 쓰이는 표 / 빈 표). 빈 표도 나중에 데이터가 쌓이면 빠지므로 미리 만들어 두는 편이 안전하다.
2. **운영 DDL** — 원본에 컬럼이 추가되면 새 DB 에 없는 컬럼은 건너뛴다. 배포 절차에 "새 DB 에도 같은 변경" 단계를 넣고, 추가 후 그 표만 다시 복사한다.
3. **시퀀스** — 복제된 행은 원본 id 를 그대로 가져오므로 새 DB 의 시퀀스는 그대로다. 쓰기를 넘기기 직전에 `setval`.
4. **원본에 아직 없는 새 구조** — 새 DB 에만 먼저 만든 구조는 복제되지 않는 스냅숏이다.

## 10. 단계적 전환·되돌리기
1. 며칠 동안 lag·행 수·값 대조를 유지한다.
2. **읽기 전환**: 조회 기능부터 새 DB 를 읽게 하고 결과를 비교한다(설정 플래그로 기능 단위 전환).
3. **쓰기 전환**: 짧은 쓰기 중단 → 복제가 따라잡은 것 확인 → 시퀀스 `setval` → 앱이 새 DB 에 쓰게 전환 → 복제 정지.
4. **되돌리기**: 쓰기 전환 전까지는 새 DB 를 버리기만 하면 된다. 쓰기 전환 후에도 되돌릴 수 있게 하려면 반대 방향 복제(새 DB → 기존 DB)를 미리 준비한다.
5. 완전 철거: 복제기·새 DB 컨테이너, 복제 계정(`DROP USER`), 데이터 디렉터리.

## 면접 예상 질문
1. **GPL 소프트웨어를 상업적으로 팔 수 있나?** 있다. 배포할 때 소스 제공·고지 의무가 생긴다. GPLv2 DB 를 SaaS 로만 쓰면 배포가 아니므로 의무가 없다.
2. **운영 중인 DB 를 무중단으로 다른 엔진으로 옮기려면?** 기존 DB 를 정본으로 두고 CDC 로 새 DB 가 따라오게 한 뒤 대조 → 읽기 전환 → 쓰기 전환. 이중 쓰기는 부분 실패와 id 갈라짐 때문에 피한다.
3. **잠금 없이 초기 스냅샷과 변경분을 이어 붙이는 방법은?** 복사 직전 binlog 위치를 기록하고 그 위치부터 재적용. 적용이 멱등이면 겹쳐도 결과가 같다.
4. **초기 복사와 실시간 복제의 데이터 모양이 같다는 걸 어떻게 보장하나?** 변환 규칙을 함수 하나로 두고 둘이 공유한다.
5. **행 수 대조에서 계속 쓰이는 표가 어긋나면?** 세는 시각 차이일 수 있다 → 고정 id 범위로 다시 센다. 값은 체크섬으로 따로 비교한다.
6. **엔티티 기준 스키마의 함정은?** ORM 밖의 표(수동 DDL, 백업, 옛 시스템)가 통째로 빠진다 → information_schema 로 양방향 차집합을 본다.
7. **MySQL 에서 되던 쿼리가 PostgreSQL 에서 실패하는 대표 원인은?** 잘못된 입력 허용 여부, 대소문자 무시 콜레이션, 자리표시자·배열 처리, 식별자 대소문자 접힘, `ON UPDATE CURRENT_TIMESTAMP` 부재, 트랜잭션 abort 규칙.
