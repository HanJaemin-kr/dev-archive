---
title: SPA 배포 후 흰 화면 — 지워진 청크와 폴백·캐시·폴링
domain: web
category: performance
tags: [web, spa, vite, react, nginx, cache, deploy, error-boundary, page-visibility]
level: intermediate
status: published
created: 2026-12-06
updated: 2026-12-06
velog: false
related: ["llm-wiki:serve-static-SPA폴백-assets-HTML오염", "llm-wiki:2026-12-06-predict-trade-웹앱점검-에이전트화면통합-배포후흰화면", "commit 1dc1a73"]
---

# SPA 배포 후 흰 화면 — 지워진 청크와 폴백·캐시·폴링

스터디 목적으로 정리. React + Vite 같은 SPA를 정적 서버(nginx 등) 뒤에 두고 자주 배포할 때 생기는 문제와 대응.

## 핵심 개념

### 1. 왜 배포하면 열린 탭이 깨지나
- Vite는 페이지를 `lazy(() => import('./pages/X'))`로 나누면 `X-<해시>.js` 청크를 만든다. 해시는 내용 기반이라 코드가 바뀌면 이름이 바뀐다.
- 배포가 "새 이미지로 교체"면 **옛 청크 파일은 서버에서 사라진다**.
- 배포 전에 열어 둔 탭의 index.html은 옛 해시를 가리킨다 → 다른 메뉴로 가는 순간 옛 청크를 요청 → 실패.

### 2. 실패를 더 나쁘게 만드는 설정: 해시 경로까지 SPA 폴백
- SPA는 `/some/route` 같은 주소를 index.html로 돌려줘야 한다(`try_files $uri /index.html`).
- 그런데 이 폴백이 `/assets/`까지 적용되면 **없는 JS 파일에 HTML이 200으로** 온다. 브라우저는 `text/html`을 모듈로 읽다가 `is not a valid JavaScript MIME type`으로 실패한다.
- 같은 location에 `Cache-Control: immutable, max-age=1년`이 붙어 있으면 그 **HTML 응답이 JS URL에 1년간 캐시**될 수 있다. 리다이렉트(301)도 브라우저가 무기한 캐시한다.
- 규칙: **해시 파일 경로는 폴백 금지, 없으면 404.** 장기 캐시는 실제로 존재하는 파일 응답에만.

### 3. 클라이언트 쪽 복구
- Vite는 미리 받기(preload) 실패 시 `vite:preloadError` 이벤트를 낸다 → 한 번 새로고침하면 새 index.html(새 해시)을 받는다.
- 새로고침 루프 방지: `sessionStorage`에 마지막 새로고침 시각을 두고 짧은 시간 안 재시도는 막는다.
- **ErrorBoundary**: React는 렌더 중 예외를 잡을 곳이 없으면 루트 전체를 언마운트한다(흰 화면). 페이지 단위로 경계를 두면 그 화면만 대체된다. 경계에서 청크 오류를 구분해 "새 버전이 배포됨 · 새로고침" 안내를 보여 준다.
- `path="*"` 라우트가 없으면 잘못된 주소에서 빈 화면이 된다.

### 4. 숨은 탭 폴링 (Page Visibility API)
- 대시보드는 `setInterval`로 여러 API를 주기 호출한다. 탭이 숨겨져도 계속 돈다(브라우저가 일부 지연시킬 뿐).
- `document.visibilityState === 'hidden'`이면 건너뛰고, `visibilitychange`로 돌아왔을 때 마지막 갱신이 주기보다 오래됐으면 바로 한 번 호출한다.
- `setInterval`과 같은 모양(id 반환)으로 만들면 기존 코드를 기계적으로 바꿀 수 있다.

### 5. 프록시 타임아웃은 바깥이 더 길게
- 브라우저 → nginx → 앱 서버 → LLM 처럼 계층이 있으면, 바깥(nginx `proxy_read_timeout`)이 안쪽(앱의 HTTP 클라이언트 timeout)보다 길어야 한다.
- 반대면 사용자는 504를 보는데 서버는 작업을 끝까지 하고 결과를 저장한다(유령 결과).

## 예제 코드

nginx:
```nginx
location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    try_files $uri =404;          # 폴백 금지
}
location / {
    add_header Cache-Control "no-cache";   # index.html은 매번 재검증
    try_files $uri $uri/ /index.html;
}
```

청크 실패 시 1회 새로고침:
```ts
const KEY = 'chunk-reload-at'
export function reloadOnce(): boolean {
  const last = Number(sessionStorage.getItem(KEY) || 0)
  if (Date.now() - last < 30_000) return false
  sessionStorage.setItem(KEY, String(Date.now()))
  location.reload()
  return true
}
window.addEventListener('vite:preloadError', (e) => { if (reloadOnce()) e.preventDefault() })
```

페이지 오류 경계:
```tsx
class PageErrorBoundary extends React.Component<{ children: React.ReactNode }, { error: Error | null }> {
  state = { error: null as Error | null }
  static getDerivedStateFromError(error: Error) { return { error } }
  componentDidCatch(error: Error) {
    if (/dynamically imported module|not a valid JavaScript MIME type/.test(error.message)) reloadOnce()
  }
  render() {
    if (!this.state.error) return this.props.children
    return <button onClick={() => location.reload()}>새로고침</button>
  }
}
```

보일 때만 폴링:
```ts
export function pollWhileVisible(fn: () => unknown, ms: number): number {
  let last = Date.now()
  const tick = () => { if (document.visibilityState === 'hidden') return; last = Date.now(); fn() }
  const id = window.setInterval(tick, ms)
  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'visible' && Date.now() - last >= ms) tick()
  })
  return id   // 실제 코드는 해제 함수에서 리스너도 제거
}
```

## 면접 예상 질문

- 배포 직후 일부 사용자만 흰 화면을 본다. 원인 후보와 확인 방법은?
  - 옛 index.html이 지워진 청크를 요청 → 응답의 상태 코드·Content-Type 확인(200 text/html이면 폴백 오염), 캐시 헤더 확인.
- `immutable` 캐시를 쓸 때 주의점은?
  - 내용 해시가 파일명에 있을 때만, 그리고 그 파일이 실제로 존재할 때만. 폴백·리다이렉트 응답에 붙으면 오염이 오래 남는다.
- 옛 청크를 서버에 남기지 않고 배포 중단 없이 해결하려면?
  - 클라이언트가 청크 실패를 감지해 새로고침(1회 제한) + 404를 확실히 돌려주기. 또는 이전 빌드 assets를 공유 저장소에 보존.
- ErrorBoundary가 잡지 못하는 오류는?
  - 이벤트 핸들러·비동기 코드(setTimeout, promise)·서버 렌더링·경계 자신의 오류. 이런 건 try/catch나 전역 핸들러로.
- 숨은 탭에서 폴링을 멈추면 생기는 문제와 대응은?
  - 돌아왔을 때 데이터가 오래됨 → visibilitychange에서 즉시 1회 갱신.
