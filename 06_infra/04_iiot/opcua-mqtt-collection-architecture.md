---
title: IIoT 수집 아키텍처 — OPC UA 와 MQTT 의 역할 구분
domain: infra
category: iiot
tags: [infra, iiot, opcua, mqtt, pubsub, edge-gateway, architecture]
level: intermediate
status: published
created: 2026-12-09
updated: 2026-12-09
velog: false
related: ["[[opcua]]", "[[mqtt]]", "[[aas]]"]
---

# IIoT 수집 아키텍처 — OPC UA 와 MQTT 의 역할 구분

> 스터디 노트. "OPC UA 는 범용 표준이니 수집을 전부 OPC UA 로 통일하자"는 주장을 판단할 때 필요한 일반 지식을 정리했다.

## 핵심 개념

### 1. 일반적인 구조 — 구간마다 프로토콜이 다르다
```
[공장 안]                              [공장 → 서버]
설비/PLC ──OPC UA──▶ 엣지 게이트웨이 ──MQTT──▶ 브로커 ──▶ 서버(앱, DB)
```
- **공장 안(장비 ↔ 게이트웨이): OPC UA Client/Server.** 여러 제조사 PLC·장비를 같은 정보 모델로 읽기 위한 표준. "범용 표준"이라는 말은 주로 이 구간을 뜻한다.
- **공장 → 서버(인터넷 구간): MQTT.** 장비 쪽이 밖으로만 연결하면 되고, 가볍고, 끊김에 강하다. 클라우드 IoT 서비스 대부분이 이 방식.
- 요약: **공장 안은 OPC UA, 서버로 보내는 건 MQTT.**

### 2. "모든 수집을 OPC UA 로 통일"이 손해일 수 있는 경우
1. **장비가 OPC UA 를 말하지 않는다** — 벤더 전용 게이트웨이나 자체 수집 프로그램이면 변환 단계만 늘어난다.
2. **연결 방향** — OPC UA Client/Server 는 서버(클라이언트)가 현장 장비(4840)로 접속해 들어가야 한다. 현장마다 포트 개방·고정 IP·VPN 이 필요해지고, LTE·NAT 뒤에서는 어렵다.
3. **고속 원파형** — OPC UA 는 스칼라 태그(온도, RMS, 상태)에 강하다. 수십 kHz 진동 원파형 같은 큰 배열은 파일 전송이 맞다.
4. **PLC 가 없으면 이점이 작다** — OPC UA 의 가치는 통제하지 못하는 이기종 장비를 연결할 때 나온다.
→ 내부적으로 실제 통일할 대상은 통신 방식보다 **수집 API 규격**(메시지 스키마·인증·재전송 규칙)인 경우가 많다.

### 3. 게이트웨이에 OPC UA 를 넣는 세 가지 방식
| 방식 | 구조 | 특징 |
|---|---|---|
| A. 둘 다 내보내기 | 게이트웨이가 OPC UA 서버를 열고, 서버로는 기존 방식 유지 | 서버 쪽 변경 없음. 현장 SCADA·PLC 가 읽어 가는 용도 |
| B. 서버가 접속해 가져가기 | 서버의 OPC UA 클라이언트가 각 게이트웨이에 접속 | 현장마다 VPN·포트 개방 — 확장 시 운영 부담 |
| C. **OPC UA PubSub over MQTT** | 게이트웨이가 OPC UA 형식 메시지를 MQTT 로 발행 | 밖으로만 연결, 표준 형식 유지 |

### 4. PubSub over MQTT 경로
```
게이트웨이(Publisher, MQTT 클라이언트) ──TLS 8883, 밖으로만──▶ MQTT 브로커 ──▶ 구독 서비스 ──▶ DB
```
- MQTT 는 경로의 한 구간이 아니라 **운반 수단** — OPC UA 메시지가 MQTT 메시지 안에 실린다.
- **브로커가 유일한 서버**. 게이트웨이와 구독 서비스는 둘 다 클라이언트.
- 브로커는 데이터를 받는 서버 옆에 둔다. 인터넷 구간은 게이트웨이 → 브로커뿐.
- 연결 모양: 장비마다 직접 붙기(회선이 따로일 때 단순, 장애 격리) vs 현장 게이트웨이 1대로 모으기(외부 연결 1개, 보안 정책·인증서 집중). 토픽·메시지에 설비 ID 를 넣어 두면 나중에 바꿔도 서버는 그대로.

### 5. 이 구조는 일반적인가
- MQTT 로 서버에 보내는 것은 **매우 일반적**.
- 메시지를 **OPC UA PubSub 형식**(IEC 62541 Part 14)으로 담는 것은 공식 표준이고 상용 퍼블리셔 제품도 있지만, 현장에서는 **각자 정의한 JSON** 이나 Sparkplug B 도 많이 쓴다.
- 운반은 MQTT 로 정하고, 메시지 형식은 PLC·외부 시스템 연동 가능성을 보고 고른다.

