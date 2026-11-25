---
title: "다중 Pod 분산 환경에서 중복 실행을 막는 2계층 멱등성 가드(Redis Lua + MariaDB CAS)와 불확실(INDETERMINATE) 예외 격리"
description: "단일 JVM 인메모리 락의 한계를 넘어, Redis Lua 원자적 제어와 MariaDB CAS 원장을 결합해 200건 동시 폭주에도 중복 실행 0건을 달성한 비동기 워커 설계기입니다."
date: 2026-11-26 00:10:00 +0900
categories: [Architecture, Backend]
tags: [idempotency, redis, lua, mariadb, java21, resilience4j, distributed-systems]
mermaid: true
visibility: public
---

## 1. 들어가며: "로컬 테스트에서는 완벽했던 멱등성 가드가 왜 운영에서 뚫렸을까?"

결제, 주문, 원장 갱신 같은 상태 변경(Mutating) 트랜잭션을 비동기 메시지 브로커(Kafka 등)로 처리할 때, 개발자가 가장 먼저 마주치는 적은 **중복 실행(Duplicate Execution)**입니다. 네트워크 타임아웃에 의한 재시도나 컨슈머 리밸런싱(Rebalancing)으로 인해 동일한 요청이 두 번, 세 번 유입되는 것은 분산 환경에서 피할 수 없는 일상입니다.

초기 프로토타입에서는 흔히 자바의 `ConcurrentHashMap`을 이용해 로컬 메모리에 멱등성 키를 저장하고 `putIfAbsent()`로 중복을 막곤 합니다. 하지만 트래픽이 늘어나 Kubernetes 환경에서 워커 Pod가 2대 이상(Pod A, Pod B)으로 스케일아웃되는 순간, 이 인메모리 가드는 **4가지 치명적인 결함**을 드러내며 무너집니다.

1. **다중 Pod 메모리 격리 실패**: Pod A와 Pod B가 각자의 JVM 힙 메모리를 보므로, 동일 키가 동시에 들어오면 양쪽 모두 선점에 성공해 **중복 트랜잭션**이 발생합니다.
2. **완료 처리의 비원자성 틈새(Race Window)**: 완료 응답을 캐시 맵에 저장하고 락 맵에서 키를 제거하는 두 연산이 원자적으로 묶여 있지 않으면, 그 마이크로초 틈새에 타 스레드가 진입합니다.
3. **리밸런싱 시 완료 캐시 유실**: Pod A가 작업을 마치고 오프셋 커밋 직전에 장애로 종료되면, 메시지를 넘겨받은 Pod B에는 완료 이력이 없어 상태 변경 작업을 다시 실행합니다.
4. **타임아웃(`INDETERMINATE`) 영구 잠금**: 처리 반영 여부를 알 수 없는 타임아웃 발생 시 중복 실행을 막으려 락 해제를 건너뛰면, TTL 만료 정책 부재 시 해당 키가 메모리에 **영구 동결(Deadlock)** 됩니다.

이 글에서는 Java 21 Virtual Thread 기반 비동기 워커 엔진을 구축하며 이 4가지 결함과 추가적인 극한 엣지 케이스(Zombie 스레드, Redis 키 유실)를 **Redis Lua + MariaDB CAS(Compare-And-Swap) 2계층 멱등성 가드**로 완전히 해결한 아키텍처를 공유합니다.

---

## 2. 핵심 철학: 모든 실패를 똑같이 취급하지 마라 (`3-Tier Exception Taxonomy`)

분산 환경에서 다운스트림 시스템(DB, REST API, 외부 소켓 등)을 호출할 때 발생하는 예외를 단순히 `try-catch (Exception)`로 뭉뚱그려 재시도하면 대형 장애로 이어집니다. 상태 반영 여부의 확실성에 따라 예외를 **반드시 3가지 등급**으로 분리해야 합니다.

| 등급 (`Kind`) | 발생 상황 예시 | 재시도 및 서킷 반영 | 멱등성 락 후속 조치 |
| :--- | :--- | :--- | :--- |
| **`RETRYABLE`**<br>(일시적 장애) | 소켓 연결 거부(`ConnectException`), HTTP 429/503, DB 데드락 | 지수 백오프(+Jitter) 재시도 허용 및 서킷브레이커 실패율 반영 | 최종 실패 시 `release()`로 **락 즉시 해제** (후속 정상 재진입 허용) |
| **`PERMANENT`**<br>(영구 실패) | 필수 파라미터 누락, 4xx 인증 오류, 페이로드/스키마 불일치 | **재시도 0회 즉시 포기** 및 서킷 통계에서 격리 | `release()`로 **락 즉시 해제** |
| **`INDETERMINATE`**<br>(결과 불확실) | **상태 변경(Mutating) 요청 송신 완료 후 Read Timeout 발생** | **절대 재시도 금지(0회)** 및 서킷 통계 격리 | **락 영구 동결(`PERSIST` + 무기한 잠금) 및 DLQ(Dead Letter Queue) 격리** |

