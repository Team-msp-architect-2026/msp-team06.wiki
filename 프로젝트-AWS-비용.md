# AWS 인프라 비용 (HomeLens)
> 기준: 2026년 6월 | 리전: EU (Paris, eu-west-3) | AWS 요금 계산기 기준 (세금 미포함)  
> 계산기 URL: https://calculator.aws/#/estimate?id=33a0939f5420b0719d6fe8b0f38a5c5adb3b4690

## 월간 비용 요약

| 서비스 | 스펙 | 월 비용 |
|---|---|---|
| Amazon EC2 (app/pipeline) | t3.medium × 2, Linux, On-Demand | $72.62 |
| Amazon EC2 (monitoring) | t3.large × 1, Linux, On-Demand | $70.77 |
| Amazon RDS for PostgreSQL | db.t3.medium, 50GB gp3, Single-AZ | $84.76 |
| Amazon EKS | 클러스터 1개 + Argo CD 4 Apps | $110.93 |
| Elastic Load Balancing | ALB × 2 | $87.69 |
| Amazon VPC (NAT Gateway) | NAT Gateway × 1 | $74.00 |
| Amazon ElastiCache | Redis, cache.t3.small × 1 | $27.74 |
| Amazon Bedrock | Claude Sonnet (Anthropic, On-Demand) | $39.83 |
| AWS Secrets Manager | 시크릿 10개 | $4.50 |
| Amazon ECR | 2개 레포, 23.5 GB | $2.35 |
| AWS Lambda | x86, 100만 요청/월, 512MB | $18.33 |
| AWS Step Functions | Standard Workflow, 1,000회/월 | $0.18 |
| Amazon SQS | Standard Queue, 200만 요청/월 | $0.80 |
| Amazon S3 | 100GB, gp3 | $4.25 |
| Amazon CloudWatch | 지표 20개, 알람 10개, 로그 5GB | $11.27 |
| **합계** | | **$610.02 / 월** |

**연간 환산: $7,320.24 / 원화 기준 약 85만 원/월 (1,400원/USD 기준)**

---

## 서비스별 구성 상세

### Amazon EC2 — $143.39
- app/pipeline 노드: t3.medium (2vCPU / 4GiB) × 2대
- monitoring 노드: t3.large (2vCPU / 8GiB) × 1대
- OS: Linux, 온디맨드 기준
- EKS 워커 노드로 운영

### Amazon RDS for PostgreSQL — $84.76
- 인스턴스 유형: db.t3.medium
- 스토리지: 50 GB gp3 SSD
- 배포 옵션: Single-AZ
- 사용률: 100% 온디맨드

### Amazon EKS — $110.93
- 클러스터 수: 1
- 클러스터 관리 요금: $0.10/hr × 730hr = $73.00
- Argo CD 기능: 1개, 앱 4개 = $37.93
  - Argo CD 기능 요금: $0.043299/hr × 730hr = $31.61
  - Argo CD 앱 요금: 4apps × $0.002164/hr × 730hr = $6.32

### Elastic Load Balancing — $87.69
- Application Load Balancer × 2
- LCU 기준 측정

### Amazon VPC / NAT Gateway — $74.00
- NAT Gateway: 1개
- 처리 데이터: 10 GB/월 기준

### Amazon ElastiCache — $27.74
- 엔진: Redis OSS 7.1
- 인스턴스 유형: cache.t3.small
- 노드: 1개, 사용률: 100% 온디맨드

### Amazon Bedrock — $39.83
- 모델: Anthropic Claude Sonnet (On-Demand)
- 추론 경로: 글로벌
- 분당 1회 요청 기준

### AWS Secrets Manager — $4.50
- 시크릿 수: 10개
- 평균 보존 기간: 30일
- API 호출: 100,000회/월

### Amazon ECR — $2.35
- 레포지토리: 2개 (백엔드, 프론트)
- 저장 용량: 23.5 GB

### AWS Lambda — $18.33
- 아키텍처: x86
- 월 요청 수: 100만 건
- 메모리: 512MB, 실행시간: 3,000ms

### AWS Step Functions — $0.18
- 타입: Standard Workflow
- 월 실행: 1,000회, 스텝당 10회 전환

### Amazon SQS — $0.80
- 타입: Standard Queue
- 월 요청: 200만 건

### Amazon S3 — $4.25
- 스토리지: 100 GB (S3 Standard)
- PUT 요청: 100,000건/월
- GET 요청: 1,000,000건/월

### Amazon CloudWatch — $11.27
- 커스텀 지표: 20개
- 알람: 10개
- 로그 수집/저장: 5 GB/월
- 대시보드: 2개

---

## 비용 산정 가정 및 참고 사항
- EC2는 온디맨드 기준 (3년 약정 시 약 40% 절감 가능)
- Bedrock은 온디맨드 Standard 기준
- NAT Gateway는 단일 AZ 배치 기준
- 세금 미포함, 데이터 전송(DT) 비용 별도 발생 가능
- S3, SQS, Step Functions은 현재 사용량 기준 프리티어 일부 적용