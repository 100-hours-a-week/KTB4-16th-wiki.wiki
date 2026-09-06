# [뮤로] 3단계 설계

'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.

## 이어지는 설계임을 먼저 밝힌다

2단계에서 우리는 CI 도구를 도입하지 않기로 결정했다. 대신 PR 리뷰와 로컬 빌드 확인, 수동 태깅으로 통합 절차를 대체하기로 했다. 

## [CD(지속적 배포) 파이프라인 설계] (목차)

1. CD가 우리팀에 필요한가
2. 대체 절차 설계 
3. 배포 전략과 선택 근거
4. 배포 검증 및 Rollback 설계
5. 배포 보안 설계
6. **현재 CD 구조가 가진 한계**
7. 재검토 조건

## 1. CD가 우리팀에 필요한가

CD는 흔히 두 가지 의미로 쓰인다. Atlassian은 Continuous Delivery를 "빌드와 테스트를 통과한 결과물을 언제든 배포할 수 있는 상태로 자동으로 준비해두되, 실제 프로덕션 반영은 사람이 최종 승인하는 방식"으로, Continuous Deployment를 "그 승인 절차마저 없애고 테스트를 통과하면 자동으로 프로덕션까지 반영되는 방식"으로 구분한다.

- 참고자료 : https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment

2단계에서 이미 확인했듯, 우리는 테스트 코드가 없다. Continuous Deployment(사람 승인 없이 자동으로 프로덕션까지 반영)는 테스트를 통과하면 안전하다는 전제 자체가 우리에게는 성립하지 않는다. 애초에 완전 자동 배포를 목표로 두는 것은 우리 상황과 맞지 않다.

최종 결정 : CD 도구 미도입

그래서 우리는 별도의 CD 도구를 도입하지 않고 VM 구조에서(2대) 수동으로 블루-그린과 유사한 절차를 수행하는 방식을 선택했다. 

## 2. 대체 절차 설계

구체적인 절차는 다음과 같다.

1. 개발자가 새 버전 이미지를 build 후 Artifact Registry에 push 
2. 현재 Standby VM에 새 이미지를 pull, docker compose up -d
3. Standby VM에서 헬스체크 
4. 문제 없으면 Nginx 연결을 새 버전이 올라간 VM으로 전환
    1. 문제 발생 시, Active VM으로 다시 전환 (롤백)
5. 트래픽이 넘어온 것을 확인한 뒤, 기존 Active였던 VM은 다음 배포를 위한 Standby로 전환

- 수동 배포 승인 정책
    - main branch를 대상으로 한 Pull Request가 승인 후 병합되어야함
    - 개발 담당자가 주요 기능을 수동 테스트로 완료해야함
    - 인프라 담당자가 새로운 환경변수나 시크릿이 생겼을 시 변경 여부를 확인해야함
    - 인프라 담당자 1명이 배포를 승인해야함
    - RollBack 준비 완료시
- 이 절차는 완전히 자동화되어 있지 않기 때문에 사람이 매번 수행해야 하지만, 배포 빈도가 하루 1~3회 수준이라 인프라 담당자 2명이 번갈아 수행해도 무리가 없는 수준이라고 판단했다.

### **3. 배포 전략과 선택 근거**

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
- 결론은 Blue-Green을 선택했다 선택한 이유는
    1. 기존에 사용하기로 한 Nginx를 트래픽 전환에 활용하고, 문제가 발생하면 Nginx의 연결 대상을 기존 환경으로 되돌려 빠르게 Rollback할 수 있다.
    2. 신규 버전을 사용자에게 노출하기 전에 실행 상태와 핵심 기능을 확인할 수 있다.
    3. v1 기준 사용자가 많지 않아 일부 사용자에게 10%, 50%씩 배포하는 Canary 방식의 결과를 판단하기 어렵다.
    4. Docker Compose는 Rolling Update를 기본적으로 제공하지 않으므로 수동 Blue-Green 방식이 더 단순하다.
- 참고자료 : https://velog.io/@takuya/ci-cd-testing-tools
- 참고자료 : https://velog.io/@eeeasy-code/%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5-%EC%A2%85%EB%A5%98-%EB%A1%A4%EB%A7%81-%EB%B8%94%EB%A3%A8-%EA%B7%B8%EB%A6%B0-%EC%B9%B4%EB%82%98%EB%A6%AC
- 참고자료 : https://jay-ji.tistory.com/99

### 4. 배포 검증 및 Rollback 설계