> [!IMPORTANT]
> **읽기(Read) vs 쓰기(Mutate) 타임아웃의 엄격한 분리**  
> 단순 조회(`SELECT`, `GET`) 중 발생한 Read Timeout은 데이터를 변조하지 않으므로 안전하게 `RETRYABLE`로 분류해 재시도할 수 있습니다. 반면 결제나 원장 갱신(`mutating = true`) 요청을 이미 네트워크로 밀어 넣은 뒤 응답을 기다리다 타임아웃이 났다면, 상대 시스템이 처리를 완료했을 가능성이 있으므로 무조건 **`INDETERMINATE`**로 격상해 자동 재시도를 원천 차단하고 운영자 대사 큐(DLQ)로 격리해야 합니다.

---

## 3. 2계층 분산 멱등성 가드 아키텍처 (Redis Lua + MariaDB CAS)

초고속 동시성 선점은 인메모리 **Redis 7 Lua Script**가 담당하고, 영속적인 상태 원장과 최종 방어선은 **MariaDB 10.6**(`idempotency_ledger`)이 책임지는 2계층(Two-Tier) 구조입니다.

```mermaid
sequenceDiagram
    autonumber
    actor Worker as Virtual Thread Worker
    participant Redis as Redis 7 (Lua Scripts)
    participant DB as MariaDB (idempotency_ledger)
    participant Backend as Downstream System (DB / REST / TCP)
    participant DLQ as Dead Letter Queue

    Worker->>Redis: 1. claim.lua (원자적 선점 + 단기 Lock TTL)
    alt 완료 캐시 히트 / 불확실 잠금 / 진행 중
        Redis-->>Worker: 즉시 캐시 응답 반환 또는 경합 차단
    else 선점 성공 (ACQUIRED)
        Worker->>DB: 2. INSERT IGNORE ➔ 조건부 UPDATE (FAILED/만료건만)
        alt DB에 COMPLETED/INDETERMINATE 잔존 (Redis 키 유실 시)
            DB-->>Worker: 3. 원장 조회 후 sync_from_db.lua 자가 복구(Self-Heal)
        else 정상 선점 완료
            Worker->>Backend: 4. RetryPolicy(외부) ➔ CircuitBreaker(내부) 실행
            alt 정상 완료
                Worker->>DB: 5-A. CAS UPDATE (STATUS='PROCESSING' AND TRACE_ID=:id)
                Worker->>Redis: 5-B. complete.lua (COMPLETED + 장기 캐시 TTL)
            else INDETERMINATE (타임아웃)
                Worker->>Redis: 6-A. mark_indeterminate.lua (PERSIST 동결)
                Worker->>DB: 6-B. STATUS='INDETERMINATE' 영구 잠금
                Worker->>DLQ: 6-C. 수동 대사용 DLQ 발행
            end
        end
    end
```

### 3.1 Redis Lua를 통한 단일 원자적 상태 전이
`claim.lua`는 키 조회, `INDETERMINATE` 동결 확인, `COMPLETED` 캐시 반환, `PROCESSING` 선점 및 단기 락 TTL 설정을 Redis 단일 스레드 안에서 **단 하나의 원자적 연산**으로 실행합니다. 완료 시에도 `complete.lua`가 `HSET`과 완료 캐시 TTL을 동시에 갱신하므로, 과거 캐시 저장과 락 해제 사이의 비원자적 틈새가 원천적으로 사라집니다.

### 3.2 Red-Team 검증으로 잡아낸 3가지 극한 엣지 케이스 방어

설계 검증 과정에서 실제 운영 환경이라면 반드시 터졌을 3가지 치명적 경계 조건을 추가 방어했습니다.

