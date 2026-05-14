# 🤖 AI 리포트

공공데이터·지도·뉴스를 결합한 AI 부동산 정보 플랫폼 **HomeLens AI**의 AI 리포트 기능을 정의한 문서입니다.  
화면 구성은 [화면 명세서](https://github.com/Team-msp-architect-2026/msp-team06/wiki/%ED%99%94%EB%A9%B4-%EB%AA%85%EC%84%B8%EC%84%9C) · API 상세 명세는 [API 명세서](https://github.com/Team-msp-architect-2026/msp-team06/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C) 참고

---

## 목차

1. [기능 개요](#1-기능-개요)
2. [리포트 구성 (4섹션)](#2-리포트-구성-4섹션)
3. [데이터 출처](#3-데이터-출처)
4. [작동 방식](#4-작동-방식)
5. [API 명세](#5-api-명세)
6. [AI 표현 원칙](#6-ai-표현-원칙)
7. [면책 고지](#7-면책-고지)
8. [에러 처리](#8-에러-처리)

---

## 1. 기능 개요

사용자가 아파트 단지 또는 지역을 검색하면, 해당 지역의 실거래가 데이터·주변 인프라·뉴스·이슈를 AI가 통합 분석하여 리포트를 자동 생성합니다.

**주요 특징**

- 국토교통부 실거래가, 카카오맵, 네이버 뉴스 3개 데이터 소스를 통합 분석
- 가격 동향 / 생활 환경 / 지역 이슈 / 종합 의견 4개 섹션으로 구성
- 하단 면책 고지 필수 표시

> **현재 상태:** AI 리포트 생성 버튼 클릭 시 mock 데이터 표시. Amazon Bedrock 연동 후 실제 AI 생성 리포트 제공 예정

---

## 2. 리포트 구성 (4섹션)

AI 리포트는 아래 4개 섹션으로 고정 구성됩니다.

### 섹션 1. 가격 동향 `price_trend`

최근 매매·전세·월세 가격 변화 흐름을 설명합니다.

- 최근 가격 변동 흐름
- 거래량 증감 추이
- 가격 변동에 영향을 줄 수 있는 요인 후보 (단정 표현 사용 안 함)

---

### 섹션 2. 생활 환경 `life_env`

단지 주변 인프라를 종합 설명합니다.

- 지하철역 도보 거리
- 주변 학교 현황
- 마트·병원 등 편의시설
- 카카오맵 API 기반 실측 데이터 활용

---

### 섹션 3. 지역 이슈 `local_issues`

해당 단지·지역과 연관된 최신 뉴스 및 이슈를 요약합니다.

- 지역명 기반 네이버 뉴스 API 검색
- 뉴스는 매일 새벽 1회 배치 수집 후 AI 요약 처리
- 기사 원문 미전재, 제목·AI 요약·원문 링크만 제공

---

### 섹션 4. 종합 의견 `overall`

실거주·매매 관점에서 앞선 3개 섹션을 종합 정리합니다.

- 가격 수준 종합 평가
- 생활 환경 종합 평가
- 주요 리스크 및 긍정 요인 후보
- 투자 권유·법률·세무 조언 미포함

---

## 3. 데이터 출처

| 데이터 | 출처 | 활용 섹션 |
|--------|------|---------|
| 매매·전세·월세 실거래가 | 국토교통부 실거래가 공개시스템 | 가격 동향 |
| 주변 인프라 (지하철, 학교, 마트, 병원) | 카카오맵 API | 생활 환경 |
| 지역 뉴스·이슈 | 네이버 뉴스 API | 지역 이슈 |

모든 외부 API는 백엔드에서 프록시 처리합니다. 클라이언트에 원본 API 키 및 응답이 직접 노출되지 않습니다.

---

## 4. 작동 방식

### 현재 구현 상태 (Mock)

```mermaid
sequenceDiagram
    participant 앱
    앱->>앱: 리포트 생성하기 버튼 클릭
    앱->>앱: status: loading (2초 대기)
    앱->>앱: status: done (mock 데이터 표시)
```

### 목표 구현 (Bedrock 연동 후)

```mermaid
sequenceDiagram
    participant 앱
    participant 서버
    앱->>서버: POST /reports
    서버-->>앱: reportId 반환
    loop Polling 2~3초
        앱->>서버: GET /reports/{id}/status
    end
    서버-->>앱: completed
    앱->>서버: GET /reports/{id}
    서버-->>앱: 리포트 내용
```

### 상태값

| status | 의미 | 화면 처리 |
|--------|------|---------|
| `idle` | 생성 전 | 리포트 생성하기 버튼 표시 |
| `loading` | 생성 중 | 로딩 표시 |
| `done` | 생성 완료 | 리포트 내용 표시 |

---

## 5. API 명세

```
Base URL: https://api.homelens.ai/api/v1
인증: 모든 요청 헤더에 X-API-KEY 필수
```

### 5-1. 리포트 생성 요청

```
POST /reports
```

**Request Body**

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| regionId | String | ✅ | 서비스 내부 지역 ID |

**Response**

| 필드 | 타입 | 설명 |
|------|------|------|
| reportId | String | 리포트 고유 ID |
| status | Enum | `pending` / `cached` |
| estimatedSeconds | Integer | 예상 생성 시간 (초) |

> 동일 조건 리포트가 이미 존재하면 `409 REPORT_ALREADY_EXISTS` 반환. 기존 reportId로 결과 재사용.

---

### 5-2. 리포트 상태 조회 (Polling)

```
GET /reports/{reportId}/status
```

**Response**

| 필드 | 타입 | 설명 |
|------|------|------|
| reportId | String | 리포트 ID |
| status | Enum | `pending` / `processing` / `completed` / `failed` |
| progressPct | Integer | 진행률 0~100 (processing 시) |
| completedAt | ISO 8601 | 완료 시각 (completed 시) |
| failReason | String | 실패 사유 (failed 시) |

---

### 5-3. 리포트 결과 조회

```
GET /reports/{reportId}
```

**Response**

| 필드 | 타입 | 설명 |
|------|------|------|
| reportId | String | 리포트 ID |
| regionId | String | 지역 ID |
| summary | String | 핵심 요약 (2~3줄) |
| sections | Array | 4섹션 상세 내용 |
| sections[].sectionKey | Enum | `price_trend` / `life_env` / `local_issues` / `overall` |
| sections[].sectionTitle | String | 섹션 제목 |
| sections[].content | String | 섹션 내용 (AI 생성) |
| sections[].sortOrder | Integer | 정렬 순서 (1~4) |
| disclaimer | String | 면책 문구 (하단 필수 표시) |
| generatedAt | ISO 8601 | 리포트 생성 시각 |
| dataBaseDate | ISO 8601 | 데이터 기준일 |

---

## 6. AI 표현 원칙

| 원칙 | 설명 | 예시 |
|------|------|------|
| 원인 단정 금지 | 가격 변동 원인을 단정하지 않음 | ❌ "재건축 때문에 올랐습니다" / ✅ "재건축 기대감이 영향을 줄 수 있는 요인 후보입니다" |
| 투자 권유 금지 | 매수·매도 권유 표현 사용 안 함 | ❌ "지금이 매수 적기입니다" |
| 법률·세무 조언 금지 | 세금·법률 관련 구체적 조언 안 함 | ❌ "양도세는 이렇게 계산하세요" |
| 데이터 기준일 명시 | 모든 수치에 기준일 표시 | ✅ "2026년 4월 기준" |

---

## 7. 면책 고지

AI 리포트 하단에 아래 문구를 반드시 표시합니다.

```
본 리포트는 국토교통부 실거래가·카카오맵·네이버 뉴스 데이터를 기반으로
AI가 생성한 참고 자료이며, 부동산 중개나 투자자문이 아닙니다.

AI 생성 내용은 부정확할 수 있으므로 실제 거래 시에는
공인중개사 등 전문가 상담을 권장하며,
거래 결정과 결과에 대한 책임은 이용자에게 있습니다.

데이터 출처: 국토교통부 실거래가 공개시스템 (기준일: YYYY-MM-DD)
```

---

## 8. 에러 처리

| 상황 | 처리 |
|------|------|
| 동일 조건 리포트 이미 존재 | 기존 reportId로 결과 재사용 |
| API 오류 | `데이터를 불러오지 못했습니다` 안내 |
| 리포트 생성 실패 | 재시도 버튼 표시 |

---

[← 이전: 검색 로직](https://github.com/Team-msp-architect-2026/msp-team06/wiki/%EA%B2%80%EC%83%89-%EB%A1%9C%EC%A7%81) | [목록](https://github.com/Team-msp-architect-2026/msp-team06/wiki/Home) | [다음: 프론트엔드 →](https://github.com/Team-msp-architect-2026/msp-team06/wiki/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C)