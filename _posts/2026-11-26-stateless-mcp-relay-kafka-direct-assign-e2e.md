---
title: "무상태(Stateless) MCP 중계 서버와 Kafka Direct-Assign 기반 3계층 비동기 E2E 파이프라인 구축기"
description: "Python 3.13 FastMCP + aiokafka 중계 계층과 Apache Kafka KRaft, Java 21 코어 워커를 연결해 멀티 Pod 응답 파티션 분리와 실전 연동 결함 3건을 해결한 아키텍처 기록입니다."
date: 2026-11-26 12:35:00 +0900
categories: [Architecture, Backend]
tags: [mcp, fastmcp, kafka, aiokafka, python313, java21, e2e, distributed-systems]
mermaid: true
visibility: public
---

## 1. 들어가며: 왜 MCP 서버와 코어 워커 사이에 Kafka를 두었을까?

AI 에이전트가 레거시 DB, 외부 HTTP API, TCP 소켓 기반 전문 시스템을 호출할 때, MCP(Model Context Protocol) 서버가 직접 백엔드 커넥션 풀과 트랜잭션 락을 떠안으면 두 가지 문제가 생깁니다.

1. **확장성 병목**: MCP 서버가 무거운 DB/소켓 커넥션 풀과 멱등성 상태를 들고 있으면 무상태(Stateless) 수평 확장이 어렵습니다.
2. **타임아웃과 중복 실행 위험**: AI 에이전트의 요청 재시도나 연결 끊김이 발생할 때 백엔드 상태 변경(Mutating) 호출을 안전하게 격리하고 제어할 계층이 필요합니다.

이를 해결하기 위해 **3계층 비동기 파이프라인(MCP Relay ↔ Kafka KRaft ↔ Core Worker)**을 설계·구현했습니다.

```mermaid
flowchart LR
    AI["AI Agent (FastMCP Client)"] -->|"Streamable-HTTP /mcp"| MCP1["MCP Relay Pod A"]
    AI -->|"Streamable-HTTP /mcp"| MCP2["MCP Relay Pod B"]

    MCP1 -->|"Domain Request Topics"| K["Apache Kafka 3.8.0 (KRaft)"]
    MCP2 -->|"Domain Request Topics"| K

    K -->|"Worker Consumer Group"| W["Java 21 Core Worker"]
    W -->|"2-Tier Idempotency Guard"| DB[("DB / Cache / HTTP / TCP")]

    W -->|"Key = instanceId (MurmurHash2)"| RESP["Response Topic (6 Partitions)"]
    W -->|"INDETERMINATE Isolation"| DLQ["DLQ Topic"]

    RESP -->|"Direct assign(p=4)"| MCP1
    RESP -->|"Direct assign(p=1)"| MCP2
```

---

## 2. 핵심 설계 1: Consumer Group 리밸런싱 없는 Direct-Assign 콜백 라우팅

멀티 Pod 환경에서 `Pod A`가 보낸 요청의 응답을 `Pod B`가 가로채면, `Pod A`의 메모리(`_pending[traceId]`)에 대기 중인 `Future`는 영원히 깨어나지 못합니다. 반대로 모든 Pod가 동일한 Consumer Group에 묶여 리밸런싱이 일어나면 순간적인 응답 유실·지연이 발생합니다.

이를 피하기 위해 양쪽 계층에 **결정론적 파티션 직접 할당(Direct-Assign)**을 적용했습니다.

1. **Java Worker (응답 발행 측)**:
   * 응답 토픽(6개 파티션)으로 결과를 발행할 때 파티션 키로 요청을 보낸 중계 서버의 식별자(`instanceId`)를 지정합니다.
   * Kafka Java 기본 파티셔너(`DefaultPartitioner`)는 키의 바이트 배열에 **MurmurHash2 (`seed=0x9747b28c`)**를 적용해 항상 동일한 파티션 번호를 계산합니다.
2. **Python MCP Relay (응답 수신 측)**:
   * `aiokafka` 컨슈머를 `group_id=None`, `enable_auto_commit=False`로 생성해 Consumer Group 코디네이터와 리밸런싱을 완전히 배제합니다.
   * Java `DefaultPartitioner`와 100% 동일한 `MurmurHash2` 함수를 구현해 본인 `instanceId`에 매핑되는 단 하나의 파티션만 `consumer.assign([TopicPartition])`으로 직접 구독합니다.
   * 타임아웃(`asyncio.wait_for`) 취소 직후 지연 응답이 도착해도 `InvalidStateError`로 컨슈머 루프가 죽지 않도록 `fut.done() or fut.cancelled()` 이중 가드와 예외 포획을 적용했습니다.

실제 2개 Pod(`mcp-pod-a`, `mcp-pod-b`)를 동시에 기동했을 때, 각각 **파티션 4**와 **파티션 1**을 독립 할당받아 동시 요청에서도 응답 혼선 없이 회신됨을 확인했습니다.

---

## 3. 실전 E2E 연동에서 잡은 3가지 숨은 결함

