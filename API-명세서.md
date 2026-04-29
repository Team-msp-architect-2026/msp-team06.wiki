# 📡 API 명세서
 
공공데이터·지도·뉴스를 결합한 AI 부동산 정보 플랫폼 **HomeLens AI**의 API 명세 문서입니다.  
화면 구성은 [화면 명세서](화면-명세서) · 데이터 구조는 [ERD 설계서](ERD-설계서) 참고
 
> **버전:** v4.0 · **Base URL:** `https://api.homelens.ai/api/v1`  
> **인증:** 모든 요청 헤더에 `X-API-KEY: {발급키}` 필수  
> **Rate Limit:** 분당 5회 / 일 20회
 
---
 
## 공통 응답 구조
 
```json
{ "success": true, "data": { }, "error": null, "meta": { "cursor": "", "hasNext": true } }
```
 
---
 
## API 목록
 
| Method | 엔드포인트 | 설명 | 기능 |
|--------|-----------|------|------|
| `GET` | `/regions/search` | 지역 검색 (자동완성) | FR-01 |
| `GET` | `/places/search` | 장소 검색 (아파트/단지) | FR-01, FR-04 |
| `GET` | `/news/highlights` | 부동산 뉴스 하이라이트 | FR-09 |
| `GET` | `/map/price-layer` | 지도 가격 레이어 | FR-08 |
| `GET` | `/regions/{regionId}` | 지역 기본 정보 | - |
| `GET` | `/locations/{locationId}` | 단지·건물 위치 정보 | FR-02 |
| `GET` | `/analysis/price` | 가격 현황 (최신) | FR-02, FR-05 |
| `GET` | `/analysis/price/trend` | 월별 가격 추이 | FR-05 |
| `GET` | `/analysis/price/stats` | 기간별 가격 통계 | FR-05 |
| `GET` | `/analysis/issues` | 이슈/뉴스 분석 | FR-06 |
| `GET` | `/map/markers` | 지도 마커 | FR-03, FR-04 |
| `POST` | `/reports` | AI 리포트 생성 요청 | FR-07 |
| `GET` | `/reports/{reportId}/status` | 생성 상태 조회 (Polling) | FR-07 |
| `GET` | `/reports/{reportId}` | 리포트 결과 조회 | FR-07 |
 
---
 
## API 상세
 
### GET /regions/search
지역 자동완성. `q` 최소 1자 입력 시 최대 10건 반환.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `q` | ✅ | 검색 키워드. 예: `아현동`, `마포래미안` |
| `limit` | - | 최대 건수 (기본 10, 최대 20) |
| `cursor` | - | 페이지네이션 커서 |
 
반환: `regionId` · `name` · `fullAddress` · `propertyType` · `lat` · `lng`
 
---
 
### GET /places/search
아파트·단지 장소 검색. 주변 인프라 검색(FR-04)에도 동일 엔드포인트 활용.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `q` | ✅ | 검색 키워드 |
| `type` | - | `apartment` \| `all` (기본 `all`) |
| `lat` / `lng` | - | 현재 위치 (근처 우선 정렬) |
| `limit` | - | 최대 건수 (기본 10, 최대 20) |
 
반환: `placeId` · `regionId` · `name` · `address` · `propertyType` · `lat` · `lng`
 
---
 
### GET /news/highlights
메인화면 뉴스 카드. 네이버 뉴스 수집 후 AI 요약.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `limit` | - | 기본 10, 최대 20 |
| `category` | - | `all` \| `policy` \| `market` \| `development` \| `law` |
| `cursor` | - | 페이지네이션 커서 |
 
반환: `newsId` · `title` · `summary` · `source` · `url` · `publishedAt` · `category`
 
> ⚠️ 기사 원문 미전재. 제목·AI 요약·원문 링크만 제공
 
---
 
### GET /map/price-layer
메인 지도 탭 버튼 색상 레이어 데이터.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `type` | - | `sale_count` \| `jeonse_ratio` \| `monthly_burden` (기본 `sale_count`) |
 
반환: `zones[].zoneId` · `lat` · `lng` · `value` · `priceGrade`(1~5) · `dataBaseDate`
 
---
 
### GET /regions/{regionId}
지역 메타 정보 조회.
 
반환: `regionId` · `name` · `fullAddress` · `legalDongCode` · `lat` · `lng` · `propertyType` · `sourceType`
 
---
 
### GET /locations/{locationId}
단지·건물 위치 정보. 검색결과 화면 한 줄 설명 데이터 소스.
 
반환: `locationId` · `name` · `address` · `lat` · `lng` · `floors` · `buildYear` · `totalHouseholds`
 
---
 
### GET /analysis/price
가격 현황 최신 스냅샷. 검색결과 가격표 + 가격분석 탭.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `dealType` | - | `sale` \| `jeonse` \| `monthly` \| `all` (기본 `all`) |
 
반환: `avgSalePrice` · `avgJeonsePrice` · `avgMonthlyRent` · `avgMonthlyDeposit` · `jeonseRatio` · `recentTradeCount` · `priceStabilityGrade` · `priceLevel` · `dataBaseDate`
 
---
 
