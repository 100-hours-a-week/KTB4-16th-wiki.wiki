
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

파드의 수는 Application 수에 가용성을 위한 최소 개수를 곱한 만큼 늘어난다. 그래서 팀과 Application을 도메인 단위로 합쳐서 구성하고, 실제 개발은 단일 레포에서 하되 역할 라벨로 파드를 나눠 배포한다. (설계는 MSA구조로 하되, 실제로는 파드에 라벨을 붙여 MSA 구조처럼 운영)

1. 웹 프론트 팀
    - 웹 프론트, 관리자 프론트
    - 정적 서빙 위주로 가볍고, 배포는 하루 1~2회
    - v3에서는 디자인을 변경할 예정이기 때문에 v2 대비 배포가 잦다.
2. 서비스 팀 (계정, 코어, 음악을 합친 팀)
    - 유저 인증
        - 모든 요청의 앞단이라 변경이 신중하고, 배포는 월 1~2회
    - 자물쇠, 업로드, 장소, 지도, 날씨, 곡 검색, 플레이리스트, Spotify 연동
        - 서비스의 핵심 읽기, 쓰기 경로이고, 외부 API 상태에 응답 시간이 좌우되며, 배포는 하루 2~3회
3. 소셜 팀 (소셜, 알림/리포트를 합친 팀)
    - 취향 투표, 친구 자물쇠, 알림, 월별 리포트
        - 월 1회 배치와 부가 기능인 알림은 평소에 놀고 있어서 상시 파드를 따로 두지 않고, 필요할 때만 실행하는 배치 작업으로 둔다.
    - 채팅
        - 연결을 오래 유지하는 WebSocket이라 성격이 다르고, 점검 시간에 주 1~3회 배포
4. AI 팀
    - 추천, 챗봇 같은 동기 API
    - 배치와 임베딩 같은 큐 소비, 주기 작업
    - 모델 메모리를 많이 쓰며, 배포는 하루 2~3회

정리하면 다음과 같다.

- Application은 4개에서 8개로 늘었다.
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

Application마다 VM과 Auto Scaling Group을 두는 4단계의 방식을 8개 Application으로 그대로 확장하면 운영해야 하는 것이 Application 수에 비례해서 늘어난다.

- 운영해야 하는 객체가 늘어난다.
    - Application 하나당 Auto Scaling Group, 시작 스크립트, Target Group, 로드밸런서 라우팅 규칙, Security Group, IAM Role, 시크릿, 배포 워크플로, 알람 등 약 10개가 필요하다.
- 공통 변경을 Application 수만큼 반복해야 한다.
    - 헬스체크 정책, 로그 설정, 보안 패치, 시크릿 접근 정책 같은 공통 변경을 반복해야 한다.
    - 빠뜨린 곳이 생기면 Application마다 설정이 어긋난다.
- 운영 환경의 표준이 팀마다 달라지기 쉽다.
    - 팀이 4개이면 헬스체크 경로, 종료 대기 시간, 로그 형식, 시크릿 주입 방식이 팀마다 조금씩 달라진다.
    - 4단계에서도 AI 팀과 헬스체크 방식, 종료 대기 시간을 따로 맞춰야 했는데, 이런 조율이 팀 수만큼 반복된다.

### 1.4. Resource Isolation

한 Application이 자원을 많이 써도 다른 Application에 영향을 주지 않게 막는 것이다. VM 기반에서는 격리 단위가 VM 한 대인데, 이 단위가 우리 Application에 맞지 않는다.

- Application마다 필요한 자원이 VM 한 대보다 작다.
    - 대부분이 VM 한 대를 다 쓰지 못한다. (정적 프론트, 알림/리포트, 임베딩 워커 등)
        - Application마다 VM을 따로 두면 낭비 자원이 생긴다.
    - 여러 Application을 한 VM에 같이 올리면 낭비는 줄지만, v1에서 하던 방식이고 4단계에서 장애 전파를 이유로 분리했던 구조로 돌아가는 것이다. 8개 Application을 사람이 VM에 직접 배치하는 것은 스케줄러 역할을 손으로 하는 일이다.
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
    - 환경 2개(dev, prod)와 Application 8개를 곱한 16개의 배포 단위가 각자 이미지 태그, 환경변수, 리소스, 개수, 헬스체크 설정을 가진다.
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

### 1.6. Kubernetes 도입 조건 정의

