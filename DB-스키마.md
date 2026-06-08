# HomeLens AI — DB 스키마 설계 문서

| 항목 | 내용 |
|------|------|
| **버전** | v5.0 |
| **최종 수정일** | 2026-06-08 |
| **담당** | 데이터 파이프라인 / 데이터 저장 |
| **기준 브랜치** | `feature/data-pipeline` |

---

## 목차

1. [개요](#1-개요)
2. [테이블 목록](#1-2-테이블-목록)
3. [테이블 상세](#1-3-테이블-상세)
4. [인덱스 목록](#1-4-인덱스-목록-총-55개)
5. [인덱스 전략](#1-5-인덱스-전략)
6. [Alembic 마이그레이션](#1-6-alembic-마이그레이션)
7. [로컬 개발 환경 설정](#8-로컬-개발-환경-설정)
8. [관련 이슈](#관련-이슈)
9. [변경 이력](#변경-이력)

---

## 1-1. 개요

- **DB**: Amazon RDS PostgreSQL 17
- **ORM**: SQLAlchemy 2.x
- **마이그레이션**: Alembic
- **확장**: PostGIS 3.2 (공간 데이터 처리)
- **테이블**: 13개 (MVP 1순위 기준)
- **인덱스**: 55개

---

## 1-2. 테이블 목록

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
| 가격 분석 | `price_trends` | 월별 가격 추이 (지역·아파트 단위) |
| 가격 분석 | `price_stats` | 가격 통계 (최저/평균/최고) |
| 지도 시각화 | `map_markers` | 지도 마커 캐시 |
| AI 리포트 | `reports` | AI 리포트 (비동기 생성) |
| AI 리포트 | `report_sections` | AI 리포트 세부 섹션 |

---

## 1-3. 테이블 상세

### regions (행정구역 마스터)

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

---

### locations (건물/아파트 단지 위치)

```sql
id              VARCHAR(50)   PK
region_id       VARCHAR(50)   FK → regions.id
name            VARCHAR(200)       -- 건물/단지명
address         VARCHAR(300)       -- 도로명 주소
property_type   VARCHAR(20)        -- apartment | landmark
lat             DECIMAL(10,7)
lng             DECIMAL(10,7)
floors          INT                -- 층수 (nullable)
build_year      INT                -- 건축연도 (nullable)
created_at      TIMESTAMP
apt_seq         VARCHAR(50)        -- 아파트 고유 시퀀스 번호, 국토부 코드 (nullable)
kakao_place_id  VARCHAR(50)        -- 카카오맵 장소 ID (nullable)
```

> 💡 `apt_seq`는 국토부 실거래가 API 연동 시 사용되는 아파트 단지 고유 코드입니다. `price_trends.apt_seq`와 논리적으로 연결됩니다 (FK 없음).  
> 💡 `kakao_place_id`는 건물 수준의 카카오맵 장소 ID입니다. `places.kakao_place_id`(인프라 검색 결과 ID)와 역할이 다릅니다.

---

### places (카카오맵 장소 캐시)

```sql
id             VARCHAR(50)   PK
region_id      VARCHAR(50)   FK → regions.id
kakao_place_id VARCHAR(50)        -- 카카오맵 원본 장소 ID (인프라 검색 결과)
name           VARCHAR(200)
address        VARCHAR(300)
place_type     VARCHAR(20)        -- subway | school | mart | hospital | apartment | landmark
lat            DECIMAL(10,7)
lng            DECIMAL(10,7)
distance_m     INT                -- 단지 중심 기준 도보 거리 (미터)
created_at     TIMESTAMP
```

---

### news (부동산 뉴스)

```sql
id           VARCHAR(50)    PK
title        VARCHAR(500)        -- 뉴스 제목
summary      TEXT                -- AI 요약문 (1~2줄)
source       VARCHAR(100)        -- 출처 언론사명
url          VARCHAR(1000)       -- 원문 링크
category     VARCHAR(20)         -- policy | market | development | law
published_at TIMESTAMP
created_at   TIMESTAMP
```

---

### news_keywords (뉴스 키워드)

```sql
id         INTEGER   PK   -- SERIAL (AUTO_INCREMENT)
news_id    VARCHAR(50)    FK → news.id
keyword    VARCHAR(100)
sort_order INT
```

---

### news_regions (뉴스 ↔ 지역 N:M)

```sql
news_id    VARCHAR(50)   PK/FK → news.id
region_id  VARCHAR(50)   PK/FK → regions.id
```

---

### issues (통합 이슈 타임라인)

```sql
id           VARCHAR(50)   PK
region_id    VARCHAR(50)   FK → regions.id
type         VARCHAR(20)        -- news | policy | traffic
title        VARCHAR(500)
summary      TEXT               -- AI 요약 (1~2줄)
impact_type  VARCHAR(20)        -- positive | negative | neutral
published_at TIMESTAMP
url          VARCHAR(1000)      -- 원문 링크 (NOT NULL)
ref_id       VARCHAR(50)        -- 원본 ID (news.id 참조, nullable)
created_at   TIMESTAMP
```

---

### price_snapshots (가격 현황 스냅샷)

```sql
id                    INTEGER       PK   -- SERIAL (AUTO_INCREMENT)
region_id             VARCHAR(50)   FK → regions.id
avg_sale_price        BIGINT             -- 평균 매매가 (원)
avg_jeonse_price      BIGINT             -- 평균 전세가 (원)
avg_monthly_rent      BIGINT             -- 평균 월세 (원)
avg_monthly_deposit   BIGINT             -- 평균 월세 보증금 (원)
jeonse_ratio          DECIMAL(5,2)       -- 전세가율 (%)
recent_trade_count    INT                -- 최근 1개월 거래 건수
price_stability_grade VARCHAR(10)        -- stable | normal | volatile
price_level           VARCHAR(15)        -- low | below_avg | avg | above_avg | high
data_base_date        DATE               -- 실거래가 기준일 (캐시 무효화 기준)
created_at            TIMESTAMP
-- UNIQUE: (region_id, data_base_date)
```

---

### price_trends (월별 가격 추이)

```sql
id           INTEGER       PK   -- SERIAL (AUTO_INCREMENT)
region_id    VARCHAR(50)   FK → regions.id
month        CHAR(7)            -- 기준 월 (YYYY-MM)
deal_type    VARCHAR(10)        -- sale | jeonse | monthly
avg_price    BIGINT
trade_count  INT
created_at   TIMESTAMP
apt_seq      VARCHAR(50)        -- 아파트 시퀀스 번호, 국토부 코드 (nullable)
apt_name     VARCHAR(200)       -- 아파트 단지명 (nullable)
deposit      BIGINT             -- 월세 보증금 (원), deal_type=monthly 시에만 유효 (nullable)
-- UNIQUE: (region_id, month, deal_type, apt_seq)
```

> 💡 `apt_seq`가 NULL이면 지역(region) 단위 집계, 값이 있으면 특정 아파트 단지 단위 실거래 데이터입니다.  
> 💡 `deposit`은 월세(`deal_type=monthly`) 거래일 때만 값이 존재합니다.  
> 💡 `apt_seq` 추가로 UNIQUE 제약이 기존 `(region_id, month, deal_type)`에서 `(region_id, month, deal_type, apt_seq)`로 변경됩니다.

---

### price_stats (가격 통계)

```sql
id                  INTEGER       PK   -- SERIAL (AUTO_INCREMENT)
region_id           VARCHAR(50)   FK → regions.id
deal_type           VARCHAR(10)        -- sale | jeonse | monthly | all
period              VARCHAR(5)         -- 1m | 3m | 1y
min_price           BIGINT
avg_price           BIGINT
max_price           BIGINT
total_trade_count   INT
recent_trade_count  INT
trade_signal        VARCHAR(10)        -- active | normal | low
data_base_date      DATE
created_at          TIMESTAMP
-- UNIQUE: (region_id, deal_type, period, data_base_date)
```

---

### map_markers (지도 마커 캐시)

```sql
id           VARCHAR(50)   PK
region_id    VARCHAR(50)   FK → regions.id
name         VARCHAR(200)
address      VARCHAR(300)
lat          DECIMAL(10,7)
lng          DECIMAL(10,7)
marker_type  VARCHAR(20)        -- apartment | landmark
avg_price    BIGINT             -- 평균 가격 (apartment 시)
price_level  VARCHAR(10)        -- low | avg | high
trade_count  INT                -- 최근 거래량
jeonse_ratio DECIMAL(5,2)       -- 전세가율
created_at   TIMESTAMP
updated_at   TIMESTAMP
```

---

### reports (AI 리포트)

```sql
id             VARCHAR(50)   PK
region_id      VARCHAR(50)   FK → regions.id
status         VARCHAR(15)        -- pending | processing | completed | failed
progress_pct   INT                -- 진행률 (0~100)
summary        TEXT               -- 핵심 요약 (2~3줄)
disclaimer     TEXT               -- 면책 문구 (필수)
fail_reason    TEXT
data_base_date DATE
cached_at      TIMESTAMP
completed_at   TIMESTAMP
generated_at   TIMESTAMP
created_at     TIMESTAMP
-- UNIQUE: (region_id, data_base_date) — 동일 조건 중복 생성 시 409 반환
```

---

### report_sections (AI 리포트 세부 섹션)

```sql
id            INTEGER       PK   -- SERIAL (AUTO_INCREMENT)
report_id     VARCHAR(50)   FK → reports.id
section_key   VARCHAR(30)        -- price_trend | life_env | local_issues | overall
section_title VARCHAR(200)
content       TEXT               -- 섹션 내용 (AI 생성)
sort_order    INT                -- 1~4
```

---

## 1-4. 인덱스 목록 (총 55개)

### regions (4개)

| 인덱스명 | 종류 |
|---------|------|
| `regions_pkey` | PK |
| `ix_regions_name` | INDEX |
| `ix_regions_legal_dong_code` | INDEX |
| `ix_regions_property_type` | INDEX |

### locations (5개)

| 인덱스명 | 종류 |
|---------|------|
| `locations_pkey` | PK |
| `ix_locations_region_id` | INDEX |
| `ix_locations_name` | INDEX |
| `ix_locations_property_type` | INDEX |
| `ix_locations_apt_seq` | INDEX |

### places (4개)

| 인덱스명 | 종류 |
|---------|------|
| `places_pkey` | PK |
| `ix_places_region_id` | INDEX |
| `ix_places_kakao_place_id` | INDEX |
| `ix_places_place_type` | INDEX |

### news (3개)

| 인덱스명 | 종류 |
|---------|------|
| `news_pkey` | PK |
| `ix_news_published_at` | INDEX |
| `ix_news_category` | INDEX |

### news_keywords (2개)

| 인덱스명 | 종류 |
|---------|------|
| `news_keywords_pkey` | PK |
| `ix_news_keywords_news_id` | INDEX |

### news_regions (2개)

| 인덱스명 | 종류 |
|---------|------|
| `news_regions_pkey` | PK |
| `ix_news_regions_region_id` | INDEX |

### issues (5개)

| 인덱스명 | 종류 |
|---------|------|
| `issues_pkey` | PK |
| `ix_issues_region_id` | INDEX |
| `ix_issues_published_at` | INDEX |
| `ix_issues_type` | INDEX |
| `ix_issues_impact_type` | INDEX |

### price_snapshots (5개)

| 인덱스명 | 종류 |
|---------|------|
| `price_snapshots_pkey` | PK |
| `ix_price_snapshots_region_id` | INDEX |
| `ix_price_snapshots_data_base_date` | INDEX |
| `ix_price_snapshots_region_date` | INDEX |
| `uq_price_snapshot_region_date` | UNIQUE |

### price_trends (6개)

| 인덱스명 | 종류 |
|---------|------|
| `price_trends_pkey` | PK |
| `ix_price_trends_region_id` | INDEX |
| `ix_price_trends_month` | INDEX |
| `ix_price_trends_deal_type` | INDEX |
| `ix_price_trends_region_deal_month` | INDEX |
| `ix_price_trends_apt_seq` | INDEX |

### price_stats (6개)

| 인덱스명 | 종류 |
|---------|------|
| `price_stats_pkey` | PK |
| `ix_price_stats_region_id` | INDEX |
| `ix_price_stats_deal_type` | INDEX |
| `ix_price_stats_period` | INDEX |
| `ix_price_stats_region_deal_period_date` | INDEX |
| `uq_price_stats_region_deal_period_date` | UNIQUE |

### map_markers (4개)

| 인덱스명 | 종류 |
|---------|------|
| `map_markers_pkey` | PK |
| `ix_map_markers_region_id` | INDEX |
| `ix_map_markers_marker_type` | INDEX |
| `ix_map_markers_price_level` | INDEX |

### reports (6개)

| 인덱스명 | 종류 |
|---------|------|
| `reports_pkey` | PK |
| `ix_reports_region_id` | INDEX |
| `ix_reports_status` | INDEX |
| `ix_reports_data_base_date` | INDEX |
| `ix_reports_region_date` | INDEX |
| `uq_reports_region_date` | UNIQUE |

### report_sections (3개)

| 인덱스명 | 종류 |
|---------|------|
| `report_sections_pkey` | PK |
| `ix_report_sections_report_id` | INDEX |
| `ix_report_sections_section_key` | INDEX |

---

## 1-5. 인덱스 전략

| 성능 목표 | 인덱스 대상 |
|----------|-----------|
| 검색 자동완성 500ms | `regions.name`, `regions.full_address` |
| 가격 데이터 2초 | `price_snapshots.(region_id, data_base_date)` UNIQUE |
| AI 리포트 Polling | `reports.(region_id, data_base_date)`, `reports.status` |
| 뉴스 목록 조회 | `news.published_at`, `news.category` |
| 이슈 분석 | `issues.region_id`, `issues.published_at` |
| 아파트 단위 가격 추이 | `price_trends.apt_seq` |
| 국토부 코드 매핑 | `locations.apt_seq` |

---

## 1-6. Alembic 마이그레이션

```bash
# 마이그레이션 파일 생성
alembic revision --autogenerate -m "설명"

# 적용
alembic upgrade head

# 롤백
alembic downgrade -1
```

**마이그레이션 순서**

1. `create_initial_tables` — 테이블 13개 생성
2. `add_indexes` — 인덱스 53개 추가
3. `seed_seoul_regions` — 서울 지역 초기 데이터 (API 수집 후 대체)
4. `add_apt_seq_kakao_to_locations` — `locations.apt_seq`, `locations.kakao_place_id` 추가 + 인덱스
5. `add_apt_fields_to_price_trends` — `price_trends.apt_seq`, `apt_name`, `deposit` 추가 + 인덱스 + UNIQUE 제약 변경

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

**DB 접속**

```bash
psql -U homelens_app -d homelens_dev -h localhost
```

**마이그레이션 버전 확인**

```bash
alembic current
```

정상이면 아래처럼 `head` 버전이 표시된다.

```
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
8d1d9f511e24 (head)
```

**마이그레이션 히스토리 확인**

```bash
alembic history --verbose
```

```
Rev: <hash> (head)   ← add_apt_fields_to_price_trends
Rev: <hash>          ← add_apt_seq_kakao_to_locations
Rev: 8d1d9f511e24    ← seed_seoul_regions
Rev: cf25a61c0f91    ← add_indexes
Rev: 5f5837a9aef4    ← create_initial_tables
```

**테이블 목록 확인 (13개)**

```
\dt
```

정상이면 아래 13개 테이블이 표시된다.

```
 public | issues          | table | homelens_app
 public | locations       | table | homelens_app
 public | map_markers     | table | homelens_app
 public | news            | table | homelens_app
 public | news_keywords   | table | homelens_app
 public | news_regions    | table | homelens_app
 public | places          | table | homelens_app
 public | price_snapshots | table | homelens_app
 public | price_stats     | table | homelens_app
 public | price_trends    | table | homelens_app
 public | regions         | table | homelens_app
 public | report_sections | table | homelens_app
 public | reports         | table | homelens_app
```

**인덱스 개수 확인 (55개)**

```sql
SELECT COUNT(*)
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename NOT IN ('alembic_version', 'spatial_ref_sys');
```

정상이면 아래처럼 55가 표시된다.

```
 count
-------
    55
(1 row)
```

**테이블별 인덱스 개수 확인**

```sql
SELECT tablename, COUNT(*) as index_count
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename NOT IN ('alembic_version', 'spatial_ref_sys')
GROUP BY tablename
ORDER BY tablename;
```

```
    tablename    | index_count
-----------------+-------------
 issues          |           5
 locations       |           5
 map_markers     |           4
 news            |           3
 news_keywords   |           2
 news_regions    |           2
 places          |           4
 price_snapshots |           5
 price_stats     |           6
 price_trends    |           6
 regions         |           4
 report_sections |           3
 reports         |           6
(13 rows)
```

---
## 변경 이력

| 버전 | 날짜 | 변경 내용 |
|------|------|----------|
| v5.0 | 2026-06-08 | `locations` 테이블에 `apt_seq`, `kakao_place_id` 컬럼 추가; `price_trends` 테이블에 `apt_seq`, `apt_name`, `deposit` 컬럼 추가 및 UNIQUE 제약 변경; `issues.url` NOT NULL 반영; PK 타입 5개 `BIGINT` → `INTEGER` (SERIAL) 수정; 인덱스 2개 추가 (53 → 55개); Alembic 마이그레이션 순서 업데이트 |
| v4.0 | 2026-04-27 | 최초 작성 |
