# [뮤로] 3단계 설계

'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.

## 이어지는 설계임을 먼저 밝힌다

2단계에서 우리는 CI 도구를 도입하기로 결정했다. 

## [CD(지속적 배포) 파이프라인 설계] (목차)

1. CD 도입 필요성
2. CD 적용 방식 결정
3. CD Pipeline 설계
4. 배포 전략 결정
5. 배포 검증 및 Rollback 설계
6. 배포 보안 설계
7. 현재 CD 구조가 가진 한계

## 1. CD 도입 필요성

CD는 흔히 두 가지 의미로 쓰인다. Atlassian은 Continuous Delivery를 "빌드와 테스트를 통과한 결과물을 언제든 배포할 수 있는 상태로 자동으로 준비해두되, 실제 프로덕션 반영은 사람이 최종 승인하는 방식"으로, Continuous Deployment를 "그 승인 절차마저 없애고 테스트를 통과하면 자동으로 프로덕션까지 반영되는 방식"으로 구분한다.

- 하루 1~3번의 배포 요구를 만족시키기 위해 수동 배포를 진행한다면 배포 과정에서 개발자의 실수로 인한 오류가 발생할 수 있고 매번 수동 배포로 인한 배포 시간이 소요된다.
- 2단계에서 이미 CI 도입이 결정된 상황에서 통합은 자동화하고 배포를 자동화하지 않는 것은 비효율적이라고 생각한다. 검증된 코드를 배포만 하면 되기 때문이다.
- 또한 인프라 2명의 인원으로 CD 설계 및 구축을 하는 것은 매번 수동 배포를 통해 시간을 소요하는 것보다 시간적으로도 안정성의 문제로도 합리적인 선택이라고 생각한다.
- 2단계에서 검토한 GitHub Actions 워크플로 뒤에 배포 단계만 추가하면 되므로 확장이 쉽다.

최종 결정 : CD 도구 도입 (GitHub Actions)

- 참고자료 : https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment
- 참고자료 : https://f-lab.kr/insight/ci-cd-and-agile-20260623

## 2. CD 적용 방식 결정

- Continuous Deployment 방식
    - 운영 환경은 PR을 통한 승인이 되는 경우만 배포가 진행되기 때문에 추가적인 승인이 필요하지 않다고 판단했다.
    - develop → main Pull Request가 승인되어 main 브랜치에 병합되면, main 브랜치의 Merge 이벤트를 기준으로 운영 배포 Workflow가 자동 실행된다.

## 3. CD Pipeline 설계

CI/CD 아키텍처 다이어그램 

<img width="2179" height="2720" alt="Image" src="https://github.com/user-attachments/assets/1afcb22a-b362-4d9d-bafe-444f3c0147ee" />

VM에 SSH로 접속하여 컨테이너에 배포는 다음과 같이 이루어진다 

1. 현재 Active/Standby 포트 판별 로직 실행
2. Standby 컨테이너에 새 버전의 이미지 pull
3. 배포 검증 (검증에 대한 설명은 5. 배포 검증 및 Rollback 설계 에서 다뤘습니다)
4. 미리 작성해둔 Blue-Green Swich 파일 실행을 통한 전환 (Nginx 전환)
5. 이전 Active VM 종료

## **4. 배포 전략과 선택 근거**

현재 가용성을 99.9% 보장하고 있기 때문에 짧은 다운타임은 허용되는 수준이지만, 하루 1~3회의 배포가 이뤄지기 때문에 배포 시간대와 사용자가 일반적으로 활동하는 시간대가 겹치지 않을거라는 보장을 할 수 없다. 또한 사용자가 서비스를 이용하지 못하게 된다면 서비스 신뢰도가 하락할 수 있고, 초기 사용자 이탈율이 증가할 수 있다. 그렇기 때문에 무중단 배포 전략 중 대표적인 3가지 전략을 비교하여 선택했다. 

- Blue-Green
    - 최신 파일과 구버전 파일 2개 환경을 병렬로 운영하는 방식
    - 문제가 있으면 즉시 구 환경으로 롤백가능
    - 위험은 낮지만 리소스 비용이 2배
    - 신 버전에 대한 테스트 선행 필요
- Canari
    - 새 버전을 조금씩 사용자에게 공개하는 방식
    - 10% → 50% → 100%와 같이 단계적으로 릴리스
    - 문제의 영향 범위를 최소화
