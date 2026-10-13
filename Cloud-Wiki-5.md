
# [뮤로] 2차 5단계 설계

'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.

2차 설계(4단계)에서 구축한 GCP 인프라와 CI/CD 파이프라인을 기반으로, 5단계에서는 서비스가 이미 큰 규모로 성장한 상황을 가정하고 이를 어떻게 확장할 지를 다룬다.

## 설계 대전제

- 가정 1. 2차 설계 5단계는 v3 의 기능을 기준으로 한다.
- 가정 2. 서비스는 4단계(v2) 설계 때보다 한 번 더 크게 성장했다.
- 가정 3. 조직이 커졌다. 서비스별로 별도의 레포지토리를 운영하며 배포 사이클도 다른 MSA 아키텍처 구조로 변경되었다. 인프라 운영 인원은 4명이다.
- 가정 4. v3에서는 전체 인프라를 GCP에서 AWS로 마이그레이션한다. 5단계의 운영 플랫폼 판단은 AWS에서 결정한다. AWS로 마이그레이션하는 이유는 스타트업 크레딧을 통해 1000크레딧을 받기 때문이다.
- 가정 5. 서비스에서 가장 중요하게 생각하는 가치는 확장성이다. 이미 폭발적으로 성장한 서비스이기 때문에 트래픽 뿐 아니라 조직과 서비스도 이전보다 더 빠른 속도로 늘어나고 있다고 가정한다.

## [Kubernetes 기반 운영 플랫폼 설계] (목차)

1. Kubernetes 도입 조건 정의
2. Kubernetes 도구 결정
3. Kubernetes Architecture 설계
4. Kubernetes 배포 전략 설계
5. Kubernetes 운영 실패 시나리오 설계
6. Kubernetes 도입으로 새롭게 발생하는 운영 비용과 복잡성

## 1. Kubernetes 도입 필요성 분석

쿠버네티스는 컨테이너 운영 플랫폼으로 널리 쓰이지만, 도입할 이유가 되지는 않는다. 서비스가 작고 조직의 규모가 작으면 쿠버네티스는 오히려 과한 선택이 되고, ECS로 충분히 해결된다면 ECS를 쓰는 것도 좋은 설계다.

4단계에서 이 판단을 5단계로 넘겼다. v3에서는 인프라를 새로 구축하므로 운영 플랫폼을 정하기에 적절한 시점이라고 생각한다. 따라서 현재의 상황을 근거로 쿠버네티스 도입의 필요성을 따져보고자 한다.

이번 판단에서 중요하게 보는 것은 트래픽 수치가 아니라 운영 복잡도다. 트래픽이 늘어난 것 자체는 서버를 더 띄우면 해결되지만, Application과 팀이 늘어나면 서버를 띄우고 관리하는 사람의 일이 함께 늘어난다. 이 일이 지금의 방식으로 감당되는지를 아래 네 가지 관점으로 본다.

- Workload 증가
- Application 수 증가
- Resource Isolation
- GitOps

### 1.1. 조직과 Application 구성 변화

v2의 Application은 4개(FE, BE, AI, Chat)였다. v3에서는 조직이 커지고 팀마다 별도 레포를 운영하면서 Application 이 도메인 단위로 나뉜다고 가정한다. 또한 배포 주기 역시 각 팀별로 다르다. 배포 주기는 v1, v2 배포 주기를 기반으로 가정하였다.

1. 웹 프론트 팀
    - 웹 프론트, 관리자 프론트
    - 정적 서빙 위주로 가볍고, 배포는 하루 1~2회
    - v3에서는 디자인을 변경할 예정이기 때문에 v2 대비 배포가 잦다.
2. 계정 팀
    - 유저 인증
    - 모든 요청의 앞단이라 변경이 신중하고, 배포는 월 1~2회
3. 코어 팀
    - 자물쇠, 업로드, 장소, 지도, 날씨
    - 서비스의 핵심 읽기, 쓰기 경로이고, 배포는 하루 2~3회
4. 음악 팀
    - 곡 검색, 플레이리스트, Spotify 연동
    - 외부 API 상태에 응답 시간이 좌우되고, 배포는 하루 1~3회