### 6. 설계 체크리스트
| 항목 | 권장 |
|---|---|
| 메시지 형식 | JSON(Part 14 JSON). 바이너리 UADP 는 작지만 해석 비용 |
| 토픽 | `{prefix}/{version}/{app}/{deviceId}/data`, 상태는 `…/status` retained + Last Will |
| 버전 | 토픽에 `v1` — 현장 장비는 한꺼번에 못 바꾸므로 v1·v2 병행 수신 |
| 정보 모델 | 노드 계층을 `설비 / 포인트 / 특징값` 처럼 DB 키와 1:1 |
| 타임스탬프 | 측정 시각(SourceTimestamp), 전송 시각 아님 |
| QoS | 1 + 수신 쪽 중복 제거(MessageId, 또는 포인트+측정시각) |
| 끊김 | 장비 로컬 버퍼 + 재전송, 브로커 persistent session |
| 수신 확인 | **저장 성공 뒤에만 PUBACK** — 클라이언트 라이브러리가 처리 완료 전 ack 하지 않게 |
| 보안 | TLS, 장비별 계정/인증서, ACL 로 자기 토픽에만 발행 |
| 큰 데이터 | 원파형은 별도 파일 경로 |

### 7. 브로커 선택 (요약)
| | Mosquitto | RabbitMQ | Redis | Kafka |
|---|---|---|---|---|
| 정체 | MQTT 브로커 | 범용 메시지 큐(플러그인으로 MQTT) | 인메모리 DB(Pub/Sub·Streams) | 분산 로그 |
| 현장 장비 직접 연결 | 적합 | 가능 | 부적합(외부 노출 금지) | 부적합 |
| 지난 메시지 재처리 | 세션 큐만 | 소비 시 삭제 | Streams 만 | 보관 기간 내 재처리 |
| 운영 난이도 | 매우 쉬움 | 중간 | 쉬움 | 어려움 |
- 대규모에선 `장비 ─MQTT─▶ 브로커 ─브리지─▶ Kafka ─▶ 여러 소비자` 로 함께 쓴다.

## 예제 코드

### 게이트웨이: OPC UA PubSub JSON 형태로 MQTT 발행 (Python, paho-mqtt)
```python
import json, ssl, uuid
import paho.mqtt.client as mqtt

client = mqtt.Client(client_id="gw-001", clean_session=False)
client.username_pw_set("gw-001", "<secret>")
client.tls_set(cert_reqs=ssl.CERT_REQUIRED)
client.will_set("demo/v1/app/gw-001/status", "offline", qos=1, retain=True)
client.connect("broker.example.com", 8883)
client.loop_start()

def publish(point_code, values, measured_at):
    msg = {
        "MessageId": str(uuid.uuid4()),
        "MessageType": "ua-data",
        "PublisherId": "gw-001",
        "Messages": [{
            "DataSetWriterName": point_code,
            "Timestamp": measured_at,                       # 측정 시각
            "Payload": {k: {"Value": v} for k, v in values.items()},
        }],
    }
    client.publish("demo/v1/app/gw-001/data", json.dumps(msg), qos=1)
```

### 서버: 저장 성공 뒤에만 ack (Node, mqtt.js)
```js
const client = mqtt.connect(url, { clientId: 'ingest', clean: false });
// mqtt.js 는 handleMessage 의 callback 이 불린 뒤 PUBACK 을 보낸다(한 번에 1건)
client.handleMessage = (packet, callback) => {
  save(packet.topic, packet.payload).then(() => callback());  // 실패 시 재시도, 성공 후에만 callback
};
client.on('connect', () => client.subscribe('demo/v1/+/+/data', { qos: 1 }));
```
주의: 처리 중에는 PINGRESP 도 처리되지 않으므로 재시도가 길어지면 keepalive 로 연결이 끊긴다. 연결 세대를 두고 끊긴 세대의 재시도는 멈춰서 브로커 재전달에 맡긴다.

## 면접 예상 질문
1. **OPC UA 와 MQTT 는 경쟁 관계인가?** 아니다. OPC UA 는 정보 모델과 공장 안 이기종 연결, MQTT 는 공장 → 서버 운반에 강하다. PubSub over MQTT 처럼 함께 쓴다.
2. **원격 서버가 현장 OPC UA 서버에 직접 접속하는 구조의 문제는?** 연결이 안쪽으로 들어와 현장마다 포트 개방·VPN 이 필요하고 NAT·LTE 뒤에서는 어렵다.
3. **MQTT 브로커는 어디에 두나?** 데이터를 받는 서버 옆. 장비와 구독 서비스 모두 클라이언트.
4. **QoS 1 수신 쪽에서 꼭 할 일은?** 중복 제거(멱등)와 저장 성공 후 ack.