Kubernetes는 운영 복잡도가 높은 플랫폼이므로 아래 조건을 여러 개 동시에 충족할 때만 도입한다.

- Workload
    - 서비스마다 필요한 서버 대수가 시간대에 따라 크게 달라서 고정 대수로는 낭비가 크거나 부족하다. (Peak 필요 대수가 평상시의 2배 이상)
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
- v3: Application 8개, 팀 4개, 배포 단위 16개이고, 위 조건을 모두 충족한다.
- 다만 이 조건은 VM 기반 운영으로는 한계가 있다는 것을 보여줄 뿐, Kubernetes만이 답이라는 뜻은 아니다. 컨테이너 오케스트레이터(ECS, EKS)가 필요하다는 근거이고, 둘 중 무엇이 맞는지는 따로 판단한다.

### 1.7. Kubernetes 외의 선택지 검토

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
        - 공통 설정의 템플릿화: Helm 같은 방식이 없어서 8개 Application의 정의를 각각 관리해야 한다.
        - 모델 서빙, 채팅, 배치를 격리하는 복잡한 배치: EC2 모드로 가야 하는데 그러면 노드를 직접 운영해야 해서 ECS의 운영 부담 이점이 줄어든다.
- Kubernetes
    - 위에서 ECS가 약한 부분을 모두 기본 기능이나 표준 도구로 제공한다.
        - ArgoCD 같은 도구로 Git과 클러스터 상태를 계속 맞춘다.
        - Namespace별 ResourceQuota로 팀 단위 한도를 건다.
        - Helm 차트로 8개 Application의 설정을 템플릿으로 관리한다.
        - HPA와 KEDA로 큐 길이, 연결 수 기반 스케일링을 한다.
    - 대신 클러스터, 노드, 업그레이드, 애드온 운영이 추가돼서 운영 부담이 가장 높다.

### 1.8. Kubernetes 기반 도구 사용

- 현재 뮤로는 dev, staging, prod 환경을 분리해 운영한다. 도메인마다 이미지 버전과 환경별 설정을 서로 다른 방식으로 기록하면, 각 환경에 실제로 무엇이 적용됐는지 확인하기 위해 여러 배포 기록과 실행 환경을 대조해야 한다. 이를 줄이기 위해 환경별 배포 설정과 실제 실행 상태를 공통 방식으로 관리할 필요가 있다.

참고 자료 :  https://bcho.tistory.com/1392

참고 자료 : https://kubernetes.io/ko/docs/tasks/manage-kubernetes-objects/kustomization/

참고 자료 : https://www.inflearn.com/blogs/13350?srsltid=AU7gw4VE3Gf8VpDJ6szU2y_68qEkoIEQUubHhWZyyYmKfknnvtYA2RKo

참고 자료 : https://devjino.tistory.com/402

참고 자료 : https://wikidocs.net/352771

### 1.9. Scheduling 요구

- v3에서 MSA로 확장하게 되면서 기존 도메인과 신규 도메인을 독립적으로 배포하고, 한 도메인의 장애가 다른 도메인에 미치는 영향을 줄여야 한다.
- 이를 위해 도메인별 워크로드를 서로 다른 VM에 배치할 수 있어야 했다.
- 또한 도메인마다 필요한 리소스의 비율이 달라졌다. 예를 들어 KcELECTRA나 임베딩 모델을 사용하는 AI 도메인은 메모리 사용량이 크지만 CPU 요구량은 상대적으로 낮다.
- VM 단위로 리소스를 늘리면 필요한 메모리를 확보하는 과정에서 불필요한 CPU까지 함께 확보해야 할 수 있다. (GCP에서 메모리와 CPU를 조정하더라도 최소 CPU 수의 제약은 남는다.)
- Docker에서 리소스 제한을 한다고 하더라도 손해를 볼 수 밖에 없다.
    - 운영체제
        - VM마다 운영체제가 깔려야한다. Scale-out을 통해 필요한 자원 사용량을 맞춘다고 하더라도 VM 마다 운영체제는 기본적으로 설치되어야한다. 운영체제는 자원을 많이 필요로 한다.
- 따라서 도메인별로 CPU와 메모리 요구량을 설정하고, 장애 격리를 고려해 워크로드를 적절한 VM에 배치할 수 있어야 한다는 필요가 있다.

### 1.10. 운영 표준화

