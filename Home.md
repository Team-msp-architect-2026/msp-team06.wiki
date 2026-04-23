공공데이터·뉴스·개발계획을 AI로 종합 분석해 부동산 정보를 쉽게 설명해주는 앱 플랫폼

---
 
## 📌 프로젝트 개요
 
| 항목 | 내용 |
|------|------|
| **프로젝트명** | HomeLens AI |
| **플랫폼** | iOS / Android (웹은 2차 확장) |
| **MVP 목표** | 2026-06-01 |
| **대상 지역** | 서울 전역 |
| **Base URL** | `https://api.homelens.ai/api/v1` |
| **인증 방식** | API Key (`X-API-KEY` 헤더) |
| **Rate Limit** | 분당 5회 / 일 20회 |
 
---
 
## 🛠️ 기술 스택
 
### 📱 프론트엔드
 
| 기술 | 설명 |
|------|------|
| **React Native** | iOS · Android 동시 개발 크로스플랫폼 프레임워크 |
| **React Native Maps** | 지도 마커 · 가격 레이어 · 히트맵 오버레이 구현 |
| **Victory Native** | 실거래가 추이 · 거래량 변화 차트 |
| **TanStack Query** | 분석 API 캐싱 · AI 리포트 Polling 관리 |
| **Zustand** | 분석 모드 · 검색 필터 · 선택 지역 전역 상태 관리 |
| **React Native Reanimated** | 모드 선택 카드 · 탭 전환 · 로딩 애니메이션 |
 
### ⚙️ 백엔드
 
| 기술 | 설명 |
|------|------|
| **FastAPI** | 비동기 API 서버 · 자동 OpenAPI 문서 생성 |
| **Pydantic v2** | 요청/응답 데이터 검증 및 직렬화 |
| **SQLAlchemy 2.x** | RDS PostgreSQL ORM · PostGIS 공간 쿼리 |
| **AI Worker (독립 Pod)** | Claude API 호출 전용 서비스 · 리포트 생성 · AI 요약 담당 |
 
### 🗄️ 데이터 저장
 
| 기술 | 설명 |
|------|------|
| **RDS PostgreSQL + PostGIS** | 핵심 정형 데이터 저장 · 공간 쿼리 (반경 내 마커·히트맵) |
| **ElastiCache (Redis)** | 분석 API 응답 캐시 · AI 리포트 캐시 · 자동완성 캐시 |
| **OpenSearch** | 뉴스·용어 한국어 전문 검색 (Nori 형태소 분석기) |
| **S3** | 공공데이터 원천 파일 적재 · 파이프라인 중간 산출물 저장 |
 
### 🔄 데이터 파이프라인
 
| 기술 | 설명 |
|------|------|
| **EventBridge** | 데이터 갱신 주기별 파이프라인 자동 트리거 (cron) |
| **Step Functions** | 수집 → 가공 → 적재 멀티 스텝 워크플로우 오케스트레이션 |
| **MSK (Kafka)** | AI Worker 비동기 통신 · AI 리포트 생성 이벤트 큐 |
| **Lambda** | 경량 처리 단계 (포맷 변환 · 캐시 무효화 트리거) |
| **KEDA / HPA** | MSK 메시지 기반 AI Worker 오토스케일링 |
 
### ☁️ 인프라 · 운영
 
| 기술 | 설명 |
|------|------|
| **Amazon EKS** | 전체 워크로드 단일 Kubernetes 런타임 |
| **ALB Ingress Controller** | L7 트래픽 라우팅 · HTTPS · WAF 연동 |
| **IRSA** | Pod별 최소 권한 IAM Role 바인딩 (시크릿 없는 AWS 접근) |
| **Terraform** | 전체 AWS 인프라 코드화 (EKS · RDS · MSK · CloudFront 등) |
| **GitHub Actions** | PR 머지 시 ECR 빌드 → Helm 배포 자동화 |
| **ECR** | 컨테이너 이미지 저장소 · 취약점 스캔 |
| **Helm** | K8s 매니페스트 템플릿화 · 환경별 values.yaml 분리 |
| **WAF + CloudFront** | L7 보안 · Rate Limit · 정적 자산 CDN 캐싱 |
| **Managed Prometheus + Grafana** | EKS Pod 레벨 메트릭 수집 · 통합 대시보드 |
| **Secrets Manager + Route 53** | API 키 보안 저장 · 도메인 관리 |
 
---
 
## 🗓️ MVP 주요 기능
 
- [x] 지역/장소 검색 (자동완성)
- [x] 실거주 / 매매·투자 / 상가 창업 모드 선택
- [x] 가격 분석 (실거래가 추이 · 전세가율)
- [x] 상권 분석 (업종 경쟁도 · 진입 유불리)
- [x] 이슈/뉴스 분석 (호재/악재 분류)
- [x] AI 요약 리포트 (비동기 생성)
- [x] AI 질의응답 (지역 맥락 기반)
- [x] 부동산 용어 클릭 설명
- [x] 지도 시각화 (마커 · 히트맵 · 가격 레이어)
- [ ] 로그인 / 회원가입 *(2차 확장)*
- [ ] 관심 지역 저장 · 알림 *(2차 확장)*
- [ ] 지역 비교 기능 *(2차 확장)*
- [ ] 전국 단위 확장 *(2차 확장)*
---
 
## 📚 문서 목록
 
| 문서 | 설명 | 상태 |
|------|------|------|
| [[API-명세서]] | 엔드포인트 · 공통 규격 · 에러 코드 · 필터 파라미터 | ✅ 완료 |
| [[ERD-설계서]] | 테이블 목록 · 관계 요약 · 설계 노트 | ✅ 완료 |
| [[화면-명세서]] | 화면 구성 · 모드별 분석 · 검색 필터 · UX 기능 | ✅ 완료 |
| [[AWS-VPC-네트워크]] | VPC · 서브넷 · ALB · NAT · Bastion | 🚧 작성 중 |
| [[EKS-클러스터]] | app · pipeline · monitoring 네임스페이스 | 🚧 작성 중 |
| [[모니터링-로깅]] | Prometheus · Grafana · Loki · Alertmanager | 🚧 작성 중 |
| [[CI-CD-파이프라인]] | GitHub Actions · 빌드 · 테스트 · 배포 | 🚧 작성 중 |
| [[외부-API-연동]] | 외부 API 신청 현황 · 발급 가이드 | 🚧 작성 중 |
 
---
 
> 💡 AI 분석 결과는 공공데이터 기반이며, 투자 판단의 근거로 활용할 수 없습니다.
 
