---
title: 프록시·컨테이너 뒤 서버의 공개 링크 만들기 — Host 헤더는 내부 주소일 수 있다
domain: web
category: security
tags: [web, security, proxy, host-header, x-forwarded-host, container, private-ip, link]
level: intermediate
status: published
created: 2026-12-08
updated: 2026-12-08
velog: false
related: ["llm-wiki:2026-12-08-in-season-v107-승인-v108-운영링크-좌표-조사", "commit 0c368d0", "[[ssrf-safe-link-preview]]", "[[mcp-tool-poisoning-output-injection-defense]]"]
---

# 프록시·컨테이너 뒤 서버의 공개 링크 만들기 — Host 헤더는 내부 주소일 수 있다

스터디 목적으로 정리. 서버가 사용자에게 줄 링크(캘린더 구독, 목록 화면 등)를 만들 때, 배포 전에는 자기 공개 주소를 모를 수 있다. 그래서 요청 헤더로 주소를 만드는 경우가 많은데, 호스팅 플랫폼 뒤에서는 이게 그대로 깨진다.

## 핵심 개념

### 1. 요청 주소로 링크를 만드는 방식과 그 함정
- 흔한 방식: `X-Forwarded-Host`가 있으면 그것을, 없으면 `Host`를 쓴다. 프로토콜은 `X-Forwarded-Proto`로 정한다.
- 함정: 관리형 호스팅이 컨테이너 안 앱에 **내부 Host(`127.0.0.1:8770` 같은)**를 넘기고, `X-Forwarded-Host`를 주지 않을 수 있다. 그러면 사용자 답변에 `http://127.0.0.1:8770/...` 링크가 찍힌다. 시험 환경(로컬)에서는 이 링크가 열리므로 운영에 올려야 발견된다.
- 요청별 값(contextvar)으로 두면, 누가 Host를 바꿔 보내도 그 사람 응답의 링크만 바뀐다. 전역 설정을 오염시키지 않는다.

### 2. 공개 주소로 쓰면 안 되는 Host
| 종류 | 예 |
|---|---|
| 루프백·미지정 | `127.0.0.0/8`, `localhost`, `0.0.0.0`, `::1` |
| 사설망 | `10.0.0.0/8`, `172.16.0.0/12`(172.16–31), `192.168.0.0/16` |
| 링크 로컬·내부 이름 | `169.254.0.0/16`, `*.localhost`, `*.internal` |
| 형식 오류 | 경로·공백·쉼표 뒤 값이 섞인 것 → 첫 값만, 정규식으로 호스트[:포트]만 허용 |

이런 값이면 **공개 주소를 모른다(None)**로 처리한다. "그럴듯한 기본값(127.0.0.1)"을 두지 않는다.

### 3. 공개 주소가 있어도 사용자가 못 열 수 있다
플랫폼이 서버 앞에서 API 키 인증을 하면, 공개 주소의 모든 경로(헬스체크 포함)가 일반 사용자에게 401이다. 이때 서버를 거치는 링크(리다이렉트·구독 피드·웹 화면)는 주소가 맞아도 쓸모가 없다.
- 사용자 링크는 **외부 서비스로 바로 가는 링크**로 만든다. 예: 구글 캘린더 일정 추가(`calendar/render?action=TEMPLATE&...`), 지도 검색 링크.
- 서버 경유 링크는 공개 주소가 확실할 때(운영자가 환경 변수로 지정)만 넣는다. 없으면 **키 자체를 빼고**, 답변 문장도 그 줄을 생략한다. 빈 문자열을 넣으면 모델이나 화면이 빈 링크를 그대로 쓴다.
- 직접 링크는 만든 시점의 값으로 고정된다. 나중에 값이 바뀌면 바뀐 결과에 새 링크를 넣는다.

## 예제 코드

```python
import ipaddress, os, re
import contextvars

REQUEST_BASE = contextvars.ContextVar("request_base", default=None)
HOST_RE = re.compile(r"^[A-Za-z0-9.-]{1,253}(:[0-9]{1,5})?$")

def private_host(host: str) -> bool:
    h = host.rsplit(":", 1)[0].strip("[]").lower()
    if h in ("localhost", "0.0.0.0", "::1") or h.endswith((".localhost", ".internal")):
        return True
    try:
        ip = ipaddress.ip_address(h)
    except ValueError:
        return False          # 도메인 이름
    return ip.is_private or ip.is_loopback or ip.is_link_local or ip.is_unspecified

def base_from_headers(host, proto):
    host = (host or "").split(",")[0].strip()
    if not HOST_RE.match(host) or private_host(host):
        return None
    proto = (proto or "").split(",")[0].strip().lower()
    return f"{proto if proto in ('http', 'https') else 'https'}://{host}"

def public_base():
    for raw in (os.environ.get("PUBLIC_BASE"), REQUEST_BASE.get()):
        if raw:
            return raw.rstrip("/")
    return None               # 모르면 None. 127.0.0.1 기본값 금지

def list_info(code, sign):
    info = {"code": code}
    base = public_base()
    if base:                  # 없으면 키를 아예 넣지 않는다
        info["page_url"] = f"{base}/list?l={code}&s={sign(code)}"
    return info

# 시험: 운영 조건(Host=내부 주소, 환경 변수 없음)에서 결과 전체에 내부 주소가 없어야 한다
# assert "127.0.0.1" not in json.dumps(result) and "localhost" not in json.dumps(result)
```

## 면접 예상 질문

**Q. 리버스 프록시 뒤 앱이 자기 공개 URL을 알아내는 방법과 위험은?**
A. `X-Forwarded-Host`/`X-Forwarded-Proto`(또는 `Forwarded`)를 씁니다. 다만 프록시가 이 헤더를 안 붙이면 `Host`가 내부 주소일 수 있고, 클라이언트가 보낸 값이면 위조될 수 있습니다. 그래서 형식을 검사하고 사설·루프백 주소는 버리며, 요청별 값으로만 쓰고, 가능하면 운영자가 지정한 공개 주소를 우선합니다.

**Q. 공개 주소를 모를 때 기본값으로 localhost를 두면 왜 문제인가?**
A. 로컬 시험에서는 링크가 열려서 문제가 숨고, 운영에서는 사용자에게 열리지 않는 링크가 나갑니다. 모르면 None으로 두고 그 링크를 빼는 쪽이 안전합니다.

**Q. 172.20.0.3은 사설 IP인가? 172.32.0.1은?**
A. 172.16.0.0/12는 172.16.0.0–172.31.255.255라서 172.20.0.3은 사설, 172.32.0.1은 사설이 아닙니다. 직접 범위를 비교하기보다 `ipaddress`의 `is_private`를 씁니다.
