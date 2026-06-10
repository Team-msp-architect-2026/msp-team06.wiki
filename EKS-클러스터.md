# EKS 클러스터

HomeLens AI · 인프라 위키 · 최종 수정: 2026-06-10

---

## 1. 클러스터 기본 정보

| 항목 | 값 |
|---|---|
| **클러스터명** | homelens-dev-eks |
| **K8s 버전** | 1.35 |
| **리전** | eu-west-3 (Paris) |
| **네임스페이스** | homelens |
| **배포 방식** | ArgoCD GitOps (`infra/k8s/`) |
| **관리 도구** | Terraform (`modules/eks`) + Helm |

---

## 2. 노드 그룹 구성

EKS는 역할에 따라 노드 그룹을 분리하여 운용합니다.

### api 노드 그룹 (FastAPI + 시스템 컴포넌트)

| 항목 | dev | 비고 |
|---|---|---|
| 인스턴스 타입 | t3.medium | vCPU 2, Memory 4GB |
| 최소 노드 수 | 1 | |
| 기본 노드 수 | 2 | |
| 최대 노드 수 | 3 | HPA 기준 확장 |
| 서브넷 | Private (eu-west-3a/c) | |

### worker 노드 그룹 (Celery Worker)

| 항목 | dev | 비고 |
|---|---|---|
| 인스턴스 타입 | t3.medium | |
| 최소 노드 수 | **0** | 유휴 시 완전 축소 |
| 기본 노드 수 | 1 | |
| 최대 노드 수 | 2 | KEDA 기준 확장 |
| Taint | `dedicated=worker:NoSchedule` | Celery Pod만 스케줄링 |
| Label | `role=worker` | |

> **Worker 노드 격리**: Taint를 설정하여 FastAPI 등 다른 파드가 Worker 노드에 배치되지 않도록 합니다.

---

## 3. 클러스터 토폴로지

```
EKS Cluster (homelens-dev-eks)
│
├── api Node Group (t3.medium × 1~3)
│    ├── fastapi Pod (FastAPI 백엔드)
│    ├── argocd Pod (GitOps 컨트롤러)
│    ├── aws-load-balancer-controller Pod
│    └── keda Pod (오토스케일러)
│
└── worker Node Group (t3.medium × 0~2)
     └── celery-worker Pod (AI 리포트 비동기 생성)
          └── Taint: dedicated=worker (Celery만 허용)
```

---

## 4. IRSA (IAM Roles for Service Accounts)

EKS 파드가 AWS 서비스(S3, Bedrock, SQS 등)에 접근할 때 **IAM 키 없이** IAM Role을 사용합니다.

```
EKS Pod
  └─ ServiceAccount (homelens-fastapi-sa)
       └─ IRSA Annotation: eks.amazonaws.com/role-arn
            └─ IAM Role ─── S3, Bedrock, SQS 접근 권한
```

**OIDC 연동 구조**:
1. EKS 클러스터의 OIDC Issuer URL로 IAM OIDC Provider 생성
2. IAM Role의 Trust Policy에 ServiceAccount를 조건으로 설정
3. 파드 내부에서 자동으로 임시 토큰 발급 → AWS API 호출

---

## 5. 오토스케일링

### HPA (Horizontal Pod Autoscaler) — FastAPI

CPU 사용률 기준으로 FastAPI 파드 수를 자동 조정합니다.

### KEDA — Celery Worker

SQS `report-generation` 큐의 메시지 수를 기준으로 Celery Worker 파드를 확장합니다.

```
SQS 큐 메시지 수 증가
    │
    ▼
KEDA ScaledObject 감지
    │
    ▼
worker 노드 그룹 확장 (min 0 → max 2)
    │
    ▼
Celery Worker Pod 추가 스케줄링
```

---

## 6. ArgoCD GitOps 배포

ArgoCD는 `infra/k8s/` 디렉터리를 지속적으로 감시하여 변경 사항을 EKS에 자동 반영합니다.

| 항목 | 값 |
|---|---|
| 감시 레포 | `github.com/Team-msp-architect-2026/msp-team06` |
| 브랜치 | `dev` |
| 매니페스트 경로 | `infra/k8s/` |
| Sync 주기 | 3분 polling (webhook 설정 시 즉시) |

---

## 7. 주요 K8s 리소스

| 리소스 | 설명 |
|---|---|
| `Ingress` (homelens-ingress) | ALB 연동, HTTPS 리다이렉트, 호스트: api-dev.ourhomelens.com |
| `Service` (fastapi) | ClusterIP, port 80 → 8080 |
| `ServiceAccount` (homelens-fastapi-sa) | IRSA 어노테이션 포함 |
| `ConfigMap` | 환경 변수 (비민감 설정) |
| `Deployment` (fastapi) | 이미지 태그 ArgoCD 자동 갱신 |
| `Deployment` (celery-worker) | worker 노드 Toleration 설정 |

---

## 8. 클러스터 로그

EKS Control Plane 로그를 CloudWatch Logs로 수집합니다.

| 로그 타입 | 내용 |
|---|---|
| api | Kubernetes API 서버 요청 로그 |
| audit | 보안 감사 로그 |
| authenticator | IAM 인증 로그 |
