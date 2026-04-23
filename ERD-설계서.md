# 🗄️ ERD 설계서
 
> **기준 버전** v2.0 · **작성일** 2026-04-23
> 상세 컬럼 정의는 팀 내부 ERD 문서 참고
 
---
 
## 변경 이력
 
| 버전 | 일자 | 주요 변경 내용 |
|------|------|----------------|
| v1.0 | 2026-04-22 | 최초 작성 |
| v2.0 | 2026-04-23 | 신규 테이블 추가 (`price_stats`, `commercial_density`, `analysis_summaries`, `analysis_decisions`, `map_markers`) · 기존 테이블 컬럼 보완 |
 
---
 
## 테이블 목록
 
| 그룹 | 테이블 | 설명 |
|------|--------|------|
| **지역·위치** | `regions` | 행정구역 마스터. 모든 분석 API의 핵심 참조 테이블 |
| | `locations` | 건물/단지/상가 위치. regions의 하위 개념 |
| | `places` | 카카오맵 장소 검색 결과 캐시 |
| **뉴스·정책·이슈** | `news` | 네이버 뉴스 API 수집 후 AI 요약 저장 |
| | `policies` | 부동산 정책/법안 정보 |
| | `developments` | 국토교통부 도시계획/개발계획 |
| | `issues` | 뉴스·정책·개발계획 통합 이슈 타임라인 |
| **가격 분석** | `price_snapshots` | 지역별 최신 가격 현황 스냅샷 |
| | `price_trends` | 월별 가격 추이 (차트용) |
| | `price_stats` ★ | 기간별 최저·평균·최고 가격 및 거래량 통계 |
| **상권 분석** | `commercial_analysis` | 상권 분석 결과 캐시 |
| | `commercial_top_categories` | 업종별 점포 수 및 경쟁도 |
| | `competitors` | 반경 내 경쟁 점포 목록 |
| | `commercial_density` ★ | 상권 밀집도 히트맵 좌표 데이터 |
| **종합 요약·판단** | `analysis_summaries` ★ | 모드별 종합 점수 및 요약 캐시 |
| | `analysis_decisions` ★ | 최종 추천/중립/주의 판단 결과 캐시 |
| **지도 시각화** | `map_markers` ★ | 지도 마커 위치 및 가격 수준 캐시 |
| **AI 리포트** | `reports` | AI 리포트 비동기 생성 및 상태 관리 |
| | `report_items` | 강점/약점/추천/주의 등 배열 항목 |
| | `report_sections` | 리포트 세부 섹션 |
| **AI 질의응답** | `conversations` | 대화 세션 관리 |
| | `chat_messages` | 질문/답변 메시지 저장 |
| | `chat_suggested_questions` ★ | AI 생성 맞춤형 후속 질문 (최대 3개) |
| | `chat_related_terms` | 답변 내 연관 부동산 용어 |
| **용어 사전** | `glossary` | 부동산 용어 정의·설명·예시 |
 
> ★ v2.0 신규 추가
 
---
 
## 테이블 간 관계 요약
 
| From | 관계 | To | 설명 |
|------|------|----|------|
| `regions` | 1:N | `locations`, `places` | 지역 하위 위치/장소 |
| `regions` | 1:N | `developments`, `issues` | 지역별 개발계획·이슈 |
| `regions` | 1:N | `price_snapshots`, `price_trends`, `price_stats` | 지역별 가격 데이터 |
| `regions` | 1:N | `commercial_analysis`, `commercial_density`, `competitors` | 지역별 상권 데이터 |
| `regions` | 1:N | `analysis_summaries`, `analysis_decisions` | 지역별 종합 분석 결과 |
| `regions` | 1:N | `map_markers` | 지역별 지도 마커 |
| `regions` | 1:N | `reports`, `conversations` | 지역별 AI 리포트·대화 |
| `news` | N:M | `regions` | via `news_regions` |
| `policies` | N:M | `regions` | via `policy_regions` |
| `commercial_analysis` | 1:N | `commercial_top_categories` | 상권분석 : 업종 N개 |
| `analysis_decisions` | 1:N | `analysis_decision_points` | 판단 : 추천/주의 포인트 N개 |
| `analysis_decisions` | 1:N | `analysis_decision_regions` | 판단 : 유사 지역 비교 N개 |
| `reports` | 1:N | `report_items`, `report_sections` | 리포트 : 항목/섹션 N개 |
| `conversations` | 1:N | `chat_messages` | 세션 : 메시지 N개 |
| `chat_messages` | 1:N | `chat_suggested_questions`, `chat_related_terms` | 메시지 : 후속질문/연관용어 N개 |
| `glossary` | N:M | `glossary` | 자기 참조 via `glossary_relations` |
 
---
 
## 설계 노트
 
- **타임스탬프** — UTC 기준 저장, 서비스 레이어에서 KST(+09:00) 변환
- **regionId** — 서비스 내부 식별자(`REGION_11680_DONG_001`) 와 법정동 코드 별도 관리
- **배열 필드** — 모두 자식 테이블로 분리
- **캐시 무효화** — `price_snapshots`, `analysis_summaries`는 `data_base_date` 변경 시 재생성
- **상권 분석 캐시** — `region_id + industry + radius` 조합으로 관리
- **dataSource 필드** — `issues`, `commercial_analysis`, `analysis_decisions`에 `data_source_*` 컬럼으로 inline 저장
- **map_markers** — `locations` 테이블과 병행 운영, 지도 렌더링 전용 최적화 캐시