- v3에서 MSA로 확장하면 도메인마다 컨테이너를 독립적으로 배포하고 운영해야 한다.
- 여러 VM의 전체 도메인의 상태를 유지하려면 어느 VM에 배포했는지, 필요한 개수가 실행 중인지, VM 장애 후 어디에서 다시 실행할지를 별도 자동화로 관리해야 한다.
- 예를 들어 v3에선 신규 도메인을 추가할 때 Compose 설정을 작성하는 것만으로 끝나지 않는다. 대상 VM에 배포하고, 실행 상태를 확인하고, VM이 정상적으로 작동하지 않을때 재실행할 방법까지 도메인이 늘면 이 자동화와 설정도 함께 관리해야 한다.
- 따라서 도메인별 설정값은 각각 정의하되, 여러 VM에 걸친 배포 상태 확인, 실행 개수 유지, 장애 복구를 하나의 운영 체계에서 일관되게 처리할 필요가 있다.

### 1.11. 결론과 Trade-off

결론: 우리 서비스는 v3에서 컨테이너 오케스트레이터가 필요하고, 그 가운데 Kubernetes를 도입하는 것이 타당하다.

- 네 가지 관점(Workload, Application 수, Resource Isolation, GitOps)의 조건을 v3에서 모두 충족하고, v2에서는 하나도 충족하지 못한다.
- ECS는 독립 배포와 Application별 자원 상한, 기본 Auto Scaling을 충분히 해결하는 가장 가까운 대안이다. 그럼에도 EKS를 선택하는 이유는 ECS가 약한 요구가 우리 서비스에 실제로 있기 때문이다.
    - 8개 Application의 지속적 동기화와 어긋남 감지
    - 4개 팀 단위의 자원 한도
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
- 참고자료 : https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html
- 참고자료 : https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html
- 참고자료 : https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html

## 2. 쿠버네티스 도구 결정

1번에서 v3는 컨테이너 오케스트레이터로 쿠버네티스를 도입하는 것이 타당하다고 판단했다. 이번에는 AWS에서 쿠버네티스를 어떤 도구로 구성할지 정한다.

선택할 수 있는 도구는 크게 둘로 나뉜다.

- 직접 구축하고 운영하는 도구
    - kubeadm: EC2 위에 Control Plane까지 직접 설치하고 운영한다.
- AWS 관리형 쿠버네티스
    - EKS: Control Plane(API 서버, etcd 등)을 AWS가 운영하고, 노드는 우리가 쓴다.
    - 노드를 쓰는 방식은 관리형 노드 그룹, 자체 관리 노드, Fargate가 있다.

도구는 서비스와 운영 환경을 기준으로 판단한다. 우리의 환경은 다음과 같다.

- 인프라 운영 인원은 4명이고, 8개 Application과 4개 팀의 요청을 함께 받는다.
- DB, 파일 저장소, 큐는 관리형 서비스를 쓰기 때문에 클러스터 안에서 상태를 가지는 워크로드가 없다.
- 1번에서 정한 것처럼 판단에서 가장 중요한 기준은 운영 복잡도다.

### 2.1. 관점별 비교

- Control Plane 운영
    - kubeadm
        - Control Plane을 고가용성으로 만들려면 노드 3대와 etcd, API 서버 앞단의 로드밸런서를 직접 구성해야 한다.
            - Control Plane을 노드 1대로 두면 그 노드가 SPOF. 그래서 3대를 두는데, etcd는 과반수가 살아 있어야 동작해서 3대 중 2대까지 장애를 견디도록 홀수로 구성
        - etcd의 백업과 복구, 인증서 관리, CNI와 CoreDNS 같은 기본 구성 요소의 설치도 직접 한다.
    - EKS
        - AWS가 여러 가용 영역에 걸쳐 Control Plane을 운영하고 가용성 SLA를 제공한다.
        - etcd와 API 서버를 우리가 다루지 않는다.
    - 판단: Control Plane은 서비스 가치와 직접 관련이 없으면서 장애가 나면 클러스터 전체가 영향을 받는 부분이라, 운영 책임을 AWS에 넘기는 쪽이 낫다.
- Cluster Upgrade
    - kubeadm
        - 마이너 버전을 한 단계씩만 올릴 수 있고, Control Plane 노드를 하나씩 올린 뒤 모든 워커 노드를 비우고 올리는 작업을 직접 한다.
        - 쿠버네티스 버전은 약 14개월 안팎으로만 지원되기 때문에 1년에 3~4번 업그레이드 작업이 생긴다.
        - 인증서 유효기간(기본 1년)도 업그레이드와 함께 챙겨야 한다.
    - EKS
        - 콘솔이나 API로 Control Plane 버전을 올릴 수 있고, 관리형 노드 그룹과 관리형 애드온도 같은 흐름으로 올린다.
        - 표준 지원 기간이 지나면 유료 연장 지원으로 넘어가기 때문에 업그레이드 일정은 여전히 우리가 챙겨야 한다.
    - 판단: 업그레이드가 없어지지는 않지만, EKS는 작업량과 실패 위험이 크게 줄어든다.
