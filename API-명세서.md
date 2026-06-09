# HomeLens AI — API 명세서

| 항목 | 내용 |
|------|------|
| **최종 수정일** | 2026-06-09 |
| **Base URL** | `https://api.homelens.ai/api/v1` |
| **인증 방식** | API Key (`X-API-KEY` 헤더) |
| **Rate Limit** | 분당 5회 / 일 20회 |

---

## 목차

1. [개요](#1-개요)
2. [지역 검색](#2-지역-검색)
3. [뉴스](#3-뉴스)
4. [지도](#4-지도)
5. [가격 분석](#5-가격-분석)
6. [이슈](#6-이슈)
7. [리포트](#7-리포트)
8. [에러 코드](#8-에러-코드)
9. [외부 API 매핑](#9-외부-api-매핑)
10. [변경 이력](#10-변경-이력)

---

## 1. 개요

HomeLens AI API는 부동산 분석 서비스를 위한 RESTful API입니다. 모든 요청에는 `X-API-KEY` 헤더가 필요하며, 응답은 JSON 형식입니다.

### 공통 응답 형식

```json
{
  "success": true,
  "data": { ... },
  "error": null
}
```

### 공통 에러 응답 형식

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "ERROR_CODE",
    "message": "에러 메시지"
  }
}
```

---

## 2. 지역 검색

### GET /regions/search

지역명 또는 아파트명으로 자동완성 검색합니다. 동(洞) 단위 검색 시 해당 동의 아파트 목록도 함께 반환합니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `q` | String | ✅ | 검색 키워드 (최소 1자). 예: 마포래미안, 아현동 |
| `limit` | Integer | ❌ | 최대 결과 수 (기본값: 10, 최대: 20) |

**Response**

배열로 반환됩니다.

```json
[
  {
    "regionId": "String",
    "name": "String",
    "fullAddress": "String",
    "propertyType": "complex | area",
    "lat": 0.0,
    "lng": 0.0,
    "aptSeq": "String | null"
  }
]
```

| 필드 | 설명 |
|------|------|
| `regionId` | 아파트: `KAKAO_{id}`, 동 단위: `KAKAO_DONG_{x}_{y}` |
| `propertyType` | `complex` (아파트 단지) 또는 `area` (행정동) |
| `aptSeq` | 국토부 아파트 코드. 미매칭 시 `null` |

---

## 3. 뉴스

### GET /news/highlights

최신 부동산 관련 뉴스를 반환합니다. 카테고리별 최대 1건씩 반환됩니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `limit` | Integer | ❌ | 최대 결과 수 (기본값: 10, 최대: 20) |
| `category` | String | ❌ | `all \| policy \| market \| development \| law` (기본값: all) |
| `region` | String | ❌ | 검색 지역명 (기본값: `서울`) |

**Response**

```json
{
  "items": [
    {
      "newsId": "String",
      "title": "String",
      "summary": "String",
      "source": "String",
      "url": "String",
      "publishedAt": "String",
      "category": "policy | market | development | law",
      "keywords": ["String"] | null
    }
  ]
}
```

> 💡 카테고리별 중복 제거 후 카테고리당 1건만 반환됩니다. cursor 기반 페이지네이션은 미지원입니다.

---

## 4. 지도

### GET /map/price-layer

메인화면 지도 탭 버튼에 사용할 가격 레이어 데이터를 반환합니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `type` | String | ❌ | `sale \| jeonse \| monthly` (기본값: `sale`) |

**Response**

```json
{
  "zones": [
    {
      "zoneId": "String",
      "lat": 0.0,
      "lng": 0.0,
      "value": 0.0,
      "priceGrade": 1,
      "aptName": "String | null",
      "aptSeq": "String | null",
      "kakaoPlaceId": "String | null"
    }
  ],
  "dataBaseDate": "YYYY-MM-DD"
}
```

| 필드 | 설명 |
|------|------|
| `priceGrade` | 1~5 (1=최저, 5=최고). 전체 데이터 5분위 기준 |

---

### GET /map/markers

주변 인프라(지하철, 학교, 마트, 병원) 마커 데이터를 반환합니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `lat` | Float | ✅ | 중심 위도 |
| `lng` | Float | ✅ | 중심 경도 |
| `type` | String | ❌ | `apartment \| infra \| all` (기본값: `all`) |
| `infraRadius` | Integer | ❌ | 검색 반경(m), 기본값: 1000 |

**Response**

```json
{
  "markers": [
    {
      "markerId": "String",
      "name": "String",
      "address": "String",
      "lat": 0.0,
      "lng": 0.0,
      "markerType": "subway | school | mart | hospital | department",
      "avgPrice": 0 | null,
      "priceLevel": "low | avg | high | null",
      "distanceM": 0 | null
    }
  ]
}
```

> 💡 반경 내 해당 카테고리 시설이 없으면 `"반경 내 {카테고리} 없음"` 플레이스홀더 마커가 반환됩니다.

---

## 5. 가격 분석

### GET /analysis/price

특정 지역의 가격 스냅샷(현재 시세 요약)을 반환합니다.  
조회 우선순위: `aptSeq` 기반 DB → `regionId` 기반 DB → 국토부 외부 API

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `lat` | Float | ✅ | 위도 |
| `lng` | Float | ✅ | 경도 |
| `dealYmd` | String | ✅ | 거래 기준 연월 (`YYYYMM`). 외부 API fallback 시 사용 |
| `dealType` | String | ❌ | `sale \| jeonse \| monthly \| all` (기본값: `all`) |
| `regionName` | String | ❌ | 아파트명 필터링용 단지명 |
| `aptSeq` | String | ❌ | 국토부 아파트 코드. 있으면 해당 단지 우선 조회 |

**Response**

```json
{
  "avgSalePrice": 0 | null,
  "avgJeonsePrice": 0 | null,
  "avgMonthlyRent": 0 | null,
  "avgMonthlyDeposit": 0 | null,
  "jeonseRatio": 0.0 | null,
  "recentTradeCount": 0,
  "priceStabilityGrade": "stable | normal | volatile",
  "priceLevel": "low | below_avg | avg | above_avg | high",
  "dataBaseDate": "YYYY-MM-DD"
}
```

---

### GET /analysis/price/trend

특정 지역의 월별 가격 추이를 반환합니다. `aptSeq` 전달 시 아파트 단위 조회를 지원합니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `lat` | Float | ✅ | 위도 |
| `lng` | Float | ✅ | 경도 |
| `period` | String | ❌ | `1m \| 3m \| 1y` (기본값: `1y`) |
| `dealType` | String | ❌ | `sale \| jeonse \| monthly \| all` (기본값: `all`) |
| `regionName` | String | ❌ | 단지명 |
| `aptSeq` | String | ❌ | 국토부 아파트 코드. 아파트 단위 조회 시 사용 |

**Response**

```json
{
  "trend": [
    {
      "month": "YYYY-MM",
      "avgPrice": 0,
      "avgDeposit": 0 | null,
      "dealType": "sale | jeonse | monthly",
      "tradeCount": 0
    }
  ],
  "changeRate1m": 0.0,
  "changeRate3m": 0.0,
  "changeRate1y": 0.0 | null,
  "dataBaseDate": "YYYY-MM-DD"
}
```

> 💡 `avgDeposit`은 `dealType=monthly`(월세) 거래일 때만 값이 반환됩니다.  
> 💡 변동률(`changeRate*`)은 현재 `0.0`으로 반환되며 추후 적용 예정입니다.

---

### GET /analysis/price/stats

특정 지역의 기간별 가격 통계를 반환합니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `lat` | Float | ✅ | 위도 |
| `lng` | Float | ✅ | 경도 |
| `dealYmd` | String | ✅ | 거래 기준 연월 (`YYYYMM`). 외부 API fallback 시 사용 |
| `dealType` | String | ❌ | `sale \| jeonse \| monthly \| all` (기본값: `all`) |
| `period` | String | ❌ | `1m \| 3m \| 1y` (기본값: `1m`) |
| `regionName` | String | ❌ | 단지명 |
| `aptSeq` | String | ❌ | 국토부 아파트 코드 |

**Response**

```json
{
  "minPrice": 0,
  "avgPrice": 0,
  "maxPrice": 0,
  "totalTradeCount": 0,
  "recentTradeCount": 0,
  "tradeSignal": "active | normal | low",
  "dataBaseDate": "YYYY-MM-DD"
}
```

---

## 6. 이슈

### GET /analysis/issues

특정 지역의 뉴스·이슈를 반환합니다. 카테고리 중복 제거 후 최대 5건 반환됩니다.

**Query Parameters**

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `regionId` | String | ✅ | 지역 ID |
| `regionName` | String | ✅ | 지역명 (네이버 뉴스 검색 키워드로 사용) |
| `limit` | Integer | ❌ | 최대 결과 수 (기본값: 20, 실제 최대 5건) |

**Response**

```json
{
  "items": [
    {
      "issueId": "String",
      "type": "news | policy | traffic",
      "title": "String",
      "summary": "String",
      "impactType": "neutral",
      "publishedAt": "String",
      "url": "String | null"
    }
  ]
}
```

> 💡 `impactType`은 현재 `neutral`로 고정됩니다. cursor 기반 페이지네이션은 미지원입니다.

---

## 7. 리포트

AI 리포트는 비동기 방식으로 생성됩니다. Polling 권장 간격: 2~3초.

| 단계 | 요청 | 설명 |
|------|------|------|
| 1 | `POST /reports` | 생성 요청, `reportId` 반환 |
| 2 | `GET /reports/{reportId}/status` | 상태 Polling |
| 3 | `GET /reports/{reportId}` | 완료 후 결과 조회 |

### POST /reports

특정 지역에 대한 AI 분석 리포트 생성을 요청합니다.  
이미 진행 중인 리포트가 있으면 해당 `reportId`를 그대로 반환합니다.

**Request Body**

```json
{
  "regionId": "String",
  "regionName": "String | null",
  "lat": 0.0 | null,
  "lng": 0.0 | null
}
```

**Response**

```json
{
  "reportId": "String",
  "status": "pending | processing | completed | failed",
  "estimatedSeconds": 30,
  "cachedAt": "ISO8601 | null"
}
```

> 💡 `failed` 상태 리포트는 자동 삭제 후 재생성됩니다. `processing` 상태가 10분 초과 시 자동으로 `failed` 처리됩니다.

---

### GET /reports/{reportId}/status

리포트 생성 진행 상태를 확인합니다.

**Path Parameters**

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| `reportId` | String | 리포트 ID |

**Response**

```json
{
  "reportId": "String",
  "status": "pending | processing | completed | failed",
  "progressPct": 0 | null,
  "completedAt": "ISO8601 | null",
  "failReason": "String | null"
}
```

---

### GET /reports/{reportId}

완성된 리포트 전문을 반환합니다. `status`가 `completed`가 아닌 경우 404를 반환합니다.

**Path Parameters**

| 파라미터 | 타입 | 설명 |
|---------|------|------|
| `reportId` | String | 리포트 ID |

**Response**

```json
{
  "reportId": "String",
  "regionId": "String",
  "summary": "String",
  "disclaimer": "String",
  "dataBaseDate": "YYYY-MM-DD",
  "generatedAt": "ISO8601",
  "sections": [
    {
      "sectionKey": "String",
      "sectionTitle": "String",
      "content": "String",
      "sortOrder": 0
    }
  ]
}
```

---

## 8. 에러 코드

| HTTP 상태 | 에러 코드 | 설명 |
|-----------|-----------|------|
| 400 | `INVALID_PARAMETER` | 요청 파라미터 오류 |
| 401 | `UNAUTHORIZED` | API Key 인증 실패 |
| 404 | `NOT_FOUND` | 리소스를 찾을 수 없음 |
| 422 | `UNPROCESSABLE_ENTITY` | 처리할 수 없는 요청 |
| 429 | `RATE_LIMIT_EXCEEDED` | 요청 한도 초과 |
| 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 |
| 503 | `SERVICE_UNAVAILABLE` | 외부 API (국토부·카카오·네이버) 연동 실패 |

---

## 9. 외부 API 매핑

| 기능 | 외부 API | 사용 엔드포인트 |
|------|---------|----------------|
| 지역·아파트 검색 | 카카오 로컬 API (키워드 검색) | `GET /regions/search` |
| 행정동 좌표 변환 | 카카오 로컬 API (주소 검색) | `GET /regions/search` |
| 주변 인프라 검색 | 카카오 로컬 API (카테고리 검색) | `GET /map/markers` |
| 아파트 실거래가 | 국토부 실거래가 API | `GET /analysis/price`, `/trend`, `/stats` |
| 뉴스 수집 | 네이버 뉴스 API | `GET /news/highlights`, `GET /analysis/issues` |

> 💡 모든 외부 API는 백엔드에서 프록시 처리합니다. 클라이언트에 원본 키가 노출되지 않습니다.

---

*© 2026 HomeLens AI. All rights reserved. 본 문서는 내부 개발용으로 외부 배포를 금합니다.*