- Rolling Update
    - 애플리케이션이 실행되는 동안 기존 버전도 계속 운영되므로 사용자에게 서비스 중단을 최소화
    - 점진적으로 변경사항을 배포하기 때문에, 문제가 발생했을 때 빠르게 이전 버전으로 되돌릴 수 있는 유연성을 제공
    - Docker Compose에서는 제공하지 않는 방식
- 최종 선택 : Blue-Green
    1. 기존에 사용하기로 한 Nginx를 트래픽 전환에 활용하고, 문제가 발생하면 Nginx의 연결 대상을 기존 환경으로 되돌려 빠르게 Rollback할 수 있다. IP를 아직 넘기기 전(4번 단계 이전)에 문제가 발견되면, Standby VM만 이전 상태로 되돌리면 되므로 사용자에게 영향이 없다.
    2. IP를 넘긴 후(배포 완료 후) 문제가 발견되면, IP를 즉시 이전 Active VM(옛 버전이 그대로 떠 있는 상태)으로 되돌린다. 이미지를 다시 빌드하거나 git을 되돌릴 필요 없이, 방금 전환했던 IP를 원래대로 되돌리는 것만으로 이전 버전 서비스가 즉시 복구된다.
    3. 신규 버전을 사용자에게 노출하기 전에 실행 상태와 핵심 기능을 확인할 수 있다.
    4. v1 기준 사용자가 많지 않아 일부 사용자에게 10%, 50%씩 배포하는 Canary 방식의 결과를 판단하기 어렵다.
    5. Docker Compose는 Rolling Update를 기본적으로 제공하지 않으므로 수동 Blue-Green 방식이 더 단순하다.

- 참고자료 : https://velog.io/@takuya/ci-cd-testing-tools
- 참고자료 : https://velog.io/@eeeasy-code/%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5-%EC%A2%85%EB%A5%98-%EB%A1%A4%EB%A7%81-%EB%B8%94%EB%A3%A8-%EA%B7%B8%EB%A6%B0-%EC%B9%B4%EB%82%98%EB%A6%AC
- 참고자료 : https://jay-ji.tistory.com/99

### 5. 배포 검증 및 Rollback 설계

- Health Check
    - 컨테이너가 Running 상태인지 확인하는 검증 단계가 필요하다
    - 서버의 비정상 상태를 신속하게 탐지해야 한다.
    - 새 버전 배포 후 헬스체크가 통과된 경우에만 실제 트래픽을 유입시켜 오류를 방지한다.

참고자료 : https://www.pwc.com/kr/ko/insights/industry-focus/voice-of-the-consumer-survey.html

[행정기관 및 공공기관 정보시스템 안정성 고시(행정안전부 고시 제2026-23호).pdf](attachment:4019c764-842d-4839-b5f1-c69e71711486:%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%86%E1%85%B5%E1%86%BE_%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%87%E1%85%A9%E1%84%89%E1%85%B5%E1%84%89%E1%85%B3%E1%84%90%E1%85%A6%E1%86%B7_%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5(%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%AB%E1%84%87%E1%85%AE_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5_%E1%84%8C%E1%85%A62026-23%E1%84%92%E1%85%A9).pdf).pdf)

- HTTP Status
    - Health Check와 핵심 기능 Smoke Test만 수행하면 검증 대상에 포함되지 않은 부가 기능의 오류를 발견하지 못할 수 있고, 핵심 기능은 정상이여도 부가 기능이 500번대 오류를 반환한다면, 정상 배포라고 판단하기 어렵다.
    - 또한 외부 API가 응답하지 않거나 응답이 지연될 경우 Backend의 요청이 누적되어 외부 API와 관계없는 기능까지 느려지는 장애 전파가 발생할 수 있다.
    - 따라서 HTTP Status 검증은 핵심 기능뿐 아니라 부가 기능의 명백한 오류와 외부 API 장애 전파 가능성을 빠르게 확인하기 위해 필요하다.
    
    - 참고자료 : https://wikidocs.net/298460
    - 참고자료 : https://www.cncf.co.kr/cloud-native/http-status/
    - 참고자료 : https://engineerinsight.tistory.com/70