- AWS IAM 연동
    - kubeadm
        - 클러스터 접근 인증, Pod에 AWS 권한을 주는 방식을 직접 구성해야 한다.
    - EKS
        - 사용자의 클러스터 접근을 IAM과 쿠버네티스 권한(RBAC)에 연결하는 방식이 기본으로 제공된다.
        - Pod 단위로 IAM 역할을 주는 IRSA, EKS Pod Identity를 쓸 수 있다.
    - 판단: Application 8개가 각자 S3, SQS, Secrets Manager에 접근해야 하는데, Pod마다 최소 권한을 주는 방식이 기본 기능으로 있는 EKS가 맞다.
    - 참고자료 : https://kim-dragon.tistory.com/279
    - 참고자료 : https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/pod-id-how-it-works.html
- Load Balancer 연동
    - 두 방식 모두 AWS Load Balancer Controller로 ALB, NLB를 쿠버네티스 리소스와 연결할 수 있다.
    - kubeadm
        - AWS와 연동하는 클라우드 컨트롤러와 IAM 권한, 서브넷 태그 설정을 직접 해야 한다.
    - EKS
        - 같은 컨트롤러를 설치하면 된다.
    - 판단: 큰 차이는 아니지만 설정 실수가 줄어드는 EKS가 낫다고 판단했다.
- Storage 연동
    - EBS, EFS 같은 저장소는 CSI 드라이버로 연동한다. EKS는 관리형 애드온으로 설치하고 업그레이드하고, kubeadm은 직접 설치하고 관리한다.
    - 우리는 상태를 가진 워크로드를 클러스터 밖의 관리형 서비스에 두기 때문에 저장소 요구가 작다. 이 관점은 선택에 큰 영향을 주지 않는다고 판단했다.
- Node 관리
    - kubeadm
        - 노드 이미지(AMI) 준비, 클러스터 가입, OS 패치, 교체 시 비우기(drain)까지 직접 자동화해야 한다.
    - EKS 관리형 노드 그룹
        - 노드 생성, 가입, 버전 업그레이드를 AWS가 맡고, 업그레이드할 때 노드를 비우고 교체하는 순서도 알아서 처리한다.
        - 노드 수는 Auto Scaling과 연동되어 늘리고 줄일 수 있다.
    - 판단: 8개 Application이 쓰는 노드를 사람이 직접 패치하고 교체하는 일은 1번에서 문제로 본 반복 작업이 노드 단위로 다시 생기는 것이라, 관리형 노드 그룹이 더 맞다고 판단했다.
- 장애 대응
    - kubeadm
        - Control Plane 노드 장애, etcd 쿼럼 손실, 인증서 만료가 모두 우리 책임이다. 새벽에 클러스터가 응답하지 않으면 우리가 etcd를 복구해야 한다.
    - EKS
        - Control Plane 장애는 AWS가 처리한다. 우리는 노드, 애드온, 애플리케이션 장애에 집중하면 된다.
    - 판단: 4명이 번갈아 대기하는 상황에서 장애 범위를 노드 이하로 줄이는 것이 중요하다.
- 비용
    - kubeadm
        - Control Plane용 EC2 3대 비용이 든다. 대신 클러스터 이용료는 없다.
        - 더 큰 비용은 운영이다. 설치, 업그레이드, 장애 복구에 드는 시간이 크다.
    - EKS
        - 클러스터마다 고정 이용료가 있다. (시간당 약 0.10달러, 월 약 73달러)
        - 표준 지원 기간이 지난 버전을 쓰면 연장 지원 비용이 추가된다.
    - 판단: EC2 3대의 비용을 고려했을 때, EKS의 월 73달러는 절약되는 운영 시간까지 생각하면 충분히 합리적이라고 판단했다.
    - 참고자료 : https://aws.amazon.com/ko/pm/eks/?trk=59ffc10f-5f79-4a1d-a669-b2e1f87808b0&sc_channel=ps&ef_id=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE:G:s&gads_camp=23846236712&gads_ag=198027745802&gads_ad=808746854857&gads_kw=eks&gads_matchtype=p&gads_network=g&gads_device=c&gads_geo=9197295&gad_campaignid=23846236712&gbraid=0AAAAADjHtp-18BiGxP-gD7dCD7PnlulBa&gclid=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE
    - 참고자료 : https://aws.amazon.com/ko/eks/pricing/?p=pm&pd=eks&z=4&refid=59ffc10f-5f79-4a1d-a669-b2e1f87808b0
