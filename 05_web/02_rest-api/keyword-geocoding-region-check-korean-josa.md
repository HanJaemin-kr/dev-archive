---
title: 지명 키워드 검색으로 좌표 잡기 — 군말 빼기·같은 시·도인지 확인, 그리고 한글 조사(을/를) 고르기
domain: web
category: rest-api
tags: [web, rest-api, geocoding, tourapi, korean, josa, nlp, unicode]
level: beginner
status: published
created: 2026-12-08
updated: 2026-12-08
velog: false
related: ["llm-wiki:2026-12-08-in-season-v107-승인-v108-운영링크-좌표-조사", "commit 0c368d0", "[[kma-ultra-short-nowcast-grid]]"]
---

# 지명 키워드 검색으로 좌표 잡기 — 군말 빼기·같은 시·도인지 확인, 그리고 한글 조사(을/를) 고르기

스터디 목적으로 정리. 사용자가 적은 지역 글("서울 종로구 청계천 일대")로 공공 API 키워드 검색을 해서 기준 좌표를 잡는 기능에서 난 버그와, 같은 화면 문장에서 난 조사 오류를 일반화했다.

## 핵심 개념

### 1. "마지막 낱말로 검색"의 함정
- 원래 코드: `region.split()[-1]`로 키워드 검색 → 첫 결과 좌표를 사용.
- "서울 종로구 청계천 **일대**" → 키워드가 "일대" → 전국 어딘가(경남)의 첫 결과가 기준 좌표가 됐다. 그 근처 1km에는 아무것도 없어서 "찾지 못했어요"가 나왔다.
- 두 가지가 겹쳤다. ① 한국어 지역 글 끝에는 **군말**(일대, 일원, 인근, 근처, 주변, 부근, 앞, 쪽)이 자주 붙는다. ② 검색 결과가 **그 지역 안인지 확인하지 않았다**.

### 2. 고치는 방법
1. **검색어 후보 만들기**: 문장부호를 공백으로 바꾸고, 군말(낱말 전체 또는 끝에 붙은 것), 숫자, 한 글자 낱말, 시·도/시·군·구 이름(끝 글자 시·군·구·도, 4자 이하)을 뺀다. 남은 **구체 지명**을 뒤에서부터 쓰고("청계천"), 다음엔 "구 + 지명"("종로구 청계천"), 그다음 주소 글의 지명을 쓴다. 호출 수는 3~4개로 제한한다.
2. **결과 검증**: 저장 항목의 시·도를 먼저 정한다. 검색 결과는 주소 첫 낱말의 시·도가 같을 때만 받는다. 주소가 없으면 시·도 중심에서의 거리(광역시 40km, 도 150km)로 본다.
   - 시·도 판정은 **낱말 단위**로 한다. 글 전체에서 부분 문자열로 찾으면 "경기도 광주시"가 광주광역시로 잡힌다.
   - "서울특별시", "경상남도", "전북특별자치도"처럼 긴 이름은 앞부분 일치(`startswith`)로 받는다.
3. **지역 단서가 없으면** 키워드 결과를 믿지 않는다.
4. **맞는 결과가 없으면** 시·군(없으면 시·도) 중심 좌표로 근사하고, 근사라는 표시를 결과에 남긴다. 사람에게 "정확한 위치를 몰라 서울 중심 기준으로 찾았어요"처럼 알린다. 근사 좌표는 저장하지 않는다.
5. 이름 검색(축제 이름 등)으로 찾은 결과에도 같은 시·도 검증을 한다.

### 3. 한글 조사 고르기
- 문장에 변수를 넣고 바로 조사를 붙이면(`f"{what}를"`) 받침에 따라 틀린다("맛집를").
- 한글 음절은 `U+AC00`(가)부터 `초성×588 + 중성×28 + 종성` 순서로 배열된다. `(ord(c) - 0xAC00) % 28`이 0이면 받침이 없다.
- 숫자로 끝나면 읽는 소리로 판정한다. 0(영)·1(일)·3(삼)·6(육)·7(칠)·8(팔)은 받침이 있다.
- 영문·기호로 끝나면 "을(를)"처럼 둘 다 쓰거나, 조사가 필요 없게 문장을 바꾼다. 날짜 뒤의 "~예요/이에요"는 바꾸는 쪽이 간단하다("기간 12/11–1/31").
- 같은 종류의 오류는 `\}(을|를|이|가|은|는|과|와)` 같은 정규식으로 f-string을 한 번에 찾는다.

## 예제 코드

```python
FILLER = ("일대에서", "일원에서", "일대", "일원", "인근", "근처", "주변", "부근", "앞", "쪽")
PROVINCES = {"서울": (37.5665, 126.9780), "경기": (37.2752, 127.0095), "경남": (35.2383, 128.6925)}  # 일부
ALIASES = {"경남": ("경남", "경상남"), "서울": ("서울",), "경기": ("경기",)}

def province(token):
    for label, keys in ALIASES.items():
        if any(token.startswith(k) for k in keys):
            return label
    return None

def keywords(region):
    out, words = [], []
    for w in region.replace(",", " ").split():
        for f in FILLER:                      # "청계천일대" → "청계천"
            if w != f and w.endswith(f) and len(w) - len(f) >= 2:
                w = w[:-len(f)]; break
        if w in FILLER or w.isdigit() or len(w) < 2:
            continue
        words.append(w)
    admin = lambda w: province(w) or (w[-1] in "시군구도" and len(w) <= 4)
    specific = [w for w in words if not admin(w)]
    out += list(reversed(specific))
    districts = [w for w in words if admin(w) and not province(w)]
    if districts and specific:
        out.append(f"{districts[-1]} {specific[-1]}")
    return out

def inside(item, prov):
    addr = (item.get("addr1") or "").split()
    return bool(addr) and province(addr[0]) == prov

def josa(word, with_final, without_final):
    c = (word or "").rstrip()[-1:]
    if "가" <= c <= "힣":
        return with_final if (ord(c) - 0xAC00) % 28 else without_final
    if c.isdigit():
        return with_final if c in "013678" else without_final
    return f"{with_final}({without_final})"

assert keywords("서울 종로구 청계천 일대") == ["청계천", "종로구 청계천"]
assert josa("맛집", "을", "를") == "을" and josa("놀거리", "을", "를") == "를"
```

## 면접 예상 질문

**Q. 키워드 지오코딩 결과를 그대로 쓰면 어떤 문제가 생기나?**
A. 검색어가 모호하면 전국 어딘가의 첫 결과가 나옵니다. 사용자가 적은 지역(시·도)과 같은지 주소나 거리로 확인하고, 안 맞으면 행정구역 중심으로 근사한 뒤 근사라고 표시해야 합니다.

**Q. 부분 문자열로 시·도를 찾으면 왜 틀리나?**
A. "광주"는 광주광역시와 경기도 광주시에 모두 있습니다. 낱말 단위로, 앞에 오는 시·도 낱말을 먼저 보고 판정해야 합니다.

**Q. 한글 받침은 어떻게 판정하나?**
A. 완성형 음절은 U+AC00부터 초성·중성·종성 조합 순서로 배열되어 있습니다. 코드값에서 0xAC00을 빼고 28로 나눈 나머지가 종성 번호이고, 0이면 받침이 없습니다.
