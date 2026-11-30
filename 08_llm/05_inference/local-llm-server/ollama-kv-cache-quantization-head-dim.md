---
title: Ollama KV 캐시 양자화(q8_0)와 head_dim 호환성
domain: llm
category: inference
tags: [llm, inference, ollama, llama.cpp, kv-cache, quantization, 함정]
level: intermediate
status: published
created: 2026-11-30
updated: 2026-11-30
velog: false
related: ["jaemin-llm-wiki: ollama-kv-cache-type-전역옵션-head_dim-비호환", "jaemin-llm-wiki: 2026-11-30-predict-trade-exaone-kv캐시-고장-모델라벨", "PredicTrade commit 12710a6"]
---

# Ollama KV 캐시 양자화(q8_0)와 head_dim 호환성

## 핵심 개념

- **KV 캐시**: 트랜스포머가 이미 처리한 토큰의 Key/Value 벡터를 저장해 두는 메모리. 크기 ≈ `2 × 레이어 수 × 컨텍스트 길이 × KV head 수 × head_dim × 원소 크기`. 컨텍스트가 길수록 모델 가중치만큼 커질 수 있다.
- **KV 캐시 양자화**: f16(2바이트) 대신 q8_0(약 1바이트)·q4_0(약 0.5바이트)로 저장해 VRAM을 줄인다. Ollama에서는 `OLLAMA_FLASH_ATTENTION=1` + `OLLAMA_KV_CACHE_TYPE=q8_0`.
- **블록 양자화 제약**: llama.cpp의 q8_0/q4_0은 **32개 원소 단위 블록**으로 양자화한다. 그래서 KV를 저장하는 축(head_dim)이 32의 배수여야 한다. head_dim이 80인 모델(예: EXAONE 3.5 2.4B)은 컨텍스트 생성 단계에서 실패한다:
  `K cache type q8_0 with block size 32 does not divide n_embd_head_k=80`
- **전역 옵션이라는 점이 함정**: Ollama는 KV 캐시 타입을 서버 단위로만 받는다. 큰 모델(head_dim 128)을 위해 켠 옵션이, 같이 서빙하던 작은 모델을 로딩 불가로 만든다. 앱이 fail-open이면 에러 대신 "기본값 응답"만 남아 품질 저하로 보인다.

## 예제 코드

```bash
# 모델별 head_dim 확인 (GGUF 메타데이터)
ollama show <model> --verbose | grep -iE "head_count|embedding_length|key_length"
# key_length(=head_dim)가 32의 배수가 아니면 q8_0/q4_0 KV 불가

# 전역 옵션 변경 후 설치된 모든 모델 로드 스모크 테스트
for m in $(ollama list | awk 'NR>1{print $1}'); do
  printf "%s: " "$m"
  curl -s localhost:11434/api/chat \
    -d "{\"model\":\"$m\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}],\"stream\":false,\"options\":{\"num_predict\":4}}" \
    | python3 -c "import json,sys;d=json.load(sys.stdin);print('ERR '+d['error'][:80] if 'error' in d else 'ok')"
done
```

## 면접 예상 질문

- KV 캐시 메모리는 무엇에 비례하고, 긴 컨텍스트에서 왜 문제가 되나?
- KV 캐시를 양자화하면 무엇을 얻고 무엇을 잃나? (VRAM ↔ 약간의 품질, 블록 크기 제약)
- 블록 양자화(q8_0)가 특정 모델에서 실패하는 이유는? (head_dim이 블록 크기 32로 나눠지지 않음)
- 여러 모델을 한 추론 서버에서 서빙할 때 전역 설정 변경을 어떻게 검증하나?