1. **Redis 재기동/Eviction 시 MariaDB 자가 복구 (`Self-Heal`)**:
   * Redis 메모리가 꽉 차서 키가 축출되거나 재기동되면 `claim.lua`는 신규 선점으로 판정합니다. 이때 DB에 무조건 `ON DUPLICATE KEY UPDATE STATUS='PROCESSING'`을 날리면 기존의 `INDETERMINATE`나 `COMPLETED` 원장을 덮어쓰는 대참사가 일어납니다.
   * 이를 막기 위해 `INSERT IGNORE` ➔ 조건부 `UPDATE(FAILED이거나 만료된 PROCESSING일 때만)` 패턴을 사용하고, 두 쿼리 모두 영향 행이 `0`이면 MariaDB 원장을 조회해 **`sync_from_db.lua`로 유실된 Redis 상태를 자가 복구**한 뒤 실행을 차단합니다.
2. **Zombie 스레드의 역전 덮어쓰기 차단 (DB CAS 선행)**:
   * 워커 리스너의 타임아웃으로 이미 `INDETERMINATE` 동결이 끝났는데, 백그라운드에서 블로킹되어 있던 스레드가 뒤늦게 깨어나 완료 처리를 호출할 수 있습니다.
   * 완료 처리 시 반드시 **MariaDB CAS 업데이트(`WHERE IDEMPOTENCY_KEY = :key AND STATUS = 'PROCESSING' AND TRACE_ID = :traceId`)를 먼저 실행**하고, 갱신 행 수가 `1`일 때만 Redis `complete.lua`를 실행하도록 순서를 강제해 좀비 스레드의 상태 덮어쓰기를 100% 차단했습니다.
3. **고아 락(Orphan Lock) 즉시 보상 삭제**:
   * `claim.lua`로 Redis 락을 잡은 직후 MariaDB 커넥션 장애가 발생하면, `try-catch` 보상 블록에서 즉시 `release.lua`를 호출해 키가 잠겨있는 고아 락을 즉시 해제합니다.

---

## 4. Java 21 Virtual Thread + `Semaphore` 배압 제어

기존 배치 리스너가 Kafka `max.poll.interval.ms` 초과에 따른 리밸런싱을 피하기 위해 단건 폴링(`max-poll-records: 1`)과 동기 대기로 병렬성을 포기하던 병목을 다음과 같이 개선했습니다.

* **마이크로 배치 + 가상 스레드 + 개별 타임아웃**: 마이크로 배치 단위로 메시지를 가져와 Java 21 Virtual Thread로 병렬 분기하되, 모든 `CompletableFuture`에 `.orTimeout()`을 강제해 전체 배치가 poll interval 이내에 반드시 종료되도록 보장했습니다.
* **누수 없는 `Semaphore` 배압 가드**: 가상 스레드는 수만 개를 띄울 수 있지만 뒷단의 DB 커넥션 풀이나 외부 소켓 풀은 유한합니다. `boolean permitted = false;` 플래그 패턴을 결합한 `Semaphore`로 다운스트림 동시 접속 상한을 엄격히 통제했습니다.

---

## 5. 실측 검증 결과 (200건 가상 스레드 동시 폭주 & 타임아웃 카오스 테스트)

로컬 Docker(MariaDB 10.6 + Redis 7)와 실제 TCP 소켓 Mock 서버를 띄워 극한 동시성 통합 테스트를 수행한 실측 수치입니다.

* **테스트 조건**: 고유 키 100개 × 중복 2건 = **총 200건 가상 스레드 동시 폭주** / `Semaphore` 동시 소켓 제한 `16`
* **실측 결과**:
  * **실제 다운스트림 호출**: **`100건 / 200건`** (중복 요청 100건에 대한 백엔드 중복 실행 **0건**)
  * **최대 동시 소켓 연결(Peak)**: **`16 / 16`** (`Semaphore(16)` 배압 상한선 100% 준수)
  * **처리 결과**: 197건 성공/캐시 응답 + 3건 동시 진입 경합 차단 (`elapsedMs = 909ms`, `TPS = 220.0`)
  * **소켓 타임아웃 카오스 검증**: `mutating=true` 요청에서 Read Timeout 발생 시 재시도 0회 ➔ 즉시 `INDETERMINATE` + `DLQ` 발행 ➔ 후속 재시도 잠금 차단(Locked) 100% 통과.

---

## 6. 마치며

분산 시스템에서 **"데이터 정합성은 우연히 지켜지지 않는다"**는 원칙을 다시 한번 체감한 설계였습니다. 단일 JVM 메모리에서 벗어나 **Redis Lua의 원자적 속도**와 **RDBMS CAS의 영속적 신뢰성**을 결합하고, `INDETERMINATE` 예외를 별도 1급 시민으로 대우해 DLQ로 격리함으로써 어떤 네트워크·Pod 장애 속에서도 무결성을 지키는 코어 실행 엔진을 완성할 수 있었습니다.
