# 외부 API 연동
 
> HomeLens AI · API 위키 · 최종 수정: 2026-04-30
 
---
 
## 1. 공통 원칙
 
> 아래 규칙은 모든 외부 API 연동에 예외 없이 적용된다.
 
- **백엔드 프록시 필수**: 모든 외부 API는 백엔드(FastAPI)에서 프록시 처리한다. 클라이언트(앱)에 외부 API 키 및 원본 응답을 직접 노출하지 않는다.
- **API Key 관리**: 외부 API 키는 코드에 하드코딩 금지. 반드시 AWS Secrets Manager에서 런타임에 참조한다.
- **저작권 준수**: 뉴스 기사 원문 미전재. 제목 · AI 요약 · 원문 링크만 제공한다.
- **클라이언트 인증**: 내부 API 호출 시 `X-API-KEY` 헤더 인증 필수.
- **외부 API 오류 응답**: 외부 API 연결 실패 시 `503 EXTERNAL_API_ERROR` 반환. 클라이언트는 '데이터를 불러오지 못했습니다' 안내 메시지를 표시한다.
### Secrets Manager 경로 규칙
 
```
homelens/{env}/{provider}/{key-name}
 
예시)
homelens/prod/kakao/map-api
homelens/dev/naver/news-api
homelens/staging/molit/real-estate-api
```
 
`{env}` = `dev` | `staging` | `prod`
 
---
 
## 2. API 목록 개요
 
| API | 제공기관 | 신청 상태 | 호출 주체 | 갱신 주기 |
|---|---|---|---|---|
| 아파트 매매 실거래가 API | 국토교통부 | 발급 완료 | Lambda (`molit-price-ingest`) | 월 1~2회 |
| 아파트 전/월세 실거래가 API | 국토교통부 | 발급 완료 | Lambda (`molit-price-ingest`) | 월 1~2회 |
| 도로명주소 API | 행정안전부 | 발급 완료 | FastAPI | 실시간 (검색 요청 시) |
| 카카오맵 API | 카카오 | 발급 완료 | FastAPI | 실시간 (검색 요청 시) |
| 네이버 부동산 뉴스 API | 네이버 | 발급 완료 | Lambda (`news-collector`) | 1일 1회 (매일 새벽) |
 
---
 
## 3. 국토부 아파트 매매 실거래가 API
 
### 기본 정보
 
| 항목 | 내용 |
|---|---|
| 제공기관 | 국토교통부 공공데이터포털 |
| 신청 상태 | 발급 완료 |
| API Key 저장 위치 | `homelens/{env}/molit/real-estate-api` |
| 호출 주체 | Lambda — `molit-price-ingest` |
| 갱신 주기 | 월 1~2회 (국토부 데이터 업데이트 기준) |
| 캐시 무효화 기준 | `dataBaseDate` 변경 감지 시 `price_snapshots` / `price_stats` UPSERT 및 Redis 키 삭제 |
 
### 연결 내부 API
 
| 내부 엔드포인트 | 용도 |
|---|---|
| `GET /analysis/price` | 검색 결과 화면 매매 평균가 표시 (FR-02) |
| `GET /analysis/price/trend` | 가격 분석 탭 기간별 추이 차트 (FR-05) |
| `GET /analysis/price/stats` | 최저 / 평균 / 최고가 통계 (FR-05) |
| `GET /map/price-layer` | 메인 지도 '매매 거래량' 탭 색상 레이어 (FR-08) |
 
### 저장 테이블
 
- `price_snapshots` — 지역별 가격 현황 스냅샷 (`avg_sale_price`, `recent_trade_count` 등)
- `price_trends` — 월별 매매 가격 추이 (`deal_type: sale`)
- `price_stats` — 기간별 최저 / 평균 / 최고가 통계
### 주의사항
 
- `dataBaseDate` 동일 조건 재수집 시 INSERT가 아닌 UPSERT 처리 (`region_id + data_base_date` UNIQUE 인덱스)
- Lambda timeout 900s (Lambda 최대값) 적용 — 대용량 데이터 수집 시 시간 초과 방지
- 수집 원본 JSON은 S3에 백업 보관 (DB 저장 실패 시 복구용)
---
 
## 4. 국토부 아파트 전/월세 실거래가 API
 
### 기본 정보
 
| 항목 | 내용 |
|---|---|
| 제공기관 | 국토교통부 공공데이터포털 |
| 신청 상태 | 발급 완료 |
| API Key 저장 위치 | `homelens/{env}/molit/real-estate-api` (매매 API와 동일 시크릿) |
| 호출 주체 | Lambda — `molit-price-ingest` |
| 갱신 주기 | 월 1~2회 (국토부 데이터 업데이트 기준) |
| 캐시 무효화 기준 | 매매 API와 동일 — `dataBaseDate` 변경 시 연동 |
 
