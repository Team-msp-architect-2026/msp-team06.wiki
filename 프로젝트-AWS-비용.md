# AWS 인프라 비용 (HomeLens)

> 기준: 2026년 6월 | 리전: EU (Paris, eu-west-3) | AWS 요금 계산기 기준 (세금 미포함)  
> 계산기 URL: https://calculator.aws/#/estimate?id=33a0939f5420b0719d6fe8b0f38a5c5adb3b4690

## 월간 비용 요약

| 서비스 | 스펙 | 월 비용 |
|---|---|---|
| Amazon EC2 | t3.medium × 3, Linux, 3yr No Upfront | $60.44 |
| Amazon RDS for PostgreSQL | db.t4g.small, 100GB SSD, Single-AZ | $89.95 |
| Amazon EKS | 클러스터 1개 | $73.00 |
| Elastic Load Balancing | ALB × 2 | $69.29 |
| Amazon VPC (NAT Gateway) | NAT Gateway × 2 | $83.00 |
| Amazon ElastiCache | Redis, cache.t4g.micro × 1 | $13.14 |
| Amazon Bedrock | Claude Sonnet 4.6 (eu cross-region) | $4.98 |
| AWS Secrets Manager | 시크릿 8개 | $3.20 |
| Amazon ECR | 2개 레포, 23.5 GB | $2.35 |
| AWS Lambda / SQS / S3 | 프리티어 범위 내 | $0.00 |
| **합계** | | **$399.35 / 월** |

**연간 환산: $4,792.20 / 원화 기준 약 56만 원/월 (1,400원/USD 기준)**

---

## 서비스별 구성 상세

### Amazon EC2 — $60.44
- 인스턴스 유형: t3.medium (2vCPU / 4GiB)
- 수량: 3대
- OS: Linux
- 워크로드: Consistent (상시 가동)
- 요금 전략: Compute Savings Plan 3yr No Upfront
- 데이터 전송: 별도 없음

### Amazon RDS for PostgreSQL — $89.95
- 인스턴스 유형: db.t4g.small
- 스토리지: 100 GB gp2 SSD
- 배포 옵션: Single-AZ
- 사용률: 100% (온디맨드 상시 가동)
- 요금 모델: OnDemand

### Amazon EKS — $73.00
- 클러스터 수: 1
- 하이브리드 노드: 1 (월간)
- 클러스터 관리 요금: $0.10/hr × 730hr = $73.00

### Elastic Load Balancing — $69.29
- Application Load Balancer × 2
- LCU 기준 측정 (실측 기반)

### Amazon VPC / NAT Gateway — $83.00
- NAT Gateway: 2개 (AZ별 독립 배치, AZ 장애 대비)
- Regional NAT Gateway: 1개
- 월 근무일 기준 22일 산정

### Amazon ElastiCache — $13.14
- 엔진: Redis OSS
- 인스턴스 유형: cache.t4g.micro
- 노드: 1개
- 사용률: 100% 온디맨드

### Amazon Bedrock — $4.98
- 모델: eu.anthropic.claude-sonnet-4-6 (EU cross-region inference)
- 요청: 분당 1회, 하루 1시간 기준
- 평균 입력 토큰: 172 / 요청
- 평균 출력 토큰: 150 / 요청
- 실측 월간 토큰: 입력 ~310K, 출력 ~269K
- 요금: $3.00/1M input tokens, $15.00/1M output tokens

### AWS Secrets Manager — $3.20
- 시크릿 수: 8개
- 평균 보존 기간: 30일
- API 호출: 1회/월

### Amazon ECR — $2.35
- 레포지토리: 2개 (백엔드, 프론트)
- 저장 용량: 23.5 GB

### 무료 서비스
- **AWS Lambda**: 요청 1,080건/월 → 프리티어 범위 (100만 건/월 무료)
- **Amazon SQS**: 사용량 적음 → 프리티어 범위
- **Amazon S3**: homelens 버킷 용량 소량 → 프리티어 범위

---

## 비용 산정 가정 및 참고 사항

- EC2 비용은 3년 약정(No Upfront) 기준이며, 온디맨드 대비 약 40% 절감
- Bedrock 비용은 실제 CloudWatch 측정값 기반으로 산정 (207,498 호출/월 중 eu 모델 실측)
- NAT Gateway는 AZ별 독립 배치로 크로스-AZ 전송 비용 제거
- 세금 미포함, 데이터 전송(DT) 비용 별도 발생 가능
- S3, Lambda, SQS는 현재 사용량 기준 프리티어 초과 없음
