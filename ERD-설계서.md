공공데이터·지도·뉴스를 결합한 AI 부동산 정보 플랫폼 **HomeLens AI**의 데이터베이스 구조를 정의한 문서입니다.  
화면 구성은 [화면 명세서](https://github.com/Team-msp-architect-2026/msp-team06/wiki/%ED%99%94%EB%A9%B4-%EB%AA%85%EC%84%B8%EC%84%9C) · API 상세 명세는 [API 명세서](https://github.com/Team-msp-architect-2026/msp-team06/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C) 참고
> **버전:** v5.0 · **작성일:** 2026-06-08 · **적용 범위:** MVP 1순위 기능 전용 (FR-01~FR-09)
---

## 목차

1. [전체 테이블 구조 한눈에 보기](#1-전체-테이블-구조-한눈에-보기)
2. [테이블 간 관계 (ERD)](#2-테이블-간-관계-erd)
3. [그룹별 테이블 상세](#3-그룹별-테이블-상세)
  - [지역/위치 마스터](#지역위치-마스터)
  - [뉴스/이슈](#뉴스이슈)
  - [가격 분석](#가격-분석)
  - [지도 시각화](#지도-시각화)
  - [AI 리포트](#ai-리포트)
4. [설계 원칙](#4-설계-원칙)
5. [2차 MVP 이후 테이블](#5-2차-mvp-이후-테이블)
6. [변경 이력](#6-변경-이력)

---

## 1. 전체 테이블 구조 한눈에 보기

총 **13개 테이블**, 5개 그룹으로 구성. `regions`가 모든 분석 테이블의 중심 참조 테이블이다.

| 그룹            | 테이블               | 역할                        |
| ------------- | ----------------- | ------------------------- |
| **지역/위치 마스터** | `regions`         | 행정구역 마스터. 모든 테이블의 핵심 참조   |
|               | `locations`       | 아파트 단지·건물 위치 정보           |
|               | `places`          | 카카오맵 장소 검색 결과 캐시 (인프라 포함) |
| **뉴스/이슈**     | `news`            | 네이버 뉴스 수집 + AI 요약 저장      |
|               | `news_keywords`   | 뉴스별 키워드 (1:N)             |
|               | `news_regions`    | 뉴스 ↔ 지역 연결 (N:M)          |
|               | `issues`          | 지역별 통합 이슈 타임라인            |
| **가격 분석**     | `price_snapshots` | 지역별 최신 가격 현황 스냅샷          |
|               | `price_trends`    | 월별 가격 추이 (차트용)            |
|               | `price_stats`     | 기간별 최저·평균·최고 통계           |
| **지도 시각화**    | `map_markers`     | 지도 마커 캐시 (렌더링 최적화)        |
| **AI 리포트**    | `reports`         | 리포트 생성 요청 및 상태 관리         |
|               | `report_sections` | 리포트 4섹션 내용 저장             |

---

## 2. 테이블 간 관계 (ERD)

```mermaid
erDiagram
    regions ||--o{ locations : "1:N"
    regions ||--o{ places : "1:N"
    regions ||--o{ issues : "1:N"
    regions ||--o{ price_snapshots : "1:N"
    regions ||--o{ price_trends : "1:N"
    locations }o--o{ price_trends : "논리 연결 (apt_seq)"
    regions ||--o{ price_stats : "1:N"
    regions ||--o{ map_markers : "1:N"
    regions ||--o{ reports : "1:N"

    news ||--o{ news_keywords : "1:N"
    news }o--o{ regions : "N:M (via news_regions)"

    reports ||--o{ report_sections : "1:N"
```

### 관계 요약

| From      | 관계    | To                | 설명                                     |
| --------- | ----- | ----------------- | -------------------------------------- |
| `regions` | 1 : N | `locations`       | 한 지역에 여러 단지·건물                         |
| `regions` | 1 : N | `places`          | 한 지역에 여러 인프라 장소                        |
| `regions` | 1 : N | `issues`          | 한 지역에 여러 이슈                            |
| `regions` | 1 : N | `price_snapshots` | 한 지역에 날짜별 가격 스냅샷                       |
| `regions` | 1 : N | `price_trends`    | 한 지역에 월별 가격 추이                         |
| `regions` | 1 : N | `price_stats`     | 한 지역에 기간별 가격 통계                        |
| `regions` | 1 : N | `map_markers`     | 한 지역에 여러 지도 마커                         |
| `regions` | 1 : N | `reports`         | 한 지역에 여러 AI 리포트                        |
| `news`    | 1 : N | `news_keywords`   | 뉴스 1건에 키워드 N개                          |
| `news`    | N : M | `regions`         | 뉴스 ↔ 영향 지역 다대다 (중간 테이블 `news_regions`) |
| `reports` | 1 : N | `report_sections` | 리포트 1건에 4개 섹션                          |

---

## 3. 그룹별 테이블 상세

---

### 지역/위치 마스터

> 모든 분석 데이터의 출발점. `regions.id`(regionId)가 시스템 전체에서 지역을 식별하는 핵심 키.

#### `regions` — 행정구역 마스터

| 컬럼                | 타입            | 설명                                                  |
| ----------------- | ------------- | --------------------------------------------------- |
| `id` 🔑            | VARCHAR(50)   | 서비스 내부 지역 ID. 예: `REGION_11680_DONG_001`            |
| `name`            | VARCHAR(100)  | 지역명. 예: `성수동`                                       |
| `full_address`    | VARCHAR(300)  | 전체 주소                                               |
| `legal_dong_code` | VARCHAR(20)   | 법정동 코드 (국토부 API 연동용)                                |
| `lat` / `lng`     | DECIMAL(10,7) | 중심 좌표 (WGS84)                                       |
| `property_type`   | VARCHAR(20)   | `apartment` \| `commercial` \| `area` \| `landmark` |
| `source_type`     | VARCHAR(20)   | `region` \| `address` \| `building` \| `complex`    |
| `created_at`      | TIMESTAMP     | 생성 일시                                               |
| `updated_at`      | TIMESTAMP     | 수정 일시                                               |

> MVP에서 `property_type = 'apartment'` 위주로 사용. `supported_modes` 컬럼은 2차 이후 추가.

---

#### `locations` — 단지·건물 위치 마스터

| 컬럼               | 타입            | 설명                                        |
| ---------------- | ------------- | ----------------------------------------- |
| `id` 🔑           | VARCHAR(50)   | 위치 고유 ID                                  |
| `region_id` 🔗    | VARCHAR(50)   | FK → `regions.id`                         |
| `name`           | VARCHAR(200)  | 건물/단지명                                    |
| `address`        | VARCHAR(300)  | 도로명 주소                                    |
| `property_type`  | VARCHAR(20)   | `apartment` \| `commercial` \| `landmark` |
| `lat` / `lng`    | DECIMAL(10,7) | 좌표 (WGS84)                                |
| `floors`         | INT           | 층수 (NULL 허용)                              |
| `build_year`     | INT           | 건축연도 (NULL 허용)                            |
| `created_at`     | TIMESTAMP     | 생성 일시                                     |
| `apt_seq`        | VARCHAR(50)   | 아파트 고유 시퀀스 번호 (국토부 코드, NULL 허용)           |
| `kakao_place_id` | VARCHAR(50)   | 카카오맵 장소 ID — 단지/건물 자체의 카카오맵 ID (NULL 허용)  |

> 💡 v5.0: `apt_seq`, `kakao_place_id` 컬럼 추가. `apt_seq`는 `price_trends`와의 아파트 단위 논리 연결 키.

---

#### `places` — 카카오맵 장소 캐시

카카오맵 API 호출 결과를 저장. 주변 인프라 검색(FR-04) 및 지도 마커(FR-03)에 활용.

| 컬럼               | 타입            | 설명                                                                        |
| ---------------- | ------------- | ------------------------------------------------------------------------- |
| `id` 🔑           | VARCHAR(50)   | 장소 고유 ID                                                                  |
| `region_id` 🔗    | VARCHAR(50)   | FK → `regions.id`                                                         |
| `kakao_place_id` | VARCHAR(50)   | 카카오맵 원본 장소 ID — 주변 인프라(지하철·학교 등) 검색 결과의 카카오맵 ID                          |
| `name`           | VARCHAR(200)  | 장소명                                                                       |
| `place_type`     | VARCHAR(20)   | `subway` \| `school` \| `mart` \| `hospital` \| `apartment` \| `landmark` |
| `lat` / `lng`    | DECIMAL(10,7) | 좌표                                                                        |
| `distance_m`     | INT           | 단지 중심 기준 도보 거리 (미터, NULL 허용)                                              |
| `created_at`     | TIMESTAMP     | 생성 일시                                                                     |

> ⚠️ `kakao_place_id` 역할 구분: `locations.kakao_place_id`는 단지/건물 자체 ID, `places.kakao_place_id`는 주변 인프라 검색 결과 ID. 용도가 다르므로 혼용 주의.

---

### 뉴스/이슈

> 네이버 뉴스 API 수집 → AI 요약 → `news` 저장 → 지역 연결(`news_regions`) → 이슈 타임라인(`issues`) 생성 흐름.

#### `news` — 부동산 뉴스

| 컬럼             | 타입            | 설명                                             |
| -------------- | ------------- | ---------------------------------------------- |
| `id` 🔑         | VARCHAR(50)   | 뉴스 고유 ID                                       |
| `title`        | VARCHAR(500)  | 뉴스 제목                                          |
| `summary`      | TEXT          | AI 요약문 (1~2줄)                                  |
| `source`       | VARCHAR(100)  | 출처 언론사명                                        |
| `url`          | VARCHAR(1000) | 원문 링크                                          |
| `category`     | VARCHAR(20)   | `policy` \| `market` \| `development` \| `law` |
| `published_at` | TIMESTAMP     | 기사 발행 일시                                       |
| `created_at`   | TIMESTAMP     | 수집 일시                                          |

#### `news_keywords` — 뉴스 키워드 (1:N)

| 컬럼           | 타입                | 설명             |
| ------------ | ----------------- | -------------- |
| `id` 🔑       | INTEGER (SERIAL)  | PK             |
| `news_id` 🔗  | VARCHAR(50)       | FK → `news.id` |
| `keyword`    | VARCHAR(100)      | 키워드            |
| `sort_order` | INT               | 정렬 순서          |

#### `news_regions` — 뉴스 ↔ 지역 연결 (N:M)

| 컬럼             | 타입          | 설명                        |
| -------------- | ----------- | ------------------------- |
| `news_id` 🔑🔗   | VARCHAR(50) | FK → `news.id` (복합 PK)    |
| `region_id` 🔑🔗 | VARCHAR(50) | FK → `regions.id` (복합 PK) |

#### `issues` — 지역별 통합 이슈 타임라인

뉴스·정책·교통 이슈를 통합하여 지역별 타임라인으로 제공 (FR-06).

| 컬럼             | 타입            | 설명                                    |
| -------------- | ------------- | ------------------------------------- |
| `id` 🔑         | VARCHAR(50)   | 이슈 ID                                 |
| `region_id` 🔗  | VARCHAR(50)   | FK → `regions.id`                     |
| `type`         | VARCHAR(20)   | `news` \| `policy` \| `traffic`       |
| `title`        | VARCHAR(500)  | 이슈 제목                                 |
| `summary`      | TEXT          | AI 요약 (1~2줄)                          |
| `impact_type`  | VARCHAR(20)   | `positive` \| `negative` \| `neutral` |
| `published_at` | TIMESTAMP     | 발생/발표 일시                              |
| `url`          | VARCHAR(1000) | 원문 링크                                 |
| `ref_id`       | VARCHAR(50)   | 원본 `news.id` 참조 (NULL 허용)             |
| `created_at`   | TIMESTAMP     | 수집 일시                                 |

> v4.0: `type`에서 `development` 제외 (2차 이후 도입)

---

### 가격 분석

> 국토부 실거래가 API → `price_snapshots` (현황) + `price_trends` (추이) + `price_stats` (통계) 3개 테이블 구조.
> `data_base_date` 변경 시 캐시 자동 무효화.

#### `price_snapshots` — 지역별 가격 현황

검색결과 화면 가격 정보표(FR-02) 및 메인 지도 탭(FR-08)에 활용.

| 컬럼                      | 타입              | 설명                                                     |
| ----------------------- | --------------- | ------------------------------------------------------ |
| `id` 🔑                  | INTEGER (SERIAL) | PK                                                     |
| `region_id` 🔗           | VARCHAR(50)     | FK → `regions.id`                                      |
| `avg_sale_price`        | BIGINT          | 평균 매매가 (원)                                             |
| `avg_jeonse_price`      | BIGINT          | 평균 전세가 (원)                                             |
| `avg_monthly_rent`      | BIGINT          | 평균 월세 (원)                                              |
| `avg_monthly_deposit`   | BIGINT          | 평균 월세 보증금 (원)                                          |
| `jeonse_ratio`          | DECIMAL(5,2)    | 전세가율 (%)                                               |
| `recent_trade_count`    | INT             | 최근 1개월 거래 건수                                           |
| `price_stability_grade` | VARCHAR(10)     | `stable` \| `normal` \| `volatile`                     |
| `price_level`           | VARCHAR(15)     | `low` \| `below_avg` \| `avg` \| `above_avg` \| `high` |
| `data_base_date`        | DATE            | 실거래가 기준일 **(캐시 무효화 기준)**                               |
| `created_at`            | TIMESTAMP       | 수집 일시                                                  |

> 🔒 `region_id + data_base_date` 조합에 UNIQUE 인덱스 권장

#### `price_trends` — 월별 가격 추이

가격 분석 탭 차트(FR-05) 시각화용 월별 데이터. v5.0부터 `apt_seq` 추가로 지역 단위 및 아파트 단위 데이터 혼재.

| 컬럼            | 타입              | 설명                              |
| ------------- | --------------- | ------------------------------- |
| `id` 🔑        | INTEGER (SERIAL) | PK                              |
| `region_id` 🔗 | VARCHAR(50)     | FK → `regions.id`               |
| `month`       | CHAR(7)         | 기준 월 (YYYY-MM)                  |
| `deal_type`   | VARCHAR(10)     | `sale` \| `jeonse` \| `monthly` |
| `avg_price`   | BIGINT          | 해당 월 평균 가격 (원)                  |
| `trade_count` | INT             | 해당 월 거래 건수                      |
| `created_at`  | TIMESTAMP       | 수집 일시                           |
| `apt_seq`     | VARCHAR(50)     | 아파트 고유 시퀀스 번호 (국토부 코드, NULL 허용) |
| `apt_name`    | VARCHAR(200)    | 아파트 단지명 (NULL 허용)               |
| `deposit`     | BIGINT          | 월세 보증금 (원, deal_type = monthly 시에만 유효, NULL 허용) |

> 💡 v5.0: `apt_seq`, `apt_name`, `deposit` 컬럼 추가. 아파트 단위 가격 추이 조회 지원.

#### `price_stats` — 기간별 가격 통계

가격 분석 탭 최저·평균·최고 카드(FR-05).

| 컬럼                   | 타입              | 설명                                       |
| -------------------- | --------------- | ---------------------------------------- |
| `id` 🔑               | INTEGER (SERIAL) | PK                                       |
| `region_id` 🔗        | VARCHAR(50)     | FK → `regions.id`                        |
| `deal_type`          | VARCHAR(10)     | `sale` \| `jeonse` \| `monthly` \| `all` |
| `period`             | VARCHAR(5)      | `1m` \| `3m` \| `1y`                     |
| `min_price`          | BIGINT          | 최저 거래가 (원)                               |
| `avg_price`          | BIGINT          | 평균 거래가 (원)                               |
| `max_price`          | BIGINT          | 최고 거래가 (원)                               |
| `total_trade_count`  | INT             | 기간 내 총 거래 건수                             |
| `recent_trade_count` | INT             | 최근 1개월 거래 건수                             |
| `trade_signal`       | VARCHAR(10)     | `active` \| `normal` \| `low`            |
| `data_base_date`     | DATE            | 실거래가 기준일 **(캐시 무효화 기준)**                 |
| `created_at`         | TIMESTAMP       | 수집 일시                                    |

> 🔒 `region_id + deal_type + period + data_base_date` 조합에 UNIQUE 인덱스 권장

---

### 지도 시각화

#### `map_markers` — 지도 마커 캐시

`locations` 테이블과 병행 운영. 지도 렌더링 전용 최적화 캐시 (FR-03, FR-08).

| 컬럼             | 타입            | 설명                        |
| -------------- | ------------- | ------------------------- |
| `id` 🔑         | VARCHAR(50)   | 마커 고유 ID                  |
| `region_id` 🔗  | VARCHAR(50)   | FK → `regions.id`         |
| `name`         | VARCHAR(200)  | 건물/단지명                    |
| `lat` / `lng`  | DECIMAL(10,7) | 좌표                        |
| `marker_type`  | VARCHAR(20)   | `apartment` \| `landmark` |
| `avg_price`    | BIGINT        | 평균 가격 (아파트만)              |
| `price_level`  | VARCHAR(10)   | `low` \| `avg` \| `high`  |
| `trade_count`  | INT           | 최근 거래량 (메인 지도 거래량 탭용)     |
| `jeonse_ratio` | DECIMAL(5,2)  | 전세가율 (메인 지도 전세가율 탭용)      |
| `created_at`   | TIMESTAMP     | 수집 일시                     |
| `updated_at`   | TIMESTAMP     | 갱신 일시                     |

> v4.0: `commercial` 마커 타입 제외 (상권 마커 2차 이후)

---

### AI 리포트

> 비동기 생성 구조. `reports`에서 상태를 관리하고, 완료 시 `report_sections`에 4개 섹션 저장.

#### `reports` — 리포트 생성 및 상태 관리

| 컬럼               | 타입          | 설명                                                   |
| ---------------- | ----------- | ---------------------------------------------------- |
| `id` 🔑           | VARCHAR(50) | 리포트 고유 ID                                            |
| `region_id` 🔗    | VARCHAR(50) | FK → `regions.id`                                    |
| `status`         | VARCHAR(15) | `pending` \| `processing` \| `completed` \| `failed` |
| `progress_pct`   | INT         | 진행률 0~100 (processing 시)                             |
| `summary`        | TEXT        | 핵심 요약 2~3줄                                           |
| `disclaimer`     | TEXT        | 면책 문구 (필수)                                           |
| `fail_reason`    | TEXT        | 실패 사유                                                |
| `data_base_date` | DATE        | 데이터 기준일 **(캐시 무효화 기준)**                              |
| `cached_at`      | TIMESTAMP   | 캐시 생성 시각                                             |
| `completed_at`   | TIMESTAMP   | 리포트 완료 시각                                            |
| `generated_at`   | TIMESTAMP   | 리포트 생성 시각                                            |
| `created_at`     | TIMESTAMP   | 요청 생성 일시                                             |

> 🔒 동일 `region_id + data_base_date` 리포트 존재 시 `409 REPORT_ALREADY_EXISTS` 반환 (캐시 재사용)  
> v4.0: `mode`, `deal_type`, `budget`, `industry` 컬럼 제외 (모드선택 2차 이후)

#### `report_sections` — 리포트 4섹션

| 컬럼              | 타입              | 설명                                                         |
| --------------- | --------------- | ---------------------------------------------------------- |
| `id` 🔑          | INTEGER (SERIAL) | PK                                                         |
| `report_id` 🔗   | VARCHAR(50)     | FK → `reports.id`                                          |
| `section_key`   | VARCHAR(30)     | `price_trend` \| `life_env` \| `local_issues` \| `overall` |
| `section_title` | VARCHAR(200)    | 섹션 제목. 예: `가격 동향`                                          |
| `content`       | TEXT            | AI 생성 섹션 내용                                                |
| `sort_order`    | INT             | 정렬 순서 (1~4)                                                |

---

## 4. 설계 원칙

| 원칙                    | 내용                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **타임스탬프 기준**          | 모든 `TIMESTAMP`는 UTC 저장 → 서비스 레이어에서 KST(+09:00) 변환                                                                |
| **regionId 관리**       | 서비스 내부 식별자(`REGION_11680_DONG_001`)와 법정동 코드(`legal_dong_code`) 분리 관리                                             |
| **캐시 무효화 기준**         | `price_snapshots`, `price_stats`, `reports` 모두 `data_base_date` 변경 시 재생성                                           |
| **지도 마커 이중 구조**       | `locations`: 위치 마스터 / `map_markers`: 렌더링 최적화 캐시. 역할 분리                                                           |
| **UNIQUE 인덱스**        | `price_snapshots`: `(region_id, data_base_date)` / `price_stats`: `(region_id, deal_type, period, data_base_date)` |
| **apt_seq 연계**        | `apt_seq`는 `locations` ↔ `price_trends` 간 아파트 단위 논리 연결 키. FK 제약 없이 운용하며, 아파트별 가격 추이 조회 시 두 테이블을 `apt_seq` 기준으로 조인. |
| **kakao_place_id 역할** | `locations.kakao_place_id`는 단지/건물 자체 카카오맵 ID, `places.kakao_place_id`는 주변 인프라 검색 결과의 카카오맵 ID. 혼용 주의.             |

---

## 5. 2차 MVP 이후 테이블

MVP 1순위에서 제외된 테이블 목록. 기능 확장 시 순차 도입 예정.

| 그룹         | 테이블                                                                                                 |
| ---------- | --------------------------------------------------------------------------------------------------- |
| 상권 분석      | `commercial_analysis`, `commercial_top_categories`, `competitors`, `commercial_density`             |
| 종합 요약/판단   | `analysis_summaries`, `analysis_decisions`, `analysis_decision_regions`, `analysis_decision_points` |
| AI 질의응답    | `conversations`, `chat_messages`, `chat_suggested_questions`, `chat_related_terms`                  |
| 용어 사전      | `glossary`, `glossary_metrics`, `glossary_relations`                                                |
| 정책/개발계획    | `policies`, `policy_regions`, `developments`                                                        |
| 리포트 모드별 항목 | `report_items` (strengths / weaknesses 등)                                                           |

---

## 6. 변경 이력

| 버전    | 일자         | 주요 변경 내용                                                                                   |
| ----- | ---------- | ------------------------------------------------------------------------------------------ |
| v1.0  | 2026-04-22 | 최초 작성                                                                                      |
| v2.0  | 2026-04-23 | 신규 테이블 6개 추가 (analysis_summaries, price_stats, map_markers 등)                              |
| v4.0  | 2026-04-27 | MVP 1순위 기준 재편. 상권분석·종합요약·AI질의응답·용어사전·정책 관련 테이블 제외. 가격분석·뉴스/이슈·AI리포트·지도시각화 테이블만 유지.       |
| v5.0  | 2026-06-08 | `locations`에 `apt_seq`, `kakao_place_id` 추가. `price_trends`에 `apt_seq`, `apt_name`, `deposit` 추가. `issues.url` NOT NULL 수정. id 컬럼 타입 INTEGER (SERIAL)로 정정. 설계 원칙에 apt_seq 연계 및 kakao_place_id 역할 구분 추가. |
