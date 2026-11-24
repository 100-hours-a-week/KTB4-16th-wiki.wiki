# MULO (뮤로)

### 프로젝트 기간: 2026.08 ~ 2026.11 <br>
### [서비스 바로가기](https://www.mulostudio.com/)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [하위 위키 보기](#하위-위키-보기)

<br>

## 프로젝트 소개
- **이름**: MULO (뮤로)
- **한 줄 소개**: 장소에 음악을 "자물쇠"로 걸어 두고, 공간 · 시간 · 음악 · 감정을 함께 기록하는 위치 기반 감성 서비스
- **목표**: 노래를 들었던 장소와 날씨, 그날의 감정은 곡이 끝나면 함께 사라진다. 사진첩과 음악 앱은 각자 일부 정보만 갖고 있어서 그날의 노래를 다시 찾기 어렵다. MULO는 공간 · 시간 · 음악 · 감정을 한 번에 묶어 자물쇠 하나로 남기고, 쌓인 기록을 추천과 검색의 재료로 쓴다.
- **주 타겟**: 국내 20대

<br>

## 주요 기능
- **자물쇠 기록**: 사진, 곡, 기분을 남기면 위치와 날씨가 자동으로 함께 기록된다.
- **맞춤 음악 추천**: 날씨 · 시간 · 장소 · 선호 장르를 반영한 상황 기반 추천(이유 함께 안내)과, 사진 분위기에 맞는 곡을 골라 주는 사진 기반 추천.
- **친구와 자물쇠 보기**: 친구를 추가하고 친구가 동네에 남긴 기록을 보며 취향을 알고 새로운 음악을 발견한다.
- **AI 기억 검색**: "그때 그 노래"처럼 말하면 장소 · 날짜 · 날씨 조건과 의미 검색으로 내 기록에서 찾아 준다.
- **월간 리포트와 취향 투표**: 쌓인 기록을 월별로 분석한 리포트와, 취향을 묻는 투표 질문.
- **단체 채팅**: 실시간 채팅(WebSocket)과 AI 모더레이션.

<br>

## 팀원 소개

| 이름 | 역할 | 주요 업무 |
|------------------|------|------------|
| 노민솔 | 클라우드 | 인프라 설계 및 구축, CI/CD, 장애 분석, 부하 테스트, GCP에서 AWS로 무중단 이전 |
| 이대훈 | 클라우드 | Terraform 인프라, 부팅 스크립트, 모니터링 |
| 최보현 | 풀스택 | Backend, 채팅 서버 개발 |
| 이지현 | 풀스택 | Backend, 채팅 서버 개발 |
| 박지원 (add) | AI | AI 서버 개발 (추천, 기억 검색, 모더레이션) |
| 박지원 (janie) | AI | AI 서버 개발 (추천, 기억 검색, 모더레이션) |

<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | React 19, TypeScript, Vite, Vitest |
| Backend | Java 21, Spring Boot 4, Spring Security, Flyway |
| Chat | Spring WebSocket (STOMP), Redis Pub/Sub |
| AI | Python, FastAPI, SQLAlchemy, Alembic, Claude API, KURE-v1 (임베딩), KcELECTRA (모더레이션), CLIP·Gemma (RunPod) |
| Database | MySQL 8.4 (Backend, Chat), PostgreSQL + pgvector (AI), Redis |
| Cloud | AWS (RDS, S3, ALB, ECR, Route 53), Kubernetes (kubeadm), Terraform |
| CI/CD | GitHub Actions (OIDC), ArgoCD, KEDA, Vault + External Secrets |
| Monitoring | Prometheus, Loki, Grafana, Discord 알림 |
| Test | k6 (부하 테스트, 마이그레이션 검증) |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 2026.08 | 기획, 1차 설계(v1), 개발 |
| 2026.09 | v1 운영, 장애 분석 및 개선, 2차 설계(v2) |
| 2026.10 | v2 인프라(Terraform) 구축, 부하 테스트, 3차 설계(v3) 작성 |
| 2026.11.20 ~ 11.23 | GCP에서 AWS로 무중단 이전, CI/CD 전환, GCP 리소스 정리 |
| 2026.11 | 최종 발표 |

<br>

## 아키텍처 구조
> 2026.11에 GCP에서 AWS로 이전했다. 아래는 이전 후 운영 구조다.

```mermaid
flowchart LR
    U[사용자] --> R53[Route 53]
    R53 --> ALB[ALB]
    subgraph K8S[Kubernetes - kubeadm]
        ALB --> FE[Frontend]
        ALB --> BE[Backend]
        ALB --> CH[Chat]
        BE --> AI[AI]
        CH --> AI
        ARGO[ArgoCD] -. 배포 .-> K8S
        VAULT[Vault + External Secrets] -. 비밀 .-> K8S
        MON[Prometheus / Loki / Grafana]
    end
    BE --> MYSQLB[(RDS MySQL - Backend)]
    CH --> MYSQLC[(RDS MySQL - Chat)]
    AI --> PG[(RDS PostgreSQL - pgvector)]
    BE --> REDIS[(Redis)]
    CH --> REDIS
    BE --> S3[(S3 - 이미지)]
    GH[GitHub Actions] -- OIDC --> ECR[ECR]
    ECR --> ARGO
```

- 서비스 4개(Frontend, Backend, Chat, AI)가 쿠버네티스에서 돌고, 이미지는 GitHub Actions가 ECR에 올린다. 배포는 매니페스트 저장소의 이미지 태그를 바꾸면 ArgoCD가 반영한다.
- 이전 과정(방식 선택, DB 승격, 장애 분석)은 [GCP에서 AWS 무중단 마이그레이션](#하위-위키-보기) 문서에 정리했다.

<br>

## API 명세서
- [Google Sheet](#)

<br>

## 하위 위키 보기
- [Frontend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-FE/wiki)
- [Backend Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-BE/wiki)
- [Chat Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-CHAT/wiki)
- [AI Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-AI/wiki)
- [Cloud Wiki 바로가기](https://github.com/100-hours-a-week/KTB4-16th-Cloud/wiki)
