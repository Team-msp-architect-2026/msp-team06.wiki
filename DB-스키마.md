<html>
<body>
<!--StartFragment--><html><head></head><body><h1>데이터 파이프라인 &amp; DB 스키마</h1>
<blockquote>
<p>HomeLens AI — 데이터 파이프라인 및 DB 스키마 설계 문서<br>
담당: 데이터 파이프라인 / 데이터 저장<br>
기준 브랜치: <code>feature/data-pipeline</code></p>
</blockquote>
<hr>
<h2>목차</h2>
<ol>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#1-db-%EC%8A%A4%ED%82%A4%EB%A7%88">DB 스키마</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#2-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%A1%B0">데이터 파이프라인 구조</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#3-lambda-%ED%95%A8%EC%88%98-%EC%83%81%EC%84%B8">Lambda 함수 상세</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#4-step-functions-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0">Step Functions 워크플로우</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#5-%EC%99%B8%EB%B6%80-api-%EC%97%B0%EB%8F%99">외부 API 연동</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#6-secrets-manager-%ED%82%A4-%EA%B2%BD%EB%A1%9C">Secrets Manager 키 경로</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#7-terraform-%EB%AA%A8%EB%93%88-%EA%B5%AC%EC%84%B1">Terraform 모듈 구성</a></li>
<li><a href="https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#8-%EB%A1%9C%EC%BB%AC-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95">로컬 개발 환경 설정</a></li>
</ol>
<hr>
<h2>1. DB 스키마</h2>
<h3>1-1. 개요</h3>
<ul>
<li><strong>DB</strong>: Amazon RDS PostgreSQL 17</li>
<li><strong>ORM</strong>: SQLAlchemy 2.x</li>
<li><strong>마이그레이션</strong>: Alembic</li>
<li><strong>확장</strong>: PostGIS 3.2 (공간 데이터 처리)</li>
<li><strong>테이블</strong>: 13개 (MVP 1순위 기준)</li>
<li><strong>인덱스</strong>: 53개</li>
</ul>
<h3>1-2. 테이블 목록</h3>

그룹 | 테이블명 | 설명
-- | -- | --
지역/위치 마스터 | regions | 행정구역 마스터 (구/동 단위)
지역/위치 마스터 | locations | 건물/아파트 단지 위치 정보
지역/위치 마스터 | places | 카카오맵 장소 검색 결과 캐시
뉴스/이슈 | news | 네이버 뉴스 API 수집 결과
뉴스/이슈 | news_keywords | 뉴스 키워드 (news 자식)
뉴스/이슈 | news_regions | 뉴스 ↔ 지역 연결 (N:M)
뉴스/이슈 | issues | 통합 이슈 타임라인
가격 분석 | price_snapshots | 지역별 가격 현황 스냅샷
가격 분석 | price_trends | 월별 가격 추이
가격 분석 | price_stats | 가격 통계 (최저/평균/최고)
지도 시각화 | map_markers | 지도 마커 캐시
AI 리포트 | reports | AI 리포트 (비동기 생성)
AI 리포트 | report_sections | AI 리포트 세부 섹션


<blockquote>
<p>각 큐에 DLQ 1개씩 쌍으로 생성 (최대 수신 횟수 초과 시 이동)</p>
</blockquote>
<hr>
<h2>8. 로컬 개발 환경 설정</h2>
<h3>8-1. 필요 도구</h3>
<ul>
<li>Python 3.12</li>
<li>PostgreSQL 14</li>
<li>VSCode</li>
</ul>
<h3>8-2. 설치 방법</h3>
<pre><code class="language-bash"># 1. 저장소 클론
git clone https://github.com/Team-msp-architect-2026/msp-team06.git
cd msp-team06

# 2. 가상환경 생성
python3.12 -m venv venv
source venv/bin/activate

# 3. 패키지 설치
pip install fastapi uvicorn sqlalchemy psycopg2-binary alembic \
            pydantic-settings geoalchemy2 redis celery boto3

# 4. PostgreSQL 설정
sudo service postgresql start
sudo -u postgres psql -c "CREATE USER homelens_app WITH PASSWORD '비밀번호';"
sudo -u postgres psql -c "CREATE DATABASE homelens_dev OWNER homelens_app;"

# 5. PostGIS 설치
sudo -u postgres psql -d homelens_dev -c "CREATE EXTENSION IF NOT EXISTS postgis;"
sudo -u postgres psql -d homelens_dev -c "CREATE EXTENSION IF NOT EXISTS postgis_topology;"

# 6. .env 파일 설정
cp .env.example .env
# .env 파일에서 DB 연결 정보 입력

