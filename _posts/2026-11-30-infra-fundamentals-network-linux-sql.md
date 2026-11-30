---
title: "[IT 인프라 기초 #1] 네트워크 · 리눅스 · DB 핵심 개념 총정리"
description: "실무 백엔드와 클라우드 인프라 설계에서 반드시 숙지해야 할 OSI 7계층, TCP/UDP, CIDR, 리눅스 권한·명령어, SQL 실행 순서 및 ACID 원칙을 정리한 핸드북입니다."
date: 2026-11-30 23:25:00 +0900
categories: [Infrastructure, Fundamentals]
tags: [network, osi, tcp, cidr, linux, sql, acid, infrastructure]
mermaid: true
visibility: public
---

## 들어가며

클라우드 환경에서 서비스를 설계하거나 운영 장애를 추적할 때, 가장 먼저 발목을 잡는 것은 결국 **네트워크 · OS · 데이터베이스 기초 체력**입니다. 이 글에서는 실무와 인프라 설계에서 자주 마주치는 핵심 개념 3가지(네트워크, 리눅스, DB·SQL)를 한눈에 참고할 수 있도록 정리했습니다.

---

## Chapter 1. 네트워크 기초

### 1. OSI 7계층 (물-데-네-전-세-표-응)

네트워크 통신 과정을 역할별로 7단계로 구분한 개념적 참조 모델입니다. 데이터를 보낼 때는 상위(L7) → 하위(L1)로 내려가며 계층별 헤더를 붙이고(**캡슐화**), 받을 때는 하위(L1) → 상위(L7)로 올라가며 헤더를 벗겨냅니다(**역캡슐화**).

```mermaid
flowchart TB
    L7["<b>L7 응용 (Application)</b><br/>HTTP/HTTPS, DNS, SSH, FTP, SMTP | L7 로드밸런서<br/><i>전송 단위: 데이터(Data)</i>"]
    L6["<b>L6 표현 (Presentation)</b><br/>SSL/TLS 암복호화, 문자 인코딩(UTF-8), 압축(gzip)<br/><i>전송 단위: 데이터(Data)</i>"]
    L5["<b>L5 세션 (Session)</b><br/>통신 세션 수립·유지·종료 (Socket, RPC)<br/><i>전송 단위: 데이터(Data)</i>"]
    L4["<b>L4 전송 (Transport)</b><br/>TCP, UDP, 포트(Port) | L4 로드밸런서<br/><i>전송 단위: 세그먼트(Segment)</i>"]
    L3["<b>L3 네트워크 (Network)</b><br/>IP 주소, 서브넷(CIDR), NAT, ICMP(ping) | 라우터(Router)<br/><i>전송 단위: 패킷(Packet)</i>"]
    L2["<b>L2 데이터링크 (Data Link)</b><br/>MAC 주소, 이더넷(Ethernet), ARP | 스위치(Switch)<br/><i>전송 단위: 프레임(Frame)</i>"]
    L1["<b>L1 물리 (Physical)</b><br/>랜선(UTP), 광케이블, 허브(Hub), 전기·광 신호<br/><i>전송 단위: 비트(Bit: 0과 1)</i>"]

    L7 <--> L6 <--> L5 <--> L4 <--> L3 <--> L2 <--> L1
```

> **핵심 구분 포인트**
> * **스위치(L2, MAC 주소)**는 같은 내부망 장비끼리 연결하고, **라우터(L3, IP 주소)**는 서로 다른 네트워크(사내망 ↔ 외부 인터넷) 간 최적 경로를 탐색합니다.
> * **L4 로드밸런서**는 IP와 포트 번호만 보고 트래픽을 분산하고, **L7 로드밸런서**는 URL(`/api`, `/image`)이나 HTTP 헤더 내용까지 읽고 분산합니다.

### 2. TCP vs UDP (L4 전송 계층)

