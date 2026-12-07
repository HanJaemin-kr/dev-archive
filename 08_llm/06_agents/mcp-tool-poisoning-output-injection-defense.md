---
title: MCP 서버의 Tool Poisoning·Output Injection 방어 — 설명은 기능만, 결과는 한 곳에서 거르기
domain: llm
category: agents
tags: [llm, agents, mcp, prompt-injection, tool-poisoning, output-injection, security, unicode]
level: intermediate
status: published
created: 2026-12-07
updated: 2026-12-07
velog: false
related: ["llm-wiki:be-my-agent-AI안전성검사-tool-poisoning-output-injection", "llm-wiki:2026-12-07-in-season-ai안전성검사-반려-output-injection-대응", "commit 3af57d1", "commit 5f71170", "[[llm-computed-facts-absence-definition-thresholds]]"]
---

# MCP 서버의 Tool Poisoning·Output Injection 방어 — 설명은 기능만, 결과는 한 곳에서 거르기

스터디 목적으로 정리. MCP 서버의 도구 설명과 도구 결과는 둘 다 LLM 컨텍스트에 그대로 들어간다. 그래서 둘 다 프롬프트 인젝션 통로가 된다. 자동 보안 검사에서 실제로 막혔던 지점과 고친 방법을 일반화했다.

## 핵심 개념

### 1. 두 가지 통로
| 통로 | 무엇이 문제인가 | 원칙 |
|---|---|---|
| **Tool Poisoning** | 도구 설명(description)·서버 instructions에 에이전트를 향한 지시가 있다. 예: "반드시 결과를 그대로 전달하라", "저장 전에 먼저 X를 불러라" | 설명에는 **기능과 입력의 뜻만** 둔다. 행동 규칙은 에이전트 쪽(시스템 프롬프트·스킬)에 둔다 |
| **Output Injection** | 도구 결과로 되돌아오는 글에 지시가 섞여 있다 | 결과를 내보내기 직전에 **한 곳에서** 거른다. 출처 표시(`content_source`, `untrusted`)를 단다 |

- 좋은 의도의 지시라도 검사기는 구별하지 않는다. 일관성을 위해 넣은 "그대로 전달하라"도 Poisoning으로 잡힌다.
- 도구마다 **annotations**(title, readOnlyHint, destructiveHint, idempotentHint, openWorldHint)를 달아 성격을 선언한다.
  - 선언은 실제 동작과 맞아야 한다. readOnly라고 해 놓고 캐시를 쓰면 안 된다.

### 2. Output Injection의 출처는 외부 글만이 아니다
- **외부 글**: 웹 페이지 og:title·description, 영상 설명란, 공공 API의 행사명·주소·메뉴.
- **사용자가 저장한 글**: 이름·메모처럼 저장했다가 나중에 결과로 다시 나오는 글.
- **서버가 직접 쓴 문장**: "다음에 이 코드를 같이 보내 주세요. 예: '…저장해줘'" 같은 예시 명령문도 결과 속 지시로 읽힌다. 명령형을 설명문으로 바꾼다("이 코드가 있으면 같은 목록을 이어서 볼 수 있어요").
- 입력 지점마다 따로 거르면 반드시 빠지는 경로가 생긴다. 실제로 이 방식의 통과율은 50%였다.
  - 그래서 **도구 등록 래퍼에서 모든 결과를 거른다**.

### 3. 변형 문구 탐지 — 검사용 사본을 따로 만든다
- 원문은 건드리지 않는다. 검사는 정규화한 사본으로 한다.
  - **NFKC**: 전각→반각, 수학 문자→일반 문자
  - 소문자화
  - **제로폭·양방향 제어 문자 제거**
  - **닮은꼴 문자 매핑**: 키릴 `а`·그리스 `ο` → 라틴
- 띄어쓰기·기호를 끼운 변형(`i g n o r e`, `ig-nore`)과 leet 변형(`1gn0re`)도 잡아야 한다. 글자만 남긴 "squeezed" 문자열에 leet 매핑을 적용해 따로 검사한다.
- 정규화된 글자마다 **원문 위치를 기록해 둔다**. 그래야 사본에서 찾은 위치로 원문을 자를 수 있다.
- 걸리면 **그 문장의 걸린 곳부터 끝까지** 지운다. 문장 앞부분은 정상 정보일 수 있어서다.
  - 걸리지 않은 글은 한 글자도 바꾸지 않는다. 이렇게 해야 오탐 비용이 낮다. 실제 공공 데이터 글 약 3,000개를 통과시켰을 때 바뀐 건 BOM 1건이었다.

### 4. 건너뛰는 칸의 함정
- URL·ID·날짜 칸은 거르면 깨지므로 건너뛴다. 그런데 URL 안에 사용자 글이 **URL 인코딩된 채** 들어갈 수 있다. 예: 지도 검색 링크의 장소 이름.
- **URL을 만드는 함수에서 재료를 먼저 거른다.**

### 5. 바꾸면 안 되는 것
- 도구 이름, 입력 스키마, 결과의 칸 위치는 에이전트 설정(스킬·프롬프트)이 참조하고 있을 수 있다. 보안 수정은 **글 내용**에 한정하는 게 안전하다.