- Error Rate
    - v1 기준 사용자가 많지 않은 서비스에서 한 두건의 실패만 생겨도 Error Rate는 크게 변할 수 있다.
    - 그렇기에 초기에 Error Rate는 배포 검증 기준에는 불필요하다.
    - 참고자료 : https://sre.google/workbook/alerting-on-slos/#low-traffic-services-and-error-budget-alerting

- Smoke Test
    - 특징
        - 핵심 기능을 얕고 빠르게 검증하는 테스트
        - 복잡한 테스트를 생략하고, 핵심 기능만 점검한다.
            - v1 MVP 단계에서 핵심 기능이 동작하지 않는다면 핵심 가치를 제공할 수 없는 우리 서비스에서 다른 테스트를 더 해야할 이유가 없다.
        
- 그렇기에 배포 성공 기준은 아래의 조건을 만족해야한다
- “핵심 기능이 제대 로 동작하는가?”에 대한 Smoke Test,
- “부가 기능이 최소한 정상적으로 응답하는가?”에 대한 HTTP Status,
- “서비스가 사용자 요청을 처리할 준비가 되었는가?” 에 대한 Health Check

#### Rollback 절차

- Green 환경 검증 실패시
    - Nginx는 기존 Blue 환경을 계속 바라보도록 유지한다.
    - Cloud Logging을 통해 실패 원인을 파악한다.
    - 문제 수정 후 재배포한다.
    
- Green 환경 트래픽 전환 후 장애 발견 시
    - 인프라 담당자가 GitHub Actions의 수동 Rollback Workflow를 실행한다.
    - Rollback Workflow는 Active VM을 Blue 환경으로 변경하고,
    - 이전 Blue 환경의 Health Check 및 핵심 기능 Smoke Test를 수행한다.
    - 서비스 복구 후 Cloud Logging과 Green 컨테이너 로그를 통해 장애 원인을 분석한다.

- 참고자료 : https://tech.hancom.com/automate-failover-with-health-check/
- 참고자료 : https://momomooo.tistory.com/207
- 참고자료 : https://velog.io/@yorange50/DOCKER-Docker-Compose-%EC%8B%A4%ED%96%89-%EC%88%9C%EC%84%9C%EC%99%80-Health-Check
- 참고자료 : https://rupijun.tistory.com/entry/%EC%8A%A4%EB%AA%A8%ED%81%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4-%ED%92%88%EC%A7%88-%EB%B3%B4%EC%A6%9D%EC%9D%98-%EC%B2%AB-%EB%B0%A9%EC%96%B4%EC%84%A0
- 참고자료 : https://nrise.github.io/posts/smoke-test/
- 참고자료 : https://www.jaenung.net/tree/46704

## 6. 배포 보안 설계

GCP IAM / Cloud Logging

- Root 권한으로 팀원들이 공유하게 되면 아래와 같은 문제들이 생긴다
    - Access Key Github 노출 = 계정 탈취
    - 무제한 적인 액세스를 제공하기 때문에 인간의 실수로 나오는 문제가 인프라 전체를 위협
        - VM 삭제, 종료 등
    - 위와 같은 문제 들로 인해 Root 계정으로 모든 팀원들이 사용하면 안된다
- 그렇기에 개발팀과 운영팀의 권한을 다르게 가져오는 것으로 결정했다.
- 예시
    - 우리 서비스에서 자원 사용량은 정상인데 DB에 데이터 내용이 제대로 저장되지 않는 것과 같은 서버에 문제가 아닌 코드레벨에 문제가 생길 수 있다. 현재 인프라팀은 배포가 완료되었을때 문제가 생기면 개발팀에서 어떤 코드를 짰는지 인프라팀에서는 알기 어렵기 때문에 개발팀에서 해결해주어야 하는 문제들이 존재한다.
    - 응답 시간 및 리소스 활용률과 같은 성능 지표를 개발팀에서 확인하는 경우
    - 단일 요청이 애플리케이션에서 다양한 서비스와 구성요소를 거치는 과정을 확인해야 하는 경우
- 그렇기에 개발팀에게 Cloud Logging에 접근할 수 있는 권한을 부여하여 개발팀이 배포가 완료된 후 개발 코드단에서 문제가 있는지 확인하고 확인되면 인프라팀에게 롤백을 요청한다던지와 같은 일을 해야함(책임 분리)
- 그렇기에 Cloud Logging을 사용할 수 있는 최소권한의 IAM을 개발팀에게 부여하기로 결정했다.