| 구분 | TCP | UDP |
| :--- | :--- | :--- |
| **연결 방식** | 연결형 (3-Way Handshake: `SYN → SYN-ACK → ACK`) | 비연결형 (사전 연결 없이 즉시 전송) |
| **특징** | 신뢰성·순서 보장, 패킷 손실 시 재전송, 흐름/혼잡 제어 | 빠른 전송 속도, 신뢰성 미보장 |
| **주요 활용** | 웹(HTTP/HTTPS), 이메일, 파일 전송 | 실시간 스트리밍, DNS, 음성/영상 통화 |

### 3. IP, NAT, 서브넷(CIDR)

* **공인 IP vs 사설 IP**: 공인 IP는 전 세계에서 유일하게 인터넷 통신이 가능한 주소이며, 사설 IP는 내부망 전용 주소로 외부 인터넷과 직접 통신할 수 없습니다.
  * **사설 IP 대역**: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
* **NAT (Network Address Translation)**: 사설 IP를 공인 IP로 변환해 내부 서버가 외부 인터넷과 통신할 수 있게 해주는 기술입니다.
* **CIDR(서브넷) 계산법**: 전체 32비트 중 네트워크 비트를 제외한 나머지 비트로 IP 개수를 계산합니다. (실제 할당 가능한 호스트 수는 네트워크 주소와 브로드캐스트 주소 2개를 제외)
  * `/24` = `2^(32-24) = 2^8 = 256`개 (할당 가능 **254개**)
  * `/25` = `128`개 (할당 가능 **126개**)
  * `/26` = `64`개 (할당 가능 **62개**) → *슬래시 숫자가 1 커질수록 IP 개수는 절반으로 감소*

### 4. 주요 포트 번호 & HTTP 상태 코드

| 서비스 | 포트 번호 | 서비스 | 포트 번호 |
| :--- | :--- | :--- | :--- |
| **FTP** | `21` | **HTTPS** | `443` |
| **SSH** | `22` | **Oracle DB** | `1521` |
| **Telnet** | `23` | **MariaDB / MySQL** | `3306` |
| **SMTP** | `25` | **PostgreSQL** | `5432` |
| **DNS** | `53` | **Redis** | `6379` |
| **HTTP** | `80` | | |

* **HTTP 상태 코드**
  * `2xx` (성공): `200 OK`
  * `3xx` (리다이렉션): `301`(영구 이동), `302`(임시 이동)
  * `4xx` (클라이언트 오류): `400`(잘못된 요청), `401`(미인증), `403`(권한 없음), `404`(리소스 없음)
  * `5xx` (서버 오류): `500`(서버 내부 에러), `502`(게이트웨이 오류), `504`(게이트웨이 타임아웃)

---

## Chapter 2. 리눅스 · 운영체제 기초

### 1. 파일 권한(`chmod`) 계산

* **권한 값**: 읽기(`r`) = **4**, 쓰기(`w`) = **2**, 실행(`x`) = **1**
* **표기 순서**: 소유자(`u`) / 그룹(`g`) / 기타 사용자(`o`)
* **자주 쓰는 조합**
  * `chmod 755` = `rwxr-xr-x` (실행 파일·디렉터리 기본 권한)
  * `chmod 644` = `rw-r--r--` (일반 설정·텍스트 파일 기본 권한)
  * `chmod 600` = `rw-------` (SSH 개인키 `.pem` 등 민감한 보안 파일)

### 2. 실무 필수 리눅스 명령어

