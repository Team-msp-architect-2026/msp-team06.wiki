# CI/CD 파이프라인

HomeLens AI · 인프라 위키 · 최종 수정: 2026-06-09

---

## 1. 개요

HomeLens AI는 **GitHub Actions** 기반의 CI/CD 파이프라인을 운영합니다.  
백엔드 배포와 데이터 파이프라인 배포를 분리된 워크플로우로 관리하며, **GitOps 패턴(ArgoCD)** 을 통해 쿠버네티스 배포를 자동화합니다.

| 워크플로우 | 파일 | 트리거 | 대상 |
|---|---|---|---|
| 백엔드 배포 | `deploy-backend.yml` | `dev` 브랜치 push (`backend/**`) | FastAPI + Celery Worker |
| 데이터 파이프라인 배포 | `data-pipeline.yml` | `dev` 브랜치 push (`data-pipeline/**`) | Lambda 함수 9개 |
| EIP 정리 | `cleanup-eip.yml` | 수동 (`workflow_dispatch`) | 미사용 EIP 해제 (1회성) |

---

## 2. 백엔드 배포 파이프라인 (`deploy-backend.yml`)

### 전체 흐름

```
개발자 push → dev 브랜치 (backend/** 변경)
  │
  ├─ [1] 코드 체크아웃
  │
  ├─ [2] AWS 인증 (정적 키: AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY)
  │
  ├─ [3] Amazon ECR 로그인
  │
  ├─ [4] Docker 이미지 빌드 & 푸시
  │     ├─ homelens-fastapi:{git_sha}
  │     └─ homelens-celeryworker:{git_sha}
  │
  ├─ [5] GitOps — k8s 매니페스트 이미지 태그 업데이트
  │     ├─ infra/k8s/fastapi-deployment.yaml
  │     └─ infra/k8s/celery-deployment.yaml
  │
  ├─ [6] 변경된 매니페스트 커밋 & push (to dev)
  │     └─ 커밋 메시지: "ci: update image tags to {sha8} [skip ci]"
  │
  ├─ [7] ArgoCD 자동 Sync (polling 3분 / webhook 즉시)
  │     └─ EKS에 새 이미지 자동 배포
  │
  ├─ [8] FastAPI 롤아웃 완료 대기
  │     └─ kubectl rollout status deployment/fastapi -n homelens --timeout=300s
  │
  └─ [9] Alembic DB 마이그레이션 실행
        └─ kubectl exec → FastAPI pod에서 alembic upgrade heads
```
<img width="1000" alt="ci_cd-페이지-9" src="https://github.com/user-attachments/assets/92981075-46ee-4ea5-b48f-d122824d4fa7" />

### GitOps 상세

백엔드 배포는 **GitOps 패턴**을 사용합니다. `kubectl apply`를 직접 실행하는 대신, k8s 매니페스트의 이미지 태그를 Git에 커밋하면 **ArgoCD가 자동으로 감지하여 EKS에 적용**합니다.

```
GitHub repo (infra/k8s/*.yaml)
       │  이미지 태그 변경 커밋
       ▼
   ArgoCD
       │  polling (3분) 또는 webhook (즉시)
       ▼
Amazon EKS
       └─ fastapi Deployment 업데이트
       └─ celery Deployment 업데이트
```

**무한 루프 방지:** 매니페스트 커밋 메시지에 `[skip ci]` 태그를 포함시켜 Actions가 재실행되지 않도록 합니다.

### ECR 저장소

| 저장소 | 이미지 | 태그 형식 |
|---|---|---|
| `homelens-fastapi` | FastAPI 백엔드 서버 | `{git_sha}` |
| `homelens-celeryworker` | Celery AI 리포트 워커 | `{git_sha}` |

- ECR 레지스트리: `611058323802.dkr.ecr.eu-west-3.amazonaws.com`

### DB 마이그레이션

배포 완료 후 FastAPI Pod에 접속하여 Alembic 마이그레이션을 자동 실행합니다.

```bash
# Secrets Manager에서 RDS 접속 정보 자동 조회
# kubectl exec → FastAPI pod 내부 실행
alembic upgrade heads
```

> ⚠️ 마이그레이션은 FastAPI rollout 완료 후 실행됩니다 (`kubectl rollout status` 대기).

---

## 3. 데이터 파이프라인 배포 (`data-pipeline.yml`)

### 전체 흐름

```
개발자 push → dev 브랜치 (data-pipeline/** 변경)
  │
  ├─ [1] 코드 체크아웃
  │
  ├─ [2] AWS 인증 (OIDC)
  │     └─ role-to-assume: homelens-github-actions-deploy-role
  │
  └─ [3] Lambda 함수 전체 자동 배포
        └─ data-pipeline/lambdas/ 하위 디렉터리 순회
             ├─ handler.py 복사
             ├─ 의존성 설치 (psycopg2-binary, redis)
             ├─ ZIP 패키징
             └─ aws lambda update-function-code
```