- 운영 난이도
    - kubeadm: 높다. 쿠버네티스 내부 구조(etcd, 인증서, 컨트롤러…)를 깊이 이해하는 사람이 계속 필요하다.
    - EKS: kubeadm 보다 낮다. 노드, 네트워크, 애드온, 권한 설정은 여전히 알아야 하지만 Control Plane 내부는 몰라도 된다.
    - 판단: 인프라 4명이 8개 Application, 4개 팀의 요청을 함께 받는 상황에서 Control Plane 운영 부담까지 지는 것은 무리라고 판단했다.

### 2.2. EKS 노드 방식 선택

EKS를 쓰기로 하고 나면 노드를 어떻게 쓸지 정해야 한다.

- 관리형 노드 그룹
    - EC2 노드의 생성, 가입, 버전 업그레이드를 AWS가 관리한다.
    - DaemonSet(로그, 모니터링 에이전트)과 GPU를 포함한 모든 워크로드를 쓸 수 있다.
- 자체 관리 노드
    - 노드 이미지와 설정을 완전히 통제할 수 있지만 업그레이드와 교체를 직접 해야 한다.
    - 특수한 커널 설정이나 노드 이미지가 필요할 때만 쓴다. 우리는 그런 요구가 없다.
- Fargate
    - 노드 관리가 없지만 DaemonSet을 쓸 수 없고 Pod 단위로 자원이 고정되며 Pod당 비용이 더 높다.
- 참고자료 : https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/managed-node-groups.html
- 참고자료 : https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/worker.html
- 참고자료 : https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/fargate.html

결론은 관리형 노드 그룹이다. 노드 관리 부담을 AWS에 넘기면서도 DaemonSet과 노드 단위 격리를 그대로 쓸 수 있다.

### 2.3. 결론

EKS를 쓰고, 노드는 관리형 노드 그룹으로 구성하며, 기본 구성 요소는 관리형 애드온으로 설치한다.

- 판단 이유
    - Control Plane 운영, 업그레이드, 장애 대응을 AWS에 넘기고 우리는 노드와 워크로드에 집중할 수 있다.
    - Pod 단위 IAM 권한이 기본으로 제공되어 8개 Application에 최소 권한을 주기 쉽다.
    - 비용은 월 73달러 정도의 고정 비용이지만, 직접 운영할 때 드는 시간과 장애 위험보다 작다.
        - 스타트업 크레딧으로 1000크레딧을 받기 때문에(예정), 비용적으로도 무리가 아니다.
    - 1번에서 도입 이유로 든 운영 복잡도를 줄이는 방향과 맞는다. 쿠버네티스를 도입하면서 Control Plane 운영까지 떠안으면 복잡도를 줄이려는 목적과 어긋난다.

### 2.4. Trade-off

- AWS 종속: 접근 인증, Pod 권한, 로드밸런서 연동이 AWS 서비스에 묶인다. 다른 클라우드나 온프레미스로 옮기기는 kubeadm보다 어렵다. 클라우드 이식성이 중요해지면 선택을 다시 해야 한다.
- 통제 범위 제한: Control Plane의 세부 설정은 우리가 바꿀 수 없다. 하지만 해당 요구는 지금 없다.
- 업그레이드 일정은 그대로 우리 책임: 지원 기간이 지나면 연장 지원 비용이 생기고, 마이너 버전을 건너뛸 수 없다.
- 직접 설치하는 구성 요소가 남는다: 로드밸런서 컨트롤러, 모니터링, Ingress 같은 애드온은 우리가 설치하고 관리한다.
- kubeadm이 더 맞는 경우: 온프레미스나 멀티 클라우드를 운영해야 하거나, Control Plane을 직접 튜닝하거나 통제해야 하는 요구가 있고 이를 운영할 전담 인력이 있는 경우다.

- 참고자료 : https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/
- 참고자료 : https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- 참고자료 : https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html
- 참고자료 : https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html