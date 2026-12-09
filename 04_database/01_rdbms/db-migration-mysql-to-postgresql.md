---
title: MySQL → PostgreSQL 이전 — 차이점과 무중단 이전 방법
domain: database
category: rdbms
tags: [database, rdbms, mysql, postgresql, migration, orm, cdc, binlog]
level: advanced
status: published
created: 2026-12-09
updated: 2026-12-09
velog: false
related: ["[[db-open-source-license]]", "[[normalization]]", "[[transaction]]"]
---

# MySQL → PostgreSQL 이전 — 차이점과 무중단 이전 방법

> 스터디 노트. 두 DB 의 공식 문서와 일반적인 이전 방법론을 정리했다.

## 핵심 개념

### 1. 일반적인 이전 단계
1. **복제본에서 시험** — 운영 DB 를 덤프해 시험 환경에서만 작업한다.
2. **스키마 정의의 기준 정하기** — ORM 을 쓰면 ORM 모델(엔티티)로 대상 스키마를 만드는 편이 ORM 과 타입이 어긋나지 않는다. 자동 변환 도구(pgloader 등)가 만든 스키마는 타입 해석이 ORM 과 다를 수 있다(예: MySQL 8 은 `tinyint` 표시 폭을 없앴기 때문에 boolean 으로 쓰던 컬럼이 정수형으로 옮겨질 수 있음).
3. **데이터 복사** — 대상에 있는 컬럼만 골라 복사하고, 계산(generated) 컬럼은 제외하고, 시퀀스를 최댓값으로 맞춘다.
4. **겸용 코드** — 전환 기간에는 같은 코드가 두 DB 에서 돌아야 한다. 직접 쓴 SQL 은 한 문법으로 두고 실행 직전에 변환하는 계층을 두는 방법이 있다.
5. **동작 비교 시험** — 같은 데이터로 기존 코드와 새 코드를 함께 띄워 같은 요청의 응답(상태 코드, 크기, 해시)을 비교한다.
6. **실시간 복제(CDC)로 단계적 전환** — 기존 DB 를 정본으로 두고 변경 로그를 읽어 새 DB 가 따라오게 한 뒤, 대조 → 읽기 전환 → 쓰기 전환.

### 2. 문법·동작 차이 (공식 문서 기준)
| MySQL | PostgreSQL |
|---|---|
| `?` 자리표시자(드라이버), `IN (?)` 배열 펼침(mysql2) | `$1..$n`, 배열은 `= ANY($1)` |
| 백틱 식별자 | 큰따옴표 식별자, 따옴표 없는 이름은 소문자로 접힘 |
| `LAST_INSERT_ID`, affectedRows | `INSERT … RETURNING`, 명령 태그의 행 수 |
| `UNIX_TIMESTAMP` / `FROM_UNIXTIME`(세션 시간대 기준) | `EXTRACT(EPOCH FROM …)` / `to_timestamp()` — 시간대 없는 값은 `AT TIME ZONE` 으로 같은 시간대를 지정해야 같은 결과 |
| `DATE_FORMAT`, `IF()`, `IFNULL` | `to_char`, `CASE`, `COALESCE` |
| `ON DUPLICATE KEY UPDATE`, `INSERT IGNORE` | `ON CONFLICT (유니크 컬럼) DO UPDATE / DO NOTHING` — 충돌 기준 컬럼이 유니크 인덱스와 정확히 같아야 함 |
| `GET_LOCK` | `pg_try_advisory_lock` |
| `ON UPDATE CURRENT_TIMESTAMP` 컬럼 옵션 | 없음 → `BEFORE UPDATE` 트리거 |
| 기본 콜레이션 `*_ci` 는 대소문자 무시 | 기본은 대소문자 구분 → `ILIKE`, `citext`, ICU 비결정 콜레이션 |
| 오류 번호 1062 / 1451 / 1213 | SQLSTATE 23505 / 23503 / 40P01 |
| 엄격 모드가 아니면 잘못된 날짜·형변환을 경고로 넘김 | 잘못된 입력은 항상 오류 → 입력 검증을 앞단에 |
| 같은 문장 안 중복 키 upsert 시 마지막 값 | `ON CONFLICT DO UPDATE` 가 같은 키를 두 번 만나면 오류 |
| 문장 오류 후에도 트랜잭션 계속 가능 | 문장 하나 실패하면 트랜잭션 전체 abort → SAVEPOINT 로 구간을 나눔 |