5. 소셜 팀
    - 취향 투표, 친구 자물쇠, 채팅
    - chat은 연결을 오래 유지하는 WebSocket이라 성격이 다르고, 점검 시간에 주 1~3회 배포
6. AI 팀
    - ai-recommend, ai-chatbot, ai-batch-worker, ai-embedding-worker
    - 동기 API, 큐 소비, 주기 작업이 섞여 있고 모델 메모리를 많이 쓰며, 배포는 하루 2~3회
7. 알림/리포트 팀
    - notification-report
    - 월 1회 배치와 부가 기능인 알림이라, 배포는 주 1회

정리하면 다음과 같다.

- Application은 4개에서 13개로 늘었다.
- 배포 주기가 팀마다 다르고, 하루 배포 횟수도 늘어났다.
- 인프라 운영 인원은 2명에서 4명으로 늘었다(가정 3). 늘어난 Application과 팀에 비하면 인원 증가는 작다.
- AWS로 옮기면 4단계의 구성 요소는 다음처럼 대응된다.
    - Compute Engine MIG는 EC2 Auto Scaling Group, ECS, EKS 중 하나로 정한다. (이 문서에서 판단)
    - Cloud SQL은 RDS, Cloud Storage는 S3, Artifact Registry는 ECR, Secret Manager는 Secrets Manager로 대응된다.
    - Cloud Tasks는 SQS와 EventBridge Scheduler 등으로 대응된다. (별도 설계)
