# 📡 API 명세서
 
> **버전** v2.0 · **작성일** 2026-04-23
> **Base URL** `https://api.homelens.ai/api/v1` · **인증** `X-API-KEY` 헤더 필수
 
---
 
## 목차
 
1. 공통 규격
2. 엔드포인트 목록
3. 필터 파라미터
4. 외부 API 연동
---
 
## 1. 공통 규격
 
### 환경별 Base URL
 
| 환경 | URL |
|------|-----|
| Production | `https://api.homelens.ai/api/v1` |
| Staging | `https://staging-api.homelens.ai/api/v1` |
| Local | `http://localhost:8080/api/v1` |
 
### 인증
 
| 헤더 | 필수 | 설명 |
|------|------|------|
| `X-API-KEY` | ✓ | 발급된 API Key. 모든 요청에 포함 |
| `Content-Type` | ✓ | `application/json` (POST/PUT 시) |
| `Accept-Language` | - | `ko` 고정 (생략 시 자동 적용) |
 
### 공통 응답 구조
 
```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "meta": { "cursor": "...", "hasNext": false, "total": 100 }
}
```
 
### 에러 코드
 
| HTTP | errorCode | 설명 |
|------|-----------|------|
| 400 | `INVALID_PARAMETER` | 파라미터 누락 또는 형식 오류 |
| 401 | `INVALID_API_KEY` | API Key 미제공 또는 유효하지 않음 |
| 404 | `RESOURCE_NOT_FOUND` | 요청한 지역/리소스 없음 |
| 409 | `REPORT_ALREADY_EXISTS` | 동일 조건 리포트 존재 (재사용 권장) |
| 422 | `UNSUPPORTED_REGION` | 지원 범위 외 지역 |
| 429 | `RATE_LIMIT_EXCEEDED` | 분당 5회 / 일 20회 초과 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |
| 503 | `EXTERNAL_API_ERROR` | 외부 공공 API 연결 실패 |
 
### Rate Limit
 
분당 5회 / 일 20회 (API Key 단위)
응답 헤더: `X-RateLimit-Remaining`, `X-RateLimit-Reset`
 
### RegionID 체계
 
프론트엔드는 `regionId` 단일 값만 사용. 백엔드가 법정동 코드·좌표·외부 API를 내부 처리.
- 형식 예시: `REGION_11680_DONG_001` (서울특별시 성동구 성수1가1동)
---
 
## 2. 엔드포인트 목록
 
### 메인화면
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| GET | `/regions/search` | 지역명 자동완성 검색 |
| GET | `/places/search` | 건물명/아파트/상가 장소 검색 |
| GET | `/news/highlights` | 부동산 뉴스 하이라이트 |
| GET | `/policy/highlights` | 정책/법안 하이라이트 |
 
### 지역 기본 정보
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| GET | `/regions/{regionId}` | 지역 기본 정보 조회 |
| GET | `/locations/{locationId}` | 건물/단지 위치 정보 조회 |
 
### 분석
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| GET | `/analysis/summary` | 모드별 종합 요약 (실거주/투자/상가창업) |
| GET | `/analysis/price` | 가격 분석 (현황) |
| GET | `/analysis/price/trend` | 가격 추이 (월별 차트용) |
| GET | `/analysis/price/stats` | 가격 통계 (최저/평균/최고) |
| GET | `/analysis/commercial` | 상권 분석 |
| GET | `/analysis/commercial/competitors` | 상권 경쟁자 분석 |
| GET | `/analysis/commercial/density` | 상권 밀집도 히트맵 |
| GET | `/analysis/issues` | 이슈/뉴스 분석 |
| GET | `/analysis/developments` | 개발계획 조회 |
| GET | `/analysis/decision` | 종합 판단 |
 
### 지도 시각화
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| GET | `/map/markers` | 아파트/상가 지도 마커 |
| GET | `/map/commercial-heatmap` | 상권 밀집도 히트맵 |
| GET | `/map/issues` | 개발계획/이슈 아이콘 |
| GET | `/map/price-layer` | 가격 색상 레이어 |
 
### AI 리포트 · 질의응답
 
AI 리포트는 비동기 3단계 방식으로 동작합니다.
 
```
1단계: POST /reports              → reportId 반환 (status: pending)
2단계: GET  /reports/{id}/status  → Polling (2~3초 간격)
3단계: GET  /reports/{id}         → 완료 후 전체 결과 조회
```
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| POST | `/reports` | AI 리포트 생성 요청 |
| GET | `/reports/{reportId}/status` | 리포트 생성 상태 조회 |
| GET | `/reports/{reportId}` | 리포트 결과 조회 |
| POST | `/chat/questions` | AI 자유 질의응답 |
 
### 용어 설명
 
| Method | 엔드포인트 | 설명 |
|--------|-----------|------|
| GET | `/glossary/{term}` | 용어 단건 조회 |
| GET | `/glossary/search` | 용어 검색 |
 
---
 
## 3. 필터 파라미터
 
### 실거주 모드 (`mode=live`)
 
| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `dealType` | Enum | `sale` \| `jeonse` \| `monthly` \| `all` |
| `budget` | Long | 예산 (원 단위) |
| `householdType` | Enum | `single` \| `couple` \| `family` |
| `commuteType` | Enum | `car` \| `transit` \| `walk` |
| `livingRadius` | Integer | 생활 반경 m (300 \| 500 \| 1000 \| 3000) |
 
### 투자 모드 (`mode=invest`)
 
| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `dealType` | Enum | `sale` \| `jeonse` \| `monthly` \| `all` |
| `period` | Enum | 분석 기간: `1y` \| `3y` \| `5y` |
| `risk` | Enum | 위험 성향: `low` \| `medium` \| `high` |
 
### 상가창업 모드 (`mode=commercial`)
 
| 파라미터 | 타입 | 설명 |
|----------|------|------|
| `industry` | String | 업종 코드 (예: `cafe`, `restaurant`) |
| `radius` | Integer | 분석 반경 m (기본 500, 최대 2000) |
| `maxRent` | Long | 최대 임대료 예산 (원/월) |
| `operatingHours` | Enum | `morning` \| `lunch` \| `evening` \| `night` |
| `hasExperience` | Boolean | 창업 경험 여부 |
 
---
 
## 4. 외부 API 연동
 
모든 외부 API는 백엔드에서 프록시 처리. 클라이언트에 원본 키 미노출.
 
| 외부 API | 연동 엔드포인트 |
|----------|----------------|
| 국토부 실거래가 (매매/전세/월세) | `/analysis/price`, `/analysis/price/trend` |
| 국토부 개별공시지가 | `/analysis/price/stats` |
| 도로명주소 API (행정안전부) | `/regions/search` |
| 카카오맵 API | `/places/search`, `/map/*` |
| 소상공인진흥공단 상가정보 | `/analysis/commercial`, `/map/commercial-heatmap` |
| 국토교통부 도시계획 API | `/analysis/developments`, `/map/issues` |
| 네이버 뉴스 API | `/news/highlights`, `/analysis/issues` |