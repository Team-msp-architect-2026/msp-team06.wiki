# 🤖 AI 리포트

HomeLens AI의 AI 리포트 생성 흐름 및 구조를 정의한 문서입니다.

[동/단지 단위 결과화면 → `AI 리포트` 탭](https://app.notion.com/p/AI-37bd74b1dc488079ac29f97291aee732?source=copy_link)

---

## 목차

1. [개요](#1-개요)
2. [전체 생성 흐름](#2-전체-생성-흐름)
3. [백엔드 처리 흐름](#3-백엔드-처리-흐름)
4. [Bedrock 연동](#4-bedrock-연동)
5. [캐시 정책](#5-캐시-정책)
6. [오류 처리](#6-오류-처리)
7. [면책 고지](#7-면책-고지)

---

## 1. 개요

선택된 지역·단지의 가격 데이터, 뉴스, 인프라 정보를 수집하여 AWS Bedrock Claude 모델이 4섹션 구조의 부동산 분석 리포트를 생성한다. 생성 시간이 30~50초 소요되므로 비동기 방식으로 처리한다.

| 항목 | 내용 |
|------|------|
| AI 모델 | Claude Sonnet 4.6 (`eu.anthropic.claude-sonnet-4-6`) |
| 리전 | eu-west-3 (파리) |
| 생성 방식 | 비동기 (SQS + Celery Worker) |
| 평균 생성 시간 | 30~50초 |
| 타임아웃 | 60초 (Bedrock 호출) / 3분 (프론트 UI) |

---

## 2. 전체 생성 흐름

```mermaid
sequenceDiagram
    participant 앱
    participant FastAPI
    participant SQS
    participant KEDA
    participant Celery
    participant Bedrock

    앱->>FastAPI: POST /reports (regionId)
    FastAPI->>FastAPI: DB에 pending 상태 리포트 생성
    FastAPI->>SQS: 태스크 전송 (report_id, region_id, region_name, lat, lng, sent_at)
    FastAPI-->>앱: reportId 반환 (status: pending)

    KEDA->>KEDA: SQS 메시지 감지
    KEDA->>Celery: Worker 자동 실행

    loop Polling 2초 간격
        앱->>FastAPI: GET /reports/{id}/status
        FastAPI-->>앱: pending → processing → completed
    end

    Celery->>Celery: 뉴스 수집 (네이버 API)
    Celery->>Celery: 인프라 수집 (카카오맵 API)
    Celery->>Celery: 가격 데이터 수집 (DB 조회)
    Celery->>Bedrock: 프롬프트 전송
    Bedrock-->>Celery: 4섹션 JSON 응답
    Celery->>FastAPI: DB 저장 (status: completed)

    앱->>FastAPI: GET /reports/{id}
    FastAPI-->>앱: 리포트 4섹션 결과
```

### 상태 전환

```mermaid
stateDiagram-v2
    [*] --> pending: POST /reports
    pending --> processing: Celery Worker 수신
    processing --> completed: Bedrock 응답 + DB 저장
    processing --> failed: 오류 발생
    failed --> [*]: 재생성 가능
```

---

## 3. 백엔드 처리 흐름

Celery Worker가 SQS에서 태스크를 수신한 후 순서대로 데이터를 수집하고 Bedrock을 호출한다.

```mermaid
flowchart TD
    A[SQS 태스크 수신] --> B[DB status: processing 10%]
    B --> C[뉴스 수집\n네이버 뉴스 API\n최대 5건]
    C --> D[DB progress: 70%]
    D --> E[인프라 수집\n카카오맵 API\n반경 1.5km]
    E --> F[DB progress: 80%]
    F --> G[가격 데이터 수집\nDB price_trends 조회]
    G --> H[DB progress: 90%]
    H --> I[Bedrock 호출\nClaude Sonnet 4.6]
    I --> J[DB status: completed 100%\n4섹션 저장]
```

---

## 4. Bedrock 연동

### 모델 설정

| 항목 | 값 |
|------|-----|
| 모델 ID | `eu.anthropic.claude-sonnet-4-6` |
| max_tokens | 4096 |
| temperature | 0.3 |
| 호출 타임아웃 | 60초 |
| 연동 방식 | LangChain `ChatBedrock` |

### 프롬프트 구조

수집된 3가지 데이터를 JSON 형태로 전달하고 4섹션 JSON 형식으로만 응답하도록 지시한다.

```
[가격 데이터] → 최근 월별 평균 매매·전세·월세 가격
[뉴스/이슈 데이터] → 네이버 뉴스 최대 5건
[인프라 데이터] → 반경 1.5km 내 지하철·마트·병원·학교
↓
JSON 응답 (summary + 4섹션)
```

### AI 작성 원칙

- 부동산 초보자도 이해할 수 있는 쉬운 표현
- 원인 단정 금지 (`~가능성이 있습니다`, `~요인 중 하나로 볼 수 있습니다`)
- 투자 권유·법률·세무 조언 절대 미제공
- 데이터 부족 시 지역 특성과 공개된 정보 기반으로 서술

### 4섹션 구성

| 순서 | sectionKey | 제목 | 내용 |
|------|------------|------|------|
| 1 | `price_trend` | 가격 동향 | 가격 흐름과 배경 설명 |
| 2 | `life_env` | 생활 환경 | 교통·학교·마트·병원 등 실생활 인프라 |
| 3 | `local_issues` | 지역 이슈 | 재개발·재건축·교통 호재·규제 등 |
| 4 | `overall` | 종합 의견 | 실거주·매매 관점 장단점 균형 서술 |

---

## 5. 캐시 정책

동일 조건의 리포트가 이미 존재하면 재생성 없이 기존 리포트를 반환한다.

| 항목 | 내용 |
|------|------|
| 캐시 키 | `region_id + data_base_date` 조합 |
| 캐시 히트 | 기존 completed 리포트 즉시 반환 |
| 재생성 조건 | failed 상태 리포트는 삭제 후 재생성 |
| processing 타임아웃 | 10분 초과 시 failed 처리 후 재생성 허용 |

---

## 6. 오류 처리

| 상황 | 처리 방식 |
|------|----------|
| Bedrock 호출 실패 | fallback 응답 반환 (섹션별 `데이터를 불러오지 못했습니다`) |
| SQS 전송 실패 | DB status: failed 처리 |
| processing 10분 초과 | failed로 변경 후 재생성 가능 |
| UniqueViolationError | 기존 리포트 반환 |
| 프론트 3분 타임아웃 | 리포트 생성 버튼 재표시 |

---

## 7. 면책 고지

리포트 하단에 항상 표시.

```
본 리포트는 국토교통부 실거래가·카카오맵·네이버 뉴스 데이터를 기반으로
AI가 생성한 참고 자료이며, 부동산 중개나 투자자문이 아닙니다.
AI 생성 내용은 부정확할 수 있으므로 실제 거래 시에는 공인중개사 등
전문가 상담을 권장하며, 거래 결정과 결과에 대한 책임은 이용자에게 있습니다.

데이터 출처: 국토교통부 실거래가 공개시스템
```

---