# 7. 마이그레이션 실행
alembic upgrade head
</code></pre>
<h3>8-3. 마이그레이션 확인</h3>
<pre><code class="language-bash"># DB 접속
psql -U homelens_app -d homelens_dev -h localhost

# 테이블 목록 확인
\dt

# 인덱스 목록 확인
\di
</code></pre>
<hr>
<h2>관련 이슈</h2>
<ul>
<li><a href="https://github.com/Team-msp-architect-2026/msp-team06/issues/30">#30 [M4-05] 데이터 파이프라인 구축 (국토부 + 네이버 뉴스)</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># 데이터 파이프라인 & DB 스키마

> HomeLens AI — 데이터 파이프라인 및 DB 스키마 설계 문서  
> 담당: 데이터 파이프라인 / 데이터 저장  
> 기준 브랜치: `feature/data-pipeline`

---

## 목차

1. [[DB 스키마](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#1-db-%EC%8A%A4%ED%82%A4%EB%A7%88)](#1-db-스키마)
2. [[데이터 파이프라인 구조](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#2-%EB%8D%B0%EC%9D%B4%ED%84%B0-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%A1%B0)](#2-데이터-파이프라인-구조)
3. [[Lambda 함수 상세](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#3-lambda-%ED%95%A8%EC%88%98-%EC%83%81%EC%84%B8)](#3-lambda-함수-상세)
4. [[Step Functions 워크플로우](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#4-step-functions-%EC%9B%8C%ED%81%AC%ED%94%8C%EB%A1%9C%EC%9A%B0)](#4-step-functions-워크플로우)
5. [[외부 API 연동](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#5-%EC%99%B8%EB%B6%80-api-%EC%97%B0%EB%8F%99)](#5-외부-api-연동)
6. [[Secrets Manager 키 경로](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#6-secrets-manager-%ED%82%A4-%EA%B2%BD%EB%A1%9C)](#6-secrets-manager-키-경로)
7. [[Terraform 모듈 구성](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#7-terraform-%EB%AA%A8%EB%93%88-%EA%B5%AC%EC%84%B1)](#7-terraform-모듈-구성)
8. [[로컬 개발 환경 설정](https://claude.ai/chat/5aa169d4-2987-4607-a757-1f6b268f32db#8-%EB%A1%9C%EC%BB%AC-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%A4%EC%A0%95)](#8-로컬-개발-환경-설정)

---

## 1. DB 스키마

### 1-1. 개요

- **DB**: Amazon RDS PostgreSQL 17
- **ORM**: SQLAlchemy 2.x
- **마이그레이션**: Alembic
- **확장**: PostGIS 3.2 (공간 데이터 처리)
- **테이블**: 13개 (MVP 1순위 기준)
- **인덱스**: 53개

### 1-2. 테이블 목록

| 그룹 | 테이블명 | 설명 |
|------|---------|------|
| 지역/위치 마스터 | `regions` | 행정구역 마스터 (구/동 단위) |
| 지역/위치 마스터 | `locations` | 건물/아파트 단지 위치 정보 |
| 지역/위치 마스터 | `places` | 카카오맵 장소 검색 결과 캐시 |
| 뉴스/이슈 | `news` | 네이버 뉴스 API 수집 결과 |
| 뉴스/이슈 | `news_keywords` | 뉴스 키워드 (news 자식) |
| 뉴스/이슈 | `news_regions` | 뉴스 ↔ 지역 연결 (N:M) |
| 뉴스/이슈 | `issues` | 통합 이슈 타임라인 |
| 가격 분석 | `price_snapshots` | 지역별 가격 현황 스냅샷 |
| 가격 분석 | `price_trends` | 월별 가격 추이 |
| 가격 분석 | `price_stats` | 가격 통계 (최저/평균/최고) |
| 지도 시각화 | `map_markers` | 지도 마커 캐시 |
| AI 리포트 | `reports` | AI 리포트 (비동기 생성) |
| AI 리포트 | `report_sections` | AI 리포트 세부 섹션 |

### 1-3. 테이블 상세

#### regions (행정구역 마스터)
```sql
id              VARCHAR(50)   PK   -- 서비스 내부 지역 ID (REGION_11680_DONG_001)
name            VARCHAR(100)       -- 지역명 (예: 성수동)
full_address    VARCHAR(300)       -- 전체 주소
legal_dong_code VARCHAR(20)        -- 법정동 코드 (국토부 API 연동용)
lat             DECIMAL(10,7)      -- 중심 위도 (WGS84)
lng             DECIMAL(10,7)      -- 중심 경도 (WGS84)
property_type   VARCHAR(20)        -- apartment | commercial | area | landmark
source_type     VARCHAR(20)        -- region | address | building | complex
created_at      TIMESTAMP
updated_at      TIMESTAMP
```

#### news (부동산 뉴스)
```sql
id           VARCHAR(50)   PK
title        VARCHAR(500)       -- 뉴스 제목
summary      TEXT               -- AI 요약문 (1~2줄)
source       VARCHAR(100)       -- 출처 언론사명
url          VARCHAR(1000)      -- 원문 링크
category     VARCHAR(20)        -- policy | market | development | law
published_at TIMESTAMP
created_at   TIMESTAMP
```

#### price_snapshots (가격 현황 스냅샷)
```sql
id                   BIGINT   PK   AUTO_INCREMENT
region_id            VARCHAR(50)   FK → regions.id
avg_sale_price       BIGINT        -- 평균 매매가 (원)
avg_jeonse_price     BIGINT        -- 평균 전세가 (원)
avg_monthly_rent     BIGINT        -- 평균 월세 (원)
avg_monthly_deposit  BIGINT        -- 평균 월세 보증금 (원)
jeonse_ratio         DECIMAL(5,2)  -- 전세가율 (%)
recent_trade_count   INT           -- 최근 1개월 거래 건수
price_stability_grade VARCHAR(10)  -- stable | normal | volatile
price_level          VARCHAR(15)   -- low | below_avg | avg | above_avg | high
data_base_date       DATE          -- 실거래가 기준일 (캐시 무효화 기준)
created_at           TIMESTAMP
-- UNIQUE: (region_id, data_base_date)
```

#### reports (AI 리포트)
```sql
id             VARCHAR(50)   PK
region_id      VARCHAR(50)   FK → regions.id
status         VARCHAR(15)       -- pending | processing | completed | failed
progress_pct   INT               -- 진행률 (0~100)
summary        TEXT              -- 핵심 요약 (2~3줄)
disclaimer     TEXT              -- 면책 문구 (필수)
fail_reason    TEXT
data_base_date DATE
cached_at      TIMESTAMP
completed_at   TIMESTAMP
generated_at   TIMESTAMP
created_at     TIMESTAMP
```

### 1-4. 인덱스 전략

성능 목표 달성을 위한 인덱스 설계:

| 목표 | 인덱스 대상 |
|------|-----------|
| 검색 자동완성 500ms | `regions.name`, `regions.full_address` |
| 가격 데이터 2s | `price_snapshots.(region_id, data_base_date)` |
| AI 리포트 Polling | `reports.(region_id, data_base_date)`, `reports.status` |
| 뉴스 목록 조회 | `news.published_at`, `news.category` |
| 이슈 분석 | `issues.region_id`, `issues.published_at` |

### 1-5. Alembic 마이그레이션

```bash
# 마이그레이션 파일 생성
alembic revision --autogenerate -m "설명"

# 마이그레이션 적용
alembic upgrade head

# 롤백
alembic downgrade -1
```

마이그레이션 순서:
1. `create_initial_tables` — 테이블 13개 생성
2. `add_indexes` — 인덱스 53개 추가
3. `seed_seoul_regions` — 서울 지역 초기 데이터 (API 수집 후 대체)

---

## 2. 데이터 파이프라인 구조

### 2-1. 전체 흐름

```
EventBridge (스케줄러)
├── 뉴스 파이프라인: 매일 02:00 KST (UTC 17:00)
└── 가격 파이프라인: 매월 1일 01:00 KST (UTC 16:00)
            ↓
    Step Functions 실행
            ↓
┌─────────────────────────────────────────┐
│           뉴스 파이프라인               │
│                                         │
│  news_collector                         │
│       ↓ (S3 저장 + SQS 전송)           │
│  summarize_news (Bedrock AI 요약)       │
│       ↓                                 │
│  news_summarizer_trigger                │
│       ↓                                 │
│  pipeline_step (news DB 저장)           │
│       ↓                                 │
│  pipeline_step (issues 자동 생성)       │
└─────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────┐
│           가격 파이프라인               │
│                                         │
│  molit_price_ingest (국토부 API 수집)   │
│       ↓ (S3 저장)                       │
│  region_normalizer (법정동 코드 정규화) │
│       ↓                                 │
│  normalize_price_data (DB 저장)         │
│       ↓                                 │
│  detect_data_update (Redis 캐시 무효화) │
└─────────────────────────────────────────┘
            ↓
    RDS PostgreSQL + Redis
```

### 2-2. 데이터 저장 흐름

```
외부 API 호출
    ↓
S3 원본 저장 (raw/)
    ↓
Lambda 파싱/가공
    ↓
RDS PostgreSQL 저장
    ↓
Redis 캐시 무효화
```

---

## 3. Lambda 함수 상세

### 3-1. 함수 목록

| 함수명 | 역할 | 메모리 | 타임아웃 | VPC |
|--------|------|--------|---------|-----|
| `news-collector` | 네이버 뉴스 수집 | 512MB | 180s | 밖 |
| `news-summarizer-trigger` | 뉴스 요약 요청 분배 | 1024MB | 180s | 밖 |
| `summarize-news` | Bedrock AI 요약 생성 | 1024MB | 180s | 밖 |
| `molit-price-ingest` | 국토부 실거래가 수집 | 1024MB | 900s | 밖 |
| `region-normalizer` | 법정동 코드 정규화 | 512MB | 180s | 밖 |
| `normalize-price-data` | 가격 데이터 파싱/저장 | 1024MB | 300s | 밖 |
| `detect-data-update` | Redis 캐시 무효화 | 512MB | 180s | 밖 |
| `pipeline-step` | DB 저장 단위 작업 | 1024MB | 300s | 밖 |

> **모든 Lambda 함수는 VPC 밖 배치** (RDS/Redis 직접 접근 없음, SQS/S3 경유)

### 3-2. 함수별 상세 설명

#### news-collector
- 네이버 뉴스 API로 부동산 키워드 6개 검색
- 중복 URL 제거 후 S3에 원본 저장
- `news-summary-queue`로 AI 요약 요청 전송
- 수집 키워드: 서울 아파트 실거래가, 서울 부동산 시장, 아파트 전세 월세, 부동산 정책, 재개발 재건축, 서울 아파트 매매

#### summarize-news
- SQS `news-summary-queue`에서 메시지 수신
- Amazon Bedrock Claude 모델 호출
- 뉴스 1~2줄 AI 요약 생성
- `news` 테이블 `summary` 컬럼 업데이트

#### molit-price-ingest
- DB `regions` 테이블에서 법정동 코드 조회
- 국토부 매매/전세/월세 API 호출 (서울 25개 구)
- XML 응답 파싱 후 S3에 원본 저장
- `price-ingest-queue`로 DB 저장 요청 전송

#### normalize-price-data
- S3에서 원본 가격 데이터 읽기
- 평균/최저/최고가 계산
- `price_snapshots`, `price_trends`, `price_stats` 테이블 저장

#### detect-data-update
- `data_base_date` 변경 감지
- Redis 캐시 키 패턴별 무효화
  - `price:*:{region_id}:*`
  - `analysis:*:{region_id}:*`
  - `report:*:{region_id}:*`

#### pipeline-step
`step` 파라미터에 따라 분기 처리:
- `process_news`: news + news_keywords + news_regions 저장
- `process_price`: 가격 데이터 DB 저장
- `process_issues`: 뉴스 기반 issues 테이블 자동 생성

---

## 4. Step Functions 워크플로우

### 4-1. 뉴스 파이프라인 (definition_news.asl.json)

```
CollectNews
    ↓ (성공)
SummarizeNews
    ↓ (성공)
SummarizeTrigger
    ↓ (성공)
SaveNewsToDB
    ↓ (성공)
SaveIssuesToDB
    ↓ (성공)
PipelineSucceeded ✅

(오류 시 → PipelineFailed ❌)
```

### 4-2. 가격 파이프라인 (definition_price.asl.json)

```
IngestPrice
    ↓ (성공)
NormalizeRegion
    ↓ (성공)
NormalizePriceData
    ↓ (성공)
InvalidateCache
    ↓ (성공)
PipelineSucceeded ✅

(오류 시 → PipelineFailed ❌)
```

### 4-3. 재시도 정책

| 오류 유형 | 대기 시간 | 최대 재시도 | 백오프 배율 |
|----------|---------|-----------|-----------|
| Lambda.ServiceException | 30s | 3회 | 2배 |
| Lambda.TooManyRequestsException | 60s | 3회 | 2배 |
| States.ALL | - | - | PipelineFailed |

---

## 5. 외부 API 연동

| API | 제공기관 | 용도 | 담당 Lambda |
|-----|---------|------|------------|
| 아파트 매매 실거래가 API | 국토교통부 | 매매 실거래가 수집 | molit-price-ingest |
| 아파트 전월세 실거래가 API | 국토교통부 | 전세/월세 실거래가 수집 | molit-price-ingest |
| 도로명주소 API | 행정안전부 | 법정동 코드 정규화 | region-normalizer |
| 뉴스 검색 API | 네이버 | 부동산 뉴스 수집 | news-collector |
| Bedrock Claude | AWS | 뉴스 AI 요약 생성 | summarize-news |

> **모든 외부 API 키는 AWS Secrets Manager에서 관리**  
> 클라이언트에 직접 노출 금지

---

## 6. Secrets Manager 키 경로

| 경로 | 내용 | 필수 여부 |
|------|------|---------|
| `homelens/{env}/molit/real-estate-api` | 국토부 API 키 | 필수 |
| `homelens/{env}/naver/news-api` | 네이버 Client ID/Secret | 필수 |
| `homelens/{env}/rds/postgres` | DB 연결 정보 | 필수 |
| `homelens/{env}/redis/auth` | Redis 인증 토큰 | prod 필수 |
| `homelens/{env}/bedrock/config` | Bedrock 모델 ID/설정 | 필수 |

> `{env}` = dev \| staging \| prod

### API 키 저장 방법 (1회 수동)

```bash
# 국토부 API 키
aws secretsmanager put-secret-value \
  --secret-id homelens/dev/molit/real-estate-api \
  --secret-string '{"api_key":"발급받은키"}'

# 네이버 API 키
aws secretsmanager put-secret-value \
  --secret-id homelens/dev/naver/news-api \
  --secret-string '{"client_id":"ID","client_secret":"Secret"}'
```

---

## 7. Terraform 모듈 구성

### 7-1. 데이터 저장 관련 모듈

| 모듈 | 경로 | 설명 |
|------|------|------|
| RDS | `modules/rds/` | PostgreSQL 17 + PostGIS |
| ElastiCache | `modules/elasticache/` | Redis 7.1 |
| S3 | `modules/s3/` | 원본 데이터 저장 버킷 |
| Secrets | `modules/secrets/` | API 키 관리 |

### 7-2. 데이터 파이프라인 관련 모듈

| 모듈 | 경로 | 설명 |
|------|------|------|
| Lambda | `modules/lambda/` | Lambda 함수 8개 |
| Step Functions | `modules/step-functions/` | 워크플로우 정의 |
| EventBridge | `modules/eventbridge/` | 스케줄러 |
| SQS | `modules/sqs/` | 메시지 큐 4개 + DLQ |

### 7-3. SQS 큐 목록

| 큐 이름 | 용도 | Visibility Timeout |
|--------|------|-------------------|
| `report-generation-queue` | AI 리포트 생성 요청 | 180s |
| `news-summary-queue` | 뉴스 AI 요약 작업 | 120s |
| `price-ingest-queue` | 가격 데이터 수집/정규화 | 300s |
| `external-api-retry-queue` | 외부 API 실패 재시도 | 300s |

> 각 큐에 DLQ 1개씩 쌍으로 생성 (최대 수신 횟수 초과 시 이동)

---

## 8. 로컬 개발 환경 설정

### 8-1. 필요 도구

- Python 3.12
- PostgreSQL 14
- VSCode

### 8-2. 설치 방법

```bash
# 1. 저장소 클론
git clone https://github.com/Team-msp-architect-2026/msp-team06.git
cd msp-team06

# 2. 가상환경 생성
python3.12 -m venv venv
source venv/bin/activate

# 3. 패키지 설치
pip install fastapi uvicorn sqlalchemy psycopg2-binary alembic \
            pydantic-settings geoalchemy2 redis celery boto3

# 4. PostgreSQL 설정
sudo service postgresql start
sudo -u postgres psql -c "CREATE USER homelens_app WITH PASSWORD '비밀번호';"
sudo -u postgres psql -c "CREATE DATABASE homelens_dev OWNER homelens_app;"

# 5. PostGIS 설치
sudo -u postgres psql -d homelens_dev -c "CREATE EXTENSION IF NOT EXISTS postgis;"
sudo -u postgres psql -d homelens_dev -c "CREATE EXTENSION IF NOT EXISTS postgis_topology;"

# 6. .env 파일 설정
cp .env.example .env
# .env 파일에서 DB 연결 정보 입력

# 7. 마이그레이션 실행
alembic upgrade head
```

### 8-3. 마이그레이션 확인

```bash
# DB 접속
psql -U homelens_app -d homelens_dev -h localhost

# 테이블 목록 확인
\dt

# 인덱스 목록 확인
\di
```

---

## 관련 이슈

- [[#30 [M4-05] 데이터 파이프라인 구축 (국토부 + 네이버 뉴스)](https://github.com/Team-msp-architect-2026/msp-team06/issues/30)](https://github.com/Team-msp-architect-2026/msp-team06/issues/30)