단위 테스트만으로는 절대 드러나지 않았던 3가지 연동 버그를 실기동 E2E 과정에서 발견해 교정했습니다.

### 결함 1. `aiokafka` `group_id=None` 무토픽 초기화 시 파티션 메타데이터 미로드
* **증상**: `AIOKafkaConsumer(bootstrap_servers=..., group_id=None)`에 토픽 인자를 넘기지 않고 기동한 뒤 `partitions_for_topic(response_topic)`을 호출하자 계속 `None`을 반환했고, 응답 컨슈머가 `assign()`에 진입하지 못해 요청마다 타임아웃이 발생했습니다. (`await consumer.topics()` 역시 토픽 이름 목록만 가져올 뿐 파티션 메타데이터를 채우지 못했습니다.)
* **해결**: 컨슈머 시작 직후 `await consumer._client.add_topic(response_topic)`을 명시 호출해 Consumer Group 구독 없이도 응답 토픽의 파티션 메타데이터를 즉시 로드하도록 수정했습니다.

### 결함 2. SnakeYAML의 `${ENV:default}` 플레이스홀더 미치환
* **증상**: 코어 워커가 SnakeYAML로 직접 파싱하는 외부 YAML 설정에 `${TARGET_HOST:127.0.0.1}`, `${TARGET_PORT:9100}` 같은 환경변수 플레이스홀더를 두었더니, 치환되지 않은 리터럴 문자열이 그대로 전달되어 소켓 연결 오류가 발생했습니다.
* **해결**: YAML 메타데이터 로더에 Spring `PropertyPlaceholderHelper`를 도입해 문자열·정수·실수 파싱 전에 시스템 프로퍼티/환경변수 및 기본값(`:default`)을 일괄 치환하도록 보완했습니다.

### 결함 3. 멱등성 캐시 히트(`AlreadyDone`) 시 과거 `traceId` 반환
* **증상**: 동일한 `idempotencyKey`로 두 번째 요청을 보냈을 때, 코어 워커가 1차 실행 시 캐시해 둔 응답 객체를 그대로 발행하면서 **1차 요청의 `traceId`**가 실려 나갔습니다. 그 결과 2차 요청의 새 `traceId`로 대기하던 MCP 중계 서버가 응답을 매칭하지 못하고 타임아웃되었습니다.
* **해결**: 멱등성 캐시 히트 분기에서 결과 본문(`resultCode`, `data`, `elapsedMs`)은 캐시 값을 재사용하되, **`traceId`와 호출자 식별자(`instanceId`)는 현재 재요청 값으로 재매핑**해 발행하도록 수정했습니다.

---

## 4. 하이브리드 로컬 실행 전략 (Docker Kafka + `uv` Python 3.13)

로컬 개발 생산성과 환경 격리를 동시에 챙기기 위해 하이브리드 구성을 채택했습니다.

* **인프라(Docker KRaft)**: ZooKeeper 없이 `apache/kafka:3.8.0` KRaft 단일 브로커와 초기화 컨테이너로 요청·응답·DLQ 토픽을 자동 프로비저닝합니다.
* **애플리케이션(로컬 `uv` + `.venv`)**: 호스트 OS 기본 Python을 건드리지 않고 `uv`로 프로젝트 내부 `.venv`에만 Python 3.13과 의존성을 격리해, 코드 수정 후 컨테이너 재빌드 없이 즉시 실행·디버깅할 수 있습니다.

---

## 5. 실측 검증 요약

| 검증 시나리오 | 검증 내용 및 실측 결과 |
| :--- | :--- |
| **다중 도메인 토픽 동시 라우팅** | DB · HTTP · TCP 전문 요청 토픽 동시 병렬 호출 모두 정상 응답(`0000`) 수신 |
| **다중 스텝 + 멱등성 재생** | `DB → TCP 전문 → HTTP` 순차 실행 후 동일 `idempotencyKey` 재요청 시 백엔드 중복 호출 **0건**, 새 `traceId` 정상 상관 매핑 |
| **멀티 Pod 파티션 분리** | `/health` 기준 `Pod A → partition 4`, `Pod B → partition 1` 독립 할당 및 동시 응답 분리 확인 |
| **DLQ 타임아웃 카오스** | 소켓 지연 시 `INDETERMINATE` 반환 + DLQ 격리 적재 + 동일 키 재시도 `LOCKED_INDETERMINATE` `1ms` 차단 |

---

## 6. 마치며

비동기 메시징 파이프라인은 각 계층의 단위 테스트가 모두 통과하더라도, 실제 브로커와 프로토콜을 맞물려 돌려보아야 메타데이터 로딩 타이밍, 설정 치환, 상관 ID(`traceId`) 재매핑 같은 경계면 결함이 드러납니다. 이번 3계층 E2E 검증을 통해 **무상태 MCP 게이트웨이부터 분산 멱등성 코어 워커까지** 실제 운영 시나리오에 준하는 End-to-End 신뢰성을 확보할 수 있었습니다.