| 분류 | 명령어 | 설명 |
| :--- | :--- | :--- |
| **파일 · 폴더** | `ls -al` / `ls -lh` | 숨김 파일 포함 상세 목록 / 파일 크기를 KB·MB·GB 단위로 표시 |
| | `pwd` | 현재 작업 디렉터리 경로 출력 |
| | `cp -r` / `mv` | 폴더(하위 포함) 복사 / 파일 이동 및 이름 변경 |
| | `rm -rf` | 폴더·파일 강제 삭제 (주의 필요) |
| | `mkdir -p` | 상위 폴더가 없을 경우 경로 전체를 한 번에 생성 |
| **내용 · 로그** | `cat` | 파일 전체 내용 출력 |
| | `tail -f` | 로그 파일의 마지막 부분을 실시간으로 추적 |
| | `grep "문자"` | 파일이나 출력 결과에서 특정 문자열 필터링 |
| | `find /경로 -name "이름"` | 지정 경로 하위의 특정 이름 파일 검색 |
| **프로세스 · 시스템** | `ps -ef` / `ps aux` | 실행 중인 모든 프로세스의 상세 정보 확인 |
| | `top` / `htop` | 실시간 CPU·메모리 사용량 모니터링 |
| | `kill -9 PID` | 특정 PID 프로세스 강제 종료 |
| | `df -h` / `free -h` | 디스크 남은 용량 확인 / 메모리 사용량 확인 |
| **네트워크 · 서비스** | `ss -tulnp` / `netstat -tulnp` | 현재 열려 있는 포트와 사용 중인 프로세스 확인 |
| | `curl` | 터미널에서 HTTP 요청·응답 테스트 |
| | `systemctl [start\|stop\|restart\|status] 서비스명` | 백그라운드 서비스 제어 및 상태 확인 |

### 3. 리눅스 표준 디렉터리 구조

* `/` : 최상위 루트 디렉터리
* `/etc` : **시스템 및 프로그램 설정 파일**
* `/var` : **로그(`/var/log`) 등 크기가 변하는 가변 데이터**
* `/home` : 일반 사용자 홈 디렉터리
* `/root` : 최고 관리자(`root`) 홈 디렉터리
* `/tmp` : 임시 파일 저장 공간
* `/bin` : 기본 실행 명령어 모음

### 4. 프로세스(Process) vs 스레드(Thread)

* **프로세스 (Process)**: OS로부터 독립된 메모리 공간(`Code`, `Data`, `Heap`, `Stack`)을 할당받아 실행되는 프로그램 단위입니다.
* **스레드 (Thread)**: 하나의 프로세스 안에서 실행되는 작은 작업 흐름 단위입니다. **`Stack` 영역만 독립적으로 쓰고 `Code`, `Data`, `Heap` 메모리는 공유**하므로 생성·전환 속도가 빠르지만, 공유 자원 접근 시 동기화(Lock) 이슈가 발생할 수 있습니다.

---

## Chapter 3. DB · SQL 기초

### 1. SQL 문법 분류

| 분류 | 대표 명령어 | 특징 |
| :--- | :--- | :--- |
| **DDL (데이터 정의어)** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | 테이블·객체 구조 정의 (자동 커밋, **롤백 불가**) |
| **DML (데이터 조작어)** | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | 데이터 조회·추가·수정·삭제 (**롤백 가능**) |
| **DCL (데이터 제어어)** | `GRANT`, `REVOKE` | 사용자 권한 부여 및 회수 |
| **TCL (트랜잭션 제어어)** | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | 트랜잭션 확정 및 취소 |

```sql
-- DDL (구조 정의 · 롤백 불가)
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));
TRUNCATE TABLE users;
DROP TABLE users;

-- DML (데이터 조작 · 롤백 가능)
INSERT INTO users (id, name) VALUES (1, '홍길동');
UPDATE users SET name = '김철수' WHERE id = 1;
DELETE FROM users WHERE id = 1;

-- DCL (권한 제어)
GRANT SELECT, INSERT ON users TO dev_user;
REVOKE INSERT ON users FROM dev_user;

-- TCL (트랜잭션 제어)
COMMIT;    -- 변경사항 영구 확정
ROLLBACK;  -- 마지막 COMMIT 시점으로 복구
```

### 2. SQL 실행 순서 & `WHERE` vs `HAVING`