- **Health Check / 배포 검증 기준**
- Health Check
    - 컨테이너가 Running 상태여도,  애플리케이션이 500이나 503 같은 에러 응답을 지속적으로 내보내는 상황이 생길 수 있다.
    - 또한 초기 사용자 경험과 브랜드 신뢰도를 보호해야 한다. 출시 초기에는 대부분 신규 사용자이므로 첫 사용에서 500 오류를 경험하면 서비스에 다시 방문하지 않을 가능성이 있다. Health Check를 통해 최소한 실행 불가능한 버전이 사용자에게 노출되는 것을 방지한다.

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
        - 깊이 보단 넓이에 집중한다.
        - 복잡한 테스트를 생략하고, 핵심 기능만 점검한다.
            - v1 MVP 단계에서 핵심 기능이 동작하지 않는다면 핵심 가치를 제공할 수 없는 우리 서비스에서 다른 테스트를 더 해야할 이유가 없다.
        
- 그렇기에 배포 성공 기준은 아래의 조건을 만족해야한다
- “핵심 기능이 제대 로 동작하는가?”에 대한 Smoke Test,
- “부가 기능이 최소한 정상적으로 응답하는가?”에 대한 HTTP Status,
- “서비스가 사용자 요청을 처리할 준비가 되었는가?” 에 대한 Health Check

#### Rollback 절차

- Green 환경 검증 실패시
    - Nginx는 기존 Blue 환경을 계속 바라보도록 유지한다.
    - 가용성을 위해 Green VM을 다시 Blue 환경으로 변경하고 트래픽을 전환한다.
    - Cloud Logging을 통해 실패 원인을 파악한다.
    
- Green 환경 트래픽 전환 후 장애 발견 시
    - Nginx 내용과 Compose를 수정하여 이전 Blue 환경으로 되돌린다.
    - nginx -t, Reload하여 사용자 트래픽을 기존 Blue 환경으로 다시 전환한다.
    - 기존 Blue 환경의 Health Check와 핵심기능 Smoke Test를 수행하여 서비스가 정상적으로 복구되었는지 확인한다.
- 참고자료 : https://tech.hancom.com/automate-failover-with-health-check/
- 참고자료 : https://momomooo.tistory.com/207
- 참고자료 : https://velog.io/@yorange50/DOCKER-Docker-Compose-%EC%8B%A4%ED%96%89-%EC%88%9C%EC%84%9C%EC%99%80-Health-Check
- 참고자료 : https://rupijun.tistory.com/entry/%EC%8A%A4%EB%AA%A8%ED%81%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4-%ED%92%88%EC%A7%88-%EB%B3%B4%EC%A6%9D%EC%9D%98-%EC%B2%AB-%EB%B0%A9%EC%96%B4%EC%84%A0
- 참고자료 : https://nrise.github.io/posts/smoke-test/

#### 5. 배포 보안 설계

- SSH Key
    - v1은 빠른 출시가 중요하고 배포 대상이 VM 2대이므로, 별도의 운영 계정을 여러 개 구성하지 않고 인프라팀 계정을 2명이 사용한다.
- GCP IAM
- Root 권한으로 팀원들이 공유하게 되면 아래와 같은 문제들이 생긴다
    - Access Key Github 노출 = 계정 탈취
    - 무제한 적인 액세스를 제공하기 때문에 인간의 실수로 나오는 문제가 인프라 전체를 위협
        - VM 삭제, 종료등
    - 위와 같은 문제 들로 인해 Root 계정으로 모든 팀원들이 사용하면 안된다
- 그렇기에 개발팀과 운영팀의 권한을 다르게 가져야한다.
- 예시
    - 우리 서비스에서 자원 사용량은 정상인데 DB에 데이터 내용이 제대로 저장되지 않는 것과 같은 서버에 문제가 아닌 코드레벨에 문제가 생길 수 있다. 현재 인프라팀은 배포가 완료되었을때 문제가 생기면 개발팀에서 어떤 코드를 짰는지 인프라팀에서는 알기 어렵기 때문에 개발팀에서 해결해주어야 하는 문제들이 존재한다.
    - 응답 시간 및 리소스 활용률과 같은 성능 지표를 개발팀에서 확인하는 경우
    - 단일 요청이 애플리케이션에서 다양한 서비스와 구성요소를 거치는 과정을 확인해야 하는 경우
