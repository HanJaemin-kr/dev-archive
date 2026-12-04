---
title: 링크 미리보기(og 태그) 서버에서 안전하게 가져오기 — SSRF 방어
domain: web
category: security
tags: [web, security, ssrf, open-graph, python]
level: intermediate
status: published
created: 2026-12-04
updated: 2026-12-04
velog: false
related: ["jaemin-llm-wiki: 2026-12-04-in-season-공유글-추측저장-중단-기한없음-캘린더", "contests commit 69ee0a2"]
---

# 링크 미리보기(og 태그) 서버에서 안전하게 가져오기 — SSRF 방어

## 핵심 개념

사용자가 준 URL을 서버가 대신 요청하는 기능(링크 미리보기, 웹훅, 이미지 가져오기)은 **SSRF**(Server-Side Request Forgery) 통로가 된다.
공격자는 `http://169.254.169.254/`(클라우드 메타데이터), `http://localhost:6379/`, 사설망 주소를 넣어 서버 안쪽을 찌른다.

막아야 할 것
- **스킴**: `http`/`https`만. `file://`, `gopher://`, `ftp://` 거부
- **목적지 IP**: 호스트를 DNS로 풀어 나온 **모든** 주소가 공인 주소인지 확인. 루프백·사설(10/8, 172.16/12, 192.168/16)·링크로컬(169.254/16)·CGNAT(100.64/10)·IPv6 ::1·fc00::/7 등
  - Python은 `ipaddress.ip_address(a).is_global`이 이 목록을 한 번에 처리한다(멀티캐스트는 따로 확인)
- **리다이렉트**: 공개 주소가 `Location: http://127.0.0.1/`로 보내면 끝이다 → 자동 리다이렉트를 끄고 **홉마다 다시 검사**, 횟수 제한
- **URL 속 계정 정보**(`http://user:pw@host`) 거부
- **자원 제한**: 타임아웃(수 초), 본문은 앞부분만 읽기(예: 512KB — og 태그는 `<head>`에 있다), HTML 아닌 Content-Type은 읽지 않기

남는 위험: **DNS 리바인딩** — 검사할 때와 실제 연결할 때 DNS 응답이 다를 수 있다. 완전히 막으려면 검사한 IP로 직접 연결하거나(Host 헤더·SNI 유지), 이그레스 프록시/방화벽에서 내부 대역을 차단한다.

og 태그 파싱은 정규식보다 `html.parser`가 안전하다(속성 순서·따옴표·엔티티 처리). 값은 `html.unescape` 후 공백 정리, 길이 제한.

로그인 벽(인스타·페북 등)은 `<title>Instagram</title>`만 오고 설명이 없다 → **내용이 없다고 판정**하고 지어내지 않는다.

## 예제 코드

```python
import ipaddress, socket, urllib.parse, urllib.request, urllib.error

class UnsafeURL(ValueError): ...

def check_url(url: str) -> None:
    p = urllib.parse.urlsplit(url.strip())
    if p.scheme not in ("http", "https") or not p.hostname:
        raise UnsafeURL("http/https만")
    if p.username or p.password:
        raise UnsafeURL("계정 정보 포함 URL 거부")
    addrs = [i[4][0] for i in socket.getaddrinfo(p.hostname, None)]
    for a in addrs:
        ip = ipaddress.ip_address(a.split("%", 1)[0])   # IPv6 zone id 제거
        if not ip.is_global or ip.is_multicast:
            raise UnsafeURL("내부 주소")

class NoRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, *a, **kw):
        return None          # 3xx를 HTTPError로 올려 직접 처리

opener = urllib.request.build_opener(NoRedirect)

def fetch(url: str, max_redirects=4, max_bytes=512 * 1024, timeout=3.0) -> str:
    for _ in range(max_redirects + 1):
        check_url(url)                                  # 홉마다 검사
        try:
            with opener.open(urllib.request.Request(url), timeout=timeout) as r:
                if "html" not in r.headers.get("Content-Type", ""):
                    return ""
                return r.read(max_bytes).decode(r.headers.get_content_charset() or "utf-8", "replace")
        except urllib.error.HTTPError as e:
            if e.code in (301, 302, 303, 307, 308) and e.headers.get("Location"):
                url = urllib.parse.urljoin(url, e.headers["Location"])
                continue
            raise
    raise UnsafeURL("리다이렉트 과다")
```

테스트는 DNS 해석 함수를 주입해서 `127.0.0.1`, `10.0.0.5`, `169.254.169.254`, `::1`, `100.64.0.1`이 모두 거부되는지 확인한다.

## 면접 예상 질문

- SSRF란 무엇이고, 클라우드 환경에서 특히 위험한 이유는? (메타데이터 엔드포인트의 임시 자격 증명)
- 호스트 이름 문자열로 `localhost`만 막으면 왜 부족한가? (`127.1`, `0x7f000001`, DNS가 내부 IP로 풀리는 도메인, 리다이렉트)
- 리다이렉트를 따라갈 때 무엇을 해야 하나?
- DNS 리바인딩은 어떻게 검사를 우회하고, 어떻게 막는가?
