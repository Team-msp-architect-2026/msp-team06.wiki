## 🏠 HomeLens AI Wiki

---

##  개요
- 프로젝트 소개
- 기술 스택
- 인프라 아키텍처

## 서비스 설계
- 화면 구성
- 검색 로직
- AI 리포트

## 데이터
- DB 스키마
- 캐시 & 갱신 정책
- 배치 작업

## API
- API 명세
- 호출 제한

## 운영
- CI/CD 파이프라인
- 보안
- 모니터링 & 로깅

## 기타
- 시뮬레이션 지역
 
## 📡 API 명세서
[[API-명세서]]
 
공통 규격 · 메인화면 · 지역정보 · 분석 · 지도 시각화 · AI 리포트 · 용어 설명
 
---
 
## 🗄️ ERD 설계서
[[ERD-설계서]]
 
지역·위치 마스터 · 뉴스·정책·이슈 · 가격 분석 · 상권 분석 · 종합 요약·판단 · 지도 시각화 · AI 리포트 · AI 질의응답 · 용어 사전
 
---
 
## 🖥️ 화면 명세서
[[화면-명세서]]
 
메인 화면 · 검색 결과 · 모드 선택 · 뉴스 허브
 
---
 
## 📱 프론트엔드
[[프론트엔드]]
 
React Native · 지도 · 차트 · 상태관리 · 애니메이션
 
---
 
## ⚙️ 백엔드
[[백엔드]]
 
FastAPI · Pydantic · SQLAlchemy · AI Worker
 
---
 
## 🗄️ 데이터 저장
[[데이터-저장]]
 
RDS PostgreSQL · ElastiCache Redis · OpenSearch · S3
 
---
 
## 🔄 데이터 파이프라인
[[데이터-파이프라인]]
 
EventBridge · Step Functions · MSK · Lambda · KEDA
 
---
 
## ☁️ 인프라 · 운영
 
[[AWS-VPC-네트워크]]
 
VPC · 서브넷 · ALB · NAT · Bastion
 
[[EKS-클러스터]]
 
app · pipeline · monitoring 네임스페이스
 
[[모니터링-로깅]]
 
Managed Prometheus · Managed Grafana (AMP/AMG)
 
[[CI-CD-파이프라인]]
 
GitHub Actions · 빌드 · 테스트 · 배포
 
[[외부-API-연동]]
 
국토부 · 카카오맵 · 소상공인 · 네이버


---

## 📃 메가존 멘토링 내용
[[메가존 멘토링 내용]]

---

## 📽️ 프로젝트 진행/마감 일정
[[프로젝트 진행/마감 일정]]

---

##  근거기반 논리 
[[프로젝트 진행/마감 일정]]