- 그렇기에 개발팀에게 Cloud Logging에 접근할 수 있는 권한을 부여하여 개발팀이 배포가 완료된 후 개발 코드단에서 문제가 있는지 확인하고 확인되면 인프라팀에게 롤백을 요청한다던지와 같은 일을 해야함(책임 분리)
- 그렇기에 Cloud Logging을 사용할 수 있는 최소권한의 IAM을 개발팀에게 부여하기로 결정함

- 참고자료 : https://cloud.google.com/products/observability/pricing?hl=ko
- 참고자료 : https://blog.naver.com/classmethodkr/224095701043
- 참고자료 : https://cloud.google.com/discover/what-is-application-monitoring?hl=ko
- 참고자료 : https://www.youtube.com/watch?v=pDg7qxQMNFo&t=94s

- Registry Credential
    - 레지스트리 권한은 인프라팀에서 관리하기로 결정했다.
    - 개발팀에는 Registry 권한을 부여하지 않는다. 개발팀은 GitHub에 코드를 병합하고, 인프라팀이 승인된 코드를 이용하여 Image Build와 Push를 수행해야하고,  Registry의 Image는 실제 운영환경에 배포되는 최종 Artifact이므로 잘못 변경되거나 삭제되면 배포와 Rollback에 직접적인 영향을 준다.
    - 개발팀에 Image Push와 삭제 권한까지 부여하면 실수로 기존 Image Tag를 덮어쓰거나 Rollback에 필요한 Image를 삭제하는 휴먼 에러가 발생할 수 있다.
    
- Application Secret
    - GCP secret manager를 사용하기로 했다.
    - 우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 최소 수준의 Secret 관리가 필요하다.
    - 이미 GCP를 사용하고 있어 Compute Engine 서비스 계정과 IAM 을 그대로 사용할 수 있고, 별도의 Vault을 도입할 때 얻는 이익보다 관리 대상과 인증 과정이 늘어나는 부담이 크므로 GCP Secret Manager를 사용하려고 한다.
    - 참고자료 : https://soondububu.tistory.com/58
    - 참고자료 : https://cloud.google.com/security/products/secret-manager?hl=ko#features
    - 참고자료 : https://rang-dev.tistory.com/26
    - 참고자료 : https://docs.cloud.google.com/secret-manager/docs/authentication

#### **6. 현재 CD 구조가 가진 한계**

- 휴먼 에러 발생 가능성
    - 잘못된 Image Tag를 선택하거나, Blue와 Green 환경을 헷갈려 잘못 설정하거나, Nginx 연결 대상을 잘못 변경할 수 있다.
    - 이를 줄이기 위해 배포할 Semantic Version, Secret Version, 현재 활성 환경과 Rollback 대상 환경을 배포 체크리스트에 기록해야 한다.
- 배포 빈도가 증가하면 운영 부담이 커진다
    - 현재는 VM 2대와 인프라 담당자 2명으로 관리할 수 있지만, 하루 1~3회 + Hotfix 배포가 많아지면 동일한 작업을 반복해야 한다.
    - 또한 배포 대상 VM과 서비스가 증가하면 수동 방식이 배포 속도가 더욱 늦춰진다.
- 수동 검증만으로 모든 오류를 발견하기 어렵다.
    - 현재는 백엔드 테스트 코드와 CI가 없으므로 Health Check와 Smoke Test를 중심으로 신규 버전을 검증한다. 핵심 기능의 실행 여부는 확인할 수 있지만, 특정 입력이나 예외 상황에서 발생하는 오류는 발견하기 어려울 수 있다.
- Secret 변경 시 컨테이너를 다시 배포해야 한다
    - Secret Manager의 값을 배포 시점에 환경변수로 주입하므로 이미 실행 중인 컨테이너에는 변경된 Secret이 자동 반영되지 않는다. 예시로 DB 비밀번호나 외부 API Key가 변경되면 다시 배포를 진행해야하는 번거로움이 생길 수 있다.

## 7. 재검토 조건

아래 조건이 충족되면 CD 파이프라인 도입을 다시 검토한다.

- VM 대수가 늘어나, 수동 배포를 하는 과정에 드는 시간이 늘어나고 위험부담이 커질 때
- 배포 빈도가 하루 3회를 넘어서, 인프라 담당자 2명이 매번 수동으로 헬스체크와 VM 전환을 수행하는 것이 부담되는 시점
- 2단계에서 정의한 CI 재검토 조건이 충족되어 CI 파이프라인을 실제로 구축하게 되는 시점. 1번(CI가 왜 필요한가)에서 말한 것과 같은 관점에서 CI가 생기면 그 뒤에 CD를 붙이는 것이 자연스러운 다음 단계가 된다.