SQL은 작성 순서와 실제 엔진의 실행 순서가 다릅니다.

> **실행 순서**: `FROM` → `WHERE` → `GROUP BY` → **`HAVING`** → `SELECT` → `ORDER BY`

* `WHERE`: 그룹화 전에 개별 행을 필터링 (집계 함수 사용 불가)
* `HAVING`: `GROUP BY`로 그룹화한 뒤 집계 결과(`COUNT`, `SUM`, `AVG` 등)에 조건 부여

```sql
-- 부서별로 재직 중인(ACTIVE) 직원만 모아, 인원이 5명 이상인 부서의 평균 급여를 높은 순으로 조회
SELECT dept_id, COUNT(*) AS emp_cnt, AVG(salary) AS avg_sal
  FROM employees
 WHERE status = 'ACTIVE'       -- 1. 개별 행 먼저 필터링
 GROUP BY dept_id              -- 2. 부서별 그룹화
HAVING COUNT(*) >= 5           -- 3. 집계 결과 필터링
 ORDER BY avg_sal DESC;        -- 4. 최종 정렬
```

### 3. `INNER JOIN` vs `LEFT OUTER JOIN`

```sql
-- INNER JOIN: 양쪽 테이블에 dept_id가 모두 일치하는 직원만 출력
SELECT e.name, d.dept_name
  FROM employees e
 INNER JOIN departments d ON e.dept_id = d.dept_id;

-- LEFT OUTER JOIN: 부서가 배정 안 된(NULL) 직원도 왼쪽(employees) 기준으로 전부 출력
SELECT e.name, d.dept_name
  FROM employees e
  LEFT OUTER JOIN departments d ON e.dept_id = d.dept_id;
```

### 4. `DELETE` vs `TRUNCATE` vs `DROP`

| 구분 | 분류 | WHERE 조건 | 롤백 여부 | 테이블 구조 | 속도 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`DELETE`** | DML | O (행 단위 삭제) | **가능** | 유지 | 느림 |
| **`TRUNCATE`** | DDL | X (전체 초기화) | **불가** | 유지 | 빠름 |
| **`DROP`** | DDL | X (통째로 삭제) | **불가** | **삭제** | 빠름 |

### 5. 트랜잭션 4대 성질 (ACID)

은행 계좌이체(내 계좌 -10만 원 → 상대 계좌 +10만 원)를 떠올리면 쉽게 기억할 수 있습니다.

* **A — Atomicity (원자성)**: *Atom(원자, 쪼갤 수 없는 최소 단위)*
  * 출금과 입금을 반으로 쪼갤 수 없으며, 전부 성공하거나 하나라도 실패하면 전부 취소(**All or Nothing**)되어야 합니다.
* **C — Consistency (일관성)**: *Consistent(일관된, 앞뒤가 맞는)*
  * 트랜잭션 전후로 데이터 제약조건(잔액 마이너스 불가, PK 중복 불가 등)과 무결성이 일관되게 유지되어야 합니다.
* **I — Isolation (격리성)**: *Isolate(격리하다)*
  * 동시에 실행되는 트랜잭션들이 서로 간섭해 중간 데이터가 꼬이지 않도록 벽을 쳐서 격리합니다.
* **D — Durability (지속성)**: *Durable(내구성이 강한)*
  * 성공적으로 `COMMIT`된 결과는 직후에 시스템 장애나 정전이 발생해도 영구적으로 반영·유지됩니다.

---

> 다음 편([#2 클라우드 · HA/DR · 프록시 · 무중단 배포 전략 총정리](/posts/cloud-architecture-ha-dr-proxy-deployment/))에서는 **클라우드 서비스 모델, VM vs 컨테이너, 고가용성(HA)과 재해복구(DR), 프록시 vs 포트포워딩, 무중단 배포 전략 4종**을 이어서 정리합니다.