### GET /analysis/price/trend
가격 분석 탭 꺾은선 차트 데이터.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `period` | - | `1m` \| `3m` \| `1y` (기본 `1y`) |
| `dealType` | - | `sale` \| `jeonse` \| `monthly` \| `all` |
 
반환: `trend[].month` · `avgPrice` · `tradeCount` · `changeRate1m` · `changeRate3m` · `changeRate1y` · `dataBaseDate`
 
---
 
### GET /analysis/price/stats
가격 분석 탭 최저·평균·최고 통계 카드.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `dealType` | - | `sale` \| `jeonse` \| `monthly` \| `all` |
| `period` | - | `1m` \| `3m` \| `1y` (기본 `1m`) |
 
반환: `minPrice` · `avgPrice` · `maxPrice` · `totalTradeCount` · `recentTradeCount` · `tradeSignal`(`active` \| `normal` \| `low`) · `dataBaseDate`
 
---
 
### GET /analysis/issues
이슈 분석 탭. 시간 역순 목록, 무한 스크롤.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `limit` | - | 기본 20 |
| `cursor` | - | 페이지네이션 커서 |
 
반환: `items[].issueId` · `type`(`news`\|`policy`\|`traffic`) · `title` · `summary` · `impactType`(`positive`\|`negative`\|`neutral`) · `publishedAt` · `url`
 
---
 
### GET /map/markers
지도 아파트 마커 + 주변 인프라 마커.
 
| 파라미터 | 필수 | 설명 |
|---------|------|------|
| `regionId` | ✅ | 서비스 내부 지역 ID |
| `type` | - | `apartment` \| `infra` \| `all` (기본 `all`) |
| `infraRadius` | - | 인프라 검색 반경 미터 (기본 `1000`) |
 
반환: `markers[].markerId` · `name` · `lat` · `lng` · `markerType` · `avgPrice`(apartment) · `distanceM`(infra)
 
| `markerType` | 색상 |
|-------------|------|
| `apartment` | 기본 |
| `subway` | 🔵 파랑 |
| `school` | 🟢 초록 |
| `mart` | 🟠 주황 |
| `hospital` | 🔴 빨강 |
 
---
 
### AI 리포트 API (FR-07)
 
비동기 생성. **스트리밍 미지원.** Polling 권장 간격 2~3초.
 
```mermaid
sequenceDiagram
    participant 앱
    participant 서버
    앱->>서버: POST /reports { regionId }
    서버-->>앱: reportId, status: pending
    loop Polling 2~3초
        앱->>서버: GET /reports/{reportId}/status
    end
    서버-->>앱: status: completed
    앱->>서버: GET /reports/{reportId}
    서버-->>앱: 리포트 전체 내용
```
 
**POST /reports**  
Request: `{ "regionId": "..." }`  
Response: `reportId` · `status`(`pending`\|`cached`) · `estimatedSeconds`
 
> ⚠️ 동일 `regionId + dataBaseDate` 리포트 존재 시 `409` 반환 → 캐시 `reportId`로 바로 결과 조회
 
**GET /reports/{reportId}/status**  
Response: `status`(`pending`\|`processing`\|`completed`\|`failed`) · `progressPct` · `failReason`
 
**GET /reports/{reportId}**  
Response: `summary` · `sections[]`(`price_trend`\|`life_env`\|`local_issues`\|`overall`) · `disclaimer` · `dataBaseDate`
 
> ⚠️ `disclaimer` 화면 하단 **필수 표시**
 
---
 
## 에러 코드
 
| Status | errorCode | 설명 |
|--------|-----------|------|
| 400 | `INVALID_PARAMETER` | 파라미터 누락 또는 형식 오류 |
| 401 | `INVALID_API_KEY` | API Key 없거나 유효하지 않음 |
| 404 | `RESOURCE_NOT_FOUND` | 요청한 지역/리소스 없음 |
| 409 | `REPORT_ALREADY_EXISTS` | 동일 조건 리포트 존재 → 캐시 재사용 |
| 422 | `UNSUPPORTED_REGION` | 서울 외 지역 요청 |
| 429 | `RATE_LIMIT_EXCEEDED` | 호출 한도 초과 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |
| 503 | `EXTERNAL_API_ERROR` | 외부 공공 API 연결 실패 |
 
---
 
## 외부 API 연동
 
> 모든 외부 API는 백엔드 프록시 처리. 클라이언트에 키 직접 노출 금지.
 
| 외부 API | 활용 내부 API |
|---------|--------------|
| 국토부 매매 실거래가 | `/analysis/price` `/analysis/price/trend` `/analysis/price/stats` `/map/price-layer` |
| 국토부 전세/월세 실거래가 | `/analysis/price` `/analysis/price/stats` |
| 도로명주소 API (행정안전부) | `/regions/search` |
| 카카오맵 API | `/places/search` `/map/markers` |
| 네이버 뉴스 API | `/news/highlights` `/analysis/issues` |
 
---
 
## 변경 이력
 
| 버전 | 날짜 | 내용 |
|------|------|------|
| v1.0 | 2026-04-22 | 최초 작성 |
| v2.0 | 2026-04-23 | API 경로 오류 수정. 신규 엔드포인트 추가 |
| v4.0 | 2026-04-27 | MVP 1순위 전용 재편. `POST /reports` 파라미터 간소화. `/analysis/issues` type에서 `development` 제외 |