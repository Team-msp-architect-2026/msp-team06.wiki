# 외부 API 연동 명세

> HomeLens AI에서 사용하는 외부 API 6종의 엔드포인트, 인증, 요청/응답 형식, 시크릿 관리 방법을 정리합니다.

---

## 목차

1. [국토부 실거래가 API](#1-국토부-실거래가-api)
2. [국토부 공동주택 단지 목록 API](#2-국토부-공동주택-단지-목록-api)
3. [네이버 뉴스 API](#3-네이버-뉴스-api)
4. [행정안전부 도로명주소 API](#4-행정안전부-도로명주소-api)
5. [AWS Bedrock (Claude AI)](#5-aws-bedrock-claude-ai)
6. [카카오 로컬 API](#6-카카오-로컬-api)
7. [시크릿 관리 일람](#시크릿-관리-일람)

---

## 1. 국토부 실거래가 API

### 개요

| 항목 | 내용 |
|------|------|
| 제공처 | 국토교통부 / 공공데이터포털 (data.go.kr) |
| 호출 위치 | `data-pipeline/lambdas/molit_price_ingest/handler.py` |
| 호출 주기 | 매월 1일 (EventBridge) |
| 응답 형식 | XML |
| Rate Limit | 공공데이터포털 기준 (일 1,000건) |

### 엔드포인트

| 거래 유형 | URL |
|-----------|-----|
| 매매 (`sale`) | `https://apis.data.go.kr/1613000/RTMSDataSvcAptTradeDev/getRTMSDataSvcAptTradeDev` |
| 전세·월세 (`jeonse` / `monthly`) | `https://apis.data.go.kr/1613000/RTMSDataSvcAptRent/getRTMSDataSvcAptRent` |

### 인증

```
Query Parameter: serviceKey={URL-encoded API 키}
```

API 키는 공공데이터포털에서 발급 후 Secrets Manager에 저장합니다.

```bash
aws secretsmanager put-secret-value \
  --secret-id homelens/{env}/molit/real-estate-api \
  --secret-string '{"api_key":"발급받은키"}'
```

### 요청 파라미터

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `serviceKey` | 인증 키 (URL 인코딩) | |
| `LAWD_CD` | 법정동 코드 앞 5자리 (구 단위) | `11680` (강남구) |
| `DEAL_YMD` | 거래 연월 (YYYYMM) | `202505` |
| `numOfRows` | 최대 조회 건수 | `1000` |
| `pageNo` | 페이지 번호 | `1` |

### 응답 필드 (XML → 파싱 후 JSON)

**매매 (`sale`)**

```json
{
  "deal_type": "sale",
  "apt_name": "래미안대치팰리스",
  "apt_seq": "11680-123",
  "deal_amount": "280000",
  "area": "84.97",
  "floor": "15",
  "build_year": "2015",
  "deal_year": "2025",
  "deal_month": "5",
  "deal_day": "10",
  "dong": "대치동",
  "jibun": "316"
}
```

**전세·월세 (`jeonse` / `monthly`)**

```json
{
  "deal_type": "jeonse",
  "apt_name": "래미안대치팰리스",
  "apt_seq": "11680-123",
  "deposit": "150000",
  "monthly_rent": "0",
  "area": "84.97",
  "floor": "15",
  "dong": "대치동"
}
```

### 수집 후 처리 흐름

```
API 호출 → XML 파싱 → S3 저장 (raw/price/{YYYYMM}/{deal_type}/{lawd_cd}.json)
                          └→ SQS (price-ingest-queue) → normalize_price_data Lambda → DB
```

---

## 2. 국토부 공동주택 단지 목록 API

### 개요

| 항목 | 내용 |
|------|------|
| 제공처 | 국토교통부 / 공공데이터포털 (data.go.kr) |
| 호출 위치 | `data-pipeline/lambdas/apt_complex_ingest/handler.py` |
| 호출 주기 | 수동 또는 필요 시 (단지 정보 갱신) |
| 응답 형식 | JSON |
| API 키 | 국토부 실거래가 API와 동일 (`homelens/{env}/molit/real-estate-api`) |

### 엔드포인트

```
GET https://apis.data.go.kr/1613000/AptListService3/getSigunguAptList3
```

### 인증

```
Query Parameter: serviceKey={URL-encoded API 키}
```

국토부 실거래가 API와 동일한 키를 사용합니다. (Secrets Manager 경로 공유)

```
homelens/{env}/molit/real-estate-api → api_key
```

### 요청 파라미터

| 파라미터 | 설명 | 예시 |
|----------|------|------|
| `serviceKey` | 인증 키 (URL 인코딩) | |
| `sigunguCode` | 시군구 코드 (5자리) | `11680` (강남구) |
| `numOfRows` | 최대 조회 건수 | `1000` |
| `pageNo` | 페이지 번호 | `1` |

**서울 25개 구 코드**

| 구 | 코드 | 구 | 코드 | 구 | 코드 |
|----|------|----|----|----|----|
| 종로구 | 11110 | 은평구 | 11380 | 동작구 | 11590 |
| 중구 | 11140 | 서대문구 | 11410 | 관악구 | 11620 |
| 용산구 | 11170 | 마포구 | 11440 | 서초구 | 11650 |
| 성동구 | 11200 | 양천구 | 11470 | 강남구 | 11680 |
| 광진구 | 11215 | 강서구 | 11500 | 송파구 | 11710 |
| 동대문구 | 11230 | 구로구 | 11530 | 강동구 | 11740 |
| 중랑구 | 11260 | 금천구 | 11545 | 강북구 | 11305 |
| 성북구 | 11290 | 영등포구 | 11560 | 도봉구 | 11320 |
| 노원구 | 11350 | | | | |

### 응답 필드

```json
{
  "response": {
    "body": {
      "items": [
        {
          "kaptCode": "A12345678",
          "kaptName": "래미안대치팰리스",
          "as1": "서울특별시",
          "as2": "강남구",
          "as3": "대치동",
          "as4": "316"
        }
      ]
    }
  }
}
```

| 필드 | 설명 |
|------|------|
| `kaptCode` | 단지 고유 코드 (= `apt_seq`로 사용) |
| `kaptName` | 단지 이름 |
| `as1` ~ `as4` | 주소 구성 요소 (시/구/동/번지) |

### apt_seq 우회 처리

단지 상세 API(`AptBasisInfoServiceV4`)가 500 오류를 반환하는 문제로, `kaptCode`를 `apt_seq`로 직접 사용합니다.

```python
apt_seq = item.get("kaptCode", "")   # 단지 상세 API 대신 kaptCode를 그대로 사용
loc_id  = f"LOC_{kapt_code}"
```

### 카카오 place_id 연동

단지 저장 시 카카오 키워드 검색으로 `kakao_place_id`도 함께 저장합니다. (지도 마커 연동용)

```python
# 주소 + 단지명으로 카카오 검색 → 아파트 카테고리인 경우만 place_id 저장
query = f"{address} {kaptName}"
```

카카오 API 키 경로: `homelens/{env}/kakao/map-api` → `rest_api_key`

### 저장 테이블

```
locations 테이블
├── id           : LOC_{kaptCode}
├── region_id    : regions 테이블 FK
├── name         : kaptName
├── address      : as1~as4 조합
├── apt_seq      : kaptCode (= apt_seq)
├── kakao_place_id : 카카오 검색 결과 place id
└── property_type : "apartment"
```

### 처리 흐름

```
Lambda 실행 (구 코드별 순차 처리)
    └→ AptListService3 API 호출 (구당 최대 1,000개 단지)
        └→ 카카오 키워드 검색 (단지명 + 주소 → place_id)
            └→ locations 테이블 INSERT OR UPDATE
```

---

## 3. 네이버 뉴스 API

### 개요

| 항목 | 내용 |
|------|------|
| 제공처 | Naver Developers (developers.naver.com) |
| 호출 위치 | `data-pipeline/lambdas/news_collector/handler.py` (수집), `backend/app/services/news.py` (실시간 조회) |
| 호출 주기 | 매일 새벽 (EventBridge) + API 요청 시 실시간 |
| 응답 형식 | JSON |

### 엔드포인트

```
GET https://openapi.naver.com/v1/search/news.json
```

### 인증

```
Header: X-Naver-Client-Id: {client_id}
Header: X-Naver-Client-Secret: {client_secret}
```

Secrets Manager 경로: `homelens/{env}/naver/news-api`

```json
{
  "client_id": "...",
  "client_secret": "..."
}
```

### 요청 파라미터

| 파라미터 | 설명 | 기본값 |
|----------|------|--------|
| `query` | 검색 키워드 | |
| `display` | 반환 건수 | `10` (최대 `100`) |
| `sort` | 정렬 기준 | `date` (최신순) |

### 수집 키워드 (6개)

```
서울 아파트 실거래가
서울 부동산 시장
아파트 전세 월세
부동산 정책
재개발 재건축
서울 아파트 매매
```

### 응답 필드

```json
{
  "items": [
    {
      "title": "강남 아파트 실거래가 <b>급등</b>",
      "originallink": "https://...",
      "link": "https://news.naver.com/...",
      "description": "뉴스 요약 내용...",
      "pubDate": "Mon, 05 May 2025 09:00:00 +0900"
    }
  ]
}
```

> `<b>` 태그는 파싱 시 자동 제거됩니다.

### 카테고리 자동 분류

수집 후 제목·내용 키워드 기반으로 카테고리를 분류합니다.

| 카테고리 | 분류 키워드 |
|----------|------------|
| `policy` | 정책, 법안, 규제, 세금, 취득세, 양도세 |
| `development` | 재개발, 재건축, 개발, 공사, 착공 |
| `law` | 법원, 판결, 소송, 분쟁 |
| `market` | 그 외 (기본값) |

### 수집 후 처리 흐름

```
수집 뉴스 → S3 저장 (raw/news/{date}/news_{timestamp}.json)
               └→ news_summarizer_trigger → SQS (news-summary-queue) → summarize_news (Bedrock AI 요약) → DB
```

---

## 4. 행정안전부 도로명주소 API

### 개요

| 항목 | 내용 |
|------|------|
| 제공처 | 행정안전부 도로명주소 서비스 (juso.go.kr) |
| 호출 위치 | `data-pipeline/lambdas/region_normalizer/handler.py` |
| 호출 주기 | 실거래가 파이프라인 실행 시 (Step Functions에서 호출) |
| 응답 형식 | JSON |

### 엔드포인트

```
GET https://business.juso.go.kr/addrlink/addrLinkApi.do
```

### 인증

```
Query Parameter: confmKey={서비스 키}
```

Secrets Manager 경로: `homelens/{env}/mois` (환경변수: `MOIS_SECRET_NAME`)

```json
{
  "service_key": "..."
}
```

### 요청 파라미터

| 파라미터 | 설명 | 기본값 |
|----------|------|--------|
| `keyword` | 주소 검색어 | |
| `confmKey` | 인증 키 | |
| `currentPage` | 페이지 번호 | `1` |
| `countPerPage` | 페이지당 결과 수 | `10` |
| `resultType` | 응답 형식 | `json` |

### 응답 필드

```json
{
  "results": {
    "juso": [
      {
        "jibunAddr": "서울특별시 강남구 대치동 316",
        "admCd": "1168010800",
        "rnMgtSn": "...",
        "bdNm": "래미안대치팰리스"
      }
    ]
  }
}
```

### 법정동 코드 추출 방식

`admCd` (행정동 코드) 앞 10자리를 잘라 법정동 코드로 사용합니다.

```python
legal_dong_code = admCd[:10]  # 예: "1168010800"
```

### 처리 흐름

```
Step Functions → region_normalizer → 도로명주소 API 검색
                                          └→ 법정동 코드 추출 → regions 테이블 upsert
```

---

## 5. AWS Bedrock (Claude AI)

### 개요

| 항목 | 내용 |
|------|------|
| 서비스 | AWS Bedrock Runtime (eu-west-3) |
| 모델 | `eu.anthropic.claude-sonnet-4-6` |
| 호출 위치 | `data-pipeline/lambdas/summarize_news/handler.py` (뉴스 요약), `backend/app/worker.py` (AI 리포트) |
| 인증 | AWS IAM 역할 (별도 API 키 불필요) |

### 모델 ID 설정

모델 ID는 Secrets Manager에서 관리합니다.

```
Secrets Manager 경로: homelens/{env}/bedrock/config
```

```json
{
  "model_id": "eu.anthropic.claude-sonnet-4-6"
}
```

시크릿이 없으면 코드 내 기본값 `eu.anthropic.claude-sonnet-4-6`을 사용합니다.

### 사용 1 — 뉴스 AI 요약

**호출 위치:** `summarize_news/handler.py`

**프롬프트**

```
다음 부동산 뉴스를 1~2줄로 간결하게 요약해주세요.
핵심 내용만 포함하고, 투자 권유나 단정적 표현은 피해주세요.

제목: {title}
내용: {description}

요약:
```

**요청 파라미터**

```json
{
  "anthropic_version": "bedrock-2023-05-31",
  "max_tokens": 200,
  "messages": [{"role": "user", "content": "..."}]
}
```

**결과 저장:** `news.summary` 컬럼에 upsert

### 사용 2 — AI 분석 리포트 생성

**호출 위치:** `backend/app/worker.py` (Celery Task)

**입력 데이터 (3종 수집 후 Bedrock 호출)**

| 데이터 | 수집 출처 |
|--------|-----------|
| 가격 데이터 | `price_trends` 테이블 (3개월) |
| 뉴스·이슈 | 네이버 뉴스 API 실시간 조회 |
| 주변 인프라 | 카카오 로컬 API (반경 1,500m) |

**리포트 생성 흐름**

```
SQS 메시지 수신 (report_id, region_id, lat, lng)
    └→ Celery Worker
        ├→ 뉴스·이슈 수집 (네이버 API)
        ├→ 인프라 수집 (카카오 API)
        ├→ 가격 데이터 조회 (DB)
        └→ Bedrock 호출 → reports / report_sections 테이블 저장
```

**진행률 업데이트**

| 단계 | progress_pct |
|------|-------------|
| SQS 수신 | 10% |
| 뉴스·인프라 수집 완료 | 70~80% |
| 가격 데이터 조회 완료 | 90% |
| Bedrock 응답 + DB 저장 완료 | 100% |

**리포트 섹션 구조 (report_sections 테이블)**

```json
{
  "sections": [
    {
      "sectionKey": "price_trend",
      "sectionTitle": "가격 동향",
      "content": "...",
      "sortOrder": 1
    }
  ],
  "summary": "전체 요약 텍스트",
  "disclaimer": "본 리포트는 참고용입니다."
}
```

---

## 6. 카카오 로컬 API

### 개요

| 항목 | 내용 |
|------|------|
| 제공처 | Kakao Developers (developers.kakao.com) |
| 호출 위치 | `backend/app/services/map.py` |
| 용도 | 아파트 주변 인프라(지하철·마트·학교·백화점·병원) 검색 |
| 응답 형식 | JSON |

### 인증

```
Header: Authorization: KakaoAK {REST API 키}
```

Secrets Manager 경로: `homelens/{env}/kakao` (환경변수: `KAKAO_SECRET_NAME`)

```json
{
  "rest_api_key": "..."
}
```

### 엔드포인트

| 검색 방식 | URL | 용도 |
|-----------|-----|------|
| 카테고리 검색 | `https://dapi.kakao.com/v2/local/search/category.json` | 지하철, 마트, 학교 |
| 키워드 검색 | `https://dapi.kakao.com/v2/local/search/keyword.json` | 백화점, 병원 |

### 카테고리 코드

| 인프라 유형 | 카테고리 코드 | 검색 방식 |
|-------------|--------------|-----------|
| 지하철역 | `SW8` | 카테고리 |
| 대형마트 | `MT1` | 카테고리 |
| 학교 | `SC4` | 카테고리 |
| 백화점 | — | 키워드 (브랜드명) |
| 병원 | — | 키워드 (종합병원·대학병원) |

### 요청 파라미터 (카테고리 검색)

| 파라미터 | 설명 | 기본값 |
|----------|------|--------|
| `category_group_code` | 카테고리 코드 | |
| `y` | 위도 | |
| `x` | 경도 | |
| `radius` | 검색 반경 (m) | `1500` |
| `size` | 결과 수 | `15` |
| `sort` | 정렬 | `distance` |

### 인프라별 검색 설정

| 유형 | 반경 | 최대 반환 수 | 필터링 규칙 |
|------|------|-------------|------------|
| 지하철 (`subway`) | 1,500m | 3개 | — |
| 대형마트 (`mart`) | 1,500m | 2개 | 이마트24·익스프레스·슈퍼 제외 |
| 백화점 (`department`) | 1,500m | 1개 | 6대 브랜드만 |
| 병원 (`hospital`) | 1,500m | 2개 | 종합병원·대학병원·요양병원만 |
| 학교 (`school`) | 1,500m | 5개 | 대학교 제외, 초·중·고 각 1개씩 |

### 응답 필드

```json
{
  "documents": [
    {
      "id": "12345678",
      "place_name": "이마트 역삼점",
      "category_name": "가정,생활 > 슈퍼마켓,편의점 > 대형마트",
      "address_name": "서울 강남구 역삼동 123",
      "x": "127.0374",
      "y": "37.5001",
      "distance": "350"
    }
  ]
}
```

### 검색 결과 활용

- AI 리포트 생성 시 주변 인프라 정보로 활용 (반경 1,500m 내 인프라 목록)
- `GET /places/apartments/{apt_seq}` API 응답에 인프라 마커 포함

---

## 시크릿 관리 일람

모든 외부 API 키는 AWS Secrets Manager에서 관리합니다. `.env`에 키를 직접 저장하지 않습니다.

| API | Secrets Manager 경로 | 키 필드 | 환경변수 (로컬 fallback) |
|-----|---------------------|---------|------------------------|
| 국토부 실거래가 | `homelens/{env}/molit/real-estate-api` | `api_key` | `MOLIT_API_KEY` |
| 국토부 공동주택 단지 | `homelens/{env}/molit/real-estate-api` | `api_key` (실거래가와 공유) | `MOLIT_API_KEY` |
| 네이버 뉴스 | `homelens/{env}/naver/news-api` | `client_id`, `client_secret` | `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` |
| 도로명주소 | `homelens/{env}/mois` | `service_key` | `JUSO_API_KEY` |
| AWS Bedrock | `homelens/{env}/bedrock/config` | `model_id` | — (IAM 역할 사용) |
| 카카오 (지도/단지) | `homelens/{env}/kakao/map-api` | `rest_api_key` | `KAKAO_API_KEY` |

### 로컬 개발 시 키 설정

로컬 환경에서는 `backend/.env`에 환경변수로 설정합니다.

```dotenv
MOLIT_API_KEY=...
NAVER_CLIENT_ID=...
NAVER_CLIENT_SECRET=...
JUSO_API_KEY=...
KAKAO_API_KEY=...
```

### 프로덕션 시크릿 등록 예시

```bash
# 네이버 뉴스 API 키 등록
aws secretsmanager put-secret-value \
  --secret-id homelens/prod/naver/news-api \
  --secret-string '{"client_id":"...","client_secret":"..."}'

# 카카오 API 키 등록
aws secretsmanager put-secret-value \
  --secret-id homelens/prod/kakao \
  --secret-string '{"rest_api_key":"..."}'
```

> `{env}` 값: 로컬 개발 = `dev`, 프로덕션 = `prod`