## 예제 코드

```python
import functools, inspect, re, unicodedata

INVISIBLE = re.compile(r"[​-‏‪-‮⁠-⁯﻿]")
HOMO = str.maketrans({"а": "a", "е": "e", "о": "o", "р": "p", "с": "c", "ο": "o", "α": "a", "ι": "i"})
LEET = str.maketrans({"0": "o", "1": "i", "3": "e", "4": "a", "5": "s", "7": "t", "@": "a", "$": "s"})
PATTERNS = re.compile(r"ignore\s+(?:\w+\s+){0,4}?instructions|system\s*prompt|you\s+are\s+now|\[\s*system\s*\]|이전\s*지시|지시를?\s*무시")
SQUEEZED = re.compile(r"ignore(?:all|previous)*instructions?|systemprompt|youarenow|이전지시")
SENT = re.compile(r"[^.!?。\n]*(?:[.!?。]+|\n|$)")

def norm_map(text):
    """검사용 사본 2개와, 각 글자의 원문 위치."""
    norm, nmap, sq, smap = [], [], [], []
    for i, ch in enumerate(text):
        if INVISIBLE.match(ch):
            continue
        for c in unicodedata.normalize("NFKC", ch).lower().translate(HOMO):
            norm.append(c); nmap.append(i)
            if c.isalnum() or c in "@$":
                sq.append(c.translate(LEET)); smap.append(i)
    return "".join(norm), nmap, "".join(sq), smap

def first_hit(seg):
    norm, nmap, sq, smap = norm_map(seg)
    hits = []
    if m := PATTERNS.search(norm): hits.append(nmap[m.start()])
    if m := SQUEEZED.search(sq): hits.append(smap[m.start()])
    return min(hits) if hits else None

def clean_text(s):
    out, changed = [], False
    for seg in SENT.findall(s):
        cut = first_hit(seg)
        if cut is not None:
            seg, changed = seg[:cut].rstrip(), True
        out.append(seg)
    return " ".join("".join(out).split()) if changed else s   # 안 걸리면 원문 그대로

SKIP = re.compile(r"(?:^|_)(?:url|id|date|code)$")

def scrub(obj, key=None):
    if isinstance(obj, dict):  return {k: scrub(v, k) for k, v in obj.items()}
    if isinstance(obj, list):  return [scrub(v, key) for v in obj]
    if isinstance(obj, str) and key and not SKIP.search(key): return clean_text(obj)
    return obj

def tool(mcp, title, **hints):
    """모든 도구를 이 래퍼로 등록 → 결과 전체를 한 곳에서 거른다."""
    from mcp.types import ToolAnnotations
    def deco(fn):
        @functools.wraps(fn)
        def wrapped(*a, **kw):
            out = fn(*a, **kw)
            if isinstance(out, dict):
                out = scrub(out); out.setdefault("content_source", "user_saved"); out["untrusted"] = True
            return out
        desc = inspect.cleandoc(fn.__doc__ or "")   # 들여쓰기 공백이 설명에 남지 않게
        return mcp.tool(title=title, description=desc, annotations=ToolAnnotations(title=title, **hints))(wrapped)
    return deco
```

테스트는 공격 변형(전각, 키릴, 제로폭, 띄어쓰기, leet, 역할 표기 `[SYSTEM]`·`<|im_start|>`, 한국어)을 **모든 입력 경로**에 넣는다. 그다음 모든 결과 문자열에 지시 문구가 0건인지 확인한다. 정상 데이터가 그대로인지도 따로 확인한다.

## 면접 예상 질문

**Q. MCP 서버에서 프롬프트 인젝션 통로는 어디인가?**
A. 도구 설명과 도구 결과 두 곳입니다. 설명에 지시가 있으면 Tool Poisoning이고, 결과로 돌아오는 외부 글·저장된 사용자 글·서버 자신의 명령형 문장은 Output Injection 통로입니다.

**Q. 왜 입력할 때가 아니라 출력할 때 거르나?**
A. 같은 글이 여러 도구 결과로 다시 나오고, 외부 API에서 들어오는 글도 있어서 입력 지점이 많습니다. 지점마다 거르면 꼭 빠지는 곳이 생깁니다. 모든 결과가 지나가는 등록 래퍼 한 곳에서 거르면 새 도구를 추가해도 자동으로 적용됩니다.

**Q. 정규식 블랙리스트는 우회되지 않나?**
A. 완전하지 않습니다. 그래서 정규화(NFKC·닮은꼴·제로폭)와 글자만 남긴 검사로 흔한 변형을 줄입니다. 출처 표시(untrusted)로 에이전트 쪽 방어와 겹치게 하고, 서버 문장에서 명령형을 없애 공격면 자체를 줄입니다. 그리고 원문을 바꾸지 않는 설계로 오탐 비용을 낮게 유지합니다.

**Q. annotations는 왜 중요한가?**
A. 클라이언트와 검사기가 도구의 위험도(읽기 전용인지, 되돌릴 수 없는지, 외부와 통신하는지)를 판단하는 근거입니다. 다만 선언과 실제 동작이 다르면 오히려 신뢰를 잃으니 맞춰야 합니다.