### 연결 내부 API
 
| 내부 엔드포인트 | 용도 |
|---|---|
| `GET /analysis/price` | 전세 / 월세 평균가 표시 (`dealType: jeonse`, `monthly`) |
| `GET /analysis/price/stats` | 전세 / 월세 기간별 통계 |
 
### 저장 테이블
 
- `price_snapshots` — `avg_jeonse_price`, `avg_monthly_rent`, `avg_monthly_deposit`, `jeonse_ratio` 컬럼
- `price_trends` — 월별 전세 / 월세 추이 (`deal_type: jeonse | monthly`)
- `price_stats` — 전세 / 월세 기간별 통계
### 주의사항
 
- 매매 API와 동일한 Lambda 함수(`molit-price-ingest`)에서 통합 처리한다.
- 전세가율(`jeonse_ratio`) 계산은 수집 후 백엔드에서 산출 (`avg_jeonse_price / avg_sale_price`).
- 메인 지도 '전세가율' 탭(`FR-08`) 및 '월세 부담 낮은 곳' 탭에 활용.
---
 
## 5. 도로명주소 API (행정안전부)
 
### 기본 정보
 
| 항목 | 내용 |
|---|---|
| 제공기관 | 행정안전부 |
| 신청 상태 | 발급 완료 |
| API Key 저장 위치 | *(행정안전부 API Key — Secrets Manager 경로 추후 확정)* |
| 호출 주체 | FastAPI (검색 요청 시 실시간 프록시) |
| 갱신 주기 | 실시간 (사용자 검색 요청 시마다 호출) |
| 캐시 | Redis에 검색 결과 단기 캐시 적용 권장 (동일 키워드 반복 요청 대응) |
 
### 연결 내부 API
 
| 내부 엔드포인트 | 용도 |
|---|---|
| `GET /regions/search` | 구 · 동 검색 자동완성 (FR-01). 지역명 → 법정동 코드 변환 |
 
### 처리 흐름
 
```
클라이언트 검색 입력 (최소 1자)
  → GET /regions/search?q={keyword}
  → FastAPI: 도로명주소 API 프록시 호출
  → 법정동 코드 → 서비스 내부 regionId 변환
  → 자동완성 결과 최대 10건 반환
```
 
### 저장 테이블
 
- `regions` — `legal_dong_code` 컬럼에 법정동 코드 저장 (국토부 API 내부 연동용)
### 주의사항
 
- 자동완성 응답 목표: **500ms 이내 (95% 요청)**. Redis 캐시로 반복 요청 최적화.
- 카카오맵 API와 함께 `/regions/search` 엔드포인트에서 복합 처리 (행정구역 + 단지명 동시 검색).
---
 
## 6. 카카오맵 API
 
### 기본 정보
 
| 항목 | 내용 |
|---|---|
| 제공기관 | 카카오 |
| 신청 상태 | 발급 완료 |
| API Key 저장 위치 | `homelens/{env}/kakao/map-api` (REST API Key, JavaScript API Key) |
| 호출 주체 | FastAPI (장소 검색 프록시) / React Native WebView (지도 렌더링) |
| 갱신 주기 | 실시간 (검색 요청 시) / 지도 렌더링은 클라이언트 WebView에서 처리 |
| 캐시 | `places` 테이블 및 `map_markers` 테이블에 검색 결과 캐시 |
 
### 연결 내부 API
 
| 내부 엔드포인트 | 용도 |
|---|---|
| `GET /places/search` | 아파트 단지명 검색 (FR-01), 주변 인프라 검색 (FR-04) |
| `GET /map/markers` | 지도 마커 데이터 — 아파트 / 지하철 / 학교 / 마트 / 병원 (FR-03) |
| `GET /map/price-layer` | 메인 지도 가격 레이어 색상 데이터 (FR-08) |
 
### 지도 렌더링 방식
 
카카오맵 JavaScript API는 웹 기반으로 제공되므로 **React Native WebView**를 통해 앱 내부에 삽입한다.
 
```
React Native 앱
  └─ WebView
       └─ 카카오맵 JavaScript API (HTML/JS)
            ├─ 지도 렌더링
            ├─ 인프라 마커 표시 (지하철/학교/마트/병원)
            └─ 메인 지도 탭 버튼 색상 레이어
```
 
### 마커 색상 정책
 
| 인프라 종류 | 마커 색상 |
|---|---|
| 지하철역 | 파랑 |
| 학교 | 초록 |
| 병원 | 빨강 |
| 마트 | 주황 |
 
### 저장 테이블
 
- `places` — 카카오맵 장소 검색 결과 캐시 (`kakao_place_id`, `place_type`, `distance_m` 등)
- `map_markers` — 지도 마커 렌더링 전용 최적화 캐시 (`trade_count`, `jeonse_ratio` 포함)
### 주의사항
 
