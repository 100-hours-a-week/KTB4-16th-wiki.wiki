# MULO Backend Wiki

### 서비스 바로가기
> V1 배포 후 서비스 URL 추가 예정

[Backend Repository](https://github.com/100-hours-a-week/KTB4-16th-BE)

## 설계

[0. 프로젝트 요구사항 분석](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F0.-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EB%B6%84%EC%84%9D)
<br />

[1. ERD 설계](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F1.-ERD-%EC%84%A4%EA%B3%84)
<br />

[2. API 설계](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F2.-API-%EC%84%A4%EA%B3%84)
<br />

[3. 기술 검토 및 스택 선정](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F3.-%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%8A%A4%ED%83%9D-%EC%84%A0%EC%A0%95)
<br />

[4. 프로젝트 도메인 테크스펙 작성](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F4.-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99-%EC%9E%91%EC%84%B1)

<br />

## 목차

> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#erd)
> - [API](#api)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

# 개발 일정

## V1 개발 일정

| 번호 | 일정 | 담당자 | 시작일 | 마감일 | 비고 |
|---|---|---|---|---|---|
| 1 | 신규 데이터 테이블 및 GPS 관련 설계 검토 | jettie.lee, Joshua.choi | 09/18 10:30 | 09/18 12:00 | 일정 지연 원인 |
| 2 | 홈 화면 백엔드 및 프론트엔드 개발 | jettie.lee | 09/18 13:10 | 09/19 20:00 | 레코드 조회 API부터 재개 |
| 3 | 회원가입·로그인 및 JWT 인증 개발 | Joshua.choi | 09/18 13:10 | 09/20 20:00 | 회원가입 구조 재정리 포함 |
| 4 | Refresh Token 및 로그아웃 개발 | Joshua.choi | 09/20 10:00 | 09/20 14:00 | 인증 흐름 점검 포함 |
| 5 | 자물쇠 생성 기능 개발 | jettie.lee | 09/20 10:00 | 09/21 20:00 | 백엔드·프론트엔드 포함 |
| 6 | 내 대시보드 기능 개발 | jettie.lee | 09/22 10:00 | 09/23 16:00 | 백엔드·프론트엔드 포함 |
| 7 | 월간 리포트 기능 및 화면 개발 | Joshua.choi | 09/21 10:00 | 09/22 18:00 | AI 기능 제외 |
| 8 | 자물쇠 상세 조회 및 화면 개발 | jettie.lee | 09/23 17:00 | 09/24 18:00 | API 연동 포함 |
| 9 | AI 추천 플레이리스트 기능 및 화면 개발 | Joshua.choi | 09/23 10:00 | 09/24 15:00 | V1 포함 |
| 10 | 담당 기능 자체 점검 및 통합 확인 | jettie.lee, Joshua.choi | 09/24 15:00 | 09/24 22:00 | 기능 구현 마감 |
| 11 | V1 1차 배포 | jettie.lee, Joshua.choi | 09/25 10:00 | 09/25 18:00 | 서버·DB·프론트 연결 |
| 12 | 배포 환경 테스트 및 오류 수정 | jettie.lee, Joshua.choi | 09/26 10:00 | 09/26 15:00 | 실제 환경 검증 |
| 13 | 수정 버전 재배포 및 회귀 테스트 | jettie.lee, Joshua.choi | 09/26 15:00 | 09/26 18:00 | 주요 기능 재확인 |
| 14 | 최종 보완 및 안정화 | jettie.lee, Joshua.choi | 09/27 10:00 | 09/27 18:00 | 버그·보안·문서 보완 |

<br />

# 컨벤션 룰

## 1. 브랜치 전략

MULO Backend는 다음 3개의 장기 브랜치를 사용합니다.

| 브랜치 | 용도 |
|---|---|
| `feature` | 백엔드 기능 개발을 진행하는 공용 개발 브랜치 |
| `develop` | 개발이 완료된 기능을 통합하는 브랜치 |
| `main` | 배포를 위한 브랜치 |

별도의 `feat/*`, `fix/*` 등의 작업 브랜치는 생성하지 않습니다.

기본 개발 흐름은 다음과 같습니다.

```text
feature → develop → main
```

`develop`, `main` 브랜치에서는 직접 개발하거나 직접 Push하지 않습니다.

작업 시작 전에는 원격 `feature` 브랜치의 최신 변경사항을 반영합니다.

```bash
git switch feature
git pull origin feature
```

Push 전에도 원격 `feature` 브랜치의 변경사항을 다시 반영하고, 충돌 여부 및 테스트 결과를 확인한 후 Push합니다.

`feature → develop` PR은 최소 1명의 Reviewer 승인을 받은 후 수동으로 Merge합니다.

<br />

## 2. 코드 스타일 가이드

현재 별도의 `.editorconfig`는 사용하지 않습니다.

Java 코드 스타일 검사는 Checkstyle을 통해 관리합니다.

<br />

## 3. Checkstyle 설정

현재 프로젝트에서 적용 중인 주요 Checkstyle 규칙은 다음과 같습니다.

| 항목 | 규칙 |
|---|---|
| 미사용 Import | 허용하지 않음 (`UnusedImports`) |
| 와일드카드 Import | 허용하지 않음 (`AvoidStarImport`) |
| 제어문 중괄호 | 중괄호 사용 필수 (`NeedBraces`) |

Checkstyle 설정 파일:

```text
config/checkstyle/checkstyle.xml
```

로컬에서는 다음 명령어로 검사할 수 있습니다.

```bash
./gradlew checkstyleMain
```

<br />

## 4. 커밋 메시지 컨벤션

커밋 메시지는 다음 형식을 사용합니다.

```text
<type>: <작업 내용> #<이슈번호>
```

| Type | 설명 |
|---|---|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `docs` | 문서 수정 |
| `style` | 코드 동작에 영향을 주지 않는 스타일 수정 |
| `refactor` | 코드 리팩터링 |
| `test` | 테스트 코드 추가 및 수정 |
| `chore` | 기타 설정 및 유지보수 작업 |

예시:

```text
feat: 홈 화면 지도 조회 기능 구현 #57
style: 와일드카드 import 제거 #57
```

<br />

## 5. Pull Request 규칙

- 하나의 PR은 하나의 목적을 가지도록 작성합니다.
- `feature → develop` 방향으로 PR을 생성합니다.
- 최소 1명의 Reviewer 승인이 필요합니다.
- 필요한 테스트가 통과해야 합니다.
- Merge Conflict가 없어야 합니다.
- Secret이 포함되어 있지 않은지 확인합니다.
- DB, API, Dependency 변경사항이 있다면 PR에 명시합니다.
- 관련 Issue 번호를 작성합니다.
- 자동 Merge를 사용하지 않고 수동으로 Merge합니다.
- `.github/PULL_REQUEST_TEMPLATE.md`가 존재하는 경우 해당 Template을 우선 적용합니다.

<br />

## 6. 데이터베이스 변경 규칙

DB Schema 변경은 Flyway Migration을 기준으로 관리합니다.

- JPA `ddl-auto`는 `validate`를 사용합니다.
- `update`, `create`, `create-drop`을 사용하지 않습니다.
- Schema 변경 시 새로운 Flyway Migration을 추가합니다.
- 이미 공유되거나 적용된 Migration 파일은 수정하지 않습니다.
- Migration 추가 전 `feature` 브랜치의 최신 Migration Version을 확인합니다.
- 동일한 Migration Version이 생성되지 않도록 확인합니다.

현재 Migration 파일의 최신 Version은 `V2`입니다.

Migration 파일 위치:

```text
src/main/resources/db/migration
```

Flyway 설정:

```text
location: classpath:db/migration
validate-on-migrate: true
```

<br />

## 7. 테스트 규칙

기본 테스트는 다음 명령어로 실행합니다.

```bash
./gradlew test
```

변경 범위가 큰 경우 전체 Build를 수행합니다.

```bash
./gradlew clean build
```

DB 관련 변경사항 검증 시 로컬 DB를 실행한 후 테스트합니다.

```bash
docker compose up -d
./gradlew test
```

실패한 테스트를 임의로 삭제하거나 비활성화하지 않으며, 실행하지 않은 테스트를 통과했다고 기록하지 않습니다.

<br />

# 트러블 슈팅

## 1. 날씨 API 호출 구조 재검토 및 Weather 테이블 추가

### 🐞 에러 내용

초기에는 홈 화면에 날씨를 표시할 때 사용자의 요청마다 외부 날씨 API를 호출하는 방식으로 설계했습니다.

하지만 사용자가 증가할 경우 동일한 지역의 날씨를 반복적으로 요청하면서 외부 API 호출량이 불필요하게 증가할 수 있다는 문제를 발견했습니다.

### 🔍 원인 분석

날씨는 사용자별로 서로 다른 데이터가 아니라 동일한 지역과 시간대의 사용자들이 공유할 수 있는 데이터임에도 사용자 요청마다 외부 API를 호출하도록 설계한 것이 원인이었습니다.

또한 외부 API 호출에만 의존할 경우 외부 API의 일시적인 호출 실패나 응답 지연이 서비스에 직접 영향을 줄 수 있다는 문제도 고려해야 했습니다.

### ✅ 해결 방법

사용자 요청마다 날씨 API를 호출하는 대신 지역별 날씨 정보를 저장하는 `weather` 테이블을 추가하는 방향으로 구조를 변경했습니다.

날씨 정보를 일정 주기로 갱신하고, 사용자가 홈 화면에 진입했을 때 저장된 데이터를 활용하는 구조를 검토했습니다.

DB Schema는 Flyway를 통해 관리하며, 기존 Migration 적용 이후 Schema 변경이 필요한 경우 기존 Migration을 수정하지 않고 새로운 Migration을 추가하여 변경 이력을 관리합니다.

### 회고

외부 API를 사용할 때 단순히 필요한 시점마다 호출하는 것이 아니라 데이터의 변경 주기와 여러 사용자가 같은 데이터를 재사용할 수 있는지를 함께 고려해야 한다는 것을 알게 되었습니다.

또한 테이블을 설계할 때 실제 저장할 데이터와 정책을 충분히 검토한 후 Schema를 확정하는 것이 중요하다는 점을 배웠습니다.

<br />

# ERD

> ERD 이미지 추가 예정

<br />

# API

API는 `/api`를 공통 Prefix로 사용합니다.

상세 API 명세는 다음 문서를 참고합니다.

[API 설계 문서](https://github.com/100-hours-a-week/KTB4-16th-wiki/wiki/F2.-API-%EC%84%A4%EA%B3%84)

<br />

# 배포 환경 및 CI/CD 파이프라인

## CI

GitHub Actions를 이용하여 `develop` 브랜치를 대상으로 하는 Pull Request에서 CI를 실행합니다.

```text
feature
   │
   │ Pull Request
   ▼
develop
   │
   └─ GitHub Actions
        ├─ Java 21 환경 구성
        ├─ Checkstyle 검사
        └─ Java Compile 검사
```

CI 실행 환경 및 단계는 다음과 같습니다.

| 항목 | 설정 |
|---|---|
| 실행 조건 | `develop` 대상 Pull Request |
| 실행 환경 | `ubuntu-latest` |
| Java | Temurin Java 21 |
| Build Tool | Gradle |
| 코드 스타일 검사 | `./gradlew checkstyleMain` |
| Java 컴파일 검사 | `./gradlew compileJava` |
| 자동 테스트 | 현재 CI에 포함되지 않음 |

현재 CI에서는 `./gradlew test`를 자동으로 실행하지 않으므로 테스트는 로컬에서 별도로 수행합니다.

## CD

현재 저장소에서는 자동 배포를 수행하는 CD Workflow가 확인되지 않았습니다.

V1 배포 일정에 맞춰 배포 환경 및 배포 파이프라인을 구축한 후 해당 내용을 추가할 예정입니다.

## 로컬 개발 환경

현재 Docker Compose는 로컬 개발용 MySQL 실행에 사용합니다.

| 항목 | 환경 |
|---|---|
| Java | Java 21 |
| Spring Boot | 4.1.1 |
| Database | MySQL 8.4 |
| DB 실행 환경 | Docker Compose |
| DB Migration | Flyway |

<br />

# 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|---|---|---|
| Checkstyle | Java 코드 스타일 및 정적 규칙 검사 | 팀 코드 스타일 통일 및 기본적인 코드 품질 검증 |
| JUnit Platform | Java 테스트 실행 환경 | 단위 및 통합 테스트 실행 |
| Flyway | DB Schema Migration 관리 | DB Schema 변경 이력 및 Version 관리 |
| Gradle | Build 및 검증 Task 실행 | 컴파일, 테스트, Checkstyle 등의 작업 관리 |

현재 JaCoCo, SonarQube, Java Test Fixtures는 프로젝트에서 사용이 확인되지 않아 포함하지 않았습니다.