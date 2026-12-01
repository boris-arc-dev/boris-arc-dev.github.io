---
title: "[IT 인프라 심화 #3] 쿠버네티스 · 사이드카 · 관측성(Observability) 아키텍처"
description: "쿠버네티스 Pod/Node/Ingress/ConfigMap 핵심 리소스, 사이드카(Sidecar) 패턴, 그리고 로그·메트릭·트레이스를 OpenTelemetry(OTel)로 통합하는 관측성 아키텍처를 정리했습니다."
date: 2026-12-02 00:22:00 +0900
categories: [Infrastructure, Kubernetes]
tags: [kubernetes, sidecar, observability, prometheus, grafana, opensearch, opentelemetry, ai]
mermaid: true
visibility: public
---

## 들어가며

이전 편([#2 클라우드 배포 모델 · OCI vs AWS · 분산 스토리지 & Redis 분산 락](/posts/cloud-oci-aws-storage-redis-distributed-lock/))까지 네트워크·OS·클라우드·스토리지를 살펴봤다면, 마지막 편에서는 **쿠버네티스(Kubernetes) 핵심 리소스, 사이드카 패턴, 그리고 분산 환경의 장애를 추적하는 관측성(Observability) 3대 축**을 정리합니다.

---

## 1. 쿠버네티스(K8s) 핵심 리소스와 사이드카(Sidecar)

* **Pod (파드)**: 쿠버네티스에서 컨테이너를 배포·실행하는 **가장 작은 단위**(컨테이너를 감싸는 실행 껍데기). 같은 Pod 안의 컨테이너들은 **IP 주소와 스토리지(볼륨)를 공유**합니다.
* **기타 핵심 리소스**:
  * **Node**: Pod가 실행되는 물리/가상 서버.
  * **Ingress**: 외부 HTTP/HTTPS 요청을 내부 서비스로 라우팅하는 관문.
  * **ConfigMap**: 환경 설정값을 Key-Value로 분리 저장.
* **사이드카(Sidecar) 패턴**: Pod 안에서 메인 앱 컨테이너 옆에 보조 컨테이너를 붙여 로그 전송, 암호화, 모니터링 같은 공통 인프라 기능을 분리·전담시키는 설계 패턴입니다.

---

## 2. 관측성(Observability) 3대 축과 통합 아키텍처

사이드카가 앞단에서 수집·노출한 **로그(Logs) · 메트릭(Metrics) · 트레이스(Traces)** 데이터를 저장·시각화해 시스템 장애를 실시간으로 추적합니다.

```mermaid
flowchart LR
    subgraph POD["Kubernetes Pod (수집 · 노출 계층)"]
        APP["메인 앱 컨테이너"]
        LOG["<b>로그 사이드카</b><br/>Fluentd / Filebeat"]
        PROXY["<b>프록시 사이드카</b><br/>Envoy / Istio"]
        OTEL["<b>통합 수집기</b><br/>OTel Collector"]
        APP --> LOG
        APP <--> PROXY
    end

    subgraph STORE["저장 · 분석 계층"]
        OS["<b>OpenSearch</b><br/>(로그 검색·저장)"]
        PROM["<b>Prometheus</b><br/>(메트릭 시계열 저장)"]
        TRACE["<b>Tempo / Jaeger</b><br/>(분산 트레이스 저장)"]
    end

    subgraph VIEW["시각화 · 알람"]
        GRAF["<b>Grafana</b><br/>(통합 대시보드 · 장애 알람)"]
    end

    LOG -->|"로그 전송"| OS
    PROXY -->|"트래픽·에러율 메트릭"| PROM
    PROXY -->|"요청 경로 트레이스"| TRACE
    OTEL -.->|"3가지 데이터 표준 통합 전송"| OS & PROM & TRACE

    OS & PROM & TRACE --> GRAF
```

* **로그 (Fluentd · Filebeat → OpenSearch)**: 앱 에러·이벤트 기록을 수집해 검색·저장.
* **메트릭 (Envoy/Istio · Exporter → Prometheus)**: CPU, 메모리, 초당 요청 수, 지연 시간 등 시계열 수치 수집.
* **트레이스 (Envoy/Istio → Tempo · Jaeger)**: 분산 환경에서 요청 1건이 거치는 서버별 병목 구간 추적.
* **Grafana**: 흩어진 관측 데이터를 한 화면의 대시보드로 시각화하고 임계치 초과 시 알람 발송.
* **OTel (OpenTelemetry)**: 제각각인 로그·메트릭·트레이스 수집기를 단일 표준 규격(OTel Collector)으로 통합 수집·분배하는 오픈소스 표준.

---

## 3. 인공지능(AI) · 머신러닝(ML) · 딥러닝(DL) 포함 관계

* **포함 관계**: **AI(인공지능) ⊃ ML(머신러닝) ⊃ DL(딥러닝)**
* 인간의 지능을 모방하는 가장 넓은 영역이 **AI**, 데이터를 기반으로 스스로 패턴을 학습하는 기법이 **ML**, 그중 인간의 뇌 신경망(다층 신경망) 구조를 모방해 대규모 비정형 데이터를 학습하는 분야가 **DL**입니다.

---

## 마치며

네트워크 패킷의 5-Tuple부터 OS 커널, 클라우드 스토리지와 Redis 분산 락, 쿠버네티스 관측성(OTel)까지 하나의 흐름으로 연결해 두면, 대규모 분산 백엔드나 AI 인프라를 설계·운영할 때 문제를 계층별로 정확히 짚어낼 수 있습니다.
