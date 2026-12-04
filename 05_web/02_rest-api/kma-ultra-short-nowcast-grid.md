---
title: 기상청 초단기실황 API — 위경도→격자(LCC) 변환과 기준시각
domain: web
category: rest-api
tags: [web, rest-api, 공공데이터, 기상청, 좌표변환, timezone]
level: intermediate
status: published
created: 2026-12-04
updated: 2026-12-04
velog: false
related: ["jaemin-llm-wiki: 2026-12-04-in-season-공유글-추측저장-중단-기한없음-캘린더"]
---

# 기상청 초단기실황 API — 위경도→격자(LCC) 변환과 기준시각

## 핵심 개념

공공데이터포털 기상청 단기예보 서비스(`VilageFcstInfoService_2.0`)의 `getUltraSrtNcst`(초단기실황)는 위경도가 아니라
**5km 격자 좌표 `nx`, `ny`** 를 받는다. 흔한 실수 두 가지:

1. **위경도를 그대로(반올림해서) 넣기** — `nx=37, ny=127` 같은 값은 엉뚱한 격자다. 기상청 Lambert 정각원추도법(LCC) 변환식을 써야 한다.
   - 상수: 지구 반경 6371.00877km, 격자 5km, 표준위도 30°/60°, 기준점 (126°E, 38°N) = 격자 (43, 136)
   - 검증값: 서울시청 (37.5665, 126.978) → (60, 127), 부산시청 → (98, 76), 제주시 → (53, 38)
2. **기준시각을 서버 로컬 시간으로 만들기** — 컨테이너는 보통 UTC라 9시간 어긋난다. `base_date`/`base_time`은 **KST**로 계산한다.
   - 초단기실황은 매시 정각 자료가 **HH:40 이후** 제공된다 → 40분 전이면 한 시간 전 자료를 요청(자정 넘김 처리 포함)

응답 `item[].category`: `T1H`(기온 ℃), `RN1`(1시간 강수량 mm), `WSD`(풍속 m/s), `REH`(습도) 등. 값은 `obsrValue`.

## 예제 코드

```ts
export function toKmaGrid(lat: number, lng: number) {
  const RE = 6371.00877, GRID = 5.0, SLAT1 = 30, SLAT2 = 60, OLON = 126, OLAT = 38, XO = 43, YO = 136;
  const DEG = Math.PI / 180;
  const re = RE / GRID, slat1 = SLAT1 * DEG, slat2 = SLAT2 * DEG, olon = OLON * DEG, olat = OLAT * DEG;

  let sn = Math.tan(Math.PI * 0.25 + slat2 * 0.5) / Math.tan(Math.PI * 0.25 + slat1 * 0.5);
  sn = Math.log(Math.cos(slat1) / Math.cos(slat2)) / Math.log(sn);
  let sf = Math.tan(Math.PI * 0.25 + slat1 * 0.5);
  sf = (Math.pow(sf, sn) * Math.cos(slat1)) / sn;
  const ro = (re * sf) / Math.pow(Math.tan(Math.PI * 0.25 + olat * 0.5), sn);

  const ra = (re * sf) / Math.pow(Math.tan(Math.PI * 0.25 + lat * DEG * 0.5), sn);
  let theta = lng * DEG - olon;
  if (theta > Math.PI) theta -= 2 * Math.PI;
  if (theta < -Math.PI) theta += 2 * Math.PI;
  theta *= sn;

  return { nx: Math.floor(ra * Math.sin(theta) + XO + 0.5), ny: Math.floor(ro - ra * Math.cos(theta) + YO + 0.5) };
}

/** 서버 시간대와 무관하게 KST. HH:40 전이면 직전 정시 자료 */
export function ultraSrtNcstBase(now = new Date()) {
  const kst = new Date(now.getTime() + 9 * 3600_000);   // UTC 필드로 KST를 읽는다
  if (kst.getUTCMinutes() < 40) kst.setUTCHours(kst.getUTCHours() - 1);
  const pad = (n: number) => String(n).padStart(2, '0');
  return {
    base_date: `${kst.getUTCFullYear()}${pad(kst.getUTCMonth() + 1)}${pad(kst.getUTCDate())}`,
    base_time: `${pad(kst.getUTCHours())}00`
  };
}
// 2026-12-05 00:10 KST → { base_date: '20261204', base_time: '2300' }
```

## 면접 예상 질문

- 서버 시간대에 의존하지 않고 특정 시간대(KST)의 날짜·시각을 계산하려면? (`Intl`/`toLocaleString(timeZone)` 또는 오프셋 더한 뒤 UTC 필드로 읽기)
- 외부 API가 "데이터 제공 시각"을 갖는 경우(정시 자료가 40분 뒤 공개) 요청 시각을 어떻게 정하나?
- 좌표 변환 코드를 어떻게 테스트하나? (기관이 공개한 검증 지점 몇 개를 고정 기댓값으로)
