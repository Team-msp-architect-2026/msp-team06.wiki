# 🏠 HomeLens AI

> 공공데이터 · 지도 · 뉴스를 결합한 AI 부동산 정보 지원 플랫폼

---

## 프로젝트 소개

**HomeLens AI**는 동·아파트명 검색 하나로 실거래가, 전월세 현황, 주변 인프라, 지역 뉴스, AI 종합 리포트를 한 화면에서 확인할 수 있는 **iOS / Android 부동산 정보 앱**입니다.

부동산 정보를 처음 탐색하는 사용자도 복잡한 데이터를 쉽게 이해할 수 있도록, 국토교통부 실거래가 공공데이터 · 카카오맵 인프라 · 네이버 뉴스를 하나의 UI에 통합하고, Claude AI(Amazon Bedrock)가 이를 종합 분석해 **가격 동향 · 생활 환경 · 지역 이슈 · 종합 의견** 4개 섹션의 리포트를 자동 생성합니다.

---

## 프로젝트 기본 정보

| 항목 | 내용 |
|---|---|
| **프로젝트명** | HomeLens AI |
| **지원 플랫폼** | iOS 15+ / Android 10+ |
| **MVP 대상 지역** | 서울 전역 |
| **MVP 오픈** | 2026-06-01 ✅ |
| **주요 사용자** | 실거주·매매 관심자, 초보 부동산 정보 탐색자 |

---

## 핵심 기능 한눈에 보기

사용자가 검색창에 동·아파트명을 입력하면 아래 정보가 하나의 화면에 통합 제공됩니다.

```
검색어 입력  (예 : 파크리오아파트)
│
├─ 📋 단지 기본 정보 ─────  단지명, 한 줄 요약
│
├─ 💰 가격 정보표 ──────────  매매 평균가 / 전세 평균가 / 월세 평균 / 거래량
│                              ※ '실거래가 데이터 최신화 기준' 날짜 항상 표시
│
├─ 🗺️  주변 인프라 ───────────  지하철역(도보거리) / 학교 / 마트 / 병원 / 백화점
│
├─ 📍 카카오맵 ──────────────  단지 중심 지도 + 인프라 마커 (색상 구분)
│                              지하철=파랑 / 학교=초록 / 병원=빨강 / 마트=주황 / 백화점=노랑
│
└─ 📊 분석 탭 3종
     ├─ 가격 분석   매매·전세·월세 추이 차트
     ├─ 이슈 분석   관련 지역 뉴스·이슈 목록 (제목·AI요약·원문링크)
     └─ AI 리포트  가격동향·생활환경·지역이슈·종합의견 4섹션
                   ※ 비동기 생성 (Polling, 30초 이내)
                   ※ 하단 면책 고지 필수 표시
```
<img width="1902" height="974" alt="image" src="https://github.com/user-attachments/assets/7ef98bf1-6dc6-4357-8ac0-70b669c5e01c" />





---

## 서비스 구성도



<img width="1168" height="919" alt="image" src="https://github.com/user-attachments/assets/868589ae-07a5-411a-bb92-cdca0ffa65ad" />



> 모든 외부 API는 **백엔드 프록시 처리** — 클라이언트에 외부 키 및 원본 응답 직접 노출 금지

---

## 기술 스택 요약

| 영역 | 주요 기술 |
|---|---|
| **프론트엔드** | React Native · React Native WebView · React Native Reanimated · Victory Native · TanStack Query · Zustand |
| **백엔드** | FastAPI · Pydantic v2 · SQLAlchemy 2.x · LangChain · Amazon Bedrock · GeoAlchemy2 |
| **데이터 저장** | Amazon RDS PostgreSQL + PostGIS · Amazon ElastiCache(Redis) · Amazon S3 |
| **데이터 파이프라인** | Amazon EventBridge · AWS Step Functions · AWS Lambda · Amazon SQS · Celery · KEDA · HPA |
| **인프라 / 운영** | Amazon EKS · ALB Ingress Controller · IRSA · Terraform · GitHub Actions · Amazon ECR · Helm · AWS WAF + CloudFront · Managed Prometheus + Grafana · Secrets Manager + Route 53 · AWS X-Ray |

> 상세 내용 → **[⚙️ 기술 스택](기술-스택)** 페이지 참고

---

## 외부 API 연동 현황

> ⚠️ **보안 원칙** : 모든 외부 API는 백엔드 프록시 처리합니다. 클라이언트에 API 키 직접 노출 금지.

| 외부 API | 제공 기관 | 주요 활용 기능 |
|---|---|---|
| 아파트 매매 실거래가 API | 국토교통부 | 가격 분석, 가격 추이, 지도 가격 레이어 |
| 아파트 전세/월세 실거래가 API | 국토교통부 | 가격 분석, 가격 통계 |
| 아파트 단지 목록 API | 국토교통부 | 단지 정보 수집 (apt_complex_ingest) |
| 카카오맵 API | 카카오 | 지도 표시, 장소 검색, 인프라 마커 |
| 네이버 부동산 뉴스 API | 네이버 | 지역 이슈·뉴스 수집 및 AI 요약 |
| 도로명주소 API | 행정안전부 | 도로명 주소 매핑 및 주소 최신화 |

---