- REST API Key는 FastAPI 프록시용, JavaScript API Key는 WebView 지도 렌더링용으로 용도가 다르다. 두 키 모두 `homelens/{env}/kakao/map-api` 시크릿에 함께 저장.
- 클라이언트에 REST API Key 노출 금지. JavaScript API Key는 WebView 내 HTML에서 사용되므로 도메인 제한 설정 필수.
- 위치 권한 미동의 시 서울 중심 좌표를 기본값으로 사용.
- 주변 인프라 검색 기본 반경: **1000m** (`infraRadius` 파라미터 기본값).
---
 
## 7. 네이버 부동산 뉴스 API
 
### 기본 정보
 
| 항목 | 내용 |
|---|---|
| 제공기관 | 네이버 |
| 신청 상태 | 발급 완료 |
| API Key 저장 위치 | `homelens/{env}/naver/news-api` (Client ID / Secret) |
| 호출 주체 | Lambda — `news-collector` |
| 갱신 주기 | 1일 1회 (매일 새벽 배치, AI 요약 포함) |
| 캐시 | `news` / `issues` 테이블 저장 후 Redis 캐시 |
 
### 연결 내부 API
 
| 내부 엔드포인트 | 용도 |
|---|---|
| `GET /news/highlights` | 메인화면 주요 부동산 뉴스 목록 (FR-09) |
| `GET /analysis/issues` | 지역별 이슈 / 뉴스 분석 탭 (FR-06) |
 
### 수집 및 처리 흐름
 
```
EventBridge (매일 새벽)
  → Lambda: news-collector
      └─ 네이버 뉴스 API 호출 (부동산 관련 기사 수집)
      └─ 원본 S3 저장
  → Lambda: news-summarizer-trigger
      └─ 기사 단위 SQS news-summary-queue 메시지 발행
  → Celery Worker
      └─ Bedrock(Claude) 호출 → AI 요약문 1~2줄 생성
      └─ news 테이블 저장 (title / summary / url / source / published_at)
      └─ news_keywords, news_regions 연결 처리
```
 
### 저장 테이블
 
- `news` — 뉴스 원문 메타 + AI 요약문
- `news_keywords` — 뉴스별 키워드 목록
- `news_regions` — 뉴스 ↔ 지역 N:M 연결
- `issues` — 지역별 통합 이슈 타임라인 (뉴스 기반 가공)
### 주의사항
 
> **저작권 준수 필수**: 기사 원문 미전재. 제목 · AI 요약 · 원문 링크만 제공한다. 본문 전체를 DB에 저장하거나 클라이언트에 노출하지 않는다.
 
- `issues.type` Enum에서 `development` 제외 (개발계획 이슈는 2차 이후 도입).
- AI 요약 실패 시 `issues.summary` null 허용. Celery retry 정책 적용.
- 뉴스 카테고리: `policy` | `market` | `development` | `law`
---
 
## 8. 에러 처리 & 재시도
 
### 에러 코드
 
| Status | errorCode | 상황 |
|---|---|---|
| `503` | `EXTERNAL_API_ERROR` | 외부 공공 API 연결 실패 |
| `429` | `RATE_LIMIT_EXCEEDED` | 내부 API 호출 한도 초과 (분당 5회 / 일 20회) |
 
### 재시도 흐름
 
```
외부 API 호출 실패
  → Step Functions 자동 재시도
  → 반복 실패 시 SQS external-api-retry-queue 이동
  → maxReceiveCount(5회) 초과 시 DLQ 보관
  → 팀 알림 수신 → 원인 확인 후 수동 재처리 또는 폐기
```
 
### 클라이언트 에러 처리 정책
 
| 상황 | 클라이언트 표시 |
|---|---|
| 외부 API 오류 (`503`) | '데이터를 불러오지 못했습니다' 안내 메시지 |
| 거래 데이터 없음 | '최근 거래 데이터 없음' 표시 |
| 지원 범위 외 지역 (`422`) | 서울 외 지역 요청 차단 |
 
---
 
## 9. 2차 MVP 이후 연동 예정 API
 
> 아래 API는 MVP 1순위에서 제외되었으며, 2차 이후 상권 분석 · 개발계획 이슈 기능 도입 시 연동한다.
 
| API | 제공기관 | 용도 | 연계 기능 |
|---|---|---|---|
| 소상공인진흥공단 상가 API | 소상공인진흥공단 | 업종 분포, 경쟁도, 상권 활성도 데이터 수집 | FR-17 상권 분석 |
| 국토교통부 도시계획 API | 국토교통부 | 개발계획 이슈 수집 | `issues.type: development` 도입 시 |
 