### Lambda 배포 규칙

| 항목 | 내용 |
|---|---|
| 배포 단위 | 디렉터리 단위 자동 순회 (전체 9개 함수 일괄 배포) |
| 함수명 규칙 | `homelens-dev-{lambda_dir_name}` (언더스코어 → 하이픈 변환) |
| 패키징 | handler.py + psycopg2-binary + redis → ZIP |
| 존재하지 않는 함수 | 오류 없이 건너뜀 (`|| echo "⚠️ 건너뜀"`) |

### AWS 인증 방식 비교

| 워크플로우 | 인증 방식 | 비고 |
|---|---|---|
| `deploy-backend.yml` | 정적 키 (AWS_ACCESS_KEY_ID) | GitHub Secrets 저장 |
| `data-pipeline.yml` | OIDC (role-to-assume) | 키 없이 IAM Role 직접 assume |

> 💡 **OIDC가 더 안전합니다.** 장기 자격증명(정적 키) 대신 단기 토큰을 발급받아 사용합니다. 백엔드 워크플로우도 추후 OIDC로 전환을 권장합니다.

---

## 4. ArgoCD 배포 구조

ArgoCD는 EKS 클러스터 내에서 실행되며, GitHub 저장소의 `infra/k8s/` 디렉터리를 지속적으로 감시합니다.

```
GitHub repo
  └─ infra/k8s/
       ├─ fastapi-deployment.yaml    ← 이미지 태그 자동 업데이트
       └─ celery-deployment.yaml    ← 이미지 태그 자동 업데이트

ArgoCD
  ├─ polling 주기: 3분 (기본값)
  ├─ webhook 설정 시: push 즉시 반영
  └─ sync 완료 → EKS Deployment 업데이트
```

**ArgoCD sync 시점:**

| 설정 | 반영 시간 |
|---|---|
| 기본 polling | 매니페스트 커밋 후 최대 3분 |
| GitHub webhook 연동 | 커밋 즉시 (초 단위) |

---

## 5. GitHub Secrets 목록

| Secret | 사용 워크플로우 | 용도 |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | deploy-backend | ECR push, EKS kubeconfig |
| `AWS_SECRET_ACCESS_KEY` | deploy-backend | ECR push, EKS kubeconfig |
| `REGION` | deploy-backend | AWS 리전 (`eu-west-3`) |
| `GH_PAT` | deploy-backend | 매니페스트 커밋 push 권한 |

> OIDC를 사용하는 `data-pipeline.yml`은 정적 키가 필요 없습니다.  
> IAM Role ARN: `arn:aws:iam::611058323802:role/homelens-github-actions-deploy-role`

---

## 6. 트리거 조건 요약

```
backend/** 또는 deploy-backend.yml 변경
  → deploy-backend.yml 실행
  → FastAPI + Celery Worker 이미지 빌드 & EKS 배포

data-pipeline/** 또는 data-pipeline.yml 변경
  → data-pipeline.yml 실행
  → Lambda 9개 함수 업데이트

그 외 변경 (infra/, docs/ 등)
  → CI/CD 미실행 (수동 배포 필요)
```

---

## 7. 배포 흐름 전체 다이어그램

```
┌─────────────────────────────────────────────────────────────┐
│                     GitHub Repository                        │
│                                                             │
│  push to dev                                                │
│    ├─ backend/**   →  deploy-backend.yml                    │
│    └─ data-pipeline/**  →  data-pipeline.yml               │
└──────────────┬──────────────────────────┬───────────────────┘
               │                          │
               ▼                          ▼
┌──────────────────────┐    ┌─────────────────────────────────┐
│  deploy-backend.yml  │    │  data-pipeline.yml              │
│                      │    │                                 │
│  Docker Build        │    │  Lambda ZIP 패키징              │
│       ↓              │    │       ↓                         │
│  ECR Push            │    │  aws lambda update-function-code│
│  (FastAPI + Celery)  │    │  (9개 함수 일괄)                │
│       ↓              │    └─────────────────────────────────┘
│  k8s manifest 커밋   │
│       ↓              │
│  ArgoCD Auto Sync    │
│       ↓              │
│  EKS 배포 완료       │
│       ↓              │
│  Alembic Migration   │
└──────────────────────┘
```

---

## 8. 주요 제약 및 참고사항

- **단일 환경 (dev)**: 현재 `dev` 브랜치만 자동 배포됩니다. `prod` 환경은 수동 또는 별도 워크플로우가 필요합니다.
- **Helm 미사용**: 현재 raw k8s 매니페스트(`infra/k8s/*.yaml`) 방식으로 운영됩니다.
- **마이그레이션 실패 시**: ArgoCD는 이미 새 이미지를 배포한 상태이므로 수동으로 rollback이 필요합니다.
- **Lambda 전체 배포**: 변경된 함수만 골라서 배포하는 기능은 없으며, `data-pipeline/**` 변경 시 9개 전체가 재배포됩니다.