- 참고자료 : https://cloud.google.com/products/observability/pricing?hl=ko
- 참고자료 : https://blog.naver.com/classmethodkr/224095701043
- 참고자료 : https://cloud.google.com/discover/what-is-application-monitoring?hl=ko
- 참고자료 : https://www.youtube.com/watch?v=pDg7qxQMNFo&t=94s

Secret (API Key, Access Token, SSH Key 등의 민감 정보)

- GitHub Actions 도입을 결정지었기 때문에, GitHub Secrets 를 사용하기로 했다. 추후 서비스가 크게 성장하여 강력한 보안이 필요하게 된다면 보안 관련 서드 파티들을 검토할 예정이다.
    - 별도의 복잡한 인증 도구(Vault 등)를 설치할 필요 없이, 워크플로 YAML 파일에서 ${{ secrets.MY_SECRET_NAME }} 형식으로 즉시 호출할 수 있다.
- 우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 Secret 관리가 필요하다.
- 코드 저장소에서는 민감 정보를 완전히 제거하고, 배포 과정에서만 안전하게 주입하도록 설계했다.
- 참고자료 : https://docs.github.com/ko/get-started/learning-to-code/storing-your-secrets-safely
- 참고자료 : https://eonhwa-theme.tistory.com/222

## 7. 현재 CD 구조가 가진 한계

1. 제한된 배포 검증 범위

현재는 Health Check, HTTP 응답 검증 및 핵심 기능 Smoke Test를 중심으로 신규 버전을 검증한다. 이 방식은 애플리케이션이 실행되고 주요 기능이 동작하는지는 빠르게 확인할 수 있지만 다음 문제까지 검증하기는 어렵다.

- 특정 입력에서만 발생하는 오류
- 동시 요청에서 발생하는 데이터 정합성 문제
- 서비스 간 API 호환성 문제
- 외부 API 지연이나 장애에 따른 영향
- 트래픽 증가에 따른 성능 저하

기능과 외부 연동 대상이 증가하면 Smoke Test 대상도 계속 늘어난다. 모든 기능을 Smoke Test에 포함하면 배포 시간이 길어지고, 일부 기능만 검사하면 검증되지 않은 기능에서 장애가 발생할 수 있다. 따라서 서비스 성장 시에는 핵심 비즈니스 로직에 대한 단위 테스트, 통합 테스트, API Contract Test 및 주요 사용자 경로에 대한 E2E Test를 CI 단계에 점진적으로 추가해야 한다.

참고 자료 :  https://blog.pages.kr/3920

1. 롤백에 따른 복구 지연
    - 현재는 트래픽 전환 후 장애가 발견되면 인프라 담당자가 GitHub Actions의 수동 Rollback Workflow를 실행한다. 이 방식은 v1에서는 단순하지만 다음과 같은 한계가 있다.
        - 담당자가 장애를 발견하기 전까지 복구가 시작되지 않는다.
        - 야간이나 담당자 부재 시 복구가 지연될 수 있다.
        - 로그를 확인하고 롤백 여부를 판단하는 시간이 필요하다.
    - 롤백하는 과정을 자동화하지 않으면 수동 프로세스에서 오류가 발생할 수 있고, 복구 시간이 지연된다.
    - 그렇기에 모니터링을 통한 롤백을 자동화 해야하는걸 고려해야한다.

참고 자료 : https://momentnote.dev/deploy-rollback-strategy/

참고 자료 : https://docs.aws.amazon.com/ko_kr/wellarchitected/latest/framework/ops_mit_deploy_risks_auto_testing_and_rollback.html

1. 추후 Kubernetes를 도입하는 경우, Kubernetesd의 확장성, 탄력성, 관리 편의성 등을 활용하기 위해서는 새로운 CI/CD 환경이 필요하다.
2. 팀 규모가 커져 수십, 수백 명의 개발자가 동시에 코드를 머지하면 배포 파이프라인에 병목이 생긴다. 앞선 배포가 끝날 때까지 다음 배포가 대기해야 하므로 개발 생산성이 크게 떨어진다.
3. PR이 승인되고 main 브랜치에 병합되고 나서야 CD 워크플로우가 실행되기 때문에 개발하고 배포하는 시간이 지체된다.
4. 파일 하나만 수정해도 전체 테스트가 실행되기 때문에 낭비가 발생한다.