- 참고자료 : [https://s-core.co.kr/insight/view/쿠버네티스를-꼭-사용해야-할까/](https://s-core.co.kr/insight/view/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4%EB%A5%BC-%EA%BC%AD-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C/)
- 참고자료 : [https://news.hada.io/topic?id=17991](https://news.hada.io/topic?id=17991)
- 참고자료 : [https://v1-33.docs.kubernetes.io/ko/docs/concepts/overview/](https://v1-33.docs.kubernetes.io/ko/docs/concepts/overview/)
- 참고자료 : [https://www.cncf.co.kr/kubernetes/kubernetes-drawbacks-criteria/](https://www.cncf.co.kr/kubernetes/kubernetes-drawbacks-criteria/)

### 1.2. Workload 증가

트래픽은 v3에서 v2보다 크게 늘었다고 가정한다. 서비스마다 필요한 서버 대수가 달라지고 시간대에 따라서도 크게 달라진다.

- 4단계에서는 Auto Scaling을 보류했다.
    - v2의 Peak 트래픽을 서버 한 대가 이미 감당했기 때문에 고정 대수로 충분했다.
    - v3에서는 이 근거가 사라진다. 고정 대수로 운영하면 Peak 기준으로 서버를 계속 유지해서 평상시에는 절반 가까이 놀고, 평상시 기준으로 운영하면 Peak 때 서비스가 느려진다. (추후 부하테스트를 통해 리포트 작성할 예정)
    - 수동 증설로 대응하면 인프라 인원이 지표를 보고 그때마다 판단해야 한다. 4단계 7.2에서도 서비스마다 성장 속도가 달라서 직접 정하고 유지하는 방식은 점점 어려워진다고 짚었다.
- 서비스마다 스케일을 결정하는 신호가 다르다.
    - Backend는 요청 수나 CPU
    - Chat은 동시 연결 수
    - AI 배치 워커는 큐에 쌓인 작업 수
    - AI 챗봇은 CPU가 포화되기 직전의 지연 변화
    - EC2 Auto Scaling Group은 CPU나 사용자 정의 지표로 확장할 수 있지만, 서비스마다 정책과 지표 연동을 따로 만들고 유지해야 한다.
- 성격이 다른 workload가 다섯 가지로 섞여 있다.
    - 상시 API, 연결 유지형 WebSocket, 큐 소비 워커, 주기 배치, 모델을 메모리에 올리는 동기 API
    - 각각 필요한 자원 모양(CPU, 메모리, 기동 시간, 종료 방식)이 달라서 한 가지 방식으로 묶어 운영하기 어렵다.
- 참고자료 : https://docs.aws.amazon.com/ko_kr/autoscaling/ec2/userguide/auto-scaling-groups.html

### 1.3. Application 수 증가

Application마다 VM과 Auto Scaling Group을 두는 4단계의 방식을 13개 Application으로 그대로 확장하면 운영해야 하는 것이 Application 수에 비례해서 늘어난다.

- 운영해야 하는 객체가 늘어난다.
    - Application 하나당 Auto Scaling Group, 시작 스크립트, Target Group, 로드밸런서 라우팅 규칙, Security Group, IAM Role, 시크릿, 배포 워크플로, 알람 등 약 10개가 필요하다.1
- 공통 변경을 Application 수만큼 반복해야 한다.
    - 헬스체크 정책, 로그 설정, 보안 패치, 시크릿 접근 정책 같은 공통 변경을 반복해야 한다.
    - 빠뜨린 곳이 생기면 Application마다 설정이 어긋난다.
- 운영 환경의 표준이 팀마다 달라지기 쉽다.
    - 팀이 7개이면 헬스체크 경로, 종료 대기 시간, 로그 형식, 시크릿 주입 방식이 팀마다 조금씩 달라진다.
    - 4단계에서도 AI 팀과 헬스체크 방식, 종료 대기 시간을 따로 맞춰야 했는데, 이런 조율이 팀 수만큼 반복된다.

### 1.4. Resource Isolation

한 Application이 자원을 많이 써도 다른 Application에 영향을 주지 않게 막는 것이다. VM 기반에서는 격리 단위가 VM 한 대인데, 이 단위가 우리 Application에 맞지 않는다.

- Application마다 필요한 자원이 VM 한 대보다 작다.
    - 대부분이 VM 한 대를 다 쓰지 못한다. (정적 프론트, 알림/리포트, 임베딩 워커 등)
        - Application마다 VM을 따로 두면 낭비 자원이 생긴다.
    - 여러 Application을 한 VM에 같이 올리면 낭비는 줄지만, v1에서 하던 방식이고 4단계에서 장애 전파를 이유로 분리했던 구조로 돌아가는 것이다. 13개 Application을 사람이 VM에 직접 배치하는 것은 스케줄러 역할을 손으로 하는 일이다.
- 서로 영향을 주면 안 되는 workload가 같은 자원을 쓴다.
    - 배치 작업과 동기 API: 배치가 CPU를 쓰는 동안 동기 API의 지연이 올라간다.
    - 채팅 연결과 일반 API: 오래 유지되는 연결이 메모리와 소켓을 점유한다.
    - 모델 메모리를 많이 쓰는 AI API와 나머지 Application
    - 특정 API 폭주와 다른 API: 이전 공격(찰리의 공격)에서 회원가입 API 하나로 요청이 몰리자 CPU가 포화되고 nginx의 파일 디스크립터가 고갈돼서, 같은 서버의 다른 기능까지 모두 응답하지 못했다. 한 Application의 폭주가 같은 자원을 쓰는 다른 Application까지 멈춘 우리의 실제 사례다.
- 팀 단위로 자원 한도가 필요하다.
    - 한 팀의 실수(메모리 누수, 잘못된 확장 설정)가 계정 전체의 자원을 소진해서 다른 팀의 배포와 운영에 영향을 주면 안 된다.

### 1.5. GitOps

Git에 선언한 상태를 운영 환경의 기준으로 삼고, 실제 상태가 Git과 달라지면 자동으로 맞추거나 알려주는 운영 방식이다.

- 우리가 이미 겪은 문제가 있다.
    - v2 롤링 배포 절차에서 긴급 롤백은 승인 없이 명령어로 이전 버전을 바로 적용하는 경로를 열어 뒀다. 이 경로를 쓰면 실제 상태와 GitHub의 기록이 어긋나서 이후에 사람이 맞춰야 한다.
    - v1에서 컨테이너를 임시로 내려둔 상태를 다른 배포가 모르고 그 서버를 active로 바꿔서 사고가 난 것도, 현재 상태가 어디에도 선언돼 있지 않았기 때문이다.
- Application이 늘면 문제가 더 커진다.
    - 환경 2개(dev, prod)와 Application 13개를 곱한 26개의 배포 단위가 각자 이미지 태그, 환경변수, 리소스, 개수, 헬스체크 설정을 가진다.
    - 팀이 각자 배포하므로 누가 언제 무엇을 바꿨는지가 PR 기록으로 남아야 한다. 인프라 팀이 모든 변경을 직접 실행하는 구조는 병목이 된다.
    - 롤백이 Git 되돌리기로 설명되면 어떤 상태로 돌아가는지가 분명하고 승인과 감사 기록이 같은 곳에 남는다.
    - 사람이 콘솔이나 명령어로 바꾼 설정이 모르는 사이에 운영에 남는 잘못됨을 감지해야 한다.
- VM과 ECS에서 할 수 있는 범위
    - Terraform 같은 코드형 인프라와 배포 파이프라인으로 선언적 관리는 할 수 있다.
    - 다만 파이프라인이 실행될 때만 상태가 반영되는 방식이라서, 파이프라인 밖에서 바뀐 상태를 자동으로 감지하거나 되돌리지 못한다.
    - Kubernetes에는 ArgoCD 처럼 Git을 계속 지켜보면서 상태를 맞추는 도구가 표준으로 쓰이고, Application별 동기화 상태와 어긋남, 롤백 이력을 한 화면에서 볼 수 있다.
- 참고자료 : [https://opengitops.dev/](https://opengitops.dev/)
- 참고자료 : [https://argo-cd.readthedocs.io/en/stable/](https://argo-cd.readthedocs.io/en/stable/)
- 참고자료 : [https://kubernetes.io/docs/concepts/policy/resource-quotas/](https://kubernetes.io/docs/concepts/policy/resource-quotas/)

### 1.6. Kubernetes 기반 도구 사용

- 현재 뮤로는 dev, staging, prod 환경을 분리해 운영한다. 도메인마다 이미지 버전과 환경별 설정을 서로 다른 방식으로 기록하면, 각 환경에 실제로 무엇이 적용됐는지 확인하기 위해 여러 배포 기록과 실행 환경을 대조해야 한다. 이를 줄이기 위해 환경별 배포 설정과 실제 실행 상태를 공통 방식으로 관리할 필요가 있다.

참고 자료 :  https://bcho.tistory.com/1392

참고 자료 : https://kubernetes.io/ko/docs/tasks/manage-kubernetes-objects/kustomization/

참고 자료 : https://www.inflearn.com/blogs/13350?srsltid=AU7gw4VE3Gf8VpDJ6szU2y_68qEkoIEQUubHhWZyyYmKfknnvtYA2RKo

참고 자료 : https://devjino.tistory.com/402

참고 자료 : https://wikidocs.net/352771

### 1.7. Scheduling 요구

- v3에서 MSA로 확장하게 되면서 기존 도메인과 신규 도메인을 독립적으로 배포하고, 한 도메인의 장애가 다른 도메인에 미치는 영향을 줄여야 한다.
- 이를 위해 도메인별 워크로드를 서로 다른 VM에 배치할 수 있어야 했다.
- 또한 도메인마다 필요한 리소스의 비율이 달라졌다. 예를 들어 KcELECTRA나 임베딩 모델을 사용하는 AI 도메인은 메모리 사용량이 크지만 CPU 요구량은 상대적으로 낮다.
- VM 단위로 리소스를 늘리면 필요한 메모리를 확보하는 과정에서 불필요한 CPU까지 함께 확보해야 할 수 있다. (GCP에서 메모리와 CPU를 조정하더라도 최소 CPU 수의 제약은 남는다.)
- Docker에서 리소스 제한을 한다고 하더라도 손해를 볼 수 밖에 없다.
    - 운영체제
        - VM마다 운영체제가 깔려야한다. Scale-out을 통해 필요한 자원 사용량을 맞춘다고 하더라도 VM 마다 운영체제는 기본적으로 설치되어야한다. 운영체제는 자원을 많이 필요로 한다.
- 따라서 도메인별로 CPU와 메모리 요구량을 설정하고, 장애 격리를 고려해 워크로드를 적절한 VM에 배치할 수 있어야 한다는 필요가 있다.

### 1.8. 운영 표준화

- v3에서 MSA로 확장하면 도메인마다 컨테이너를 독립적으로 배포하고 운영해야 한다.
- 여러 VM의 전체 도메인의 상태를 유지하려면 어느 VM에 배포했는지, 필요한 개수가 실행 중인지, VM 장애 후 어디에서 다시 실행할지를 별도 자동화로 관리해야 한다.
- 예를 들어 v3에선 신규 도메인을 추가할 때 Compose 설정을 작성하는 것만으로 끝나지 않는다. 대상 VM에 배포하고, 실행 상태를 확인하고, VM이 정상적으로 작동하지 않을때 재실행할 방법까지 도메인이 늘면 이 자동화와 설정도 함께 관리해야 한다.
- 따라서 도메인별 설정값은 각각 정의하되, 여러 VM에 걸친 배포 상태 확인, 실행 개수 유지, 장애 복구를 하나의 운영 체계에서 일관되게 처리할 필요가 있다.

### 1.9. Kubernetes 도입 조건 정의

Kubernetes는 운영 복잡도가 높은 플랫폼이므로 아래 조건을 여러 개 동시에 충족할 때만 도입한다.

- Workload
    - 서비스마다 필요한 서버 대수가 시간대에 따라 크게 달라서 고정 대수로는 낭비가 크거나 부족하다.
    - 서비스마다 스케일 신호가 달라서 서비스별 정책이 필요하다. (신호 3종 이상)
    - 성격이 다른 workload가 여러 개 섞여 있다.
- Application 수
    - MSA 구조로 독립적으로 배포되는 Application이 늘어났다.
    - 배포 주기가 팀마다 다르다.
    - 공통 변경을 한 번에 많은 애플리케이션에 적용해야 한다.
- Resource Isolation
    - 작은 Application까지 VM 단위로 확보하면 낭비가 크다.
    - 서로 영향을 주면 안 되는 workload 쌍이 여러 개이다.
    - 팀 단위로 자원 한도를 나눠야 한다.
- GitOps
    - Git으로 관리해야 하는 배포 단위가 늘어났다.
- 참고자료 : https://cloud.google.com/learn/what-is-kubernetes?hl=ko
- 참고자료 : https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-13.md

v2와 v3를 비교하면 다음과 같다.

- v2: Application 4개, 팀 2개, 배포 단위 8개, 고정 대수로 운영해서 위 조건을 하나도 충족하지 못한다. 4단계에서 Kubernetes를 도입하지 않고 MIG로 간 판단이 맞았다는 근거가 된다.
- v3: Application 13개, 팀 7개, 배포 단위 26개이고, 위 조건을 모두 충족한다.
- 다만 이 조건은 VM 기반 운영으로는 한계가 있다는 것을 보여줄 뿐, Kubernetes만이 답이라는 뜻은 아니다. 컨테이너 오케스트레이터(ECS, EKS)가 필요하다는 근거이고, 둘 중 무엇이 맞는지는 따로 판단한다.

### 1.10. Kubernetes 외의 선택지 검토

조건을 충족한다고 해서 곧바로 Kubernetes가 답은 아니다. 더 단순한 방법이 같은 문제를 해결할 수 있다면 그쪽이 낫다. AWS에서 현실적인 선택지는 세 가지다.

- EC2 Auto Scaling Group 유지
    - 4단계의 방식을 AWS로 그대로 옮긴다.
    - 1.2부터 1.5의 한계를 해결하지 못한다. 객체와 반복 작업이 Application 수에 비례해서 늘어나고, 자원 격리는 VM 단위뿐이며, GitOps의 지속적 동기화가 없다.
- ECS (Fargate 또는 EC2)
    - 가장 강한 대안이다. Control Plane을 직접 다루지 않고, IAM Task Role, ALB, CloudWatch, Secrets Manager와 기본으로 연동되며, Fargate를 쓰면 노드 운영도 없다.
    - 잘 해결하는 것
        - Application별 독립 배포와 롤링 업데이트, Blue/Green 배포
        - Application별 CPU와 메모리 상한, Task마다 Security Group과 IAM 권한을 따로 주는 네트워크와 권한 격리
        - CPU나 CloudWatch 지표 기반의 Auto Scaling
        - 운영 부담이 가장 낮다.
    - 약한 것
        - 지속적 동기화와 어긋남 감지: Terraform과 배포 파이프라인으로 선언적 관리는 되지만, 파이프라인 밖에서 바뀐 상태를 자동으로 감지하거나 되돌리는 표준 도구가 없다.
        - 팀 단위 자원 한도: 공유 클러스터에서 팀별 총 CPU, 메모리 상한을 거는 기본 기능이 없다. 서비스별 최대 개수를 정해두거나 팀별로 클러스터(또는 계정)를 나누는 방식으로 비슷하게 흉내 낼 수는 있지만, 후자는 활용률이 떨어진다.
        - 공통 설정의 템플릿화: Helm 같은 방식이 없어서 13개 Application의 정의를 각각 관리해야 한다.
        - 모델 서빙, 채팅, 배치를 격리하는 복잡한 배치: EC2 모드로 가야 하는데 그러면 노드를 직접 운영해야 해서 ECS의 운영 부담 이점이 줄어든다.
- Kubernetes
    - 위에서 ECS가 약한 부분을 모두 기본 기능이나 표준 도구로 제공한다.
        - ArgoCD 같은 도구로 Git과 클러스터 상태를 계속 맞춘다.
        - Namespace별 ResourceQuota로 팀 단위 한도를 건다.
        - Helm 차트로 13개 Application의 설정을 템플릿으로 관리한다.
        - HPA와 KEDA로 큐 길이, 연결 수 기반 스케일링을 한다.
    - 대신 클러스터, 노드, 업그레이드, 애드온 운영이 추가돼서 운영 부담이 가장 높다.

### 1.11. 결론과 Trade-off

결론: 우리 서비스는 v3에서 컨테이너 오케스트레이터가 필요하고, 그 가운데 Kubernetes를 도입하는 것이 타당하다.

- 네 가지 관점(Workload, Application 수, Resource Isolation…)의 조건을 v3에서 모두 충족하고, v2에서는 하나도 충족하지 못한다.
- ECS는 독립 배포와 Application별 자원 상한, 기본 Auto Scaling을 충분히 해결하는 가장 가까운 대안이다. 그럼에도 EKS를 선택하는 이유는 ECS가 약한 요구가 우리 서비스에 실제로 있기 때문이다.
    - 13개 Application의 지속적 동기화와 어긋남 감지
    - 7개 팀 단위의 자원 한도
    - 공통 설정의 템플릿화
    - 모델 서빙, 채팅, 배치를 격리하는 배치
- 클라우드를 AWS로 옮기는 시점이라 운영 플랫폼을 새로 정하는 데 이중 비용이 들지 않는다.
- 도입 범위는 제한한다.
    - DB, 파일 저장소, 큐 같은 상태 저장 서비스는 관리형 서비스를 그대로 쓴다.
        - 상태를 가진 서비스를 쿠버네티스에서 운영하면 데이터 보존, 백업, 복구, 장애 시 정합성을 우리가 책임져야 함.
    - 외부 GPU 서버(RunPod)는 클러스터 밖에 둔다.
    - ECS와 EKS를 같이 쓰지 않는다. 플랫폼이 둘로 나뉘면 배포 방식, 모니터링, 권한 관리, 장애 대응 절차가 두 쌍이 되어 줄이려던 복잡도가 다시 늘어난다고 판단했다.

Trade-off

- 운영 부담: 노드와 클러스터 업그레이드, 애드온, 네트워크, 권한(Kubernetes RBAC와 AWS IAM 연동) 등 새로 익히고 운영해야 하는 영역이 생긴다. ECS보다 복잡도가 높고 인프라 4명이 학습 비용을 감수해야 한다. 하지만 인프라 인원 중 2명은 쿠버네티스 학습 및 사용 경험이 있다.
- 두 가지를 동시에 바꾸는 위험: 클라우드 이전(GCP에서 AWS로)과 운영 플랫폼 전환(VM에서 Kubernetes로)을 같은 시기에 하면 장애 원인을 분리하기 어렵고 이전 일정이 늘어난다.
- 이전 비용: Docker Compose와 MIG 기반 CD에서 Helm과 GitOps 기반 배포로 옮겨야 한다. 배포 전략은 설계 뒷 부분에서 다룬다.
- 참고자료 : [https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- 참고자료 : [https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- 참고자료 : [https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)