### 3. 실시간 복제(CDC) 설계 원칙
- **앱이 두 DB 에 직접 쓰는 이중 쓰기는 피한다** — 한쪽만 성공하는 경우, 자동 증가 id 가 갈라지는 문제, 지연 증가.
- 기성 도구: pg_chameleon(MySQL binlog → PostgreSQL), Debezium(Kafka Connect 기반). 대상 스키마를 직접 설계했다면 binlog 라이브러리로 가벼운 복제기를 만드는 선택지도 있다.
- 원칙
  - INSERT/UPDATE → 기본키 기준 upsert, DELETE → 기본키 삭제 → **멱등**(같은 이벤트가 다시 와도 결과 같음)
  - 적용 세션에서 트리거·FK 검사를 끈다(PostgreSQL `SET session_replication_role = replica`) — 원본 값을 그대로 쓰기 위해
  - **잠금 없는 초기 복사**: 복사 직전의 binlog 위치를 기록 → 전체 복사 → 기록한 위치부터 재적용(멱등이라 겹쳐도 안전)
  - 재적용 구간에서는 원본이 "행 삭제 후 새 id 로 재생성"한 경우 **보조 유니크 키 충돌**이 날 수 있다 → 같은 키의 다른 PK 행을 정리하고 재시도
  - 진행 위치(checkpoint)는 트랜잭션 끝마다 대상 쪽에 저장, DDL 은 자동 적용하지 않고 알림
- MySQL 쪽 조건: `log_bin=ON`, `binlog_format=ROW`, `binlog_row_image=FULL`, 충분한 binlog 보관 기간, 복제 전용 계정(`REPLICATION SLAVE`, `REPLICATION CLIENT`, `SELECT`).
- 라이브러리 참고: `python-mysql-replication` 0.45 계열은 `distutils` 에 의존해 Python 3.12 에서 import 가 실패한다. 1.0 계열은 컬럼 이름에 `binlog_row_metadata=FULL` 이 필요하다. 0.45 계열의 JSON 값은 bytes 키를 가진 dict 로 온다. `python:*-slim` 이미지는 tzdata 가 없어 `TZ=<지역명>` 이 UTC 로 동작한다(POSIX 표기 사용).

## 예제 코드

### `?` → `$n` 변환 (문자열 리터럴·식별자 안은 건너뜀)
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

### 시간 버킷을 두 DB 에서 같은 값으로
```ts
// tz = MySQL 세션 시간대(시간대 없는 DATETIME 을 어떤 시간대로 저장했는지)
const epoch = (d: 'mysql' | 'postgres', x: string, tz: string) =>
  d === 'postgres' ? `EXTRACT(EPOCH FROM (${x}) AT TIME ZONE '${tz}')` : `UNIX_TIMESTAMP(${x})`;
const fromEpoch = (d: 'mysql' | 'postgres', x: string, tz: string) =>
  d === 'postgres' ? `(to_timestamp(${x}) AT TIME ZONE '${tz}')` : `FROM_UNIXTIME(${x})`;
// 1시간 버킷 시작: fromEpoch(d, `FLOOR(${epoch(d, 'created_at', tz)} / 3600) * 3600`, tz)
```

### `ON UPDATE CURRENT_TIMESTAMP` 대체 트리거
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

### CDC 적용부 골격 (Python, python-mysql-replication + psycopg3)
```python
stream = BinLogStreamReader(connection_settings=MYSQL, server_id=4321, blocking=True, resume_stream=True,
                            log_file=f, log_pos=p, only_schemas=DBS,
                            only_events=[WriteRowsEvent, UpdateRowsEvent, DeleteRowsEvent, XidEvent, RotateEvent])
for ev in stream:
    if isinstance(ev, XidEvent):          # 트랜잭션 끝: 대상 커밋 후 위치 저장
        commit_targets(); save_checkpoint(cur_file, stream.log_pos); continue
    tgt = targets[ev.schema]              # 적용 세션: SET session_replication_role = replica
    for r in ev.rows:
        if isinstance(ev, DeleteRowsEvent): tgt.delete(ev.table, r['values'])
        else: tgt.upsert(ev.table, r.get('after_values', r.get('values')))  # ON CONFLICT (pk) DO UPDATE
```

## 면접 예상 질문
1. **운영 중인 DB 를 무중단으로 다른 엔진으로 옮기려면?** 기존 DB 를 정본으로 두고 CDC 로 새 DB 가 따라오게 한 뒤 대조 → 단계적 전환. 이중 쓰기는 부분 실패와 id 갈라짐 때문에 피한다.
2. **잠금 없이 초기 스냅샷과 변경분을 이어 붙이는 방법은?** 복사 직전 binlog 위치를 기록하고 그 위치부터 재적용. 적용이 멱등이면 겹쳐도 결과가 같다.
3. **MySQL 에서 되던 쿼리가 PostgreSQL 에서 실패하는 대표 원인은?** 잘못된 입력 허용 여부, 대소문자 무시 콜레이션, 자리표시자·배열 처리, 식별자 대소문자 접힘, `ON UPDATE CURRENT_TIMESTAMP` 부재, 트랜잭션 abort 규칙.
4. **두 버전의 백엔드가 같은 동작인지 어떻게 확인하나?** 같은 데이터로 두 버전을 함께 띄워 같은 요청의 응답(상태·크기·해시)을 비교한다.
