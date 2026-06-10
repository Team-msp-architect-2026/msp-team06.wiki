# AWS VPC 네트워크

HomeLens AI · 인프라 위키 · 최종 수정: 2026-06-10

---

## 1. 개요

| 항목 | 값 |
|---|---|
| **리전** | eu-west-3 (Paris) |
| **VPC CIDR** | 10.0.0.0/16 |
| **가용 영역** | eu-west-3a, eu-west-3c (2개) |
| **서브넷 계층** | Public / Private / DB (3계층) |
| **관리 방식** | Terraform IaC (`modules/networking`) |

---

## 2. 네트워크 토폴로지

```
VPC (10.0.0.0/16)
│
├── 🌐 Public Subnet (eu-west-3a)  10.0.10.0/24   ── ALB, NAT GW
├── 🌐 Public Subnet (eu-west-3c)  10.0.110.0/24  ── ALB, NAT GW
│
├── 🔒 Private Subnet (eu-west-3a) 10.0.20.0/24   ── EKS 노드
├── 🔒 Private Subnet (eu-west-3c) 10.0.120.0/24  ── EKS 노드
│
├── 🗄️  DB Subnet (eu-west-3a)     10.0.30.0/24   ── RDS, ElastiCache
└── 🗄️  DB Subnet (eu-west-3c)     10.0.130.0/24  ── RDS, ElastiCache
```

---

## 3. 서브넷 상세

| 계층 | AZ | CIDR | 용도 |
|---|---|---|---|
| Public | eu-west-3a | 10.0.10.0/24 | ALB, NAT Gateway |
| Public | eu-west-3c | 10.0.110.0/24 | ALB, NAT Gateway |
| Private | eu-west-3a | 10.0.20.0/24 | EKS 노드 (FastAPI, Celery) |
| Private | eu-west-3c | 10.0.120.0/24 | EKS 노드 (FastAPI, Celery) |
| DB | eu-west-3a | 10.0.30.0/24 | RDS PostgreSQL, ElastiCache Redis |
| DB | eu-west-3c | 10.0.130.0/24 | RDS PostgreSQL, ElastiCache Redis |

---

## 4. 인터넷 연결

### Internet Gateway
Public 서브넷에서 인터넷으로 직접 통신합니다. ALB가 외부 트래픽을 수신합니다.

### NAT Gateway
Private 서브넷의 EKS 노드가 인터넷으로 아웃바운드 통신할 때 사용합니다. 가용성을 위해 각 AZ에 1개씩 총 2개를 운용합니다.

```
Private Subnet (eu-west-3a) → NAT GW (eu-west-3a) → Internet
Private Subnet (eu-west-3c) → NAT GW (eu-west-3c) → Internet
```

---

## 5. VPC Endpoint

외부 인터넷을 거치지 않고 AWS 서비스를 내부망에서 직접 호출합니다. 비용 절감 및 보안 강화 효과가 있습니다.

### Gateway Endpoint

| 서비스 | 타입 | 용도 |
|---|---|---|
| S3 | Gateway | Lambda · EKS → S3 원본 데이터 접근 |

### Interface Endpoint (dev/staging/prod 공통)

| 서비스 | 용도 |
|---|---|
| ECR API / ECR DKR | EKS 노드 → ECR 이미지 Pull |
| SQS | Lambda / FastAPI → SQS 큐 접근 |
| Secrets Manager | FastAPI · Lambda → API 키, DB 접속 정보 조회 |
| STS | IRSA 토큰 발급 |
| CloudWatch Logs | 애플리케이션 로그 수집 |
| Bedrock Runtime | FastAPI · Lambda → Claude AI 모델 호출 |

### Interface Endpoint (prod 추가)

| 서비스 | 용도 |
|---|---|
| EKS / EC2 / ELB | 클러스터 내부 API 호출 |
| CloudWatch Monitoring | 메트릭 수집 |
| X-Ray | 분산 추적 |
| Step Functions / EventBridge | 데이터 파이프라인 트리거 |

---

## 6. 보안 그룹

| 보안 그룹 | 인바운드 | 아웃바운드 | 적용 대상 |
|---|---|---|---|
| ALB SG | 80 (HTTP), 443 (HTTPS) from 0.0.0.0/0 | 8080 → EKS | Application Load Balancer |
| EKS Node SG | Self (노드 간 통신) | All | EKS 워커 노드 |
| RDS SG | 5432 from EKS Cluster SG | — | RDS PostgreSQL |
| Redis SG | 6379 from EKS Cluster SG | — | ElastiCache Redis |
| VPC Endpoint SG | 443 from Private CIDR | All | Interface VPC Endpoints |

> **Note**: RDS · Redis는 EKS Cluster SG 소스만 허용합니다. EKS 노드에서만 접근 가능합니다.

---

## 7. 라우팅 구조

```
[Internet]
    │
    ▼
[Internet Gateway]
    │
    ▼
[Public Subnet] ──── ALB (인터넷 트래픽 수신)
    │                  │
    │ NAT GW           │ :8080
    ▼                  ▼
[Private Subnet] ─── EKS 노드 (FastAPI, Celery)
    │                  │
    │                  │ :5432 / :6379
    ▼                  ▼
[DB Subnet] ──────── RDS PostgreSQL / ElastiCache Redis
```
