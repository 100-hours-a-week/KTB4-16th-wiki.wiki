<h1>[뮤로] 2차 5단계 설계</h1>
<p>'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.</p>
<p>2차 설계(4단계)에서 구축한 GCP 인프라와 CI/CD 파이프라인을 기반으로, 5단계에서는 서비스가 이미 큰 규모로 성장한 상황을 가정하고 이를 어떻게 확장할 지를 다룬다.</p>
<h2>설계 대전제</h2>
<ul>
<li>가정 1. 2차 설계 5단계는 v3 의 기능을 기준으로 한다.</li>
<li>가정 2. 서비스는 4단계(v2) 설계 때보다 한 번 더 크게 성장했다.</li>
<li>가정 3. 조직이 커졌다. 서비스별로 별도의 레포지토리를 운영하며 배포 사이클도 다른 MSA 아키텍처 구조로 변경되었다. 인프라 운영 인원은 4명이다.</li>
<li>가정 4. v3에서는 전체 인프라를 GCP에서 AWS로 마이그레이션한다. 5단계의 운영 플랫폼 판단은 AWS에서 결정한다. AWS로 마이그레이션하는 이유는 스타트업 크레딧을 통해 1000크레딧을 받기 때문이다.</li>
<li>가정 5. 서비스에서 가장 중요하게 생각하는 가치는 확장성이다. 이미 폭발적으로 성장한 서비스이기 때문에 트래픽 뿐 아니라 조직과 서비스도 이전보다 더 빠른 속도로 늘어나고 있다고 가정한다.</li>
</ul>
<h2>[Kubernetes 기반 운영 플랫폼 설계] (목차)</h2>
<ol>
<li>Kubernetes 도입 조건 정의</li>
<li>Kubernetes 도구 결정</li>
<li>Kubernetes Architecture 설계</li>
<li>Kubernetes 배포 전략 설계</li>
<li>Kubernetes 운영 실패 시나리오 설계</li>
<li>Kubernetes 도입으로 새롭게 발생하는 운영 비용과 복잡성</li>
</ol>
<h2>1. Kubernetes 도입 필요성 분석</h2>
<p>쿠버네티스는 컨테이너 운영 플랫폼으로 널리 쓰이지만, 도입할 이유가 되지는 않는다. 서비스가 작고 조직의 규모가 작으면 쿠버네티스는 오히려 과한 선택이 되고, ECS로 충분히 해결된다면 ECS를 쓰는 것도 좋은 설계다.</p>
<p>4단계에서 이 판단을 5단계로 넘겼다. v3에서는 인프라를 새로 구축하므로 운영 플랫폼을 정하기에 적절한 시점이라고 생각한다. 따라서 현재의 상황을 근거로 쿠버네티스 도입의 필요성을 따져보고자 한다.</p>
<p>이번 판단에서 중요하게 보는 것은 트래픽 수치가 아니라 운영 복잡도다. 트래픽이 늘어난 것 자체는 서버를 더 띄우면 해결되지만, Application과 팀이 늘어나면 서버를 띄우고 관리하는 사람의 일이 함께 늘어난다. 이 일이 지금의 방식으로 감당되는지를 아래 네 가지 관점으로 본다.</p>
<ul>
<li>Workload 증가</li>
<li>Application 수 증가</li>
<li>Resource Isolation</li>
<li>GitOps</li>
</ul>
<h3>1.1. 조직과 Application 구성 변화</h3>
<p>v2의 Application은 4개(FE, BE, AI, Chat)였다. v3에서는 조직이 커지고 팀마다 별도 레포를 운영하면서 Application 이 도메인 단위로 나뉜다고 가정한다. 또한 배포 주기 역시 각 팀별로 다르다. 배포 주기는 v1, v2 배포 주기를 기반으로 가정하였다.</p>
<p>파드의 수는 Application 수에 가용성을 위한 최소 개수를 곱한 만큼 늘어난다. 그래서 팀과 Application을 도메인 단위로 합쳐서 구성하고, 실제 개발은 단일 레포에서 하되 역할 라벨로 파드를 나눠 배포한다. (설계는 MSA구조로 하되, 실제로는 파드에 라벨을 붙여 MSA 구조처럼 운영)</p>
<ol>
<li>웹 프론트 팀
<ul>
<li>웹 프론트, 관리자 프론트</li>
<li>정적 서빙 위주로 가볍고, 배포는 하루 1~2회</li>
<li>v3에서는 디자인을 변경할 예정이기 때문에 v2 대비 배포가 잦다.</li>
</ul>
</li>
<li>서비스 팀 (계정, 코어, 음악을 합친 팀)
<ul>
<li>유저 인증
<ul>
<li>모든 요청의 앞단이라 변경이 신중하고, 배포는 월 1~2회</li>
</ul>
</li>
<li>자물쇠, 업로드, 장소, 지도, 날씨, 곡 검색, 플레이리스트, Spotify 연동
<ul>
<li>서비스의 핵심 읽기, 쓰기 경로이고, 외부 API 상태에 응답 시간이 좌우되며, 배포는 하루 2~3회</li>
</ul>
</li>
</ul>
</li>
<li>소셜 팀 (소셜, 알림/리포트를 합친 팀)
<ul>
<li>취향 투표, 친구 자물쇠, 알림, 월별 리포트
<ul>
<li>월 1회 배치와 부가 기능인 알림은 평소에 놀고 있어서 상시 파드를 따로 두지 않고, 필요할 때만 실행하는 배치 작업으로 둔다.</li>
</ul>
</li>
<li>채팅
<ul>
<li>연결을 오래 유지하는 WebSocket이라 성격이 다르고, 점검 시간에 주 1~3회 배포</li>
</ul>
</li>
</ul>
</li>
<li>AI 팀
<ul>
<li>추천, 챗봇 같은 동기 API</li>
<li>배치와 임베딩 같은 큐 소비, 주기 작업</li>
<li>모델 메모리를 많이 쓰며, 배포는 하루 2~3회</li>
</ul>
</li>
</ol>
<p>정리하면 다음과 같다.</p>
<ul>
<li>Application은 4개에서 8개로 늘었다.</li>
<li>배포 주기가 팀마다 다르고, 하루 배포 횟수도 늘어났다.</li>
<li>인프라 운영 인원은 2명에서 4명으로 늘었다(가정 3). 늘어난 Application과 팀에 비하면 인원 증가는 작다.</li>
<li>AWS로 옮기면 4단계의 구성 요소는 다음처럼 대응된다.
<ul>
<li>Compute Engine MIG는 EC2 Auto Scaling Group, ECS, EKS 중 하나로 정한다. (이 문서에서 판단)</li>
<li>Cloud SQL은 RDS, Cloud Storage는 S3, Artifact Registry는 ECR, Secret Manager는 Secrets Manager로 대응된다.</li>
<li>Cloud Tasks는 SQS와 EventBridge Scheduler 등으로 대응된다. (별도 설계)</li>
</ul>
</li>
<li>참고자료 : <a href="https://s-core.co.kr/insight/view/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4%EB%A5%BC-%EA%BC%AD-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C/"><a href="https://s-core.co.kr/insight/view/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4%EB%A5%BC-%EA%BC%AD-%EC%82%AC%EC%9A%A9%ED%95%B4%EC%95%BC-%ED%95%A0%EA%B9%8C/">https://s-core.co.kr/insight/view/쿠버네티스를-꼭-사용해야-할까/</a></a></li>
<li>참고자료 : <a href="https://news.hada.io/topic?id=17991">https://news.hada.io/topic?id=17991</a></li>
<li>참고자료 : <a href="https://v1-33.docs.kubernetes.io/ko/docs/concepts/overview/">https://v1-33.docs.kubernetes.io/ko/docs/concepts/overview/</a></li>
<li>참고자료 : <a href="https://www.cncf.co.kr/kubernetes/kubernetes-drawbacks-criteria/">https://www.cncf.co.kr/kubernetes/kubernetes-drawbacks-criteria/</a></li>
</ul>
<h3>1.2. Workload 증가</h3>
<p>트래픽은 v3에서 v2보다 크게 늘었다고 가정한다. 서비스마다 필요한 서버 대수가 달라지고 시간대에 따라서도 크게 달라진다.</p>
<ul>
<li>4단계에서는 Auto Scaling을 보류했다.
<ul>
<li>v2의 Peak 트래픽을 서버 한 대가 이미 감당했기 때문에 고정 대수로 충분했다.</li>
<li>v3에서는 이 근거가 사라진다. 고정 대수로 운영하면 Peak 기준으로 서버를 계속 유지해서 평상시에는 절반 가까이 놀고, 평상시 기준으로 운영하면 Peak 때 서비스가 느려진다. (추후 부하테스트를 통해 리포트 작성할 예정)</li>
<li>수동 증설로 대응하면 인프라 인원이 지표를 보고 그때마다 판단해야 한다. 4단계 7.2에서도 서비스마다 성장 속도가 달라서 직접 정하고 유지하는 방식은 점점 어려워진다고 짚었다.</li>
</ul>
</li>
<li>서비스마다 스케일을 결정하는 신호가 다르다.
<ul>
<li>Backend는 요청 수나 CPU</li>
<li>Chat은 동시 연결 수</li>
<li>AI 배치 워커는 큐에 쌓인 작업 수</li>
<li>AI 챗봇은 CPU가 포화되기 직전의 지연 변화</li>
<li>EC2 Auto Scaling Group은 CPU나 사용자 정의 지표로 확장할 수 있지만, 서비스마다 정책과 지표 연동을 따로 만들고 유지해야 한다.</li>
</ul>
</li>
<li>성격이 다른 workload가 다섯 가지로 섞여 있다.
<ul>
<li>상시 API, 연결 유지형 WebSocket, 큐 소비 워커, 주기 배치, 모델을 메모리에 올리는 동기 API</li>
<li>각각 필요한 자원 모양(CPU, 메모리, 기동 시간, 종료 방식)이 달라서 한 가지 방식으로 묶어 운영하기 어렵다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/autoscaling/ec2/userguide/auto-scaling-groups.html">https://docs.aws.amazon.com/ko_kr/autoscaling/ec2/userguide/auto-scaling-groups.html</a></li>
</ul>
<h3>1.3. Application 수 증가</h3>
<p>Application마다 VM과 Auto Scaling Group을 두는 4단계의 방식을 8개 Application으로 그대로 확장하면 운영해야 하는 것이 Application 수에 비례해서 늘어난다.</p>
<ul>
<li>운영해야 하는 객체가 늘어난다.
<ul>
<li>Application 하나당 Auto Scaling Group, 시작 스크립트, Target Group, 로드밸런서 라우팅 규칙, Security Group, IAM Role, 시크릿, 배포 워크플로, 알람 등 약 10개가 필요하다.</li>
</ul>
</li>
<li>공통 변경을 Application 수만큼 반복해야 한다.
<ul>
<li>헬스체크 정책, 로그 설정, 보안 패치, 시크릿 접근 정책 같은 공통 변경을 반복해야 한다.</li>
<li>빠뜨린 곳이 생기면 Application마다 설정이 어긋난다.</li>
</ul>
</li>
<li>운영 환경의 표준이 팀마다 달라지기 쉽다.
<ul>
<li>팀이 4개이면 헬스체크 경로, 종료 대기 시간, 로그 형식, 시크릿 주입 방식이 팀마다 조금씩 달라진다.</li>
<li>4단계에서도 AI 팀과 헬스체크 방식, 종료 대기 시간을 따로 맞춰야 했는데, 이런 조율이 팀 수만큼 반복된다.</li>
</ul>
</li>
</ul>
<h3>1.4. Resource Isolation</h3>
<p>한 Application이 자원을 많이 써도 다른 Application에 영향을 주지 않게 막는 것이다. VM 기반에서는 격리 단위가 VM 한 대인데, 이 단위가 우리 Application에 맞지 않는다.</p>
<ul>
<li>Application마다 필요한 자원이 VM 한 대보다 작다.
<ul>
<li>대부분이 VM 한 대를 다 쓰지 못한다. (정적 프론트, 알림/리포트, 임베딩 워커 등)
<ul>
<li>Application마다 VM을 따로 두면 낭비 자원이 생긴다.</li>
</ul>
</li>
<li>여러 Application을 한 VM에 같이 올리면 낭비는 줄지만, v1에서 하던 방식이고 4단계에서 장애 전파를 이유로 분리했던 구조로 돌아가는 것이다. 8개 Application을 사람이 VM에 직접 배치하는 것은 스케줄러 역할을 손으로 하는 일이다.</li>
</ul>
</li>
<li>서로 영향을 주면 안 되는 workload가 같은 자원을 쓴다.
<ul>
<li>배치 작업과 동기 API: 배치가 CPU를 쓰는 동안 동기 API의 지연이 올라간다.</li>
<li>채팅 연결과 일반 API: 오래 유지되는 연결이 메모리와 소켓을 점유한다.</li>
<li>모델 메모리를 많이 쓰는 AI API와 나머지 Application</li>
<li>특정 API 폭주와 다른 API: 이전 공격(찰리의 공격)에서 회원가입 API 하나로 요청이 몰리자 CPU가 포화되고 nginx의 파일 디스크립터가 고갈돼서, 같은 서버의 다른 기능까지 모두 응답하지 못했다. 한 Application의 폭주가 같은 자원을 쓰는 다른 Application까지 멈춘 우리의 실제 사례다.</li>
</ul>
</li>
<li>팀 단위로 자원 한도가 필요하다.
<ul>
<li>한 팀의 실수(메모리 누수, 잘못된 확장 설정)가 계정 전체의 자원을 소진해서 다른 팀의 배포와 운영에 영향을 주면 안 된다.</li>
</ul>
</li>
</ul>
<h3>1.5. GitOps</h3>
<p>Git에 선언한 상태를 운영 환경의 기준으로 삼고, 실제 상태가 Git과 달라지면 자동으로 맞추거나 알려주는 운영 방식이다.</p>
<ul>
<li>우리가 이미 겪은 문제가 있다.
<ul>
<li>v2 롤링 배포 절차에서 긴급 롤백은 승인 없이 명령어로 이전 버전을 바로 적용하는 경로를 열어 뒀다. 이 경로를 쓰면 실제 상태와 GitHub의 기록이 어긋나서 이후에 사람이 맞춰야 한다.</li>
<li>v1에서 컨테이너를 임시로 내려둔 상태를 다른 배포가 모르고 그 서버를 active로 바꿔서 사고가 난 것도, 현재 상태가 어디에도 선언돼 있지 않았기 때문이다.</li>
</ul>
</li>
<li>Application이 늘면 문제가 더 커진다.
<ul>
<li>환경 2개(dev, prod)와 Application 8개를 곱한 16개의 배포 단위가 각자 이미지 태그, 환경변수, 리소스, 개수, 헬스체크 설정을 가진다.</li>
<li>팀이 각자 배포하므로 누가 언제 무엇을 바꿨는지가 PR 기록으로 남아야 한다. 인프라 팀이 모든 변경을 직접 실행하는 구조는 병목이 된다.</li>
<li>롤백이 Git 되돌리기로 설명되면 어떤 상태로 돌아가는지가 분명하고 승인과 감사 기록이 같은 곳에 남는다.</li>
<li>사람이 콘솔이나 명령어로 바꾼 설정이 모르는 사이에 운영에 남는 잘못됨을 감지해야 한다.</li>
</ul>
</li>
<li>VM과 ECS에서 할 수 있는 범위
<ul>
<li>Terraform 같은 코드형 인프라와 배포 파이프라인으로 선언적 관리는 할 수 있다.</li>
<li>다만 파이프라인이 실행될 때만 상태가 반영되는 방식이라서, 파이프라인 밖에서 바뀐 상태를 자동으로 감지하거나 되돌리지 못한다.</li>
<li>Kubernetes에는 ArgoCD 처럼 Git을 계속 지켜보면서 상태를 맞추는 도구가 표준으로 쓰이고, Application별 동기화 상태와 어긋남, 롤백 이력을 한 화면에서 볼 수 있다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://opengitops.dev/">https://opengitops.dev/</a></li>
<li>참고자료 : <a href="https://argo-cd.readthedocs.io/en/stable/">https://argo-cd.readthedocs.io/en/stable/</a></li>
<li>참고자료 : <a href="https://kubernetes.io/docs/concepts/policy/resource-quotas/">https://kubernetes.io/docs/concepts/policy/resource-quotas/</a></li>
</ul>
<h3>1.6. Kubernetes 도입 조건 정의</h3>
<p>Kubernetes는 운영 복잡도가 높은 플랫폼이므로 아래 조건을 여러 개 동시에 충족할 때만 도입한다.</p>
<ul>
<li>Workload
<ul>
<li>서비스마다 필요한 서버 대수가 시간대에 따라 크게 달라서 고정 대수로는 낭비가 크거나 부족하다. (Peak 필요 대수가 평상시의 2배 이상)</li>
<li>서비스마다 스케일 신호가 달라서 서비스별 정책이 필요하다. (신호 3종 이상)</li>
<li>성격이 다른 workload가 여러 개 섞여 있다.</li>
</ul>
</li>
<li>Application 수
<ul>
<li>MSA 구조로 독립적으로 배포되는 Application이 늘어났다.</li>
<li>배포 주기가 팀마다 다르다.</li>
<li>공통 변경을 한 번에 많은 애플리케이션에 적용해야 한다.</li>
</ul>
</li>
<li>Resource Isolation
<ul>
<li>작은 Application까지 VM 단위로 확보하면 낭비가 크다.</li>
<li>서로 영향을 주면 안 되는 workload 쌍이 여러 개이다.</li>
<li>팀 단위로 자원 한도를 나눠야 한다.</li>
</ul>
</li>
<li>GitOps
<ul>
<li>Git으로 관리해야 하는 배포 단위가 늘어났다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://cloud.google.com/learn/what-is-kubernetes?hl=ko">https://cloud.google.com/learn/what-is-kubernetes?hl=ko</a></li>
<li>참고자료 : ‣</li>
</ul>
<p>v2와 v3를 비교하면 다음과 같다.</p>
<ul>
<li>v2: Application 4개, 팀 2개, 배포 단위 8개, 고정 대수로 운영해서 위 조건을 하나도 충족하지 못한다. 4단계에서 Kubernetes를 도입하지 않고 MIG로 간 판단이 맞았다는 근거가 된다.</li>
<li>v3: Application 8개, 팀 4개, 배포 단위 16개이고, 위 조건을 모두 충족한다.</li>
<li>다만 이 조건은 VM 기반 운영으로는 한계가 있다는 것을 보여줄 뿐, Kubernetes만이 답이라는 뜻은 아니다. 컨테이너 오케스트레이터(ECS, EKS)가 필요하다는 근거이고, 둘 중 무엇이 맞는지는 따로 판단한다.</li>
</ul>
<h3>1.7. Kubernetes 외의 선택지 검토</h3>
<p>조건을 충족한다고 해서 곧바로 Kubernetes가 답은 아니다. 더 단순한 방법이 같은 문제를 해결할 수 있다면 그쪽이 낫다. AWS에서 현실적인 선택지는 세 가지다.</p>
<ul>
<li>EC2 Auto Scaling Group 유지
<ul>
<li>4단계의 방식을 AWS로 그대로 옮긴다.</li>
<li>1.2부터 1.5의 한계를 해결하지 못한다. 객체와 반복 작업이 Application 수에 비례해서 늘어나고, 자원 격리는 VM 단위뿐이며, GitOps의 지속적 동기화가 없다.</li>
</ul>
</li>
<li>ECS (Fargate 또는 EC2)
<ul>
<li>가장 강한 대안이다. Control Plane을 직접 다루지 않고, IAM Task Role, ALB, CloudWatch, Secrets Manager와 기본으로 연동되며, Fargate를 쓰면 노드 운영도 없다.</li>
<li>잘 해결하는 것
<ul>
<li>Application별 독립 배포와 롤링 업데이트, Blue/Green 배포</li>
<li>Application별 CPU와 메모리 상한, Task마다 Security Group과 IAM 권한을 따로 주는 네트워크와 권한 격리</li>
<li>CPU나 CloudWatch 지표 기반의 Auto Scaling</li>
<li>운영 부담이 가장 낮다.</li>
</ul>
</li>
<li>약한 것
<ul>
<li>지속적 동기화와 어긋남 감지: Terraform과 배포 파이프라인으로 선언적 관리는 되지만, 파이프라인 밖에서 바뀐 상태를 자동으로 감지하거나 되돌리는 표준 도구가 없다.</li>
<li>팀 단위 자원 한도: 공유 클러스터에서 팀별 총 CPU, 메모리 상한을 거는 기본 기능이 없다. 서비스별 최대 개수를 정해두거나 팀별로 클러스터(또는 계정)를 나누는 방식으로 비슷하게 흉내 낼 수는 있지만, 후자는 활용률이 떨어진다.</li>
<li>공통 설정의 템플릿화: Helm 같은 방식이 없어서 8개 Application의 정의를 각각 관리해야 한다.</li>
<li>모델 서빙, 채팅, 배치를 격리하는 복잡한 배치: EC2 모드로 가야 하는데 그러면 노드를 직접 운영해야 해서 ECS의 운영 부담 이점이 줄어든다.</li>
</ul>
</li>
</ul>
</li>
<li>Kubernetes
<ul>
<li>위에서 ECS가 약한 부분을 모두 기본 기능이나 표준 도구로 제공한다.
<ul>
<li>ArgoCD 같은 도구로 Git과 클러스터 상태를 계속 맞춘다.</li>
<li>Namespace별 ResourceQuota로 팀 단위 한도를 건다.</li>
<li>Helm 차트로 8개 Application의 설정을 템플릿으로 관리한다.</li>
<li>HPA와 KEDA로 큐 길이, 연결 수 기반 스케일링을 한다.</li>
</ul>
</li>
<li>대신 클러스터, 노드, 업그레이드, 애드온 운영이 추가돼서 운영 부담이 가장 높다.</li>
</ul>
</li>
</ul>
<h3>1.8. Kubernetes 기반 도구 사용</h3>
<ul>
<li>현재 뮤로는 dev, staging, prod 환경을 분리해 운영한다. 도메인마다 이미지 버전과 환경별 설정을 서로 다른 방식으로 기록하면, 각 환경에 실제로 무엇이 적용됐는지 확인하기 위해 여러 배포 기록과 실행 환경을 대조해야 한다. 이를 줄이기 위해 환경별 배포 설정과 실제 실행 상태를 공통 방식으로 관리할 필요가 있다.</li>
</ul>
<p>참고 자료 :  <a href="https://bcho.tistory.com/1392">https://bcho.tistory.com/1392</a></p>
<p>참고 자료 : <a href="https://kubernetes.io/ko/docs/tasks/manage-kubernetes-objects/kustomization/">https://kubernetes.io/ko/docs/tasks/manage-kubernetes-objects/kustomization/</a></p>
<p>참고 자료 : <a href="https://www.inflearn.com/blogs/13350?srsltid=AU7gw4VE3Gf8VpDJ6szU2y_68qEkoIEQUubHhWZyyYmKfknnvtYA2RKo">https://www.inflearn.com/blogs/13350?srsltid=AU7gw4VE3Gf8VpDJ6szU2y_68qEkoIEQUubHhWZyyYmKfknnvtYA2RKo</a></p>
<p>참고 자료 : <a href="https://devjino.tistory.com/402">https://devjino.tistory.com/402</a></p>
<p>참고 자료 : <a href="https://wikidocs.net/352771">https://wikidocs.net/352771</a></p>
<h3>1.9. Scheduling 요구</h3>
<ul>
<li>v3에서 MSA로 확장하게 되면서 기존 도메인과 신규 도메인을 독립적으로 배포하고, 한 도메인의 장애가 다른 도메인에 미치는 영향을 줄여야 한다.</li>
<li>이를 위해 도메인별 워크로드를 서로 다른 VM에 배치할 수 있어야 했다.</li>
<li>또한 도메인마다 필요한 리소스의 비율이 달라졌다. 예를 들어 KcELECTRA나 임베딩 모델을 사용하는 AI 도메인은 메모리 사용량이 크지만 CPU 요구량은 상대적으로 낮다.</li>
<li>VM 단위로 리소스를 늘리면 필요한 메모리를 확보하는 과정에서 불필요한 CPU까지 함께 확보해야 할 수 있다. (GCP에서 메모리와 CPU를 조정하더라도 최소 CPU 수의 제약은 남는다.)</li>
<li>Docker에서 리소스 제한을 한다고 하더라도 손해를 볼 수 밖에 없다.
<ul>
<li>운영체제
<ul>
<li>VM마다 운영체제가 깔려야한다. Scale-out을 통해 필요한 자원 사용량을 맞춘다고 하더라도 VM 마다 운영체제는 기본적으로 설치되어야한다. 운영체제는 자원을 많이 필요로 한다.</li>
</ul>
</li>
</ul>
</li>
<li>따라서 도메인별로 CPU와 메모리 요구량을 설정하고, 장애 격리를 고려해 워크로드를 적절한 VM에 배치할 수 있어야 한다는 필요가 있다.</li>
</ul>
<h3>1.10. 운영 표준화</h3>
<ul>
<li>v3에서 MSA로 확장하면 도메인마다 컨테이너를 독립적으로 배포하고 운영해야 한다.</li>
<li>여러 VM의 전체 도메인의 상태를 유지하려면 어느 VM에 배포했는지, 필요한 개수가 실행 중인지, VM 장애 후 어디에서 다시 실행할지를 별도 자동화로 관리해야 한다.</li>
<li>예를 들어 v3에선 신규 도메인을 추가할 때 Compose 설정을 작성하는 것만으로 끝나지 않는다. 대상 VM에 배포하고, 실행 상태를 확인하고, VM이 정상적으로 작동하지 않을때 재실행할 방법까지 도메인이 늘면 이 자동화와 설정도 함께 관리해야 한다.</li>
<li>따라서 도메인별 설정값은 각각 정의하되, 여러 VM에 걸친 배포 상태 확인, 실행 개수 유지, 장애 복구를 하나의 운영 체계에서 일관되게 처리할 필요가 있다.</li>
</ul>
<h3>1.11. 결론과 Trade-off</h3>
<p>결론: 우리 서비스는 v3에서 컨테이너 오케스트레이터가 필요하고, 그 가운데 Kubernetes를 도입하는 것이 타당하다.</p>
<ul>
<li>네 가지 관점(Workload, Application 수, Resource Isolation, GitOps)의 조건을 v3에서 모두 충족하고, v2에서는 하나도 충족하지 못한다.</li>
<li>ECS는 독립 배포와 Application별 자원 상한, 기본 Auto Scaling을 충분히 해결하는 가장 가까운 대안이다. 그럼에도 EKS를 선택하는 이유는 ECS가 약한 요구가 우리 서비스에 실제로 있기 때문이다.
<ul>
<li>8개 Application의 지속적 동기화와 어긋남 감지</li>
<li>4개 팀 단위의 자원 한도</li>
<li>공통 설정의 템플릿화</li>
<li>모델 서빙, 채팅, 배치를 격리하는 배치</li>
</ul>
</li>
<li>클라우드를 AWS로 옮기는 시점이라 운영 플랫폼을 새로 정하는 데 이중 비용이 들지 않는다.</li>
<li>도입 범위는 제한한다.
<ul>
<li>DB, 파일 저장소, 큐 같은 상태 저장 서비스는 관리형 서비스를 그대로 쓴다.
<ul>
<li>상태를 가진 서비스를 쿠버네티스에서 운영하면 데이터 보존, 백업, 복구, 장애 시 정합성을 우리가 책임져야 함.</li>
</ul>
</li>
<li>외부 GPU 서버(RunPod)는 클러스터 밖에 둔다.</li>
<li>ECS와 EKS를 같이 쓰지 않는다. 플랫폼이 둘로 나뉘면 배포 방식, 모니터링, 권한 관리, 장애 대응 절차가 두 쌍이 되어 줄이려던 복잡도가 다시 늘어난다고 판단했다.</li>
</ul>
</li>
</ul>
<p>Trade-off</p>
<ul>
<li>운영 부담: 노드와 클러스터 업그레이드, 애드온, 네트워크, 권한(Kubernetes RBAC와 AWS IAM 연동) 등 새로 익히고 운영해야 하는 영역이 생긴다. ECS보다 복잡도가 높고 인프라 4명이 학습 비용을 감수해야 한다. 하지만 인프라 인원 중 2명은 쿠버네티스 학습 및 사용 경험이 있다.</li>
<li>두 가지를 동시에 바꾸는 위험: 클라우드 이전(GCP에서 AWS로)과 운영 플랫폼 전환(VM에서 Kubernetes로)을 같은 시기에 하면 장애 원인을 분리하기 어렵고 이전 일정이 늘어난다.</li>
<li>이전 비용: Docker Compose와 MIG 기반 CD에서 Helm과 GitOps 기반 배포로 옮겨야 한다. 배포 전략은 설계 뒷 부분에서 다룬다.</li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html">https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html</a></li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html">https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html</a></li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html">https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html</a></li>
</ul>
<h2>2. 쿠버네티스 도구 결정</h2>
<p>1번에서 v3는 컨테이너 오케스트레이터로 쿠버네티스를 도입하는 것이 타당하다고 판단했다. 이번에는 AWS에서 쿠버네티스를 어떤 도구로 구성할지 정한다.</p>
<p>선택할 수 있는 도구는 크게 둘로 나뉜다.</p>
<ul>
<li>직접 구축하고 운영하는 도구
<ul>
<li>kubeadm: EC2 위에 Control Plane까지 직접 설치하고 운영한다.</li>
</ul>
</li>
<li>AWS 관리형 쿠버네티스
<ul>
<li>EKS: Control Plane(API 서버, etcd 등)을 AWS가 운영하고, 노드는 우리가 쓴다.</li>
<li>노드를 쓰는 방식은 관리형 노드 그룹, 자체 관리 노드, Fargate가 있다.</li>
</ul>
</li>
</ul>
<p>도구는 서비스와 운영 환경을 기준으로 판단한다. 우리의 환경은 다음과 같다.</p>
<ul>
<li>인프라 운영 인원은 4명이고, 8개 Application과 4개 팀의 요청을 함께 받는다.</li>
<li>DB, 파일 저장소, 큐는 관리형 서비스를 쓰기 때문에 클러스터 안에서 상태를 가지는 워크로드가 없다.</li>
<li>1번에서 정한 것처럼 판단에서 가장 중요한 기준은 운영 복잡도다.</li>
</ul>
<h3>2.1. 관점별 비교</h3>
<ul>
<li>Control Plane 운영
<ul>
<li>kubeadm
<ul>
<li>Control Plane을 고가용성으로 만들려면 노드 3대와 etcd, API 서버 앞단의 로드밸런서를 직접 구성해야 한다.
<ul>
<li>Control Plane을 노드 1대로 두면 그 노드가 SPOF. 그래서 3대를 두는데, etcd는 과반수가 살아 있어야 동작해서 3대 중 2대까지 장애를 견디도록 홀수로 구성</li>
</ul>
</li>
<li>etcd의 백업과 복구, 인증서 관리, CNI와 CoreDNS 같은 기본 구성 요소의 설치도 직접 한다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>AWS가 여러 가용 영역에 걸쳐 Control Plane을 운영하고 가용성 SLA를 제공한다.</li>
<li>etcd와 API 서버를 우리가 다루지 않는다.</li>
</ul>
</li>
<li>판단: Control Plane은 서비스 가치와 직접 관련이 없으면서 장애가 나면 클러스터 전체가 영향을 받는 부분이라, 운영 책임을 AWS에 넘기는 쪽이 낫다.</li>
</ul>
</li>
<li>Cluster Upgrade
<ul>
<li>kubeadm
<ul>
<li>마이너 버전을 한 단계씩만 올릴 수 있고, Control Plane 노드를 하나씩 올린 뒤 모든 워커 노드를 비우고 올리는 작업을 직접 한다.</li>
<li>쿠버네티스 버전은 약 14개월 안팎으로만 지원되기 때문에 1년에 3~4번 업그레이드 작업이 생긴다.</li>
<li>인증서 유효기간(기본 1년)도 업그레이드와 함께 챙겨야 한다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>콘솔이나 API로 Control Plane 버전을 올릴 수 있고, 관리형 노드 그룹과 관리형 애드온도 같은 흐름으로 올린다.</li>
<li>표준 지원 기간이 지나면 유료 연장 지원으로 넘어가기 때문에 업그레이드 일정은 여전히 우리가 챙겨야 한다.</li>
</ul>
</li>
<li>판단: 업그레이드가 없어지지는 않지만, EKS는 작업량과 실패 위험이 크게 줄어든다.</li>
</ul>
</li>
<li>AWS IAM 연동
<ul>
<li>kubeadm
<ul>
<li>클러스터 접근 인증, Pod에 AWS 권한을 주는 방식을 직접 구성해야 한다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>사용자의 클러스터 접근을 IAM과 쿠버네티스 권한(RBAC)에 연결하는 방식이 기본으로 제공된다.</li>
<li>Pod 단위로 IAM 역할을 주는 IRSA, EKS Pod Identity를 쓸 수 있다.</li>
</ul>
</li>
<li>판단: Application 8개가 각자 S3, SQS, Secrets Manager에 접근해야 하는데, Pod마다 최소 권한을 주는 방식이 기본 기능으로 있는 EKS가 맞다.</li>
<li>참고자료 : <a href="https://kim-dragon.tistory.com/279">https://kim-dragon.tistory.com/279</a></li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/pod-id-how-it-works.html">https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/pod-id-how-it-works.html</a></li>
</ul>
</li>
<li>Load Balancer 연동
<ul>
<li>두 방식 모두 AWS Load Balancer Controller로 ALB, NLB를 쿠버네티스 리소스와 연결할 수 있다.</li>
<li>kubeadm
<ul>
<li>AWS와 연동하는 클라우드 컨트롤러와 IAM 권한, 서브넷 태그 설정을 직접 해야 한다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>같은 컨트롤러를 설치하면 된다.</li>
</ul>
</li>
<li>판단: 큰 차이는 아니지만 설정 실수가 줄어드는 EKS가 낫다고 판단했다.</li>
</ul>
</li>
<li>Storage 연동
<ul>
<li>EBS, EFS 같은 저장소는 CSI 드라이버로 연동한다. EKS는 관리형 애드온으로 설치하고 업그레이드하고, kubeadm은 직접 설치하고 관리한다.</li>
<li>우리는 상태를 가진 워크로드를 클러스터 밖의 관리형 서비스에 두기 때문에 저장소 요구가 작다. 이 관점은 선택에 큰 영향을 주지 않는다고 판단했다.</li>
</ul>
</li>
<li>Node 관리
<ul>
<li>kubeadm
<ul>
<li>노드 이미지(AMI) 준비, 클러스터 가입, OS 패치, 교체 시 비우기(drain)까지 직접 자동화해야 한다.</li>
</ul>
</li>
<li>EKS 관리형 노드 그룹
<ul>
<li>노드 생성, 가입, 버전 업그레이드를 AWS가 맡고, 업그레이드할 때 노드를 비우고 교체하는 순서도 알아서 처리한다.</li>
<li>노드 수는 Auto Scaling과 연동되어 늘리고 줄일 수 있다.</li>
</ul>
</li>
<li>판단: 8개 Application이 쓰는 노드를 사람이 직접 패치하고 교체하는 일은 1번에서 문제로 본 반복 작업이 노드 단위로 다시 생기는 것이라, 관리형 노드 그룹이 더 맞다고 판단했다.</li>
</ul>
</li>
<li>장애 대응
<ul>
<li>kubeadm
<ul>
<li>Control Plane 노드 장애, etcd 쿼럼 손실, 인증서 만료가 모두 우리 책임이다. 새벽에 클러스터가 응답하지 않으면 우리가 etcd를 복구해야 한다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>Control Plane 장애는 AWS가 처리한다. 우리는 노드, 애드온, 애플리케이션 장애에 집중하면 된다.</li>
</ul>
</li>
<li>판단: 4명이 번갈아 대기하는 상황에서 장애 범위를 노드 이하로 줄이는 것이 중요하다.</li>
</ul>
</li>
<li>비용
<ul>
<li>kubeadm
<ul>
<li>Control Plane용 EC2 3대 비용이 든다. 대신 클러스터 이용료는 없다.</li>
<li>더 큰 비용은 운영이다. 설치, 업그레이드, 장애 복구에 드는 시간이 크다.</li>
</ul>
</li>
<li>EKS
<ul>
<li>클러스터마다 고정 이용료가 있다. (시간당 약 0.10달러, 월 약 73달러)</li>
<li>표준 지원 기간이 지난 버전을 쓰면 연장 지원 비용이 추가된다.</li>
</ul>
</li>
<li>판단: EC2 3대의 비용을 고려했을 때, EKS의 월 73달러는 절약되는 운영 시간까지 생각하면 충분히 합리적이라고 판단했다.</li>
<li>참고자료 : <a href="https://aws.amazon.com/ko/pm/eks/?trk=59ffc10f-5f79-4a1d-a669-b2e1f87808b0&amp;sc_channel=ps&amp;ef_id=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE:G:s&amp;gads_camp=23846236712&amp;gads_ag=198027745802&amp;gads_ad=808746854857&amp;gads_kw=eks&amp;gads_matchtype=p&amp;gads_network=g&amp;gads_device=c&amp;gads_geo=9197295&amp;gad_campaignid=23846236712&amp;gbraid=0AAAAADjHtp-18BiGxP-gD7dCD7PnlulBa&amp;gclid=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE">https://aws.amazon.com/ko/pm/eks/?trk=59ffc10f-5f79-4a1d-a669-b2e1f87808b0&amp;sc_channel=ps&amp;ef_id=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE:G:s&amp;gads_camp=23846236712&amp;gads_ag=198027745802&amp;gads_ad=808746854857&amp;gads_kw=eks&amp;gads_matchtype=p&amp;gads_network=g&amp;gads_device=c&amp;gads_geo=9197295&amp;gad_campaignid=23846236712&amp;gbraid=0AAAAADjHtp-18BiGxP-gD7dCD7PnlulBa&amp;gclid=CjwKCAjwrbfWBhAeEiwAc2e6PjETuhKK68x5EuRdqv9I9xn39QK-QUtSiSjGGsxNzZ6QyxKTuidz1RoCvWIQAvD_BwE</a></li>
<li>참고자료 : <a href="https://aws.amazon.com/ko/eks/pricing/?p=pm&amp;pd=eks&amp;z=4&amp;refid=59ffc10f-5f79-4a1d-a669-b2e1f87808b0">https://aws.amazon.com/ko/eks/pricing/?p=pm&amp;pd=eks&amp;z=4&amp;refid=59ffc10f-5f79-4a1d-a669-b2e1f87808b0</a></li>
</ul>
</li>
<li>운영 난이도
<ul>
<li>kubeadm: 높다. 쿠버네티스 내부 구조(etcd, 인증서, 컨트롤러…)를 깊이 이해하는 사람이 계속 필요하다.</li>
<li>EKS: kubeadm 보다 낮다. 노드, 네트워크, 애드온, 권한 설정은 여전히 알아야 하지만 Control Plane 내부는 몰라도 된다.</li>
<li>판단: 인프라 4명이 8개 Application, 4개 팀의 요청을 함께 받는 상황에서 Control Plane 운영 부담까지 지는 것은 무리라고 판단했다.</li>
</ul>
</li>
</ul>
<h3>2.2. EKS 노드 방식 선택</h3>
<p>EKS를 쓰기로 하고 나면 노드를 어떻게 쓸지 정해야 한다.</p>
<ul>
<li>관리형 노드 그룹
<ul>
<li>EC2 노드의 생성, 가입, 버전 업그레이드를 AWS가 관리한다.</li>
<li>DaemonSet(로그, 모니터링 에이전트)과 GPU를 포함한 모든 워크로드를 쓸 수 있다.</li>
</ul>
</li>
<li>자체 관리 노드
<ul>
<li>노드 이미지와 설정을 완전히 통제할 수 있지만 업그레이드와 교체를 직접 해야 한다.</li>
<li>특수한 커널 설정이나 노드 이미지가 필요할 때만 쓴다. 우리는 그런 요구가 없다.</li>
</ul>
</li>
<li>Fargate
<ul>
<li>노드 관리가 없지만 DaemonSet을 쓸 수 없고 Pod 단위로 자원이 고정되며 Pod당 비용이 더 높다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/managed-node-groups.html">https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/managed-node-groups.html</a></li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/worker.html">https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/worker.html</a></li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/fargate.html">https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/fargate.html</a></li>
</ul>
<p>결론은 관리형 노드 그룹이다. 노드 관리 부담을 AWS에 넘기면서도 DaemonSet과 노드 단위 격리를 그대로 쓸 수 있다.</p>
<h3>2.3. 결론</h3>
<p>EKS를 쓰고, 노드는 관리형 노드 그룹으로 구성하며, 기본 구성 요소는 관리형 애드온으로 설치한다.</p>
<ul>
<li>판단 이유
<ul>
<li>Control Plane 운영, 업그레이드, 장애 대응을 AWS에 넘기고 우리는 노드와 워크로드에 집중할 수 있다.</li>
<li>Pod 단위 IAM 권한이 기본으로 제공되어 8개 Application에 최소 권한을 주기 쉽다.</li>
<li>비용은 월 73달러 정도의 고정 비용이지만, 직접 운영할 때 드는 시간과 장애 위험보다 작다.
<ul>
<li>스타트업 크레딧으로 1000크레딧을 받기 때문에(예정), 비용적으로도 무리가 아니다.</li>
</ul>
</li>
<li>1번에서 도입 이유로 든 운영 복잡도를 줄이는 방향과 맞는다. 쿠버네티스를 도입하면서 Control Plane 운영까지 떠안으면 복잡도를 줄이려는 목적과 어긋난다.</li>
</ul>
</li>
</ul>
<h3>2.4. Trade-off</h3>
<ul>
<li>
<p>AWS 종속: 접근 인증, Pod 권한, 로드밸런서 연동이 AWS 서비스에 묶인다. 다른 클라우드나 온프레미스로 옮기기는 kubeadm보다 어렵다. 클라우드 이식성이 중요해지면 선택을 다시 해야 한다.</p>
</li>
<li>
<p>통제 범위 제한: Control Plane의 세부 설정은 우리가 바꿀 수 없다. 하지만 해당 요구는 지금 없다.</p>
</li>
<li>
<p>업그레이드 일정은 그대로 우리 책임: 지원 기간이 지나면 연장 지원 비용이 생기고, 마이너 버전을 건너뛸 수 없다.</p>
</li>
<li>
<p>직접 설치하는 구성 요소가 남는다: 로드밸런서 컨트롤러, 모니터링, Ingress 같은 애드온은 우리가 설치하고 관리한다.</p>
</li>
<li>
<p>kubeadm이 더 맞는 경우: 온프레미스나 멀티 클라우드를 운영해야 하거나, Control Plane을 직접 튜닝하거나 통제해야 하는 요구가 있고 이를 운영할 전담 인력이 있는 경우다.</p>
</li>
<li>
<p>참고자료 : <a href="https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/">https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/</a></p>
</li>
<li>
<p>참고자료 : <a href="https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/">https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html">https://docs.aws.amazon.com/eks/latest/userguide/managed-node-groups.html</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html">https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html</a></p>
</li>
</ul>
<h2>3. Kubernetes Architecture 설계</h2>
<p>1번에서 Kubernetes를 도입하기로 하고, 2번에서 kubeadm으로 직접 구축하기로 했다. 이번에는 아래의 구성요소별 설계를 진행한다.</p>
<ul>
<li>Cluster</li>
<li>Node / Node Group</li>
<li>Namespace</li>
<li>Deployment</li>
<li>Service</li>
<li>Gateway API / Ingress</li>
<li>ConfigMap / Secret</li>
<li>Storage</li>
<li>Resource Requests / Limits</li>
<li>Probe</li>
<li>Scheduling</li>
<li>Pod Replica</li>
</ul>
<p>설계의 기준은 1번에서 정한 네 가지 문제(Workload 증가, Application 수 증가, Resource Isolation, GitOps)를 실제로 해결하는가다. kubeadm을 선택했기 때문에 EKS에서는 AWS가 해 주던 것(Control Plane, 노드 가입, Pod 권한, 로드밸런서 연동  등)을 함께 정한다. 가정 5에 따라 확장성을 가장 중요한 가치로 두되, 운영 인원 4명이 Control Plane까지 운영해야 한다는 부담이 커졌기 때문에 구성 요소를 필요한 만큼만 쓴다.</p>
<h3>3.0. 설계 전제</h3>
<ul>
<li>DB, 파일, 큐, 이미지는 RDS, S3, SQS, ECR이고 클러스터 안에는 상태를 가진 workload가 없다.</li>
<li>외부 GPU 서버(RunPod)는 클러스터 밖에 둔다.</li>
<li>상시로 켜두는 환경은 dev와 prod 두 개이고 클러스터를 따로 둔다. 검증용으로 prod와 같은 구성의 스테이징 클러스터를 필요할 때만 켜서 사용한다.</li>
</ul>
<h3><strong>3.1. Cluster</strong></h3>
<p>환경마다 클러스터를 따로 둔다.</p>
<ul>
<li>prod: 상시 운영한다. 구성은 아래에서 다시 다룬다.</li>
<li>dev: 상시 운영하는 작은 클러스터다. v2 dev가 하던 일과 같다. prod와 구성을 맞추지 않는다.</li>
<li>임시 스테이징: prod와 같은 구성을 Terraform으로 만들었다가 훈련이 끝나면 지운다. HA 업그레이드 리허설, etcd 복구 훈련, 장애 주입, 부하테스트로 자원 값을 확정하는 데 쓴다.</li>
</ul>
<p>한 클러스터를 네임스페이스로 나누면 비용은 줄지만 dev에서의 문제가 prod에 번질 수 있다.</p>
<h4>네트워크</h4>
<ul>
<li>서울 리전의 3개 AZ에 걸쳐 구성한다. 노드는 프라이빗 서브넷에 둔다.</li>
<li>로드밸런서는 용도에 따라 두 종류를 쓴다.
<ul>
<li>내부 NLB: Control Plane의 API 서버 앞. 프라이빗 서브넷에 둔ㅇ다.</li>
<li>공용 ALB : 사용자 트래픽 앞. 퍼블릭 서브넷에 둔다.</li>
</ul>
</li>
<li>로드밸런서를 두 종류로 나누는 이유
<ul>
<li>내부 NLB는 Control Plane의 API 서버(6443) 앞에 둔다.
<ul>
<li>Control Plane이 3대인데 노드의 kubelet과 kubectl이 접속할 주소는 하나여야 한다. NLB가 고정 주소 하나를 주고, 한 대가 죽으면 살아 있는 서버로 보낸다.</li>
<li>API 서버는 TLS와 인증을 직접 처리해서 L4로 전달만 하면 되므로 NLB로 충분하다.</li>
<li>사용자 트래픽이 아니고 API 서버를 인터넷에 열지 않기로 했기 때문에 프라이빗 서브넷의 내부 로드밸런서이다.</li>
<li>클러스터 안의 Pod는 기본으로 있는 kubernetes Service로 API 서버에 가므로 이 NLB를 거치지 않는다.</li>
</ul>
</li>
<li>공용 ALB는 사용자 HTTPS 트래픽 앞에 둔다.
<ul>
<li>인터넷에서 닿아야 하므로 퍼블릭 서브넷에 둔다. 퍼블릭에 있는 건 이것뿐이다.</li>
<li>L7인 ALB를 쓰는 이유는 WAF를 붙이고(NLB에는 WAF를 못 붙임), ACM 인증서로 TLS를 종료하고, 호스트와 경로 규칙을 쓰고, admin 호스트를 허용 IP만 열어야 하기 때문이다. ACM은 갱신을 AWS가 해 줘서 클러스터 안에 cert-manager를 두지 않아도 된다.</li>
<li>대상 그룹을 general 노드 그룹의 ASG에 붙이면 노드가 늘고 줄 때 ASG가 대상을 자동으로 등록하고 해제한다. 그래서 AWS Load Balancer Controller를 설치하지 않아도 된다.</li>
<li>Pod IP는 VPC와 분리된 오버레이 대역이라 ALB가 Pod으로 바로 못 가고 노드의 NodePort로 보낸다. 이 뒤의 구조(Envoy Gateway, NodePort를 쓰는 이유와 노출 범위)는 아래에서 작성되어 있다.</li>
</ul>
</li>
<li>하나로 합치지 않는 이유는 역할이 다르기 때문이다. API 서버와 사용자 트래픽을 한 로드밸런서에 두면 API 서버가 외부에 노출된다.</li>
</ul>
</li>
<li>ECR, S3와 같은 AWS 서비스로 나가는 경로는 VPC 엔드포인트로 둔다.</li>
<li>노드 사이 통신(오버레이 포트, kubelet, etcd 2379와 2380, API 서버 6443)은 보안 그룹으로 필요한 방향만 연다.</li>
<li>general 노드의 Envoy NodePort는 ALB의 보안 그룹에서 오는 트래픽만 허용한다. NodePort는 모든 노드에서 열리기 때문에, 이 규칙이 없으면 노드 IP로 직접 들어오는 요청이 ALB의 WAF와 admin 403 규칙을 우회한다. 노드가 퍼블릭 IP가 없는 프라이빗 서브넷에 있다는 것과 이 보안 그룹 규칙으로 닫는다.</li>
</ul>
<p>API 서버 접근</p>
<ul>
<li>선택: API 서버는 퍼블릭에 열지 않는다. 운영자는 VPN이나 SSM으로 접근하고, 배포는 클러스터 안의 ArgoCD가 Git을 보고 반영한다.</li>
<li>이유
<ul>
<li>ArgoCD가 안에서 당겨 오는 구조라 CI가 클러스터 API에 접근할 필요가 없다. 그래서 API 서버를 밖에 열 이유가 없다.</li>
</ul>
</li>
<li>다른 선택지: 퍼블릭 NLB에 허용 IP만 열어 둔다.</li>
<li>Trade-off
<ul>
<li>퍼블릭 허용 IP 방식은 접근이 쉽다. 하지만 인증서나 토큰이 유출되면 인터넷에서 바로 공격 대상이 되고, 팀원 IP가 바뀔 때마다 규칙을 고쳐야 한다.</li>
<li>프라이빗은 운영자가 VPN이나 SSM 세션을 먼저 거쳐야 해서 번거롭다.</li>
</ul>
</li>
<li>감수하는 이유: kubectl을 쓰는 사람이 4명 정도라 접근 경로를 하나 더 거치는 불편이 작고, 노출 면적을 없애는 이득이 더 크다고 판단했다.</li>
</ul>
<p>사용자 인증과 Pod 권한</p>
<ul>
<li>선택: 사람은 aws-iam-authenticator로 IAM과 연결하고 팀마다 자기 네임스페이스만 다룰 수 있게 RBAC에 매핑한다. Pod의 AWS 권한은 IRSA로 준다.</li>
<li>이유
<ul>
<li>팀원이 이미 AWS IAM 계정을 쓰고 있어서 계정을 따로 만들지 않고 퇴사나 권한 변경이 IAM 한 곳에서 처리된다.</li>
<li>Pod마다 자기 서비스 계정에 연결된 IAM 역할만 쓰게 해야 한 Application이 침해돼도 다른 Application의 S3, SQS, 시크릿으로 번지지 않는다.</li>
</ul>
</li>
<li>다른 선택지
<ul>
<li>사람 인증: kubeconfig 정적 인증서를 나눠 주는 방식, 또는 OIDC 인증.</li>
<li>Pod 권한: 노드의 인스턴스 프로파일에 권한을 몰아 주는 방식, 또는 AWS 액세스 키를 Secret에 넣는 방식.</li>
</ul>
</li>
<li>Trade-off
<ul>
<li>정적 인증서는 만료까지 폐기가 어렵고 누가 썼는지 추적하기 어렵다.</li>
<li>OIDC는 SSO로 편하지만 인증 서버를 하나 더 운영해야 한다.</li>
<li>인스턴스 프로파일은 설정이 가장 쉽지만 같은 노드의 모든 Pod이 같은 권한을 쓴다.</li>
<li>액세스 키는 장기 키 유출 위험과 교체 부담이 있다.</li>
</ul>
</li>
<li>감수하는 이유: IRSA 구성은 처음 한 번의 작업이고 Terraform으로 선언해 둘 수 있다. 그 대가로 Pod 단위 권한 분리를 얻는다. 사람 인증 OIDC는 도입하지 않고 팀이 커져서 계정 관리가 힘들어지면 다시 본다.</li>
<li>참고자료 : <a href="https://kim-dragon.tistory.com/279">https://kim-dragon.tistory.com/279</a></li>
</ul>
<h4>Stacked etcd</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>etcd와 컨트롤 플레인 노드가 같이 위치해있는 구조로 kubeadm의 기본 구조이다.</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>각 마스터 노드는 kube-apiserver, kube-scheduler, kube-controller-manager의 인스턴스를 실행하고, kube-apiserver는 로드밸런서를 사용하여 worker node에 노출됩니다.</li>
<li>각 master node는 Local etcd member를 생성하고 이 etcd 멤버는 이 노드의 kube-apiserver와만 통신하게 됩니다.</li>
<li>Local kube-cm, scheduler 또한 kube-apiserver와 통신합니다.</li>
<li>HA 구성을 위해선 최소 3개의 클러스터가 구성되어야합니다.
<ul>
<li>왜?</li>
<li>이를 대답하기 위해선 간단한 동작 설명이 필요합니다.</li>
</ul>
</li>
<li>동작 설명
<ul>
<li>etcd를 구성하는 서버는 State를 가지며 이는 Leader, Follower, Candidate 중 하나가 됩니다.</li>
<li>첫 3개의 서버를 이용해서 etcd 클러스터를 최초 구성했을 때, 각 서버는 모두 follwer 상태이며 term이라는 값을 0으로 설정하고 동작을 시작합니다. etcd클러스터는 초기 세팅되었을때 Reader가 없는 상태기 때문에 그 누구도 heartbeat를 보내지 않습니다.</li>
<li>따라서 etcd 서버 중 한대에서 election timeout이 발생하게 되고, timeout이 발생한 서버는 자신의 상태를 Condidate로 변경하고, term 값을 1 증가시킨 다음에 클러스터에 존재하는 다른 서버에게 Request Vote RPC Call을 보냅니다.</li>
<li>RequestVote를 받은 각 서버는 자신이 가진 term 정보와 log를 비교해서 다른 condidate보다 자신의 것이 크다면 거절하는데, 크지 않다면 RequestVote에 대해 OK 응답을 하게된다.</li>
<li>Condidate는 자기 자신을 포함하여 다른 서버로부터 받은 OK 응답의 숫자가 quorum과 같으면 leader가 됩니다. 이렇게 Leader가 된 서버는 클러스터의 다른 서버에서 heartbeat를 보내는데요 이 Append RPC Call에는 leader에 term과 보유한 log index 정보가 들어있습니다.</li>
<li>Leader가 아닌 서버는 Append RPC call을 받았을 때 자신의 term보다 높은 term을 가진 서버의 call인지 확인하고, 자신의 term을 받은 term값으로 업데이트합니다. 이로써 etcd cluster는 leader가 선출되고, 외부로부터 유입되는 write와 read요청을 받게됩니다.</li>
</ul>
</li>
<li>동작 설명을 보고 만약에 2개로 클러스터가 구성되었다고 생각해보겠습니다.
<ul>
<li>그럼 만약 첫 후보자를 리더로 선출할때 Quorum은 어떡하나?</li>
<li>정족수가 맞지 않아 리더로 선출할 수 없게 됩니다.</li>
<li>그럼 리더로 선출됐다고해도….
<ul>
<li>그럼 리더 클러스터가 장애가 걸리면?</li>
<li>누가 정족수를 채워주지….</li>
</ul>
</li>
<li>etcd에서는 Raft 알고리즘 방식을 따르기 때문에 위와 같은 이유들로 etcd를 홀수로 배치하게 됩니다.</li>
</ul>
</li>
</ul>
<h4>장점</h4>
<ul>
<li>소규모 클러스터에 적합하다
<ul>
<li>클러스터가 100대면?
<ul>
<li>Condidate가 너무 많아져서 너도 나도 리더로 선출해달라고 Request RPC Call을 너도나도 보내게 된다. 그렇게 되면 네트워크 부하로 너도 나도 etcd Leader를 결정하지 못함</li>
</ul>
</li>
</ul>
</li>
</ul>
<h4>단점</h4>
<ul>
<li>CP에 etcd까지 포함되어 있기 때문에 마스터노드가 장애가 생기면 CP 전체가 장애가 된다.</li>
<li>동일한 서버 자원 위에 컴포넌트들이 모여있기 때문에 규모가 커지면 커질 수록 자원 간섭이나 네트워크 오버헤드가 생길 수 있다.</li>
</ul>
<h4>External etcd</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>etcd에서 제공하는 분산 데이터 저장소가 컨트롤 플레인 구성 요소를 실행하는 노드에 의해 형성된 클러스터 외부에 있는 구조</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>컨트롤 플레인 노드와 etcd 가 분리되어있는 구조</li>
<li>외부에 etcd를 kube-apiserver를 통해 etcd에 read/write할 수 있다.</li>
<li>kubeadm 클러스터 설정에서 etcd.external.endpoints에 외부 etcd endpoint 목록을 지정하여 사용할 수 있다.</li>
</ul>
<h4>장점</h4>
<ul>
<li>마스터노드와 etcd가 분리되어 있기 때문에 마스터노드의 수와 etcd의 수를 별도로 구성 가능하며, 부하의 영향을 덜 받는다.</li>
</ul>
<h4>단점</h4>
<ul>
<li>마스터 노드 HA 구성 + etcd HA 구성으로 더 많은 수의 노드가 필요하다</li>
<li>이는 곧 비용의 증가를 의미한다.</li>
</ul>
<p><strong>우리 서비스에는 stacked etcd를 선택했다.</strong></p>
<p><strong>우리는 비용을 절감하기 위해 GCP에서 AWS로 CSP 이전을 선택했다. SPOT 문제와 Quorum을 고려하여 비용을 최대한 줄이기 위해 Cluster 3대로 구성하고, Master Node 인스턴스는 t3.medium으로 결정한다.</strong></p>
<p>이 결정을 한 이유는 kubeadm Master Node를 기본적으로 설치했을때, <strong>CPU 0.15, Memory 1GB</strong>가 적용됐다. 이 결과를 통해 보수적인 선택으로 t3.medium으로 CP 스펙을 결정했다.</p>
<p>etcd의 최대 데이터베이스 크기 공간 제한(—quota-backend-bytes)는 기본 2GB이기 때문에 만약 할당된 메모리가 데이터베이스 크기보다 작으면 리눅스 커널은 Page Fault를 발생시키며, 디스크에서 데이터를 다시 읽어와야하므로, etcd의 응답 지연 시간이 치명적으로 증가합니다. 그렇기에 t3.small, t3.micro는 이 최대 데이터베이스 크기 공간 제한에 적합하지 않습니다. 그렇기에 최대 etcd 최대 메모리의 추가 여유분인 1GB로 운영을 진행한다. 하지만 이는 말 그대로 여유분일 뿐이고, 대규모 트래픽 상황엔 적절치 않다.</p>
<p>etcd 공식사이트에서도 2~4cpu, 8GB를 추천하고 있긴하지만, 우리 트래픽에서 적절한 구성용량을 찾기 위해 4GB로 먼저 진행하고, 이를 검증하기 위해 부하테스트를 진행하여 그에대한 결과를 통해 추가 증설을 고려한다.</p>
<p>참고 자료 : <a href="https://news.hada.io/topic?id=9487">https://news.hada.io/topic?id=9487</a></p>
<p>참고 자료 : <a href="https://etcd.io/docs/v3.6/op-guide/hardware/">https://etcd.io/docs/v3.6/op-guide/hardware/</a></p>
<p>참고 자료 : <a href="https://tech.kakao.com/posts/484">https://tech.kakao.com/posts/484</a></p>
<p>참고 자료 : <a href="https://pinggoopark.tistory.com/entry/Kubernetes-%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4%EC%9D%98-etcd-%EA%B0%9C%EB%85%90">https://pinggoopark.tistory.com/entry/Kubernetes-쿠버네티스의-etcd-개념</a></p>
<p>참고 자료 : <a href="https://velog.io/@pinion7/Kubernetes-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%EB%A5%BC-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B3%A0-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-%EA%B5%AC%EC%84%B1%EC%9A%94%EC%86%8C%EB%A5%BC-%ED%8C%8C%EC%95%85%ED%95%B4%EB%B3%B4%EA%B8%B0">https://velog.io/@pinion7/Kubernetes-클러스터를-이해하고-클러스터-구성요소를-파악해보기</a></p>
<h3><strong>3.2. Node / Node Group</strong></h3>
<h4>노드 그룹 구성</h4>
<ul>
<li>쿠버네티스에는 Node라는 객체는 있어도 NodeGroup이라는 객체는 없다.
<ul>
<li>EKS : Managed Node Group이라는 기능이 있어서 AWS가 만들고 업그레이드까지 해 준다.</li>
<li>kubeadm : 그런 기능이 없다. AWS 쪽 구성요소를 조합해서 노드 그룹을 직접 만든다.</li>
</ul>
</li>
<li>노드 그룹을 만들 구성 요소
<ul>
<li>Launch Template : 어떤 AMI, 인스턴스 유형, 보안 그룹, 디스크, 시작 스크립트로 띄울지 적는다</li>
<li>Auto Scaling Group : Launch Template으로 인스턴스를 min~max 사이 개수로 유지하고 죽으면 다시 띄운다.</li>
<li>Kubernetes taint : 노드 안에서 “어떤 그룹의 노드다”를 표시하고 Pod 배치를 제한한다. 테인트가 설정된 노드에는, 대응하는 Toleration을 가진 파드만 배치될 수 있습니다.</li>
</ul>
</li>
<li>구성 : Control Plane과 워커 4종(system, general, chat, ai)으로 나눈다.
<ul>
<li>나누는 이유 : 서로 영향을 주면 안되기 때문이다.</li>
<li>배치와 동기 API : 배치가 CPU를 오래 쓰면 API 응답이 느려진다.</li>
<li>채팅 연결과 일반 API : chat은 WebSocket 연결을 오래 잡고 있다. 그 노드가 내려가면 연결이 한꺼번에 끊기고, 재접속이 몰린다. 일반 API와 한 노드에 두면 영향이 번진다.</li>
<li>모델 메모리와 나머지 Application : moderation 모델이 메모리를 많이 쓴다. 같은 노드에 있으면 OOM이나 eviction이 다른 Application을 건드린다. v2에서 실제로 AI 컨테이너로 인해 메모리 부족이 일어나 장애가 발생한 적이 있다.</li>
<li>system을 따로 두는 이유 : ArgoCD, 오토스케일러, 모니터링은 문제가 생겼을 때 복구에 쓰이는 도구들이다. Application이 노드를 다 써 버려도 이 도구들은 살아 있어야 복구할 수 있다.</li>
</ul>
</li>
<li>다른 선택지
<ul>
<li>노드 그룹 하나에 모든 Application을 섞고 requests와 limits만으로 격리한다.</li>
<li>Application마다 노드 그룹을 따로 둔다.</li>
</ul>
</li>
<li>Trade-off
<ul>
<li>하나로 합치면 노드 활용률이 가장 높고 단순하지만, 메모리를 많이 쓰는 ai나 소켓을 오래 잡는 chat이 다른 Application 노드에 같이 있게 되어 한 노드가 풀리면 영향이 번진다.</li>
<li>Application마다 그룹을 두면 격리는 최고지만 8개 그룹이 각각 최소 2대를 가져야 해서 작은 Application이 노드 하나를 통째로 낭비하고 1번에서 말한 낭비 문제를 그대로 가져온다.</li>
<li>4종 분리는 중간이다. 노드 그룹이 늘어난 만큼 최소 노드 수 합이 늘고, 꼭 갈라야하는 쌍만 갈라서 격리와 활용률을 절충한다.</li>
</ul>
</li>
<li>감수하는 이유: 격리가 꼭 필요한 쌍이 정확히 세 개라서 그 정도만 분리한다. 나머지는 같이 두어 노드 활용률을 챙긴다.</li>
</ul>
<h4>노드 크기와 유형</h4>
<ul>
<li>선택
<ul>
<li>워커는 모두 m 계열(범용)을 쓴다. t 계열은 쓰지 않는다.</li>
<li>general, system, chat은 2vCPU 8GB 노드를 여러 대 쓰고, ai는 4vCPU 16GB 노드를 쓴다. 예를 들면 m7i.large와 m7i.xlarge 크기다.</li>
</ul>
</li>
<li>이유
<ul>
<li>t 계열을 쓰지 않는 이유
<ul>
<li>t 계열은 평소에 CPU를 적게 쓰다가 가끔 몰아서 쓰는 워크로드용이다. 기준보다 오래 쓰면 CPU 크레딧이 떨어져서 성능이 제한된다.</li>
<li>v2가 e2-medium으로 버틴 건 요청이 적었기 때문이다.</li>
<li>워커 노드는 kubelet과 Pod들이 항상 CPU를 쓴다. 그리고 Pod의 CPU requests는 이만큼은 쓸 수 있게 해 준다는 약속인데, 노드 성능이 제한되면 이 약속이 깨진다.</li>
</ul>
</li>
<li>m으로 정한 이유
<ul>
<li>같은 2vCPU에서 고를 수 있는 건 c(4GB), m(8GB), r(16GB)다.</li>
<li>메모리가 모자라면 Pod이 죽는데, v2에서 메모리 부족으로 계속 재시작한 적이 있다. Spring Boot 메모리 값도 서비스를 나누기 전 backend 값을 가져온 거라 틀릴 수 있다. 그래서 메모리가 남는 쪽인 m으로 했다. 틀려도 비용만 더 드는 쪽이다.</li>
</ul>
</li>
<li>2vCPU로 정한 이유
<ul>
<li>AZ 3개에 하나씩 놓으려면 최소 3대가 필요하다. 노드를 크게 하면 한 대가 죽을 때 잃는 Pod이 많아진다.</li>
</ul>
</li>
<li>ai 노드
<ul>
<li>v2에서 4GB VM에 AI 컨테이너가 2~4.7GB를 쓰다가 메모리가 모자랐고, 모더레이션 프로세스 하나가 2.1GB까지 올라 OOM이 났다. 그래서 ai 노드는 메모리를 넉넉하게 둔다.</li>
<li>4vCPU는 CPU requests 때문이다. ai-api 2개와 ai-worker 1개의 합이 3인데, 노드 2대에 나누면 한 노드에 ai-api 하나와 ai-worker가 같이 앉고 그때 1.75다. 2vCPU 노드는 kubelet이나 Calico가 쓰는 걸 빼면 1.5 정도라 안 들어간다.</li>
<li>16GB로 정한 이유는 계산 때문이다. 한 노드에 올라가는 메모리 requests가 많아야 6.5Gi 정도(ai-api 3.5 + ai-worker 3)라서 32GB까지는 필요하지 않다고 봤다. 모델 크기와 임베딩 서버 위치가 아직 정해지지 않아서 이 값은 바뀔 수 있고, 모자라면 r 계열로 올린다.</li>
</ul>
</li>
</ul>
</li>
<li>다른 선택지
<ul>
<li>t 계열 : 더 싸다(AWS 문서 기준 m보다 최대 15% 정도). 하지만 위 이유로 상시 노드에는 안 쓴다.</li>
<li>c 계열 2vCPU 4GB : requests 비율에는 맞지만 메모리 여유가 없다.</li>
<li>general까지 4vCPU 16GB 같은 큰 노드를 적게 쓴다 : 노드 하나가 죽을 때 영향이 크다.</li>
<li>ai를 r 계열 4vCPU 32GB로 한다 : 메모리 여유는 크지만 계산상 필요하지 않고 노드 비용이 더 든다.</li>
<li>Graviton(arm) : 싸고 성능이 좋을 수 있지만 이미지를 전부 arm64로 만들어야 한다. AI 이미지가 arm64에서 도는지 확인하지 않았고 개발과 CI도 x86이다.</li>
</ul>
</li>
<li>Trade-off
<ul>
<li>작은 노드는 kubelet, 로그 에이전트처럼 노드마다 깔리는 것들이 차지하는 비중이 커서 실제로 쓸 수 있는 양이 줄어든다.</li>
<li>m은 메모리가 남을 수 있다. ai는 16GB로 시작했는데, 모델과 임베딩 서버가 확정되면 모자랄 수 있다. 그때는 r 계열로 올리고 서울 리전 가격도 같이 본다.</li>
</ul>
</li>
<li>감수하는 이유
<ul>
<li>Application 하나가 Pod 2~3개로 시작하는 규모에서는 노드가 죽었을 때 영향이 작은 쪽이 낫다.</li>
<li>메모리 부족은 v2에서 장애로 겪었고, 메모리가 남는 건 비용만 든다.</li>
<li>유형은 ASG의 시작 템플릿 값이라 나중에 바꾸기 쉽다. instance refresh로 노드를 하나씩 교체하면 된다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html">https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html</a></li>
<li>참고자료 : <a href="https://learnkube.com/kubernetes-node-size">https://learnkube.com/kubernetes-node-size</a></li>
</ul>
<h4>노드 이미지와 가입</h4>
<ul>
<li>AMI는 EC2 인스턴스를 띄울 때 쓰는 디스크 이미지다. Packer는 이 AMI를 코드로 만드는 도구다.</li>
<li>선택지는 두 가지였다.
<ul>
<li>기본 AMI로 띄우고 부팅할 때 설치한다. 이미지를 만들 필요가 없는 대신, 노드가 뜰 때마다 설치를 하니 느리다. v2 VM이 이렇게 했고 새로 뜨는 데 6분 넘게 걸렸다. 설치가 중간에 실패하면 반쯤 설치된 노드가 남기도 한다.</li>
<li>필요한 것을 이미지에 미리 넣는다. 부팅은 빠르고 모든 노드가 같은 이미지에서 나와서 서로 다르지 않다. 대신 이미지를 만드는 파이프라인을 우리가 유지해야 한다.</li>
</ul>
</li>
<li>AMI에 넣는 것은 OS, containerd, kubelet, kubeadm, 보안 패치, 노드 에이전트다. kubeReserved 같은 kubelet 설정도 여기에 넣는다.</li>
<li>이 파이프라인은 노드 업그레이드와 보안 패치에도 그대로 쓰인다. 노드를 고치지 않고 새 AMI로 바꿔 끼운다는 방식(immutable)의 기반이다.</li>
<li>kubeadm join에 필요한 것
<ul>
<li>API 서버 주소: Control Plane 앞의 내부 NLB 주소.</li>
<li>토큰: join 인증용 임시 토큰. kubeadm 기본 수명은 24시간이다. 새 노드가 며칠 뒤 뜰 수도 있으니 토큰을 주기적으로 새로 발급하는 작업이 필요하다. 토큰이 만료돼 있으면 새 노드는 가입하지 못하고, 증설이 조용히 실패한다.</li>
<li>CA 해시: join하는 노드가 진짜 우리 API 서버와 이야기하는지 확인하는 값.</li>
<li>이 값들을 SSM Parameter Store에 두고 노드가 부팅할 때 읽는다. AMI에 박아 두면 토큰이 곧 만료되기 때문이다.</li>
</ul>
</li>
</ul>
<h4>확장과 교체</h4>
<p>k8s에서 대규모 트래픽이 들어올때 Pod는 늘어야하는데 노드가 제 시간이 붙지 않으면 Pod마다 받아야 할 트래픽이 많아진다. 이 말은 트래픽을 온전히 받지 못한다라는 증거다</p>
<p>Pod는 그럼 HPA로 증가 시키면 되는거 아닌가라고 생각할 수 있지만 현실은 그리 녹록치 않다. Pod는 새롭게 증가된다. 하지만 파드도 하나의 컨테이너인데 컨테이너는 각 할당받은 리소스를 사용한다. 리소스 할당량이 부족하다면 어떡할 것인가? 새로운 Pod가 뜨려고 할때 할당량이 부족하면 Pod는 스케줄러에 의해 Pending 상태가 된다. 아니면 k8s에서 QoS Classes를 통해 Pod가 제거될 수 있다.</p>
<p>그렇기에 파드가 늘어날 수 있도록 노드가 붙어줘야한다. 하지만 이를 수동으로 노드를 직접 늘리게 되면 문제가 생기게 된다.</p>
<ul>
<li>갑자기 트래픽이 증가했을때 대처
<ul>
<li>우리는 트래픽이 늘어나는지 안늘어나는지 24시간 확인할 수 없다.</li>
<li>4교대로 트래픽만 쳐다볼 것인가?</li>
<li>그리고 트래픽이 갑자기 늘어나 수동으로 대처한다면 노드를 붙이는 시간동안 가용량보다 더 많은 요청을 받게되는 기존 노드들은 어떡하는가?</li>
</ul>
</li>
<li>노드가 갑자기 장애가 생겼을시
<ul>
<li>노드가 한대가 이유도 모르게 죽었다.</li>
<li>우리는 이것을 어떻게 대처해야하는가?</li>
</ul>
</li>
<li>이런 상황이기에 우리는 언제든지 수동으로 대처하지 않고 자동화를 하기 위해 힘쓴다.</li>
<li>그렇다면 자동화할 수 있는 도구는 있는가?
<ul>
<li>존재한다</li>
</ul>
</li>
<li>그렇기에 우리는 이러한 문제들을 해결하기 위해 다음과 같은 도구들을 고려한다.</li>
</ul>
<h4>Cluster AutoScaler</h4>
<p>CA의 동작 방식</p>
<pre><code class="language-yaml">CA가 리소스 부족으로 Pending 상태인 Pod 발견
-&gt;
오토 스케일링 그룹(ASG)은 적정 인스턴스 수를 계산하여 증가하도록 전달
-&gt;
오토 스케일링 그룹(ASG)는 신규 노드(인스턴스)를 생성한다.
-&gt;
kube-scheduler를 통해서 신규 노드로 Pending 상태의 파드들이 스케줄링 된다.
</code></pre>
<h4>Cluster AutoScaler 단점</h4>
<ul>
<li>느린 확장속도가 문제점이 될 수 있다.
<ul>
<li>Cluster AutoScaler는 ASG를 통해 노드를 생성해야하는데 파드가 Pending일때 노드를 생성하게 하면 트래픽은 꾸준히 들어오고… 노드가 생성되야하는데… 노드는 아직.. 그러면 트래픽은 누가 받나?</li>
<li>하지만 이 부분은 오버 프로비저닝 하면 가능하다.</li>
<li>“노드 가용량이 50%일때 노드 추가해줘라고 설정” = 해결이 가능하다</li>
<li>= 돈 더 내시면 됩니다</li>
</ul>
</li>
<li>비 효율적인 리소스 사용
<ul>
<li>약간의 리소스 부족으로 스케일 아웃이 발생할 때, 동일한 스펙의 노드가 생성되어 자원 낭비가 발생할 수 있습니다.</li>
<li>t3.large로 ASG 설정</li>
<li>난 cpu 100m, 200mi만 필요한데</li>
<li>t3.large 만들게요 ~</li>
<li>나머지 자원들은 그냥 사용 안해버림</li>
</ul>
</li>
</ul>
<h4>Karpenter</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>ASG 없이 직접 EC2 API를 호출하여 노드를 생성하고 관리하는 기능</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>AWS로 구축된 유연한 오픈소스의 고성능 Kubernetes 클러스터 오토스케일러로, 애플리케이션 로드에 변화에 대응하여 적절한 크기의 컴퓨팅 리소스를 신속하게 실행함으로써 애플리케이션 가용성과 클러스터 효율성을 개선할 수 있습니다. 또한 Karpenter는 애플리케이션의 요구 사항을 충족하는 컴퓨팅 리소스를 적시에 제공하며, 클러스터의 컴퓨팅 리소스 공간을 자동으로 최적화하여 비용을 절감하고 성능을 개선하게 됩니다.</li>
</ul>
<h4>동작 방식</h4>
<pre><code class="language-yaml">Karpenter가 리소스 부족으로 Pending 상태인 Pod 발견
-&gt; 
새로운 Node 추가를 결정하고 배포
-&gt;
추가된 Node가 Ready 상태가 되면 Karpenter는 kube-scheduler를 대신해서 pod의 Node binding 요청 수행
</code></pre>
<h4>Provisioner</h4>
<p>ASG를 사용하면 실제 EC2 인스턴스를 다양한 워크로드에 맞게 비용 효율적인 인스턴스를 구성할 수가 없게 된다. 하지만 Karpenter는 컴퓨팅 리소스를 프로비저닝하는데 필요한 설정 외에 추가 사용자 지정 없이 인스턴스 유형, 영역, 아키텍처, 운영체제, 인스턴스 구매유형등의 노드 속성을 자동으로 검색합니다.</p>
<ul>
<li>예시</li>
</ul>
<pre><code class="language-yaml">apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
name: default
spec:
#프로비저닝된 노드의 파라미터를 제한하는 요구 사항 
#연산자 { In, NotIn }은 값을 포함하거나 제외할 수 있도록 하기 위해 지원됨
  requirements:
    - key: node.k8s.aws/instance-type #If not included, all instance types are considered
      operator: In
      values: [&quot;m5.large&quot;, &quot;m5.2xlarge&quot;]
    - key: &quot;topology.kubernetes.io/zone&quot; #If not included, all zones are considered
      operator: In
      values: [&quot;us-east-1a&quot;, &quot;us-east-1b&quot;]
    - key: &quot;kubernetes.io/arch&quot; #If not included, all architectures are considered
      values: [&quot;arm64&quot;, &quot;amd64&quot;]
    - key: &quot; karpenter.sh/capacity-type&quot; #If not included, the webhook for the AWS cloud provider will default to on-demand
      operator: In
      values: [&quot;spot&quot;, &quot;on-demand&quot;]
  provider:
    instanceProfile: KarpenterNodeInstanceProfile-eks-karpenter-demo
  ttlSecondsAfterEmpty: 30  
</code></pre>
<h4>Karpenter 단점</h4>
<ul>
<li>매우 유연하다는 것은 다양한 설정 옵션이 필요하다는 것
<ul>
<li>이 옵션을 최적화하고 서비스에 완벽하게 적용하기 위해선 학습이 많이 필요할 수 있습니다.</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://cloud.google.com/blog/ko/topics/inside-google-cloud/whats-new-google-cloud">https://cloud.google.com/blog/ko/topics/inside-google-cloud/whats-new-google-cloud</a></p>
<h4>Karpenter 초기에는 어땠나?</h4>
<p>도입 초기에는 비용 절감을 위해 Spot 인스턴스를 함께 사용하면서, 중단 대응을 설정하고 검증해야 하는 부담이 있었다. EC2의 Spot 중단 알림을 EventBridge와 SQS를 통해 Karpenter에 전달하도록 구성해야 했으며, 연동이 제대로 동작하지 않으면 사전 대응 없이 노드가 중단될 수 있었다. 채팅 서비스에서는 해당 노드의 Pod가 종료되면 사용자의 WebSocket 연결도 끊기므로, 대체 노드를 생성하는 것만으로 기존 연결이 끊기는 것을 해결하기 위한 다른 방법을 찾았어야 했다.</p>
<p>비용 최적화를 위한 자동 노드 통합(Consolidation)도 신중하게 적용해야 했다. 장애가 없는 노드라도 워크로드를 다른 노드에 수용해 비용을 줄일 수 있다면, 실행 중인 Pod가 종료되고 다른 노드에서 다시 생성될 수 있기 때문이다. 이러한 재배치 역시 WebSocket 연결에 영향을 줄 수 있어 자동 통합을 보수적으로 적용했고, 그 결과 사용률이 낮은 일부 노드는 서비스 영향을 확인하며 수동으로 정리해야 했다.</p>
<p>참고 자료 : <a href="https://nyyang.tistory.com/168">https://nyyang.tistory.com/168</a></p>
<h4>그렇다면 지금은 해결 됐나?</h4>
<p>Spot 인스턴스를 함께 사용하면서 사전 대응없이 노드가 중단될 수 있다는건 여전히 존재하지만</p>
<p>현재 Karpenter는 중단 알림을 받으면 대체 노드를 생성하고, 기존 노드를 drain하여 Pod가 정상 종료할 기회를 제공한다. 애플리케이션의 graceful shutdown과 함께 사용하면 진행 중인 처리와 WebSocket 연결을 정리하며 사용자 영향을 줄일 수 있다. 다만 Spot 회수까지 주어진 시간에는 제한이 있고, 기존 연결이 새 Pod로 이전되는 것은 아니므로 클라이언트 재연결과 필요한 상태 복원은 별도로 처리해야 한다.</p>
<p>참고 자료 : <a href="https://karpenter.sh/docs/concepts/disruption/#interruption">https://karpenter.sh/docs/concepts/disruption/#interruption</a></p>
<p>참고 자료 : <a href="https://hackjsp.tistory.com/79">https://hackjsp.tistory.com/79</a></p>
<p>참고 자료 : <a href="https://aws.github.io/aws-eks-best-practices/ko/karpenter/">https://aws.github.io/aws-eks-best-practices/ko/karpenter/</a></p>
<p>참고 자료 : <a href="https://pswq.tistory.com/726">https://pswq.tistory.com/726</a></p>
<h4>선택</h4>
<ul>
<li>Cluster Autoscaler가 ASG 태그를 보고 노드를 늘리고 줄인다.</li>
</ul>
<p>이유: Karpenter는 Pod을 옮겨도 괜찮은 workload가 많고 requests가 다양할수록 이득이 큰 도구다. 우리 노드 그룹을 하나씩 대 본 결과는 이렇다.</p>
<ul>
<li>chat 그룹
<ul>
<li>consolidation은 가동 중인 노드의 Pod을 옮긴다. chat은 WebSocket 연결을 오래 잡고 있어서 Pod가 옮겨지면 연결이 모두 끊기고 재접속이 몰린다.</li>
<li>막으려면 <a href="http://karpenter.sh/do-not-disrupt%EB%A5%BC">karpenter.sh/do-not-disrupt를</a> 달거나 disruption budget을 걸어야 한다. 그러면 이 그룹에서는 Karpenter의 핵심 이점인 consolidation을 쓰지 못한다. 수명이 지나 만료되는 노드(expireAfter)는 이 설정으로도 막히지 않아서 어차피 연결이 끊긴다. ASG 방식에서도 노드를 교체할 때는 연결이 끊기지만, 교체 시점을 우리가 정한다는 점이 다르다.</li>
</ul>
</li>
<li>general 그룹
<ul>
<li>ALB 대상 그룹이 이 그룹의 ASG에 붙어 있다. ASG가 노드가 늘고 줄 때 대상을 자동으로 등록하고 해제한다.</li>
<li>Karpenter 노드는 ASG 소속이 아니라 이 자동 등록이 되지 않는다. 대신 AWS Load Balancer Controller의 TargetGroupBinding 같은 별도 방법이 필요하다.</li>
</ul>
</li>
<li>system 그룹
<ul>
<li>Karpenter 컨트롤러 자체가 이 그룹에서 돈다. 컨트롤러를 Karpenter가 만든 노드 위에 두면 그 노드가 정리될 때 컨트롤러가 같이 내려가서 노드를 다시 만들 수 없게 되므로, Karpenter 밖의 노드에 두는 것이 일반적이다.</li>
</ul>
</li>
<li>ai 그룹
<ul>
<li>이 그룹이 Karpenter의 이점이 있는 유일한 곳이다. 특정 AZ에서 인스턴스 용량이 부족할 수 있는데, Karpenter는 후보 유형을 넓게 두면 이를 피한다.</li>
<li>하지만 moderation 모델을 올려야 Ready가 되어서, consolidation으로 Pod이 옮겨질 때마다 모델 로딩 시간 동안 처리 능력이 줄어든다.</li>
</ul>
</li>
<li>그룹 전체
<ul>
<li>노드 그룹이 용도별로 고정돼 있고 requests도 정해진 값 몇 가지라서, 상황에 맞춰 노드 크기를 고르는 이점이 작다. 유형을 의도해서 고르기 때문에 여러 유형을 자유롭게 섞는 이점도 작다.</li>
<li>워커가 최소 9대에서 시작하는 규모라서 consolidation으로 줄이는 노드 수도 적을 것으로 보인다.</li>
</ul>
</li>
<li>증설 속도
<ul>
<li>두 방식 모두 시간의 대부분은 EC2 시작, 부팅, join, 이미지 받기다. Karpenter가 줄이는 것은 Pending 감지와 ASG를 거치는 단계다.</li>
</ul>
</li>
<li>Trade-off
<ul>
<li>증설이 느리다. 급증이 오면 새 Pod가 Pending인 채 몇 분을 기다릴 수 있다.</li>
<li>비용 최적화가 약하다. 노드 유형이 그룹마다 고정이고, 줄일 때 정리(consolidation)가 없어서 Pod이 흩어져 있으면 노드가 남는다.</li>
<li>스팟을 쓰기 어렵다. ASG의 혼합 인스턴스 정책으로 가능하지만 Karpenter만큼 유연하지 않다.</li>
</ul>
</li>
<li>감수하는 이유
<ul>
<li>지금 규모에서는 노드 비용 최적화의 이득이 작다. 노드 수가 수십 대가 되기 전에는 아끼는 금액이 도입하고 운영하는 비용보다 작다고 본다.</li>
<li>이점이 있는 곳이 ai 그룹 하나 뿐이다.</li>
<li>예약 스케일링을 Cluster Autoscaler와 같이 쓸 수 있다. 예측 가능한 시간대는 미리 올려 두고, 예측 못 한 급증만 Cluster Autoscaler에 맡길 수 있다.</li>
</ul>
</li>
<li>다시 Karpenter를 고려해 볼 조건
<ul>
<li>부하테스트에서 증설 지연이 SLO를 해친다는 것이 확인될 때</li>
<li>노드 비용 비중이 커져서 consolidation이나 스팟이 필요해질 때</li>
<li>노드 그룹이 늘어나 운영 피로도가 커질 때</li>
</ul>
</li>
<li>참고자료: <a href="https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/">https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/</a></li>
<li>참고자료: <a href="https://aws.amazon.com/ko/blogs/korea/introducing-karpenter-an-open-source-high-performance-kubernetes-cluster-autoscaler/">https://aws.amazon.com/ko/blogs/korea/introducing-karpenter-an-open-source-high-performance-kubernetes-cluster-autoscaler/</a></li>
<li>참고자료 : <a href="https://devblog.kakaostyle.com/ko/2022-10-13-1-karpenter-on-eks/">https://devblog.kakaostyle.com/ko/2022-10-13-1-karpenter-on-eks/</a></li>
<li>참고자료 : <a href="https://pswq.tistory.com/677">https://pswq.tistory.com/677</a></li>
<li>참고자료 : <a href="https://jennifersoft.com/ko/blog/kubernetes/2023-10-18-kubernetes-8/">https://jennifersoft.com/ko/blog/kubernetes/2023-10-18-kubernetes-8/</a></li>
<li>참고자료 : <a href="https://josteady.tistory.com/1001">https://josteady.tistory.com/1001</a></li>
</ul>
<h3>3.3. Namespace</h3>
<p>NameSpace는 클러스터 리소스를 구분하고 격리하기 위해 사용하고, 현재 우리 서비스에서는 개발 환경, 스테이징 환경, 운영 환경으로 분리하였습니다.</p>
<p>이를 하나의 클러스터에서 환경별 네임스페이스 단위로 분리하게 되면 아래와 같은 문제가 발생할 수 있습니다.</p>
<ul>
<li>Master Node Network
<ul>
<li>스테이징 환경을 구성한 이유는 새로운 버전을 배포할때 장애가 발생함을 방지하기 위해 만들었다. 하지만 이는 ResourceQuota를 통해 네임스페이스 자원을 통제할 수 있지만, MasterNode의 Control Plane의 네트워크는 나눌 수 없다. 부하테스트 트래픽이 많으면 많아질수록 이를 관리하는 Control Plane은 더 많은 네트워크 통신을 해야하고, 이는 운영환경에 영향을 끼칠 수 있다.</li>
</ul>
</li>
</ul>
<p>그렇기에 팀별, 서비스별 분리를 선택해야한다. 팀별과 서비스별 장단점을 파악해보자</p>
<ul>
<li>
<p>Team Namespace</p>
<ul>
<li>장점
<ul>
<li>타 팀에 의해 리소스가 변경되는 것을 RBAC를 통해 방지할 수 있다.</li>
<li>ResourceQuota를 통해 팀별 자원 경합을 방지할 수 있다.</li>
</ul>
</li>
<li>단점
<ul>
<li>팀 내부 서비스간에 자원 경합 가능성이 있다.</li>
<li>네트워크 정책 적용을 특별히 해줘야한다.
<ul>
<li>어느 A서비스는 B서비스로만 통신하면 된다면 굳이 C서비스, D서비스에 접근할 필요는 없다. 네트워크 정책을 설정하지 않으면 파드를 통한 보안 문제가 생길 수 있다.</li>
<li>Lateral Movement
<ul>
<li>측면 이동이라는 뜻으로 공격자가 최초 침투로 인해 내부 시스템들을 돌아다니며, DB나 Secret에 접근할 수 있다.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Service Namespace</p>
<ul>
<li>장점
<ul>
<li>서비스별로 독립된 RBAC를 적용하여, 특정 서비스 담당자만 해당 네임스페이스에 접근하게 할 수 있다.</li>
<li>세밀한 네트워크 통신 제어
<ul>
<li>예를 들면 A 서비스가 B 서비스에만 접근할 수 있도록 NetworkPolicy를 통해</li>
<li>Lateral Movement 보안 취약점을 해결할 수 있다.</li>
</ul>
</li>
</ul>
</li>
<li>단점
<ul>
<li>서비스가 늘어나면 늘어날 수록 관리해야할 네임 스페이스가 늘어남과 동시에 자원관리가 어려워진다.</li>
<li>로깅이나 모니터링, 공통 시크릿을 네임스페이스마다 반복해서 주입해주어야 한다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p>우리는 서비스별 접근 권한과 자원 사용 범위를 명확히 관리하기 위해 네임스페이스를 분리하기로 했다. 현재 서비스에 금융권 수준의 보안이 요구되지는 않더라도, 인지한 보안 위험을 초기 설계부터 줄일 필요가 있다고 판단했다. 서비스별로 권한, 통신, 자원 정책을 적용할 기반을 마련하고, 이에 따른 관리 복잡도의 증가를 감수하기로 한 것이다.</p>
<p>참고 자료 : <a href="https://boansecurity.tistory.com/178">https://boansecurity.tistory.com/178</a></p>
<p>참고 자료 : <a href="https://nomajorkorean.tistory.com/entry/k8s-naemspace-%E3%85%A1-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0">https://nomajorkorean.tistory.com/entry/k8s-naemspace-ㅡ-이해하기</a></p>
<p>참고 자료 : <a href="https://brownbears.tistory.com/650">https://brownbears.tistory.com/650</a></p>
<h3>3.4. Deployment</h3>
<p><strong>상시 요청을 처리하는 애플리케이션은 Deployment로, Redis같은 인메모리 저장소같은 경우에는 StatefulSet, 실행 후 종료되는 정기 작업은 CronJob으로 관리한다.</strong></p>
<p>뮤로는 애플리케이션마다 배포 주기와 필요한 처리 용량이 다르다. 인증과 자물쇠가 실제로 별도 프로그램으로 실행될때, 자물쇠 API를 배포하거나 확장할 때 인증까지 함께 교체할 이유가 없다.</p>
<p><strong>Redis는 StatefulSet으로 관리한다.</strong></p>
<p>일반 API는 교체된 Pod가 같은 역할을 수행하면 되지만, Redis는 구성에 따라 각 인스턴스의 식별자와 저장 데이터의 연결을 유지해야 한다. 따라서 Pod가 교체돼도 동일한 식별자와 저장소를 이어서 사용하도록 StatefulSet을 선택한다.</p>
<p><strong>정기 배치 작업은 CronJob과 Job으로 관리한다.</strong></p>
<p>현재 확인된 작업은 다음과 같다.</p>

작업 | 실행 방식
-- | --
개인화 월별 리포트 | 월별 CronJob
매일 사용자 대표 장르, 질문 생성 | 일별 CronJob
5분마다 Backend MySQL의 특정 컬럼 전체 조회 | 5분 주기 CronJob으로 실행할 수 있도록 작업 분리


<p>ArgoCD 동작 방식</p>
<pre><code>1. 개발자가 애플리케이션 코드를 변경

2. CI가 테스트 및 이미지 빌드

3. 컨테이너 이미지를 Registry에 Push

4. Git의 배포 설정에서 이미지 태그 변경

5. Argo CD가 Git 변경을 감지

6. Git과 Kubernetes 상태 비교

7. Kubernetes 리소스 동기화

8. 배포 상태 확인
</code></pre>
<p>컴포넌트</p>
<ul>
<li><code>argocd-application-controller</code>
<ul>
<li>애플리케이션의 상태를 주기적으로 확인하고, Git에 정의된 상태와 클러스터 상태가 다르면 자동으로 동기화한다.</li>
</ul>
</li>
<li><code>argocd-applicationset-controller</code>
<ul>
<li>ArgoCD의 ApplicationSet CRD를 관리하는 컨트롤러로, Helm values, Git 디렉터리 구조, Cluster 목록 등 다양한 source를 기반으로 여러 ArgoCD Application 리소스를 동적으로 생성한다.</li>
</ul>
</li>
<li><code>argocd-dex-server</code>
<ul>
<li>ArgoCD의 SSO를 지원하는 인증 서버 역할로, 다양한 외부 ID Provider와 연동하여 인증을 처리한다.</li>
</ul>
</li>
<li><code>argocd-notifications-controller</code>
<ul>
<li>ArgoCD 애플리케이션 상태 변경시 Slack, Webhook, Email등의 방식으로 알림을 보낸다.</li>
</ul>
</li>
<li><code>argocd-redis</code>
<ul>
<li>빠른 성능을 위해 application 상태나 diff 정보를 Redis에 캐싱하는 내부 캐시 및 상태 저장소 역할을 한다.</li>
</ul>
</li>
<li><code>argocd-repo-server</code>
<ul>
<li>Git Repository를 다운받고, Helm, Kustomize 등을 사용해 매니페스트를 렌더링 한다.</li>
</ul>
</li>
<li><code>argocd-server</code>
<ul>
<li>사용자와 ArgoCD간의 인터페이스 역할을 하는 핵심 컴포넌트로 웹 UI, CLI 명령, API 요청을 처리한다.</li>
</ul>
</li>
</ul>
<p>장점</p>
<ul>
<li>직관적인 UI/UX
<ul>
<li>배포된 애플리케이션의 상태, 동기화 이력, 헬스 체크 등을 시각적으로 쉽게 파악할 수 있는 UI 제공</li>
</ul>
</li>
<li>다양한 배포 전략 지원
<ul>
<li>자동/수동 동기화, 사전/사후(Pre/Post) 동기화 훅, 롤백 등 유연한 배포 전략 제공</li>
</ul>
</li>
<li>클러스터 관리
<ul>
<li>단일 ArgoCD 인스턴스로 여러 Kubernetes 클러스터에 애플리케이션 배포 관리 가능</li>
</ul>
</li>
<li>RBAC
<ul>
<li>세분화된 접근 제어를 통해 누가 어떤 리소스에 접근하고 어떤 작업을 수행할 수 있는지 정의</li>
</ul>
</li>
<li>리소스 헬스 체크
<ul>
<li>배포된 k8s 리소스의 헬스 상태를 자동으로 감지하고, 시각화하여 문제 발생 시 빠른 대응을 돕습니다</li>
</ul>
</li>
</ul>
<p>단점</p>
<ul>
<li>Kubernetes 외부 자원 관리 제한
<ul>
<li>ArgoCD는 Kubernetes 내부의 리소스 관리에 특화되어 있습니다. S3 버킷, RDS 인스턴스 등 Kubernetes 외부의 클라우드 인프라 자원을 직접 관리하는 데는 제한적</li>
</ul>
</li>
<li>배포 전 사전 검증
<ul>
<li>배포 전에 Helm diff와 같이 대규모 변경이나 위험한 변경사항을 미리 시뮬레이션하거나 확인하기가 번거롭다</li>
</ul>
</li>
</ul>
<h4>Flux</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>kubernetes를 위한 GitOps 도구로, Git 저장소에 저장된 구성 파일을 기반으로 클러스터를 자동으로 동기화</p>
<p>&lt;/aside&gt;</p>
<ul>
<li>GitOps ToolKit이라 불리는 모듈화된 컨트롤러들을 통해 관찰</li>
<li>Kustomize, Helm, image automation 컨트롤러로 실제 클러스터에 리소스를 적용 및 갱신</li>
<li>기능별 컨트롤러(소스 가져오기, Helm 적용, Kustomize 적용, 알림)로 나뉘어 있고, 설정이 모두 Kubernetes 리소스다. 이미지 태그를 Git에 자동으로 써 주는 기능도 있다.</li>
</ul>
<p>Component</p>
<ul>
<li>Source Controller
<ul>
<li>GitRepository, HelmRepository, Bucket 등 외부 소스 변화를 감지</li>
</ul>
</li>
<li>Kustomize Controller
<ul>
<li>Kustomization CR을 통해 Kustomize 오버레이를 빌드 및 적용</li>
</ul>
</li>
<li>Helm Controller
<ul>
<li>HelmRelease CR로 Helm 차트를 관리하고, 의존성 차트도 함께 동기화</li>
</ul>
</li>
<li>Notification Controller
<ul>
<li>Slack, Email 등으로 배포 이벤트를 알림</li>
</ul>
</li>
<li>Image Automation Controller
<ul>
<li>OCI 레지스트리의 최신 이미지 태그를 검사하고, Git 매니페스트의 이미지 태그를 자동으로 업데이트</li>
</ul>
</li>
<li>Image Reflector Controller
<ul>
<li>레지스트리 메타데이터를 kubernetes CR에 반영하여 다른 컨트롤러가 사용할 수 있도록 하며, ImageRepository에 지정한 이미지 저장소를 주기적으로 조회하고 ImagePolicy에 정의한 버전 선택 규칙에 따라 사용할 이미지 태그나 digest를 결정한다.</li>
</ul>
</li>
</ul>
<p>장점</p>
<ul>
<li>경량 아키텍처
<ul>
<li>필요한 컨트롤러만 선택적인 설치가 가능하다. 예를 들면
<ul>
<li>Helm 안쓰면 Helm Controller 설치안해도된다.</li>
<li>권한을 팀별 Service Account로 나눠 쓰는 방식이 Kubernetes의 RBAC와 그대로 맞는다.</li>
</ul>
</li>
</ul>
</li>
<li>네이티브 이미지 자동 업데이트
<ul>
<li>CI에서 새 이미지를 빌드하면, Flux가 자동으로 감지하여 Git Repository의 매니페스트를 업데이트합니다. 이 기능은 “CI가 이미지를 빌드하면, Flux가 Git에 Commit하고 다시 Flux가 그 커밋을 감지해서 배포” 하는 완전 자동화 루프</li>
</ul>
</li>
</ul>
<p>단점</p>
<ul>
<li>직관적인 UI 부족
<ul>
<li>ArgoCD와 다르게 기본 웹 UI를 제공하지 않아 CLI 기반으로 상태를 확인해야한다.</li>
<li>화면은 별도 도구를 붙여야 하고, 문제가 생기면 어느 리소스가 어긋났는지 CLI로 찾아야 한다.</li>
</ul>
</li>
<li>디버깅 복잡도
<ul>
<li>여러 컨트롤러가 독립적으로 동작하므로, 문제 발생 시 어떤 컨트롤러에서 이슈가 발생했는지 파악해야합니다.</li>
</ul>
</li>
</ul>
<p>선택</p>
<ul>
<li>
<p>ArgoCD로 당겨 오는 방식을 쓴다.</p>
</li>
<li>
<p>이유</p>
<ul>
<li>가장 중요하게 생각한 부분은 디버깅 편의성과 직관적인 UI였다.</li>
<li>Flux가 리소스 사용량이 적기 때문에 확실한 이점이 있으나, 독립적인 컨트롤러로 인한 디버깅과 CLI를 주로 사용하기 때문에 장애 대응시 불편함이 생길 수 있다. 하지만 ArgoCD는 직관적인 UI를 제공하여 장애 대응시 가시성을 제공하기 때문에 장애대응이 더 편할 수 있다고 생각했다.</li>
<li>서비스가 확장하면서 운영 복잡도가 크게 증가하면서, 얼마나 빠르게 장애를 대응하고 정상적으로 복구할 수 있는지를 중요하게 생각하게 되었고, 이는 기술적인 선택에서도 적용되었다.</li>
<li>3번에서 API 서버를 퍼블릭에 열지 않기로 했다. pull 방식은 클러스터 안의 컨트롤러가 GitHub를 보므로 들어오는 경로가 필요없다. CI가 가진 권한은 ECR에 이미지를 올리는 것과 배포 저장소에 쓰는 것뿐이고, 클러스터에 대한 권한은 없다.</li>
<li>Git과 실제 클러스터에 대한 어긋남을 감지하는 것이 핵심이다. ArgoCD는 계속 비교하므로 이런 어긋남이 바로 보이고, selfHeal을 켜면 Git 상태로 되돌린다.</li>
<li>Flux도 같은 pull 방식이지만, ArgoCD를 고르는 이유는 팀별 AppProject, 상태를 보는 화면, sync window를 기본으로 쓸 수 있기 때문이다.</li>
</ul>
</li>
<li>
<p>Trade-off</p>
<ul>
<li>Git에 병합한 뒤 클러스터에 반영되기까지 ArgoCD의 확인 주기만큼 지연이 있다(기본 3분). webhook으로 줄일 수 있지만 GitHub가 ArgoCD에 닿아야 해서 클러스터를 밖에 여는 쪽으로 가야해서 쓰지 않는다. 급할 때는 수동 refresh를 한다.</li>
<li>ArgoCD가 죽으면 새 배포가 멈춘다. 이미 떠 있는 Pod에는 영향이 없다.</li>
<li>배포 결과가 Actions 화면에 나오지 않는다. 배포가 끝났는지는 ArgoCD화면과 알림으로 봐야 한다. 배포 직후 스모크 테스트도 Actions가 아니라 ArgoCD 쪽이나 별도 워크플로로 옮겨야 한다.</li>
</ul>
</li>
<li>
<p>감수하는 이유</p>
<ul>
<li>지연은 하루에 몇 번 배포하는 규모에서 3분이 서비스에 주는 영향이 작다고 판단했고, 급하면 수동으로 실행할 수 있다.</li>
<li>ArgoCD가 죽었을 때만 VPN이나 SSM으로 접속해 kubectl로 직접 대응하고, 복구한 뒤 Git에 반영하면 된다.</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://aidenslab-newsletter.beehiiv.com/p/119-gitops-pull-push">https://aidenslab-newsletter.beehiiv.com/p/119-gitops-pull-push</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.cloudbro.ai/t/%F0%9F%9A%80-%EC%B6%94%EC%B2%9C-%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5-6%EA%B0%80%EC%A7%80-%EC%B4%9D%EC%A0%95%EB%A6%AC-%EB%A9%B4%EC%A0%91%EB%B6%80%ED%84%B0-%EC%8B%A4%EB%AC%B4%EA%B9%8C%EC%A7%80/3319">https://www.cloudbro.ai/t/🚀-추천-쿠버네티스-배포-전략-6가지-총정리-면접부터-실무까지/3319</a></p>
</li>
<li>
<p>참고자료 : <a href="https://github.com/100-hours-a-week/KTB4-16th-AI/actions">https://github.com/100-hours-a-week/KTB4-16th-AI/actions</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.ibm.com/kr-ko/think/insights/kubernetes-deployment">https://www.ibm.com/kr-ko/think/insights/kubernetes-deployment</a></p>
</li>
<li>
<p>참고자료 : <a href="https://tech.ktcloud.com/entry/2025-05-ktcloud-kubernetes-gitops-appofapps-%EA%B5%AC%ED%98%84%ED%99%98%EA%B2%BD-%EC%A0%84%EB%9E%B5">https://tech.ktcloud.com/entry/2025-05-ktcloud-kubernetes-gitops-appofapps-구현환경-전략</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.computerweekly.com/blog/Open-Source-Insider/CNCF-Argo-CD-is-top-of-the-GitOps-pops-for-Kubernetes?utm_content=340148053&amp;utm_medium=social&amp;utm_source=linkedin&amp;hss_channel=lcp-12893459">https://www.computerweekly.com/blog/Open-Source-Insider/CNCF-Argo-CD-is-top-of-the-GitOps-pops-for-Kubernetes?utm_content=340148053&amp;utm_medium=social&amp;utm_source=linkedin&amp;hss_channel=lcp-12893459</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/eks-gitops-tools/comparison.html">https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/eks-gitops-tools/comparison.html</a></p>
</li>
<li>
<p>참고자료 : <a href="https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-28.md">https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-28.md</a></p>
</li>
</ul>
<h3>4.3. 저장소 구성과 ArgoCD 배치</h3>
<p>저장소 구성과 ArgoCD 배치를 비교해본다.</p>
<h4>앱 코드와 배포 정의를 같은 repo에 둘 때</h4>
<p>현재 레포 안에 deploy/ 디렉터리를 만들어 매니페스트를 두는 방식이다.</p>
<ul>
<li>장점
<ul>
<li>새 환경변수를 쓰는 코드와 배포 설정을 같은 PR에서 리뷰할 수 있다. 코드와 설정이 어긋날 일이 줄어든다.</li>
<li>저장소가 하나라 권한과 PR 흐름을 따로 만들 필요가 없다.</li>
</ul>
</li>
<li>단점
<ul>
<li>커밋이 앱 코드 히스토리에 섞여서 코드 변경 이력을 보기 어려워진다.</li>
<li>코드를 바꿀 수 있는 사람이 곧 prod 설정을 바꿀 수 있는 사람이 된다. ArgoCD에서는 Git에 쓸 수 있는 권한이 배포 권한이다.</li>
<li>개발이 단일 레포에서 이뤄지므로 병합이 잦다. 병합마다 ArgoCD가 확인할 대상이 늘어난다.</li>
</ul>
</li>
</ul>
<h4>배포 저장소를 따로 둘 때</h4>
<ul>
<li>장점
<ul>
<li>위의 단점이 없다. 이미지 태크 변경 커밋은 이 저장소에만 쌓이고, prod 디렉터리에는 따로 승인 규칙을 건다.</li>
<li>이 저장소 하나가 클러스터에 선언된 상태 전체다. 무엇이 어디에 배포되어 있는지 이 저장소만 보면 된다.</li>
</ul>
</li>
<li>단점
<ul>
<li>저장소가 두 곳이 된다. 새 환경변수를 쓰는 코드는 앱 repo로, 그 값을 넣는 설정은 배포 repo로 나뉜다. 코드가 먼저 나가고 설정이 늦으면 Pod가 환경변수가 없어서 실패한다.</li>
</ul>
</li>
</ul>
<p>선택</p>
<ul>
<li>배포 저장소를 따로 둔다.</li>
<li>이유
<ul>
<li>권한 분리가 가능하다.</li>
<li>저장소가 두 곳이 되는 것 이외에는 배포 저장소의 장점이 더 크다고 판단했다.</li>
</ul>
</li>
</ul>
<h4>ArgoCD를 클러스터마다 둘지, 하나로 모을지</h4>
<ul>
<li>
<p>ArgoCD 하나가 여러 클러스터를 관리하는 방식(hub)</p>
<ul>
<li>장점
<ul>
<li>중앙에서 멀티 클러스터의 상태를 통합적으로 추적하여 관리하면, 하나의 대시보드에서 모든 클러스터의 애플리케이션 상태를 확인할 수 있고 문제점을 빠르게 파악할 수 있다.</li>
</ul>
</li>
<li>단점
<ul>
<li>ArgoCD가 각 클러스터의 API 서버에 접속해야 한다. API 서버를 비공개로 두었기 때문에, 접속 경로와 자격 증명을 따로 관리해야 한다. 이 ArgoCD가 장애이거나 뚫리면 모든 환경에 영향이 간다. 환경마다 클러스터를 따로 둔 이유가 한 환경의 문제가 다른 환경에 번지지 않게 하려는 것이었는데, 배포 도구가 하나로 묶이면 그 격리가 약해진다.</li>
<li>멀티 클러스터 배포는 네트워크 간의 통신과 접근 권한 같은 추가적인 설정이 필요하다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>클러스터마다 ArgoCD를 하나씩 두는 방식</p>
<ul>
<li>장점
<ul>
<li>각 클러스터가 자기 안에서 Git만 보면 된다. 클러스터를 지우고 다시 만들어도 ArgoCD 설치로 그 클러스터가 독립적으로 복구된다.</li>
</ul>
</li>
<li>단점
<ul>
<li>ArgoCD가 환경 수만큼 늘어 운영과 업그레이드 대상이 많아진다. 화면도 환경마다 따로다.</li>
<li>관리 클러스터가 많아짐에 따라 각각의 ArgoCD로 모든 클러스터의 상태와 변화를 실시간으로 파악하는 데에 오래 걸린다.</li>
<li>여러 환경의 ArgoCD를 오가며 환경별 상태나 버전 차이와 같은 문제를 빠르게 찾는 것이 쉽지 않다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>선택 : 클러스터 마다  ArgoCD를 둔다.</p>
<ul>
<li>환경 분리와 비공개 API 서버를 그대로 지키는 쪽이다. ArgoCD는 system 노드 그룹에 둔다. 운영 대상이 늘어나는 것은 같은 구성을 Terraform으로 설치하고 같은 저장소의 argocd/ 로 관리해서 줄인다.</li>
<li>또한 현재 클러스터 개수가 많은 것이 아니기 때문에 운영과 업그레이드 대상이 크게 늘어나는 것도 아니고, 화면도 클러스터 개수 만큼만 보면 된다.</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://techblog.uplus.co.kr/%ED%86%B5%ED%95%A9-argocd-%EA%B5%AC%EC%B6%95%EA%B8%B0-3bd300074cb5">https://techblog.uplus.co.kr/통합-argocd-구축기-3bd300074cb5</a></p>
</li>
</ul>
<h3><strong>4.4. 매니페스트 작성 도구: YAML, Kustomize, Helm</strong></h3>
<p>Application 한 개를 클러스터에 올리려면 Deployment, Service, HTTPRoute, HPA, ExternalSecret 같은 리소스들이 필요하다. 이것을 어떻게 만들고 환경별로 다르게 할지를 정한다.</p>
<h4>순수 YAML</h4>
<p>Application마다, 환경마다 매니페스트 파일을 그대로 작성한다.</p>
<ul>
<li>장점 : 파일이 곧 결과라서 무엇이 적용되는지 읽으면 알 수 있다. 배울 것이 없다.</li>
<li>단점 : 구조가 거의 같은 Application 8개를 환경 2개로 복제하면 파일이 크게 늘고, probe나 종료 설정 같은 공통 값을 고칠 때 모든 파일을 고쳐야 한다. 하나를 빠뜨리면 Application마다 표준이 달라진다.</li>
</ul>
<h4>Kustomize</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>kubernetes 매니페스트를 커스터마이징하는 도구이다.</p>
<p>&lt;/aside&gt;</p>
<p>Base, Overlay</p>
<ul>
<li>모든 환경에서 공통으로 사용되는 리소스 파일을 배치합니다. (예: deployment.yaml)</li>
<li>production이나 staging과 같은 각 환경을 위한 새로운 디렉터리 (overlay)를 만들고, 여기에는 해당 환경에만 특화된 kustomization.yaml 파일을 둡니다.</li>
</ul>
<p>Helm과의 차이점: Helm이 정해진 템플릿에 변수 값을 채워 넣어 결과물을 만드는 방식이라면, Kustomize는 원본(base) 매니페스트에 변경 사항을 덧씌우는(Overlay/Patch) 방식으로 동작한다.</p>
<p>예시</p>
<pre><code class="language-yaml">.
├── base                  # 공통 파일 
│  ├── deployment.yaml
│  └── kustomization.yaml
├── production            #  prod 환경 전용 변경 사항
│   └── kustomization.yaml 
└── staging               # staing 환경 전용 변경 사항
   └── kustomization.yaml 
</code></pre>
<ul>
<li>
<p>base 디렉터리에는 모든 환경이 공유하는 핵심 리소스 정의를, overlay 디렉터리에는 각 환경의 고유한 변경 사항을 정의합니다.</p>
</li>
<li>
<p>장점</p>
<ul>
<li>템플릿 문법이 없어서 base가 순수 YAML이고 읽기 쉽다. kubectl에 내장되어 있다. 환경별 차이를 patch로만 둔다.</li>
<li>base와 overlay 구조가 직관적이다</li>
<li>실제로 무엇이 바뀌는지 코드 리뷰에서 확인하기 쉽다.</li>
<li>별도의 템플릿 문법을 거의 배우지 않아도 된다.</li>
</ul>
</li>
<li>
<p>단점</p>
<ul>
<li>리소스를 만들지 말지 정하는 조건 분기를 표현하기 어렵다. Application마다 Deployment를 쓸지 CronJob을 쓸지, HPA를 쓸지, KEDA를 쓸지, ExternalSecret이 몇 개인지가 다를 수 있다. 이런 차이는 base를 Application 유형별로 나눠야 해서 base가 여러 개로 갈라진다. 값을 바꿀 수 있는 곳이 patch 대상 경로로 정해져 있어서 팀에게 열어주는 값의 범위를 제한하기도 어렵다.</li>
<li>overlay가 너무 많아져 오히려 최종 결과를 추적하기가 어려워질 수 있고, Helm처럼 릴리스 단위의 설치 이력과 롤백을 직접 관리해주지도 않는다.</li>
</ul>
</li>
</ul>
<h4>Helm</h4>
<p>&lt;aside&gt;<br>
💡</p>
<p>여러 Kubernetes YAML 파일을 하나의 설치 패키지인 <code>Chart</code> 로 묶고, 설정값만 바꿔 반복적으로 설치, 업데이트할 수 있게 해주는 Kubernetes 패키지 관리자 입니다.</p>
<p>&lt;/aside&gt;</p>
<p>템플릿 차트와 값 파일로 나눈다. 차트에 구조를 한 번 쓰고 Application마다 값만 둔다.</p>
<p>왜 사용하는가?</p>
<ul>
<li>kubectl 명령을 해서 생성 및 배포한다
<ul>
<li>Service, pod, configMap</li>
</ul>
</li>
<li>yaml은 정적 파일이기 때문에 리소스 별로 yaml파일을 만드는데 하나의 환경에선 문제가 없을 수도 있지만, 환경마다 리소스 구조가 같고 값만 다른 것 즉, 반복되는 YAML 구조는 유지보수하기가 까다롭다</li>
<li>리소스가 많아짐에 따라 동일한 형태를 같은 환경에 대해 동적으로 생성해주는 Tool이 필요하게 됐다</li>
</ul>
<p>장점</p>
<ul>
<li>템플릿 기능
<ul>
<li>복잡한 YAML 파일들을 그대로 두고, 오직 values.yaml이라는 파일 하나의 원하는 설정값만 적어주면 Helm이 알아서 결합하여 배포하기 때문에 그로 인해 환경별 관리가 쉬워집니다</li>
</ul>
</li>
<li>쉬운 롤백
<ul>
<li>만약 새로 업데이트한 애플리케이션에 문제가 생겼다면, helm rollback 명령어로 이전 상태로 빠르게 되돌릴 수 있다.</li>
</ul>
</li>
</ul>
<p>단점</p>
<ul>
<li>보안 우려
<ul>
<li>Chart의 출처를 신중히 확인해야한다 비공식 레포는 안전하지 않을 수 있다.</li>
</ul>
</li>
<li>복잡성
<ul>
<li>Helm Template에 조건문과 반복문이 늘어나면 복잡성이 증가하고 템플릿만 보고서 실제로 어떤 매니페스트가 만들어지는지 바로 알기 어렵고, 단순한 환경 차이만 관리하려는데 구조가 지나치게 커질 우려가 있다.</li>
</ul>
</li>
</ul>
<p>선택</p>
<ul>
<li>Helm 공통 차트와 Application별 values를 쓴다</li>
<li>이유
<ul>
<li>우리 Application은 네임스페이스가 분리되어 있지만, Deployment, Service, NetworkPolicy, ServiceAccount, HPA등과 같이 필요한 리소스의 형태가 유사하다. Kustomize로 관리하면 서비스별 차이와 환경별 차이를 각각 패치해야 하므로 관리할 파일이 크게 늘어난다. 반면 Helm은 공통 차트 하나에 서비스별, 환경별 차이만 values로 분리할 수 있다.</li>
<li>Application 별 차이를 Kustomize base로 풀면 유형마다 base가 갈라지고, 순수 YAML이면 중복이 된다. 또한 Application이 늘 때 values 파일 하나가 늘어나는 것으로 끝난다.</li>
</ul>
</li>
</ul>
<h3>4.5. Application 배포 전략</h3>
<p>새 버전으로 Pod를 바꾸는 방식을 정한다.</p>
<h4>Recreate</h4>
<ul>
<li>기존 Pod를 모두 내린다 → 새 Pod를 모두 띄운다</li>
<li>장점 : 구버전과 신버전이 동시에 떠 있는 시간이 없다. 추가 자원이 필요 없다.</li>
<li>단점 : 내려가 있는 동안 서비스가 끊긴다. 무중단 배포가 불가능하다.</li>
</ul>
<h4>Rolling Update</h4>
<ul>
<li>새 Pod를 하나 띄운다 → 새 Pod가 Ready가 되면 기존 Pod를 하나 내린다 → 모두 바뀔 때까지 반복</li>
<li>장점 : 교체 중에도 서비스가 유지된다. Kubernetes 기본 방식이라 추가 도구가 필요없다. v2 MIG 롤링 업데이트와 같은 개념이다.</li>
<li>단점
<ul>
<li>구버전과 신버전이 같은 DB와 같은 큐를 쓰는 시간이 생긴다. 스키마 변경은 두 버전이 모두 동작해야 한다.</li>
<li>교체 중에 Pod가 maxSurge만큼 더 떠서 노드 용량이 필요하다. 여러 팀이 동시에 배포하면 노드 용량이 부족해질 수 있다.</li>
<li>카나리 배포에 비해 롤백 복잡도가 높아질 수 있다.
<ul>
<li><strong>Canary</strong>
<ul>
<li>v1 90%, v2 10% → 문제 발견 → v1 100%, v2 0%로 트래픽을 되돌린다.</li>
<li>기존 버전이 전체 요청을 처리할 수 있는 상태라면, Pod 재생성을 기다리지 않고 트래픽 복귀를 시작할 수 있다.</li>
</ul>
</li>
<li><strong>Rolling Update</strong>
<ul>
<li>이전 버전으로 롤백하면 이전 Pod 템플릿을 기준으로 다시 교체가 진행된다.<br>
<code>kubectl rollout undo</code>로 실행할 수 있지만, 기존 Pod가 충분히 남아 있지 않으면 재기동과 준비 시간이 필요하다.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<h4>Blue/Green</h4>
<ul>
<li>현재 버전(Blue)는 그대로 둔다 → 새 버전(green) 전체를 따로 띄워서 검증한다 → 트래픽을 한 번에 green으로 바꾼다 → 문제가 있으면 트래픽을 blue로 되돌린다</li>
<li>장점 : 전환과 되돌림이 순간적이다. 전환 전에 새 버전 전체를 검증할 수 있다.</li>
<li>단점
<ul>
<li>배포 중에 필요한 자원이 두 배가 된다. 두 버전이 같은 DB를 쓰므로 스키마 호환 문제는 Rolling과 똑같다. 쿠버네티스 기본 기능만으로는 전환을 직접 구현해야 한다. 일반적으로 Argo Rollouts 같은 도구를 쓴다.</li>
<li>여유 노드 자체의 유휴 자원이 크지 않고, Green을 위한 자원을 2배로 유지해야하는 부분에서 운영 비용을 2배로 유지해야한다. 이 부분은 비용을 고려하여 클라우드 이전을 한 우리의 이유와도 맞지 않는다.</li>
</ul>
</li>
</ul>
<h3>Canary</h3>
<ul>
<li>새 버전으로 트래픽의 일부만 보낸다 → 에러율과 지연을 보면서 비율을 단계적으로 올린다 → 문제가 있으면 비율을 0으로 되돌린다</li>
<li>장점
<ul>
<li>초기 유연한 트래픽 분배를 통해 전체 서비스로의 장애 확산을 방지할 수 있고, 장애 발생시 롤백이 간편하다.또한 트래픽 비율을 조절하여 검증 범위를 점차 늘리며 검증해나갈 수 있다.</li>
<li>문제가 있는 버전의 영향이 소수의 사용자에 한정된다. 지표로 판단하므로 헬스 체크를 통과한 기능 오류도 잡는다.</li>
<li>Gateway API를 사용하여 버전별 트래픽 분배를 통해 카나리 배포를 진행할 수 있다.</li>
</ul>
</li>
<li>단점
<ul>
<li>트래픽 분할 모니터링, A/B 테스트 로직등과 같은 추가 운영 복잡도가 증가합니다.</li>
<li>에러율과 지연으로 새 버전을 판단하는 기준(SLO)과 지표 수집이 먼저 있어야 한다. 기준이 없으면 단계를 올릴지 말지 사람이 보고 정해야 한다.</li>
<li>트래픽을 나누는 계층이 필요하고, 구현 난이도가 가장 높다.</li>
</ul>
</li>
</ul>
<p>선택</p>
<ul>
<li>기본은 Rolling Update이고 maxSurge 1, maxUnavailable은 0이다. v2 MIG와 같은 값으로 선정했다.</li>
<li>이유
<ul>
<li>현재는 여유 노드 자원이 제한적이고, 배포 과정에 필요한 추가 자원을 줄이는 것이 중요한데 Rolling Update는 Kubernetes Deployment가 기본 지원하고, <code>maxSurge</code>와 <code>maxUnavailable</code>을 통해 추가 Pod 수와 배포 중 가용 Pod 수를 조절할 수 있어 현재 운영 환경에 적합하다고 판단했다.</li>
<li>또한 채팅 서비스를 사용하는 우리 서비스에서 WebSocket 기반 채팅은 연결을 장시간 유지하므로,<br>
Gateway API의 가중치를 변경하더라도 기존 연결의 처리 버전이 바뀌지 않는다. 따라서 Canary의 트래픽 비율만으로 실제 메시지 처리 비중을 통제하기 어렵고, 문제 발생 시에도 기존 연결의 종료와 재접속을 함께 관리해야 한다.</li>
<li>Canary가 필요한 만큼 장애가 큰 손실로 일어나는 서비스가 아니라고 판단했다.</li>
<li>Blue/Green은 배포 중에 필요한 자원이 두 배가 되고, 스키마 호환은 Rolling과 똑같이 필요하다. 롤링 방식의 롤백 시간은 현재의 서비스에서 수용할 수 있는 부분으로 결정했다.</li>
<li>운영 인원 4명이 CP까지 맡는 상황에서 컴포넌트를 필요한 만큼만 두고자 한다.</li>
<li>다만 Rolling Update에서도 Pod 종료 시 채팅 연결이 끊길 수 있으므로, 종료할 Pod의 신규 연결 유입을 차단하고 클라이언트의 재접속, 채팅방 재구독, 누락 메시지 복구를 함께 설계한다.</li>
</ul>
</li>
</ul>
<h3>4.6. 배포 흐름</h3>
<p><img src="attachment:cdce1aed-e4ee-4e3d-8840-7dc5b54c7100:image.png" alt="image.png"></p>
<!-- notionvc: 586aa11c-ddef-4af1-8a89-5471723ecbd6 --># [뮤로] 2차 5단계 설계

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
- 참고자료 : https://news.hada.io/topic?id=17991
- 참고자료 : https://v1-33.docs.kubernetes.io/ko/docs/concepts/overview/
- 참고자료 : https://www.cncf.co.kr/kubernetes/kubernetes-drawbacks-criteria/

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
- 참고자료 : https://opengitops.dev/
- 참고자료 : https://argo-cd.readthedocs.io/en/stable/
- 참고자료 : https://kubernetes.io/docs/concepts/policy/resource-quotas/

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
- 참고자료 : ‣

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

## 3. Kubernetes Architecture 설계

1번에서 Kubernetes를 도입하기로 하고, 2번에서 kubeadm으로 직접 구축하기로 했다. 이번에는 아래의 구성요소별 설계를 진행한다.

- Cluster
- Node / Node Group
- Namespace
- Deployment
- Service
- Gateway API / Ingress
- ConfigMap / Secret
- Storage
- Resource Requests / Limits
- Probe
- Scheduling
- Pod Replica

설계의 기준은 1번에서 정한 네 가지 문제(Workload 증가, Application 수 증가, Resource Isolation, GitOps)를 실제로 해결하는가다. kubeadm을 선택했기 때문에 EKS에서는 AWS가 해 주던 것(Control Plane, 노드 가입, Pod 권한, 로드밸런서 연동  등)을 함께 정한다. 가정 5에 따라 확장성을 가장 중요한 가치로 두되, 운영 인원 4명이 Control Plane까지 운영해야 한다는 부담이 커졌기 때문에 구성 요소를 필요한 만큼만 쓴다.

### 3.0. 설계 전제

- DB, 파일, 큐, 이미지는 RDS, S3, SQS, ECR이고 클러스터 안에는 상태를 가진 workload가 없다.
- 외부 GPU 서버(RunPod)는 클러스터 밖에 둔다.
- 상시로 켜두는 환경은 dev와 prod 두 개이고 클러스터를 따로 둔다. 검증용으로 prod와 같은 구성의 스테이징 클러스터를 필요할 때만 켜서 사용한다.

### **3.1. Cluster**

환경마다 클러스터를 따로 둔다.

- prod: 상시 운영한다. 구성은 아래에서 다시 다룬다.
- dev: 상시 운영하는 작은 클러스터다. v2 dev가 하던 일과 같다. prod와 구성을 맞추지 않는다.
- 임시 스테이징: prod와 같은 구성을 Terraform으로 만들었다가 훈련이 끝나면 지운다. HA 업그레이드 리허설, etcd 복구 훈련, 장애 주입, 부하테스트로 자원 값을 확정하는 데 쓴다.

한 클러스터를 네임스페이스로 나누면 비용은 줄지만 dev에서의 문제가 prod에 번질 수 있다. 

#### 네트워크

- 서울 리전의 3개 AZ에 걸쳐 구성한다. 노드는 프라이빗 서브넷에 둔다.
- 로드밸런서는 용도에 따라 두 종류를 쓴다.
    - 내부 NLB: Control Plane의 API 서버 앞. 프라이빗 서브넷에 둔ㅇ다.
    - 공용 ALB : 사용자 트래픽 앞. 퍼블릭 서브넷에 둔다.
- 로드밸런서를 두 종류로 나누는 이유
    - 내부 NLB는 Control Plane의 API 서버(6443) 앞에 둔다.
        - Control Plane이 3대인데 노드의 kubelet과 kubectl이 접속할 주소는 하나여야 한다. NLB가 고정 주소 하나를 주고, 한 대가 죽으면 살아 있는 서버로 보낸다.
        - API 서버는 TLS와 인증을 직접 처리해서 L4로 전달만 하면 되므로 NLB로 충분하다.
        - 사용자 트래픽이 아니고 API 서버를 인터넷에 열지 않기로 했기 때문에 프라이빗 서브넷의 내부 로드밸런서이다.
        - 클러스터 안의 Pod는 기본으로 있는 kubernetes Service로 API 서버에 가므로 이 NLB를 거치지 않는다.
    - 공용 ALB는 사용자 HTTPS 트래픽 앞에 둔다.
        - 인터넷에서 닿아야 하므로 퍼블릭 서브넷에 둔다. 퍼블릭에 있는 건 이것뿐이다.
        - L7인 ALB를 쓰는 이유는 WAF를 붙이고(NLB에는 WAF를 못 붙임), ACM 인증서로 TLS를 종료하고, 호스트와 경로 규칙을 쓰고, admin 호스트를 허용 IP만 열어야 하기 때문이다. ACM은 갱신을 AWS가 해 줘서 클러스터 안에 cert-manager를 두지 않아도 된다.
        - 대상 그룹을 general 노드 그룹의 ASG에 붙이면 노드가 늘고 줄 때 ASG가 대상을 자동으로 등록하고 해제한다. 그래서 AWS Load Balancer Controller를 설치하지 않아도 된다.
        - Pod IP는 VPC와 분리된 오버레이 대역이라 ALB가 Pod으로 바로 못 가고 노드의 NodePort로 보낸다. 이 뒤의 구조(Envoy Gateway, NodePort를 쓰는 이유와 노출 범위)는 아래에서 작성되어 있다.
    - 하나로 합치지 않는 이유는 역할이 다르기 때문이다. API 서버와 사용자 트래픽을 한 로드밸런서에 두면 API 서버가 외부에 노출된다.
- ECR, S3와 같은 AWS 서비스로 나가는 경로는 VPC 엔드포인트로 둔다.
- 노드 사이 통신(오버레이 포트, kubelet, etcd 2379와 2380, API 서버 6443)은 보안 그룹으로 필요한 방향만 연다.
- general 노드의 Envoy NodePort는 ALB의 보안 그룹에서 오는 트래픽만 허용한다. NodePort는 모든 노드에서 열리기 때문에, 이 규칙이 없으면 노드 IP로 직접 들어오는 요청이 ALB의 WAF와 admin 403 규칙을 우회한다. 노드가 퍼블릭 IP가 없는 프라이빗 서브넷에 있다는 것과 이 보안 그룹 규칙으로 닫는다.

API 서버 접근

- 선택: API 서버는 퍼블릭에 열지 않는다. 운영자는 VPN이나 SSM으로 접근하고, 배포는 클러스터 안의 ArgoCD가 Git을 보고 반영한다.
- 이유
    - ArgoCD가 안에서 당겨 오는 구조라 CI가 클러스터 API에 접근할 필요가 없다. 그래서 API 서버를 밖에 열 이유가 없다.
- 다른 선택지: 퍼블릭 NLB에 허용 IP만 열어 둔다.
- Trade-off
    - 퍼블릭 허용 IP 방식은 접근이 쉽다. 하지만 인증서나 토큰이 유출되면 인터넷에서 바로 공격 대상이 되고, 팀원 IP가 바뀔 때마다 규칙을 고쳐야 한다.
    - 프라이빗은 운영자가 VPN이나 SSM 세션을 먼저 거쳐야 해서 번거롭다.
- 감수하는 이유: kubectl을 쓰는 사람이 4명 정도라 접근 경로를 하나 더 거치는 불편이 작고, 노출 면적을 없애는 이득이 더 크다고 판단했다.

사용자 인증과 Pod 권한

- 선택: 사람은 aws-iam-authenticator로 IAM과 연결하고 팀마다 자기 네임스페이스만 다룰 수 있게 RBAC에 매핑한다. Pod의 AWS 권한은 IRSA로 준다.
- 이유
    - 팀원이 이미 AWS IAM 계정을 쓰고 있어서 계정을 따로 만들지 않고 퇴사나 권한 변경이 IAM 한 곳에서 처리된다.
    - Pod마다 자기 서비스 계정에 연결된 IAM 역할만 쓰게 해야 한 Application이 침해돼도 다른 Application의 S3, SQS, 시크릿으로 번지지 않는다.
- 다른 선택지
    - 사람 인증: kubeconfig 정적 인증서를 나눠 주는 방식, 또는 OIDC 인증.
    - Pod 권한: 노드의 인스턴스 프로파일에 권한을 몰아 주는 방식, 또는 AWS 액세스 키를 Secret에 넣는 방식.
- Trade-off
    - 정적 인증서는 만료까지 폐기가 어렵고 누가 썼는지 추적하기 어렵다.
    - OIDC는 SSO로 편하지만 인증 서버를 하나 더 운영해야 한다.
    - 인스턴스 프로파일은 설정이 가장 쉽지만 같은 노드의 모든 Pod이 같은 권한을 쓴다.
    - 액세스 키는 장기 키 유출 위험과 교체 부담이 있다.
- 감수하는 이유: IRSA 구성은 처음 한 번의 작업이고 Terraform으로 선언해 둘 수 있다. 그 대가로 Pod 단위 권한 분리를 얻는다. 사람 인증 OIDC는 도입하지 않고 팀이 커져서 계정 관리가 힘들어지면 다시 본다.
- 참고자료 : https://kim-dragon.tistory.com/279

#### Stacked etcd

<aside>
💡

etcd와 컨트롤 플레인 노드가 같이 위치해있는 구조로 kubeadm의 기본 구조이다.

</aside>

- 각 마스터 노드는 kube-apiserver, kube-scheduler, kube-controller-manager의 인스턴스를 실행하고, kube-apiserver는 로드밸런서를 사용하여 worker node에 노출됩니다.
- 각 master node는 Local etcd member를 생성하고 이 etcd 멤버는 이 노드의 kube-apiserver와만 통신하게 됩니다.
- Local kube-cm, scheduler 또한 kube-apiserver와 통신합니다.
- HA 구성을 위해선 최소 3개의 클러스터가 구성되어야합니다.
    - 왜?
    - 이를 대답하기 위해선 간단한 동작 설명이 필요합니다.
- 동작 설명
    - etcd를 구성하는 서버는 State를 가지며 이는 Leader, Follower, Candidate 중 하나가 됩니다.
    - 첫 3개의 서버를 이용해서 etcd 클러스터를 최초 구성했을 때, 각 서버는 모두 follwer 상태이며 term이라는 값을 0으로 설정하고 동작을 시작합니다. etcd클러스터는 초기 세팅되었을때 Reader가 없는 상태기 때문에 그 누구도 heartbeat를 보내지 않습니다.
    - 따라서 etcd 서버 중 한대에서 election timeout이 발생하게 되고, timeout이 발생한 서버는 자신의 상태를 Condidate로 변경하고, term 값을 1 증가시킨 다음에 클러스터에 존재하는 다른 서버에게 Request Vote RPC Call을 보냅니다.
    - RequestVote를 받은 각 서버는 자신이 가진 term 정보와 log를 비교해서 다른 condidate보다 자신의 것이 크다면 거절하는데, 크지 않다면 RequestVote에 대해 OK 응답을 하게된다.
    - Condidate는 자기 자신을 포함하여 다른 서버로부터 받은 OK 응답의 숫자가 quorum과 같으면 leader가 됩니다. 이렇게 Leader가 된 서버는 클러스터의 다른 서버에서 heartbeat를 보내는데요 이 Append RPC Call에는 leader에 term과 보유한 log index 정보가 들어있습니다.
    - Leader가 아닌 서버는 Append RPC call을 받았을 때 자신의 term보다 높은 term을 가진 서버의 call인지 확인하고, 자신의 term을 받은 term값으로 업데이트합니다. 이로써 etcd cluster는 leader가 선출되고, 외부로부터 유입되는 write와 read요청을 받게됩니다.
- 동작 설명을 보고 만약에 2개로 클러스터가 구성되었다고 생각해보겠습니다.
    - 그럼 만약 첫 후보자를 리더로 선출할때 Quorum은 어떡하나?
    - 정족수가 맞지 않아 리더로 선출할 수 없게 됩니다.
    - 그럼 리더로 선출됐다고해도….
        - 그럼 리더 클러스터가 장애가 걸리면?
        - 누가 정족수를 채워주지….
    - etcd에서는 Raft 알고리즘 방식을 따르기 때문에 위와 같은 이유들로 etcd를 홀수로 배치하게 됩니다.

#### 장점

- 소규모 클러스터에 적합하다
    - 클러스터가 100대면?
        - Condidate가 너무 많아져서 너도 나도 리더로 선출해달라고 Request RPC Call을 너도나도 보내게 된다. 그렇게 되면 네트워크 부하로 너도 나도 etcd Leader를 결정하지 못함

#### 단점

- CP에 etcd까지 포함되어 있기 때문에 마스터노드가 장애가 생기면 CP 전체가 장애가 된다.
- 동일한 서버 자원 위에 컴포넌트들이 모여있기 때문에 규모가 커지면 커질 수록 자원 간섭이나 네트워크 오버헤드가 생길 수 있다.

#### External etcd

<aside>
💡

etcd에서 제공하는 분산 데이터 저장소가 컨트롤 플레인 구성 요소를 실행하는 노드에 의해 형성된 클러스터 외부에 있는 구조

</aside>

- 컨트롤 플레인 노드와 etcd 가 분리되어있는 구조
- 외부에 etcd를 kube-apiserver를 통해 etcd에 read/write할 수 있다.
- kubeadm 클러스터 설정에서 etcd.external.endpoints에 외부 etcd endpoint 목록을 지정하여 사용할 수 있다.

#### 장점

- 마스터노드와 etcd가 분리되어 있기 때문에 마스터노드의 수와 etcd의 수를 별도로 구성 가능하며, 부하의 영향을 덜 받는다.

#### 단점

- 마스터 노드 HA 구성 + etcd HA 구성으로 더 많은 수의 노드가 필요하다
- 이는 곧 비용의 증가를 의미한다.

**우리 서비스에는 stacked etcd를 선택했다.**

**우리는 비용을 절감하기 위해 GCP에서 AWS로 CSP 이전을 선택했다. SPOT 문제와 Quorum을 고려하여 비용을 최대한 줄이기 위해 Cluster 3대로 구성하고, Master Node 인스턴스는 t3.medium으로 결정한다.**

이 결정을 한 이유는 kubeadm Master Node를 기본적으로 설치했을때, **CPU 0.15, Memory 1GB**가 적용됐다. 이 결과를 통해 보수적인 선택으로 t3.medium으로 CP 스펙을 결정했다. 

etcd의 최대 데이터베이스 크기 공간 제한(—quota-backend-bytes)는 기본 2GB이기 때문에 만약 할당된 메모리가 데이터베이스 크기보다 작으면 리눅스 커널은 Page Fault를 발생시키며, 디스크에서 데이터를 다시 읽어와야하므로, etcd의 응답 지연 시간이 치명적으로 증가합니다. 그렇기에 t3.small, t3.micro는 이 최대 데이터베이스 크기 공간 제한에 적합하지 않습니다. 그렇기에 최대 etcd 최대 메모리의 추가 여유분인 1GB로 운영을 진행한다. 하지만 이는 말 그대로 여유분일 뿐이고, 대규모 트래픽 상황엔 적절치 않다. 

etcd 공식사이트에서도 2~4cpu, 8GB를 추천하고 있긴하지만, 우리 트래픽에서 적절한 구성용량을 찾기 위해 4GB로 먼저 진행하고, 이를 검증하기 위해 부하테스트를 진행하여 그에대한 결과를 통해 추가 증설을 고려한다.

참고 자료 : https://news.hada.io/topic?id=9487

참고 자료 : https://etcd.io/docs/v3.6/op-guide/hardware/

참고 자료 : https://tech.kakao.com/posts/484

참고 자료 : https://pinggoopark.tistory.com/entry/Kubernetes-%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4%EC%9D%98-etcd-%EA%B0%9C%EB%85%90

참고 자료 : https://velog.io/@pinion7/Kubernetes-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%EB%A5%BC-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B3%A0-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0-%EA%B5%AC%EC%84%B1%EC%9A%94%EC%86%8C%EB%A5%BC-%ED%8C%8C%EC%95%85%ED%95%B4%EB%B3%B4%EA%B8%B0

### **3.2. Node / Node Group**

#### 노드 그룹 구성

- 쿠버네티스에는 Node라는 객체는 있어도 NodeGroup이라는 객체는 없다.
    - EKS : Managed Node Group이라는 기능이 있어서 AWS가 만들고 업그레이드까지 해 준다.
    - kubeadm : 그런 기능이 없다. AWS 쪽 구성요소를 조합해서 노드 그룹을 직접 만든다.
- 노드 그룹을 만들 구성 요소
    - Launch Template : 어떤 AMI, 인스턴스 유형, 보안 그룹, 디스크, 시작 스크립트로 띄울지 적는다
    - Auto Scaling Group : Launch Template으로 인스턴스를 min~max 사이 개수로 유지하고 죽으면 다시 띄운다.
    - Kubernetes taint : 노드 안에서 “어떤 그룹의 노드다”를 표시하고 Pod 배치를 제한한다. 테인트가 설정된 노드에는, 대응하는 Toleration을 가진 파드만 배치될 수 있습니다.
- 구성 : Control Plane과 워커 4종(system, general, chat, ai)으로 나눈다.
    - 나누는 이유 : 서로 영향을 주면 안되기 때문이다.
    - 배치와 동기 API : 배치가 CPU를 오래 쓰면 API 응답이 느려진다.
    - 채팅 연결과 일반 API : chat은 WebSocket 연결을 오래 잡고 있다. 그 노드가 내려가면 연결이 한꺼번에 끊기고, 재접속이 몰린다. 일반 API와 한 노드에 두면 영향이 번진다.
    - 모델 메모리와 나머지 Application : moderation 모델이 메모리를 많이 쓴다. 같은 노드에 있으면 OOM이나 eviction이 다른 Application을 건드린다. v2에서 실제로 AI 컨테이너로 인해 메모리 부족이 일어나 장애가 발생한 적이 있다.
    - system을 따로 두는 이유 : ArgoCD, 오토스케일러, 모니터링은 문제가 생겼을 때 복구에 쓰이는 도구들이다. Application이 노드를 다 써 버려도 이 도구들은 살아 있어야 복구할 수 있다.
- 다른 선택지
    - 노드 그룹 하나에 모든 Application을 섞고 requests와 limits만으로 격리한다.
    - Application마다 노드 그룹을 따로 둔다.
- Trade-off
    - 하나로 합치면 노드 활용률이 가장 높고 단순하지만, 메모리를 많이 쓰는 ai나 소켓을 오래 잡는 chat이 다른 Application 노드에 같이 있게 되어 한 노드가 풀리면 영향이 번진다.
    - Application마다 그룹을 두면 격리는 최고지만 8개 그룹이 각각 최소 2대를 가져야 해서 작은 Application이 노드 하나를 통째로 낭비하고 1번에서 말한 낭비 문제를 그대로 가져온다.
    - 4종 분리는 중간이다. 노드 그룹이 늘어난 만큼 최소 노드 수 합이 늘고, 꼭 갈라야하는 쌍만 갈라서 격리와 활용률을 절충한다.
- 감수하는 이유: 격리가 꼭 필요한 쌍이 정확히 세 개라서 그 정도만 분리한다. 나머지는 같이 두어 노드 활용률을 챙긴다.

#### 노드 크기와 유형

- 선택
    - 워커는 모두 m 계열(범용)을 쓴다. t 계열은 쓰지 않는다.
    - general, system, chat은 2vCPU 8GB 노드를 여러 대 쓰고, ai는 4vCPU 16GB 노드를 쓴다. 예를 들면 m7i.large와 m7i.xlarge 크기다.
- 이유
    - t 계열을 쓰지 않는 이유
        - t 계열은 평소에 CPU를 적게 쓰다가 가끔 몰아서 쓰는 워크로드용이다. 기준보다 오래 쓰면 CPU 크레딧이 떨어져서 성능이 제한된다.
        - v2가 e2-medium으로 버틴 건 요청이 적었기 때문이다.
        - 워커 노드는 kubelet과 Pod들이 항상 CPU를 쓴다. 그리고 Pod의 CPU requests는 이만큼은 쓸 수 있게 해 준다는 약속인데, 노드 성능이 제한되면 이 약속이 깨진다.
    - m으로 정한 이유
        - 같은 2vCPU에서 고를 수 있는 건 c(4GB), m(8GB), r(16GB)다.
        - 메모리가 모자라면 Pod이 죽는데, v2에서 메모리 부족으로 계속 재시작한 적이 있다. Spring Boot 메모리 값도 서비스를 나누기 전 backend 값을 가져온 거라 틀릴 수 있다. 그래서 메모리가 남는 쪽인 m으로 했다. 틀려도 비용만 더 드는 쪽이다.
    - 2vCPU로 정한 이유
        - AZ 3개에 하나씩 놓으려면 최소 3대가 필요하다. 노드를 크게 하면 한 대가 죽을 때 잃는 Pod이 많아진다.
    - ai 노드
        - v2에서 4GB VM에 AI 컨테이너가 2~4.7GB를 쓰다가 메모리가 모자랐고, 모더레이션 프로세스 하나가 2.1GB까지 올라 OOM이 났다. 그래서 ai 노드는 메모리를 넉넉하게 둔다.
        - 4vCPU는 CPU requests 때문이다. ai-api 2개와 ai-worker 1개의 합이 3인데, 노드 2대에 나누면 한 노드에 ai-api 하나와 ai-worker가 같이 앉고 그때 1.75다. 2vCPU 노드는 kubelet이나 Calico가 쓰는 걸 빼면 1.5 정도라 안 들어간다.
        - 16GB로 정한 이유는 계산 때문이다. 한 노드에 올라가는 메모리 requests가 많아야 6.5Gi 정도(ai-api 3.5 + ai-worker 3)라서 32GB까지는 필요하지 않다고 봤다. 모델 크기와 임베딩 서버 위치가 아직 정해지지 않아서 이 값은 바뀔 수 있고, 모자라면 r 계열로 올린다.
- 다른 선택지
    - t 계열 : 더 싸다(AWS 문서 기준 m보다 최대 15% 정도). 하지만 위 이유로 상시 노드에는 안 쓴다.
    - c 계열 2vCPU 4GB : requests 비율에는 맞지만 메모리 여유가 없다.
    - general까지 4vCPU 16GB 같은 큰 노드를 적게 쓴다 : 노드 하나가 죽을 때 영향이 크다.
    - ai를 r 계열 4vCPU 32GB로 한다 : 메모리 여유는 크지만 계산상 필요하지 않고 노드 비용이 더 든다.
    - Graviton(arm) : 싸고 성능이 좋을 수 있지만 이미지를 전부 arm64로 만들어야 한다. AI 이미지가 arm64에서 도는지 확인하지 않았고 개발과 CI도 x86이다.
- Trade-off
    - 작은 노드는 kubelet, 로그 에이전트처럼 노드마다 깔리는 것들이 차지하는 비중이 커서 실제로 쓸 수 있는 양이 줄어든다.
    - m은 메모리가 남을 수 있다. ai는 16GB로 시작했는데, 모델과 임베딩 서버가 확정되면 모자랄 수 있다. 그때는 r 계열로 올리고 서울 리전 가격도 같이 본다.
- 감수하는 이유
    - Application 하나가 Pod 2~3개로 시작하는 규모에서는 노드가 죽었을 때 영향이 작은 쪽이 낫다.
    - 메모리 부족은 v2에서 장애로 겪었고, 메모리가 남는 건 비용만 든다.
    - 유형은 ASG의 시작 템플릿 값이라 나중에 바꾸기 쉽다. instance refresh로 노드를 하나씩 교체하면 된다.
- 참고자료 : https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html
- 참고자료 : https://learnkube.com/kubernetes-node-size

#### 노드 이미지와 가입

- AMI는 EC2 인스턴스를 띄울 때 쓰는 디스크 이미지다. Packer는 이 AMI를 코드로 만드는 도구다.
- 선택지는 두 가지였다.
    - 기본 AMI로 띄우고 부팅할 때 설치한다. 이미지를 만들 필요가 없는 대신, 노드가 뜰 때마다 설치를 하니 느리다. v2 VM이 이렇게 했고 새로 뜨는 데 6분 넘게 걸렸다. 설치가 중간에 실패하면 반쯤 설치된 노드가 남기도 한다.
    - 필요한 것을 이미지에 미리 넣는다. 부팅은 빠르고 모든 노드가 같은 이미지에서 나와서 서로 다르지 않다. 대신 이미지를 만드는 파이프라인을 우리가 유지해야 한다.
- AMI에 넣는 것은 OS, containerd, kubelet, kubeadm, 보안 패치, 노드 에이전트다. kubeReserved 같은 kubelet 설정도 여기에 넣는다.
- 이 파이프라인은 노드 업그레이드와 보안 패치에도 그대로 쓰인다. 노드를 고치지 않고 새 AMI로 바꿔 끼운다는 방식(immutable)의 기반이다.
- kubeadm join에 필요한 것
    - API 서버 주소: Control Plane 앞의 내부 NLB 주소.
    - 토큰: join 인증용 임시 토큰. kubeadm 기본 수명은 24시간이다. 새 노드가 며칠 뒤 뜰 수도 있으니 토큰을 주기적으로 새로 발급하는 작업이 필요하다. 토큰이 만료돼 있으면 새 노드는 가입하지 못하고, 증설이 조용히 실패한다.
    - CA 해시: join하는 노드가 진짜 우리 API 서버와 이야기하는지 확인하는 값.
    - 이 값들을 SSM Parameter Store에 두고 노드가 부팅할 때 읽는다. AMI에 박아 두면 토큰이 곧 만료되기 때문이다.

#### 확장과 교체

k8s에서 대규모 트래픽이 들어올때 Pod는 늘어야하는데 노드가 제 시간이 붙지 않으면 Pod마다 받아야 할 트래픽이 많아진다. 이 말은 트래픽을 온전히 받지 못한다라는 증거다

Pod는 그럼 HPA로 증가 시키면 되는거 아닌가라고 생각할 수 있지만 현실은 그리 녹록치 않다. Pod는 새롭게 증가된다. 하지만 파드도 하나의 컨테이너인데 컨테이너는 각 할당받은 리소스를 사용한다. 리소스 할당량이 부족하다면 어떡할 것인가? 새로운 Pod가 뜨려고 할때 할당량이 부족하면 Pod는 스케줄러에 의해 Pending 상태가 된다. 아니면 k8s에서 QoS Classes를 통해 Pod가 제거될 수 있다.

그렇기에 파드가 늘어날 수 있도록 노드가 붙어줘야한다. 하지만 이를 수동으로 노드를 직접 늘리게 되면 문제가 생기게 된다.

- 갑자기 트래픽이 증가했을때 대처
    - 우리는 트래픽이 늘어나는지 안늘어나는지 24시간 확인할 수 없다.
    - 4교대로 트래픽만 쳐다볼 것인가?
    - 그리고 트래픽이 갑자기 늘어나 수동으로 대처한다면 노드를 붙이는 시간동안 가용량보다 더 많은 요청을 받게되는 기존 노드들은 어떡하는가?
- 노드가 갑자기 장애가 생겼을시
    - 노드가 한대가 이유도 모르게 죽었다.
    - 우리는 이것을 어떻게 대처해야하는가?
- 이런 상황이기에 우리는 언제든지 수동으로 대처하지 않고 자동화를 하기 위해 힘쓴다.
- 그렇다면 자동화할 수 있는 도구는 있는가?
    - 존재한다
- 그렇기에 우리는 이러한 문제들을 해결하기 위해 다음과 같은 도구들을 고려한다.

#### Cluster AutoScaler

CA의 동작 방식

```yaml
CA가 리소스 부족으로 Pending 상태인 Pod 발견
->
오토 스케일링 그룹(ASG)은 적정 인스턴스 수를 계산하여 증가하도록 전달
->
오토 스케일링 그룹(ASG)는 신규 노드(인스턴스)를 생성한다.
->
kube-scheduler를 통해서 신규 노드로 Pending 상태의 파드들이 스케줄링 된다.
```

#### Cluster AutoScaler 단점

- 느린 확장속도가 문제점이 될 수 있다.
    - Cluster AutoScaler는 ASG를 통해 노드를 생성해야하는데 파드가 Pending일때 노드를 생성하게 하면 트래픽은 꾸준히 들어오고… 노드가 생성되야하는데… 노드는 아직.. 그러면 트래픽은 누가 받나?
    - 하지만 이 부분은 오버 프로비저닝 하면 가능하다.
    - “노드 가용량이 50%일때 노드 추가해줘라고 설정” = 해결이 가능하다
    - = 돈 더 내시면 됩니다
- 비 효율적인 리소스 사용
    - 약간의 리소스 부족으로 스케일 아웃이 발생할 때, 동일한 스펙의 노드가 생성되어 자원 낭비가 발생할 수 있습니다.
    - t3.large로 ASG 설정
    - 난 cpu 100m, 200mi만 필요한데
    - t3.large 만들게요 ~
    - 나머지 자원들은 그냥 사용 안해버림

#### Karpenter

<aside>
💡

ASG 없이 직접 EC2 API를 호출하여 노드를 생성하고 관리하는 기능

</aside>

- AWS로 구축된 유연한 오픈소스의 고성능 Kubernetes 클러스터 오토스케일러로, 애플리케이션 로드에 변화에 대응하여 적절한 크기의 컴퓨팅 리소스를 신속하게 실행함으로써 애플리케이션 가용성과 클러스터 효율성을 개선할 수 있습니다. 또한 Karpenter는 애플리케이션의 요구 사항을 충족하는 컴퓨팅 리소스를 적시에 제공하며, 클러스터의 컴퓨팅 리소스 공간을 자동으로 최적화하여 비용을 절감하고 성능을 개선하게 됩니다.

#### 동작 방식

```yaml
Karpenter가 리소스 부족으로 Pending 상태인 Pod 발견
-> 
새로운 Node 추가를 결정하고 배포
->
추가된 Node가 Ready 상태가 되면 Karpenter는 kube-scheduler를 대신해서 pod의 Node binding 요청 수행
```

#### Provisioner

ASG를 사용하면 실제 EC2 인스턴스를 다양한 워크로드에 맞게 비용 효율적인 인스턴스를 구성할 수가 없게 된다. 하지만 Karpenter는 컴퓨팅 리소스를 프로비저닝하는데 필요한 설정 외에 추가 사용자 지정 없이 인스턴스 유형, 영역, 아키텍처, 운영체제, 인스턴스 구매유형등의 노드 속성을 자동으로 검색합니다.

- 예시

```yaml
apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
name: default
spec:
#프로비저닝된 노드의 파라미터를 제한하는 요구 사항 
#연산자 { In, NotIn }은 값을 포함하거나 제외할 수 있도록 하기 위해 지원됨
  requirements:
    - key: node.k8s.aws/instance-type #If not included, all instance types are considered
      operator: In
      values: ["m5.large", "m5.2xlarge"]
    - key: "topology.kubernetes.io/zone" #If not included, all zones are considered
      operator: In
      values: ["us-east-1a", "us-east-1b"]
    - key: "kubernetes.io/arch" #If not included, all architectures are considered
      values: ["arm64", "amd64"]
    - key: " karpenter.sh/capacity-type" #If not included, the webhook for the AWS cloud provider will default to on-demand
      operator: In
      values: ["spot", "on-demand"]
  provider:
    instanceProfile: KarpenterNodeInstanceProfile-eks-karpenter-demo
  ttlSecondsAfterEmpty: 30  
```

#### Karpenter 단점

- 매우 유연하다는 것은 다양한 설정 옵션이 필요하다는 것
    - 이 옵션을 최적화하고 서비스에 완벽하게 적용하기 위해선 학습이 많이 필요할 수 있습니다.

참고 자료 : https://cloud.google.com/blog/ko/topics/inside-google-cloud/whats-new-google-cloud

#### Karpenter 초기에는 어땠나?

도입 초기에는 비용 절감을 위해 Spot 인스턴스를 함께 사용하면서, 중단 대응을 설정하고 검증해야 하는 부담이 있었다. EC2의 Spot 중단 알림을 EventBridge와 SQS를 통해 Karpenter에 전달하도록 구성해야 했으며, 연동이 제대로 동작하지 않으면 사전 대응 없이 노드가 중단될 수 있었다. 채팅 서비스에서는 해당 노드의 Pod가 종료되면 사용자의 WebSocket 연결도 끊기므로, 대체 노드를 생성하는 것만으로 기존 연결이 끊기는 것을 해결하기 위한 다른 방법을 찾았어야 했다.

비용 최적화를 위한 자동 노드 통합(Consolidation)도 신중하게 적용해야 했다. 장애가 없는 노드라도 워크로드를 다른 노드에 수용해 비용을 줄일 수 있다면, 실행 중인 Pod가 종료되고 다른 노드에서 다시 생성될 수 있기 때문이다. 이러한 재배치 역시 WebSocket 연결에 영향을 줄 수 있어 자동 통합을 보수적으로 적용했고, 그 결과 사용률이 낮은 일부 노드는 서비스 영향을 확인하며 수동으로 정리해야 했다.

참고 자료 : https://nyyang.tistory.com/168

#### 그렇다면 지금은 해결 됐나?

Spot 인스턴스를 함께 사용하면서 사전 대응없이 노드가 중단될 수 있다는건 여전히 존재하지만 

현재 Karpenter는 중단 알림을 받으면 대체 노드를 생성하고, 기존 노드를 drain하여 Pod가 정상 종료할 기회를 제공한다. 애플리케이션의 graceful shutdown과 함께 사용하면 진행 중인 처리와 WebSocket 연결을 정리하며 사용자 영향을 줄일 수 있다. 다만 Spot 회수까지 주어진 시간에는 제한이 있고, 기존 연결이 새 Pod로 이전되는 것은 아니므로 클라이언트 재연결과 필요한 상태 복원은 별도로 처리해야 한다.

참고 자료 : https://karpenter.sh/docs/concepts/disruption/#interruption

참고 자료 : https://hackjsp.tistory.com/79

참고 자료 : https://aws.github.io/aws-eks-best-practices/ko/karpenter/

참고 자료 : https://pswq.tistory.com/726

#### 선택

- Cluster Autoscaler가 ASG 태그를 보고 노드를 늘리고 줄인다.

이유: Karpenter는 Pod을 옮겨도 괜찮은 workload가 많고 requests가 다양할수록 이득이 큰 도구다. 우리 노드 그룹을 하나씩 대 본 결과는 이렇다.

- chat 그룹
    - consolidation은 가동 중인 노드의 Pod을 옮긴다. chat은 WebSocket 연결을 오래 잡고 있어서 Pod가 옮겨지면 연결이 모두 끊기고 재접속이 몰린다.
    - 막으려면 [karpenter.sh/do-not-disrupt를](http://karpenter.sh/do-not-disrupt%EB%A5%BC) 달거나 disruption budget을 걸어야 한다. 그러면 이 그룹에서는 Karpenter의 핵심 이점인 consolidation을 쓰지 못한다. 수명이 지나 만료되는 노드(expireAfter)는 이 설정으로도 막히지 않아서 어차피 연결이 끊긴다. ASG 방식에서도 노드를 교체할 때는 연결이 끊기지만, 교체 시점을 우리가 정한다는 점이 다르다.
- general 그룹
    - ALB 대상 그룹이 이 그룹의 ASG에 붙어 있다. ASG가 노드가 늘고 줄 때 대상을 자동으로 등록하고 해제한다.
    - Karpenter 노드는 ASG 소속이 아니라 이 자동 등록이 되지 않는다. 대신 AWS Load Balancer Controller의 TargetGroupBinding 같은 별도 방법이 필요하다.
- system 그룹
    - Karpenter 컨트롤러 자체가 이 그룹에서 돈다. 컨트롤러를 Karpenter가 만든 노드 위에 두면 그 노드가 정리될 때 컨트롤러가 같이 내려가서 노드를 다시 만들 수 없게 되므로, Karpenter 밖의 노드에 두는 것이 일반적이다.
- ai 그룹
    - 이 그룹이 Karpenter의 이점이 있는 유일한 곳이다. 특정 AZ에서 인스턴스 용량이 부족할 수 있는데, Karpenter는 후보 유형을 넓게 두면 이를 피한다.
    - 하지만 moderation 모델을 올려야 Ready가 되어서, consolidation으로 Pod이 옮겨질 때마다 모델 로딩 시간 동안 처리 능력이 줄어든다.
- 그룹 전체
    - 노드 그룹이 용도별로 고정돼 있고 requests도 정해진 값 몇 가지라서, 상황에 맞춰 노드 크기를 고르는 이점이 작다. 유형을 의도해서 고르기 때문에 여러 유형을 자유롭게 섞는 이점도 작다.
    - 워커가 최소 9대에서 시작하는 규모라서 consolidation으로 줄이는 노드 수도 적을 것으로 보인다.
- 증설 속도
    - 두 방식 모두 시간의 대부분은 EC2 시작, 부팅, join, 이미지 받기다. Karpenter가 줄이는 것은 Pending 감지와 ASG를 거치는 단계다.
- Trade-off
    - 증설이 느리다. 급증이 오면 새 Pod가 Pending인 채 몇 분을 기다릴 수 있다.
    - 비용 최적화가 약하다. 노드 유형이 그룹마다 고정이고, 줄일 때 정리(consolidation)가 없어서 Pod이 흩어져 있으면 노드가 남는다.
    - 스팟을 쓰기 어렵다. ASG의 혼합 인스턴스 정책으로 가능하지만 Karpenter만큼 유연하지 않다.
- 감수하는 이유
    - 지금 규모에서는 노드 비용 최적화의 이득이 작다. 노드 수가 수십 대가 되기 전에는 아끼는 금액이 도입하고 운영하는 비용보다 작다고 본다.
    - 이점이 있는 곳이 ai 그룹 하나 뿐이다.
    - 예약 스케일링을 Cluster Autoscaler와 같이 쓸 수 있다. 예측 가능한 시간대는 미리 올려 두고, 예측 못 한 급증만 Cluster Autoscaler에 맡길 수 있다.
- 다시 Karpenter를 고려해 볼 조건
    - 부하테스트에서 증설 지연이 SLO를 해친다는 것이 확인될 때
    - 노드 비용 비중이 커져서 consolidation이나 스팟이 필요해질 때
    - 노드 그룹이 늘어나 운영 피로도가 커질 때
- 참고자료: https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
- 참고자료: https://aws.amazon.com/ko/blogs/korea/introducing-karpenter-an-open-source-high-performance-kubernetes-cluster-autoscaler/
- 참고자료 : https://devblog.kakaostyle.com/ko/2022-10-13-1-karpenter-on-eks/
- 참고자료 : https://pswq.tistory.com/677
- 참고자료 : https://jennifersoft.com/ko/blog/kubernetes/2023-10-18-kubernetes-8/
- 참고자료 : https://josteady.tistory.com/1001

### 3.3. Namespace

NameSpace는 클러스터 리소스를 구분하고 격리하기 위해 사용하고, 현재 우리 서비스에서는 개발 환경, 스테이징 환경, 운영 환경으로 분리하였습니다.

이를 하나의 클러스터에서 환경별 네임스페이스 단위로 분리하게 되면 아래와 같은 문제가 발생할 수 있습니다. 

- Master Node Network
    - 스테이징 환경을 구성한 이유는 새로운 버전을 배포할때 장애가 발생함을 방지하기 위해 만들었다. 하지만 이는 ResourceQuota를 통해 네임스페이스 자원을 통제할 수 있지만, MasterNode의 Control Plane의 네트워크는 나눌 수 없다. 부하테스트 트래픽이 많으면 많아질수록 이를 관리하는 Control Plane은 더 많은 네트워크 통신을 해야하고, 이는 운영환경에 영향을 끼칠 수 있다.

그렇기에 팀별, 서비스별 분리를 선택해야한다. 팀별과 서비스별 장단점을 파악해보자

- Team Namespace
    - 장점
        - 타 팀에 의해 리소스가 변경되는 것을 RBAC를 통해 방지할 수 있다.
        - ResourceQuota를 통해 팀별 자원 경합을 방지할 수 있다.
    - 단점
        - 팀 내부 서비스간에 자원 경합 가능성이 있다.
        - 네트워크 정책 적용을 특별히 해줘야한다.
            - 어느 A서비스는 B서비스로만 통신하면 된다면 굳이 C서비스, D서비스에 접근할 필요는 없다. 네트워크 정책을 설정하지 않으면 파드를 통한 보안 문제가 생길 수 있다.
            - Lateral Movement
                - 측면 이동이라는 뜻으로 공격자가 최초 침투로 인해 내부 시스템들을 돌아다니며, DB나 Secret에 접근할 수 있다.
    
- Service Namespace
    - 장점
        - 서비스별로 독립된 RBAC를 적용하여, 특정 서비스 담당자만 해당 네임스페이스에 접근하게 할 수 있다.
        - 세밀한 네트워크 통신 제어
            - 예를 들면 A 서비스가 B 서비스에만 접근할 수 있도록 NetworkPolicy를 통해
            - Lateral Movement 보안 취약점을 해결할 수 있다.
    - 단점
        - 서비스가 늘어나면 늘어날 수록 관리해야할 네임 스페이스가 늘어남과 동시에 자원관리가 어려워진다.
        - 로깅이나 모니터링, 공통 시크릿을 네임스페이스마다 반복해서 주입해주어야 한다.

우리는 서비스별 접근 권한과 자원 사용 범위를 명확히 관리하기 위해 네임스페이스를 분리하기로 했다. 현재 서비스에 금융권 수준의 보안이 요구되지는 않더라도, 인지한 보안 위험을 초기 설계부터 줄일 필요가 있다고 판단했다. 서비스별로 권한, 통신, 자원 정책을 적용할 기반을 마련하고, 이에 따른 관리 복잡도의 증가를 감수하기로 한 것이다.

참고 자료 : https://boansecurity.tistory.com/178

참고 자료 : https://nomajorkorean.tistory.com/entry/k8s-naemspace-%E3%85%A1-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0

참고 자료 : https://brownbears.tistory.com/650

### 3.4. Deployment

**상시 요청을 처리하는 애플리케이션은 Deployment로, Redis같은 인메모리 저장소같은 경우에는 StatefulSet, 실행 후 종료되는 정기 작업은 CronJob으로 관리한다.**

뮤로는 애플리케이션마다 배포 주기와 필요한 처리 용량이 다르다. 인증과 자물쇠가 실제로 별도 프로그램으로 실행될때, 자물쇠 API를 배포하거나 확장할 때 인증까지 함께 교체할 이유가 없다.

**Redis는 StatefulSet으로 관리한다.**

일반 API는 교체된 Pod가 같은 역할을 수행하면 되지만, Redis는 구성에 따라 각 인스턴스의 식별자와 저장 데이터의 연결을 유지해야 한다. 따라서 Pod가 교체돼도 동일한 식별자와 저장소를 이어서 사용하도록 StatefulSet을 선택한다.

**정기 배치 작업은 CronJob과 Job으로 관리한다.**

현재 확인된 작업은 다음과 같다.

| 작업 | 실행 방식 |
| --- | --- |
| 개인화 월별 리포트 | 월별 CronJob |
| 매일 사용자 대표 장르, 질문 생성 | 일별 CronJob |
| 5분마다 Backend MySQL의 특정 컬럼 전체 조회 | 5분 주기 CronJob으로 실행할 수 있도록 작업 분리 |

배포 방식

- 구체적인 배포 방식은 4번에서 작성한다.

### **3.5. Service와 클러스터 네트워크**

#### Service

- 선택: 모든 Application은 ClusterIP Service로만 연다. 클러스터 안에서는 `<service>.<namespace>.svc.cluster.local`로 부른다. Application마다 네임스페이스가 달라서 다른 Application을 부를 때는 네임스페이스까지 쓴다(예: `ai-api.ai-api.svc.cluster.local`). 밖에서 닿아야 하는 Envoy Gateway 하나만 NodePort로 연다(3.6).
- Service 타입별 특징
    - ClusterIP
        - 클러스터 안에서만 쓰는 가상 IP다. 노드의 kube-proxy가 이 IP로 오는 요청을 Ready인 Pod들로 나눠 보낸다. DNS 이름이 붙어서 Pod IP가 바뀌어도 이름으로 부를 수 있다.
        - 장점: 만들어지는 AWS 리소스가 없고 설정이 가장 단순하다. 서비스 간 호출이 로드밸런서를 거치지 않는다.
        - 단점: VPC나 인터넷에서는 닿지 않는다.
    - NodePort
        - 모든 노드에 같은 포트(기본 30000~32767)를 열고, 그 포트로 오는 요청을 Service로 보낸다.
        - 장점: 노드 IP로 VPC 안에서 닿을 수 있어서 ALB 대상으로 쓸 수 있다. 추가 비용이 없다.
        - 단점: 포트가 모든 노드에서 열려서 보안 그룹으로 막아야 한다. 포트 번호를 직접 관리해야 한다. 노드가 ASG로 늘고 줄어서 앞에 로드밸런서가 있어야 하고, TLS나 경로 라우팅 기능은 없다.
    - LoadBalancer
        - 클라우드 컨트롤러가 Service마다 AWS 로드밸런서를 만들어 붙인다.
        - 장점: Service 하나로 외부 주소가 생긴다.
        - 단점: 서비스마다 로드밸런서가 생겨서 비용과 관리 객체가 늘고, WAF와 TLS 설정을 서비스마다 반복해야 한다. AWS Load Balancer Controller를 쓰지 않아서(3.14) ALB가 아닌 NLB나 Classic 로드밸런서가 만들어지는데, 이 둘에는 WAF를 못 붙인다.
    - Headless (clusterIP: None)
        - 가상 IP 없이 DNS가 Pod IP들을 그대로 돌려준다. StatefulSet처럼 Pod마다 이름이 필요하거나 클라이언트가 Pod을 직접 골라야 할 때 쓴다.
        - 단점: kube-proxy의 분산을 못 쓰고, Pod IP가 바뀌는 것을 클라이언트가 처리해야 한다. 우리는 Pod을 구분해서 불러야 하는 곳이 없다(3.4).
    - ExternalName
        - 클러스터 안의 이름을 외부 DNS 이름(CNAME)으로 연결한다. RDS 같은 외부 주소를 Service 이름처럼 부를 수 있다.
        - 단점: 연결된 이름과 TLS 인증서의 호스트명이 맞지 않을 수 있고, 외부 의존성이 Service 뒤에 숨어서 Git에서 한눈에 안 보인다. RDS 주소는 ConfigMap으로 넣는다(3.7).
- 이유
    - 외부 진입은 ALB 하나가 받고(3.1), Pod IP는 VPC에서 보이지 않는다(아래 CNI). 그래서 밖에서 닿아야 하는 것은 Envoy Gateway 하나뿐이고, 그것만 ALB가 노드로 보낼 수 있게 NodePort로 연다.
    - 나머지 Application은 클러스터 안에서만 호출되므로 ClusterIP로 충분하다. 가장 단순하고 AWS 리소스가 늘지 않으며, v2에서 서비스마다 내부 로드밸런서와 내부 DNS 레코드를 따로 만들던 일이 Service 하나로 끝난다.
    - LoadBalancer는 Application 8개에 로드밸런서 8개와 WAF, TLS 반복을 만든다. NodePort를 Application마다 열면 모든 노드에 열린 포트가 그만큼 늘어서 노출 면적이 커진다. Headless와 ExternalName은 쓸 일이 없다.
- Trade-off: ClusterIP만 쓰면 외부 트래픽이 Gateway 하나를 지나는 단일 경로가 되어, Gateway가 죽으면 외부 트래픽이 모두 끊긴다.
- 감수하는 이유: Gateway는 Pod 2개 이상, 별도 PriorityClass로 보호한다. 단일 경로 위험이 서비스마다 로드밸런서를 두는 비용보다 관리하기 쉽다.
- ai-api, ai-worker는 HTTPRoute를 만들지 않아서 밖에서 접근할 수 없다. v2에서는 /ai 경로로 AI가 공개돼 있었는데 v3에서는 내부 전용이 된다.
- 참고자료 : https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-15.md
- 참고자료 : https://kubernetes.io/ko/docs/concepts/services-networking/service/
- 참고자료 : https://wikidocs.net/375201
- 참고자료 : https://www.linkedin.com/pulse/load-balancing-kubernetes-srinivasa-addepalli-fqkmc/
- 참고자료 : https://kubernetes.io/ko/docs/concepts/services-networking/

#### CNI

CNI가 필요한 이유

- 지금까지 본 CoreDNS는 Service 이름을 ClusterIP로 바꿔 주고, kube-proxy는 그 ClusterIP로 보낸 요청이 실제 Pod의 IP와 포트로 전달되도록 노드에 규칙을 설정한다. 하지만 Pod IP까지 패킷이 가는 경로는 아직 없다. 이 경로, 즉 Pod 네트워크를 구성하기 위한 표준 규격이 CNI(Container Network Interface)이고, 이를 구현한 것이 CNI 플러그인이다. 플러그인은 여러 종류라서 비교해서 정한다.
- CNI 플러그인이 하는 일
    - 노드별로 사용할 Pod IP 대역을 구분해서 관리한다.
    - Pod가 네트워크에 연결되도록 인터페이스와 경로를 구성한다.
    - 서로 다른 노드의 Pod끼리 통신할 수 있게 연결한다.
    - VXLAN 같은 방식에서는 Pod 패킷을 노드 사이에 전달할 수 있는 패킷으로 캡슐화한다.
- 같은 노드: Pod끼리 노드 안의 가상 네트워크로 서로 통신한다.
- 다른 노드: 기존 노드나 라우터에 Pod IP 정보가 자동으로 등록되는 것은 아니다. 그래서 기존 물리 네트워크는 Pod IP의 경로를 모를 수 있다.
    - kube-proxy가 목적지를 Pod IP로 바꿔 주는데 왜 따로 필요하냐는 의문이 생길 수 있다. 택배로 비유하면, 택배기사인 커널은 kube-proxy가 노드에 설정한 규칙에 따라 배송지를 Service 주소에서 실제 Pod 주소로 바꾼다. 그러나 최종 배송지 주소를 아는 것과 그 주소까지 가는 경로를 아는 것은 다르다. 기존 도로로 노드 B까지는 갈 수 있지만, "이 Pod IP가 노드 B 안에 있다"는 경로 정보가 필요하고 이 설정을 CNI 플러그인이 맡는다.
- Pod 통신 방식은 크게 둘로 나뉜다.
    - 오버레이 방식: Flannel, Calico, Cilium이 지원한다. 원래 패킷을 한 번 더 감싸서 노드 사이로 보낸다.
    - 네이티브 라우팅 방식: AWS VPC CNI, Cilium 네이티브 라우팅, Calico 비오버레이가 있다. Pod에 VPC CIDR 안의 IP를 직접 주거나 라우팅 테이블로 Pod IP가 직접 통신하게 한다. DNAT와 캡슐화 없이 통신해서 네트워크 오버헤드가 줄어든다.

VXLAN과 터널링

- 캡슐화는 데이터나 기존 패킷에 바깥쪽 헤더 등을 붙여 감싸는 동작이다. 터널링은 캡슐화한 패킷을 기존 네트워크로 전달하고, 터널 끝에서 포장을 벗겨 원래 패킷을 전달하는 기술이다.
- VXLAN(Virtual eXtensible LAN)은 Pod 패킷을 노드 사이로 전달할 때 UDP 패킷 안에 한 번 더 감싸는 터널링 기술이다. 기반 네트워크가 각 Pod의 IP 대역을 알 필요가 없고, 노드 사이 통신과 터널 프로토콜이 허용되어야 한다.
    - 원본 패킷: [Pod A IP → Pod B IP]
    - 캡슐화된 패킷: [노드 A IP → 노드 B IP] [UDP + VXLAN(또는 Geneve)] [Pod A IP → Pod B IP]
- 터널링에 UDP를 쓰는 이유
    - 쿠버네티스는 기본 프로토콜로 TCP를 쓴다. TCP는 신뢰성을 보장한다. 택배 내용물이 깨지거나 손상되지 않았는지 확인하고 다시 보내는 방식이라 그만큼 느리다. UDP는 확인 없이 던지는 방식이라 TCP보다 빠르다. 웹 서버 같은 애플리케이션은 신뢰성 있는 연결이 필요해서 기본이 TCP이고, UDP를 쓰지 못하는 것은 아니다.
    - 애플리케이션의 TCP 패킷을 바깥쪽 TCP 연결로 한 번 더 감싸면 안쪽 TCP와 바깥쪽 TCP가 각각 재전송과 순서 보장을 한다. 바깥쪽에서 패킷이 유실되면 재전송으로 복구될 때까지 뒤에 도착한 데이터도 기다려야 할 수 있다. 네트워크가 느려져 패킷이 늦게 도착하면 안쪽과 바깥쪽이 서로 재전송하다가 네트워크가 멈출 수 있다(TCP Meltdown).
    - 우리는 노드 A에서 노드 B로 빨리 보내기만 하면 된다. 내용물은 볼 필요가 없고, 중간에 데이터가 깨지면 안쪽 TCP가 감지해서 다시 요청한다. 그래서 터널링은 대부분 빠르고 가벼운 UDP를 쓴다.
- 선택 : Calico 오버레이(VXLAN)를 선택한다.
    - 데이터 플레인은 Calico의 iptables 모드로 시작하고 kube-proxy를 그대로 쓴다. 이 구성으로 서비스 간 통신과 접근 정책을 만들고, 규모가 커져서 네트워크 병목이 측정되면 그 결과를 바탕으로 Calico의 eBPF 모드 전환을 검토한다.
- Calico 오버레이(VXLAN)의 특징
    - Tigera사에서 주도적으로 개발하고 있는 CNI 플러그인으로, 고성능, 고확장성, 그리고 강력한 네트워크 보안 기능을 특징으로 한다. 대규모 프로덕션 환경에서 널리 채택되고 있다.
    - Pod 간 패킷을 노드 사이 UDP(4789)로 감싸서 보낸다. VXLAN 모드에서는 BGP를 쓰지 않아서 BGP 설정이 필요 없다.
    - 장점
        - 서브넷 IP와 노드당 Pod수에 제한이 없다
        - NetworkPolicy를 지원하고, 널리 쓰여서 자료가 많다
        - 비오버레이(BGP를 이용한 직접 라우팅)를 쓰면 캡슐화 없이 패킷을 전달해서 성능이 높다. 우리는 VXLAN을 쓰므로 이 장점은 얻지 못한다.
        - 파드 간 트래픽을 제어하는 L3/L4 수준의 네트워크 정책과 보안 기능을 기본으로 내장하고 있다. L7 정책을 어디까지 지원하는지는 확인하지 못했다.
        - eBPF 모드를 지원해서 데이터 플레인을 바꾸고 성능을 높일 수 있다.
        - iptables 기반 구조를 쓰면 네트워크 문제가 생겼을 때 규칙을 따라가며 디버깅하기가 비교적 직관적이다.
    - 단점
        - 캡슐화로 성능이 조금 떨어지고 MTU를 맞춰야 한다. Pod IP가 VPC에서 안 보여서 ALB가 Pod로 바로 전달할 수 없다.
        - Flannel과 달리 설정과 구조가 복잡해서 선택한 데이터 플레인과 라우팅 구성을 이해해야 한다.
        - 기능이 많은 만큼 리소스 소모량이 높은 편이다.
    - 알아 둘 구성 요소 (VXLAN 모드에서는 BGP를 쓰지 않아서 Bird와 Confd는 쓰지 않는다. 비오버레이로 바꿀 때 필요한 개념이라 함께 정리한다)
        - Bird: 오픈소스 BGP 소프트웨어다. BGP Peer에 라우팅 정보를 전파하고 받으며, BGP Route Reflector 역할도 한다.
        - BGP Route Reflector: 노드들이 서로 peer를 맺지 않고 Route Reflector를 만들어 거기에 경로를 저장하는 방식이다. 자신이 받은 라우팅 정보를 다른 라우터에게 다시 전달한다.
            - 구조: Route Reflector 하나 아래에 노드 A, 노드 B, 노드 C가 연결된다.
        - BGP: 어떤 IP 대역에 도달하려면 어느 이웃으로 보내야 하는지를 네트워크 장비 사이에서 교환하는 라우팅 프로토콜이다. NLRI(Network Layer Reachability Information)는 목적지 네트워크의 경로와 도달 가능성 정보를 표현하는 데이터 블록이다.
            - Peer 형성: 두 라우터가 TCP 179 포트로 연결을 맺고 BGP 세션을 만든다. 179는 IANA가 BGP 전용으로 공식 할당한 포트라서 방화벽이나 보안 정책에서 BGP 트래픽만 허용하거나 차단하기 쉽다.
            - 경로 교환: 라우터들이 자신이 아는 경로를 광고한다. 각 경로에는 속성이 붙는다. NEXT_HOP은 목적지로 가려면 다음에 거칠 라우터의 IP, AS_PATH는 경로가 거쳐 온 AS 번호 목록, LOCAL_PREF는 같은 AS 안에서 쓰는 경로 선호도, MED는 이웃 AS에 여러 진입 경로 중 어느 쪽을 선호하는지 알리는 값, ORIGIN은 경로 정보의 기원(IGP, EGP, INCOMPLETE)이다.
            - 경로 선택: 목적지까지 경로가 여러 개면 AS_PATH 길이, ORIGIN, MED, eBGP 우선, IGP metric 등을 기준으로 가장 좋은 경로 하나를 고른다.
            - 경로 전파: 선택된 경로만 다른 피어에게 전달한다. 루프를 막으려고 자신이 속한 AS가 이미 경로에 있으면 폐기한다.
            - BGP는 패킷을 직접 운반하지 않는다. 라우팅 정보를 교환해서 리눅스 라우팅 테이블을 갱신하고, 실제 패킷 전달은 리눅스 커널이 한다. BGP가 컨트롤 플레인(길을 알려 준다)이고 커널이 데이터 플레인(운반한다)이다.
        - Felix: 인터페이스 관리, 라우팅 정보 관리, ACL 관리 등 여러 역할을 맡는다. calico-node Pod 안에 있고 모든 노드의 endpoint를 제공한다. 쿠버네티스 etcd 정보를 읽어 라우팅 테이블을 만들고, kube-proxy 모드(iptables, ipvs)에 따라 제어 방식이 달라진다.
        - IPAM(IP Address Management): IP 주소와 도메인 이름, 네트워크를 관리하기 위해 소프트웨어로 구현한 방법이다. 노드별로 쓸 Pod 대역을 엔지니어가 직접 정하면 대역이 모자랄 때 곤란해진다. Calico는 자체 IPAM으로 Pod에 할당할 대역을 적절하게 지정한다.
        - Confd: 경량 설정 관리 오픈소스 도구다. 데이터스토어를 감시하다가 BGP 설정이나 IPAM 정보가 바뀌면 그 값이 반영되도록 트리거 역할을 한다.
    - Calico 네트워크 모드
        - IP-in-IP: 노드 사이 파드 통신을 IP-in-IP 터널링으로 전달하는 기본 네트워크 모드다. 네트워크 인프라에 추가 요구 사항이 없어도 파드 간 통신이 되고 설치와 관리가 간편하다. 대신 터널링으로 약간의 네트워크 오버헤드와 성능 영향이 있다. 캡슐화는 VXLAN과 같지만, VXLAN은 UDP로 포장하고 IP-in-IP는 바깥쪽 IP 헤더를 추가해서 목적지 노드로 보낸다.
        - VXLAN: 위에서 설명한 UDP 캡슐화 방식이다. 우리가 선택했다.
        - Direct: 터널링이나 캡슐화 없이 패킷을 직접 라우팅한다. 아래 다른 선택지의 Calico 비오버레이에서 설명한다.
- 판단 기준
    - Pod 네트워크가 VPC IP 한도에 묶이지 않을 것. kubeadm을 고른 이유 중 하나가 Pod 네트워크를 VPC IP 한도에서 떼어 내는 것이었다. 오버레이를 쓰면 서브넷 IP가 모자라거나 노드당 Pod수가 막히는 일이 없다.
    - NetworkPolicy를 지원할 것. 3.3에서 Application마다 네임스페이스를 나누고 NetworkPolicy로 호출을 제한하기로 했다.
    - 직접 운영하는 부담이 작을 것. Control Plane까지 직접 운영하고 있다.
- 다른 선택지
    - AWS VPC CNI (kubeadm에서 그대로 사용)
        - Pod이 VPC의 IP를 직접 받는다(노드의 ENI에 붙은 보조 IP).
        - 장점
            - Pod IP가 VPC에서 보여서 ALB가 Pod으로 바로 전달(target-type ip)할 수 있다.
            - 캡슐화가 없어서 성능 손해와 MTU 문제가 없다.
        - 단점
            - 인스턴스 유형마다 ENI와 IP 수가 정해져 있어서 노드당 Pod 수가 제한되고, Pod이 늘수록 서브넷 IP가 줄어든다. 첫 번째 기준과 정반대다.
    - Calico 비오버레이(VPC 라우팅)
        - 캡슐화없이 Pod 대역을 VPC 라우팅 테이블로 보낸다.
        - 장점
            - 오버레이의 성능 손해가 없다.
        - 단점 : 노드가 ASG로 늘고 줄 때마다 경로를 관리해야 하고 노드의 source/dest check도 꺼야 한다. 운영할 것이 늘어난다.
        - 파드 통신 패킷이 출발지 노드의 라우팅 정보를 보고 원본 그대로 목적지 노드로 전달된다. 그래서 네트워크 오버헤드가 줄고 성능이 좋아진다.
        - AWS 같은 클라우드는 자체 Route Table로 경로를 관리한다. 같은 서브넷 안이면 별도 route 설정 없이 Pod 간 통신이 되지만, 서브넷이 다르면 서브넷 사이에 라우팅이 필요하다. 그런데 Pod IP에 대한 라우팅은 Route Table에서 할 수 없다.
        - 방법이 없지는 않다. AWS에서 이 모드를 쓰면 NIC에 맞지 않는 IP 패킷은 차단되므로 NIC의 Source/Destination Check를 꺼야 한다.
    - Cilium (eBPF)
        - eBPF는 커널 코드를 직접 수정하거나 재컴파일하지 않고도, 사용자가 작성한 프로그램을 커널 내의 특정 이벤트(예: 네트워크 패킷 수신/송신, 시스템 콜 발생)에 연결하여 실행할 수 있게 해주는 매우 강력한 기술이다. Cilium은 이 eBPF를 활용하여 커널 데이터 경로(datapath)에서 직접 네트워크 패킷을 효율적으로 처리하고, 보안 정책을 적용하며, 서비스 라우팅을 수행한다. 이는 전통적인 iptables 기반의 네트워크 폴리시나 서비스 프록시 방식보다 훨씬 더 뛰어난 성능과 낮은 지연 시간을 제공하며, 훨씬 더 세밀하고 동적인 제어가 가능하게 한다.
        - Cilium은 오버레이 네트워크 모드(VXLAN, Geneve)와 직접 라우팅(네이티브 라우팅) 모드를 모두 지원하며, L3/L4 레벨의 네트워크 폴리시뿐만 아니라 HTTP, gRPC, Kafka와 같은 L7(애플리케이션 계층) 프로토콜까지 인지하여 API 호출 단위의 보안 정책을 적용하거나 트래픽 가시성을 확보하는 고급 기능을 제공한다. 또한, Envoy 프록시와의 통합을 통해 서비스 메시 기능을 지원하기도 한다.
        - 장점
            - iptables나 kube-proxy를 대체할 수 있어서 Service와 정책이 많아져도 iptables 방식보다 처리 비용이 덜 늘어난다.
            - eBPF 기반의 고성능 네트워킹
            - Hubble을 통한 실시간 트래픽 관찰이 가능하다. 어떤 호출이 NetworkPolicy에 막혔는지 바로 볼 수 있다.
            - WireGuard를 통한 암호화 지원
            - 서비스 메시 기능 내장
            - 레이블과 Identity를 활용한 세밀한 정책을 쓸 수 있고, Envoy와 연계해서 HTTP 메서드, 경로 같은 L7 조건도 제어할 수 있다.
            - 환경에 따라 오버레이와 네이티브 라우팅 중 고를 수 있다.
        - 단점
            - 최신 리눅스 커널이 필요하다. 공식 문서 기준으로 5.10 이상이다(RHEL 8.10은 4.18). AMI를 우리가 만들어서 맞출 수는 있지만 노드 이미지가 커널 버전에 묶인다.
            - eBPF라서 장애 때 iptables 규칙처럼 눈으로 따라가며 원인을 찾기 어렵다.
            - 위의 L7 정책, kube-proxy 대체, 서비스 메시는 우리 규모(Application 8개)에서는 필요한 문제가 아니다.
            - 알아야 할 개념이 많다(eBPF, BPF Map, Identity, 라우팅 모드 등).
            - L7 정책을 적용하면 Envoy 프록시를 거치는 처리 비용이 생길 수 있다.
            - eBPF를 써도 VXLAN 모드에서는 추가 헤더와 터널 처리 비용이 생긴다.
        - 네트워크 모드
            - 오버레이 모드: 원본 Pod 패킷을 VXLAN(또는 Geneve)으로 캡슐화해 목적지 노드로 보낸다. 기반 네트워크가 각 Pod의 IP 대역을 알 필요가 없고, 노드 사이 통신과 터널 프로토콜이 허용되어야 한다. 장점은 기반 네트워크에 Pod CIDR 경로를 설정할 부담이 적다는 것이고, 단점은 추가 헤더로 유효 MTU가 줄고 캡슐화와 역캡슐화 비용이 든다는 것이다.
            - 네이티브 라우팅 모드: Pod에 VPC CIDR 안의 IP를 직접 주거나 라우팅 테이블로 Pod IP가 직접 통신하게 한다. 캡슐화 없이 목적지 Pod IP의 경로에 따라 노드 사이로 전달된다.
        - kube-proxy를 대체하면 좋은 점
            - 기존 kube-proxy는 쿠버네티스 API 서버를 감시하며 Service와 Endpoints(Pod IP 목록)의 변경을 받아 iptables 규칙으로 바꿔 노드에 적용한다. 서비스나 Pod가 많아지면 iptables 규칙이 선형으로 늘고, 패킷이 처리될 때마다 수많은 규칙을 순서대로 거쳐서 대규모 환경에서 지연 시간이 급격히 늘 수 있다.
            - eBPF는 key-value 방식의 BPF Map 데이터를 써서 수만 개의 서비스 중에서도 목적지를 단번에 찾는다. 그래서 iptables 방식처럼 규칙을 위에서부터 하나씩 검사하지 않는다.
        - NetworkPolicy 지원 범위: 쿠버네티스 기본 NetworkPolicy와 Cilium 전용 정책인 CiliumNetworkPolicy, CiliumClusterwideNetworkPolicy를 지원한다. 계층별 제어 기준은 다음과 같다.
            - L3: IP, CIDR, Pod의 Identity 등을 기준으로 한다. 예를 들어 frontend에서 backend로의 통신을 허용한다.
            - L4: TCP, UDP 같은 프로토콜과 포트를 기준으로 한다. 예를 들어 TCP 8080만 허용한다.
            - L7: HTTP 메서드, 경로 등을 기준으로 한다. 예를 들어 GET /api만 허용한다.
        - Hubble: Cilium과 eBPF를 기반으로 네트워크 트래픽을 관측하는 도구다. 어떤 Pod와 Service가 통신하는지, 트래픽이 허용됐는지 차단됐는지, 연결 실패가 있었는지를 확인할 수 있다.
    - Flannel
        - CoreOS(현재는 Red Hat의 일부)에서 개발한 CNI 플러그인으로, 단순성과 설정 용이성을 최우선으로 한다. 주로 소규모 클러스터나 학습용 환경, 또는 복잡한 네트워크 정책이 필요 없는 단순한 파드 간 통신 요구사항을 가진 환경에 적합하다.
        - 가장 일반적인 동작 방식은 VXLAN(Virtual Extensible LAN) 터널링 기술을 사용하여 노드 간에 가상의 L2 오버레이 네트워크를 구축하는 것이다. 이 가상 네트워크 위에 파드들이 배치되어 서로 통신하게 된다. VXLAN은 UDP 패킷으로 원래의 이더넷 프레임을 캡슐화하여 전송하므로, 기존 L3 네트워크 인프라 위에서도 L2 연결성을 제공할 수 있다. Flannel은 etcd나 쿠버네티스 API 서버를 백엔드 스토어로 사용하여 각 노드에 할당된 파드 IP 대역(CIDR) 정보와 서브넷 정보를 공유하고, 이를 바탕으로 라우팅 정보를 관리한다.
        - Flannel은 라우팅 전달 및 통신을 위해 TCP 데이터를 다른 네트워크 패킷으로 캡슐화 시킬 수 있는 오버레이 네트워크 모드이며 UDP, Vxlan, AWS VPC 및 GCE와 같은 네트워크 프로토콜을 지원한다.
        - 하는 일: 노드별 Pod 대역을 관리하고, Pod 네트워크(인터페이스와 경로)를 구성하고, 서로 다른 노드의 Pod끼리 통신할 경로를 제공한다. VXLAN을 쓰면 Pod 패킷을 노드 사이로 전달할 수 있게 캡슐화한다.
        - 네트워크 구성 방식으로 host-gw와 VXLAN이 있다. 그 밖의 방식은 아직 실험적이라 배제했다. Flannel GitHub 저장소는 VXLAN을 권장한다. host-gw는 성능 향상을 원하고 인프라가 이를 지원하는 숙련된 사용자에게 권장되며 일반적인 클라우드 환경에서는 쓸 수 없다고 적고 있다. 그래서 VXLAN만 살펴봤다.
        - 장점
            - 가장 단순하고 가벼운 CNI 플러그인이다.
            - 클러스터 설치 직후 별도의 설정 없이도 파드 간 통신이 가능하며, 복잡한 네트워크 튜닝이 필요하지 않다.
        - 단점
            - NetworkPolicy를 지원하지 않는다. 두 번째 기준에 맞지 않는다.
            - 정책 컨트롤러를 별도로 구성해야 한다.
            - 기본(VXLAN) 설정은 트래픽을 암호화하지 않는다. WireGuard 백엔드로 암호화할 수는 있다.
            - WireGuard로 암호화하더라도 노드를 추가하거나 바꾼 뒤에 통신이 정상인지 확인해야 하고, 막힌 것이 정책 때문인지 암호화 터널 문제인지 가려야 한다. 관리 대상이 늘고 복잡해진다.
            - 대규모 트래픽 처리나 보안이 중요한 프로덕션 환경에는 적합하지 않다.
            - 다중 서브넷 분리 메커니즘의 부재, 상위 어플리케이션 설계에 대한 의존성이 높기 때문에, 유연성에 대한 요구사항이 낮은 컨테이너 클러스터에만 사용 가능하다.
        - 정리: Flannel은 Pod 간 네트워크 연결을 단순하게 구성하는 데 강점이 있다. 다만 네트워크 정책과 암호화까지 필요한 환경에서는 추가 구성과 운영 부담을 고려해야 한다.
- CNI 플러그인 주요 비교표 (성능, 확장성 칸은 참고자료의 일반적인 비교이고 우리 환경에서 측정한 값이 아니다)

| 특징 | Flannel (플란넬) | Calico (칼리코) | Cilium (실리움) |
| --- | --- | --- | --- |
| 주요 개발사 | CoreOS (현 Red Hat) | Tigera | Isovalent (주요 기여자 다수) |
| 네트워킹 방식 | L2/L3 오버레이 (주로 VXLAN) | L3 라우팅 (BGP 선호), 오버레이 (VXLAN, IP-in-IP) 지원. 우리는 VXLAN | L3/L4 네이티브 라우팅, 오버레이 (VXLAN, Geneve) |
| 성능 | 중간 (VXLAN 캡슐화 오버헤드) | 높음 (순수 L3 라우팅 시 오버헤드 적음) | 매우 높음 (eBPF 기반 커널 데이터 경로 최적화) |
| 네트워크 폴리시 | 지원 안 함 (Canal 등으로 Calico와 통합 사용) | 매우 강력하고 유연 (자체 엔진, iptables/eBPF) | 매우 강력하고 유연 (eBPF, L7 정책 지원) |
| 주요 특징 | 단순성, 쉬운 설정, 경량 | 고성능, 확장성, 강력한 보안 (네트워크 폴리시) | eBPF 기반, 고성능, 고급 보안, 서비스 메시 통합 가능성 |
| IPAM | host-local, Kubernetes API 등 | host-local, Calico IPAM, Kubernetes API 등 | host-local, Kubernetes API, Cilium IPAM (ENI 등) |
| 암호화 지원 | 기본은 없음 (WireGuard 백엔드로 가능) | WireGuard*, IPsec (CNI Chaining) | WireGuard*, IPsec* |
| 운영 복잡성 | 낮음 | 중간 (BGP 모드는 높음. VXLAN 모드는 BGP 설정이 필요 없음) | 중간 ~ 높음 (eBPF 및 커널 버전 의존성) |
| 확장성 | 중간 (대규모 클러스터에서는 BGP 기반 솔루션 대비 불리) | 높음 (BGP 기반으로 대규모 클러스터 지원) | 매우 높음 (eBPF의 효율성) |
| 커널 의존성 | 낮음 (기본적인 커널 모듈로 동작) | 낮음 (iptables 모드), eBPF 모드 시 커널 버전 요구 | 높음 (eBPF 지원하는 최신 커널 필요, 공식 문서 기준 5.10 이상) |
| 주요 사용 사례 | 개발/테스트, 소규모 클러스터, 단순한 네트워크 요구 | 프로덕션, 대규모 클러스터, 강력한 보안 요구, 고성능 요구 | 고성능/저지연 요구, 고급 보안(L7), 서비스 메시 환경 |
| K3s 기본 CNI | 예 (주로 사용됨) | 아니요 (설치 가능) | 아니요 (설치 가능) |
- 표의 * 표시: WireGuard와 IPsec의 지원 상태(베타, 정식)는 버전마다 달라서 각 문서에서 확인이 필요하다.

- 판단 기준별 결과

| 방식 | VPC IP 한도에 묶이지 않음 | NetworkPolicy 지원 | 직접 운영하는 부담 |
| --- | --- | --- | --- |
| AWS VPC CNI | 아니요 | (평가 안 함) | (평가 안 함) |
| Calico 오버레이(VXLAN) | 예 | 예 | 중간 |
| Calico 비오버레이 | 예 | 예 | 높음 (경로 관리, source/dest check) |
| Cilium | 예 | 예 | 높음 (커널 5.10 이상, eBPF 디버깅) |
| Flannel | 예 | 아니요 | 낮음 |
- 이유
    - VPC CNI는 첫 번째 기준, Flannel은 두 번째 기준에서 빠진다. 비오버레이는 경로 관리가 늘어서 뺐다.
    - 남는 것은 Calico 오버레이와 Cilium이다. 두 가지 모두 앞의 두 기준을 만족해서 차이는 세 번째 기준과 필요한 기능이다.
        - 우리 NetworkPolicy는 3.3에서 정한 대로 네임스페이스 사이에서 오는 호출만 허용하는 L3/L4 수준이라 Cilium의 L7 정책이 필요 없다.
        - kube-proxy(iptables)가 느려지는 것은 Service와 규칙이 아주 많아졌을 때이고, 우리는 Application 8개라서 아직 그 문제가 없다. Cilium이 푸는 문제가 지금 규모에는 없다.
        - 커널 5.10 이상과 eBPF를 다루는 부담이 새로 생긴다. Control Plane까지 직접 운영하는 지금, 필요 없는 기능을 위해 운영할 것을 늘리지 않는다.
    - 오버레이의 단점인 성능과 MTU는 측정해서 조정할 수 있지만, 서브넷 IP 고갈과 노드당 Pod 수 제한은 규모가 커진 뒤에는 되돌리기 어렵다.
    - 데이터 플레인은 Calico의 iptables 모드와 kube-proxy로 시작한다. iptables 때문에 네트워크가 느려진다는 관측은 아직 없고(v3는 측정 전이다), 우리 규모에서 eBPF 기반 성능 최적화를 먼저 할 이유가 없다. 병목이 확인되면 측정 결과를 바탕으로 Calico의 eBPF 모드 전환을 검토한다.
- Trade-off
    - 오버레이는 캡슐화로 약간의 성능 손해(측정하지 않았다)와 MTU 설정이 생기고, Pod IP가 VPC에서 보이지 않아 ALB가 노드의 NodePort로 보낸다. 그 뒤를 kube-proxy와 Gateway가 맡아서 경로가 한 번 늘어난다. 이 영향이 3.6의 구조를 정했다.
    - 3.3에서 기본 거부로 NetworkPolicy를 걸어서, 허용 규칙을 빠뜨리면 정상 호출이 막힌다. Cilium의 Hubble 같은 도구가 없어서 어떤 호출이 막혔는지 찾기가 더 어렵다. Calico에서 막힌 호출을 어떻게 확인하는지는 확인하지 않았다.
    - CNI는 운영 중에 바꾸기 어렵다. 나중에 Cilium이 필요해지면 옮기는 비용이 크다.
- 감수하는 이유
    - 성능 손해는 부하테스트로 재서 조정하면 된다. 오버레이 포트(UDP 4789)를 보안 그룹에서 열고 MTU를 맞춘다.
    - 정책 디버깅은 임시 스테이징에서 NetworkPolicy를 적용해 보면서 허용 목록의 빠진 호출을 먼저 찾고, 막힌 호출을 확인하는 방법도 이때 정한다.
    - 지금 규모에서 Cilium의 이점은 작고 바꾸는 비용은 크지만, 아래 조건이 보이면 바꾸는 것을 다시 검토한다.
- Cilium을 다시 고려해 볼 조건
    - Service가 수백 개로 늘어 kube-proxy(iptables)가 한계를 보일 때
    - 서비스 사이 호출을 HTTP 경로나 메서드 단위로 제한해야 할 때
    - NetworkPolicy 디버깅이 반복해서 문제가 되어 트래픽 관찰 도구가 필요할 때
- Calico eBPF 모드 전환을 검토할 조건
    - 트래픽과 서비스 규모가 늘어 네트워크 병목이 측정으로 확인될 때
- 참고자료 : https://kubernetes.io/ko/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/
- 참고자료 : https://docs.aws.amazon.com/ko_kr/eks/latest/userguide/managing-vpc-cni.html
- 참고자료 : https://docs.cilium.io/en/stable/operations/system_requirements/
- 참고자료 : https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-22.md
- 참고자료 : [https://velog.io/@lee_nah/CNI-종류-분석-Calico-vs.-Cilium-vs.-Flannel](https://velog.io/@lee_nah/CNI-%EC%A2%85%EB%A5%98-%EB%B6%84%EC%84%9D-Calico-vs.-Cilium-vs.-Flannel)
- 참고자료 : https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE08767161
- 참고자료 : https://www.cncf.co.kr/ebook/kubernetes/part-3-mastering-core-kubernetes-objects/chapter-8-service-discovery-and-networking/8-1-kubernetes-networking-basics/8-1-3-container-network-interface-cni/
- 참고자료 : Linux iptables 기본부터 중급까지
- 참고자료 : [https://rldnjsdlsi.tistory.com/entry/CKA-CNI-선택-및-설치-Flannel-vs-Calico](https://rldnjsdlsi.tistory.com/entry/CKA-CNI-%EC%84%A0%ED%83%9D-%EB%B0%8F-%EC%84%A4%EC%B9%98-Flannel-vs-Calico)
- 참고자료 : https://yskko.tistory.com/116
- 참고자료 : https://www.cncf.co.kr/ebook/kubernetes/part-3-mastering-core-kubernetes-objects/chapter-8-service-discovery-and-networking/8-1-kubernetes-networking-basics/
- 참고자료 : https://kubernetes.io/ko/docs/reference/networking/service-protocols/#protocol-tcp
- 참고자료 : https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/
- 참고자료 : https://github.com/flannel-io/flannel/blob/master/Documentation/backends.md#backends
- 참고자료 : https://peterica.tistory.com/284
- 참고자료 : [https://velog.io/@200ok/Kubernetes-K8S-Flannel-CNI-PAUSE-컨테이너-동작원리-이해하기](https://velog.io/@200ok/Kubernetes-K8S-Flannel-CNI-PAUSE-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EB%8F%99%EC%9E%91%EC%9B%90%EB%A6%AC-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
- 참고자료 : https://themapisto.tistory.com/267
- 참고자료 : https://hackjsp.tistory.com/62
- 참고자료 : https://themapisto.tistory.com/269
- 참고자료 : https://kubernetes.io/ko/docs/setup/best-practices/cluster-large/
- 참고자료 : [https://tech.osci.kr/쿠버네티스-네트워크-calico/](https://tech.osci.kr/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC-calico/)
- 참고자료 : https://naver-alaax.tistory.com/32
- 참고자료 : https://themapisto.tistory.com/327
- 참고자료 : [https://tech.ktcloud.com/entry/eBPF-기반의-강력한-쿠버네티스-네트워킹-Cilium-CNI-소개](https://tech.ktcloud.com/entry/eBPF-%EA%B8%B0%EB%B0%98%EC%9D%98-%EA%B0%95%EB%A0%A5%ED%95%9C-%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%82%B9-Cilium-CNI-%EC%86%8C%EA%B0%9C)
- 그림 출처 : https://mokpolar.tistory.com/64?pidx=0 (Calico 구성도)
- 그림 출처 : https://cilium.io/blog/2024/08/19/hubble-for-network-security-and-observability-part-2/ (Hubble 화면)

### **3.6. Gateway API / Ingress**

- 선택 : Gateway API를 쓰고 구현체는 Envoy Gateway다. 예전 방식인 Ingress는 쓰지 않는 것으로 결정했다. GateAPI가 Ingress의 후속 표준이고, Envoy Gateway가 ingress controller가 하던 일을 한다. edge 네임스페이스에 Gateway를 두고 Envoy 데이터 플레인은 NodePort Service 하나로 연다. Envoy Pod은 general 노드에 2개 이상 둔다. 각 팀의 HTTPRoute가 호스트와 경로를 보고 자기 Service로 보낸다.

Ingress와 Gateway API 비교

- Ingress
    - 인그레스는 URI, 호스트네임, 경로 등과 같은 웹 개념을 이해하는 프로토콜 인지형(protocol-aware configuration) 설정 메커니즘을 이용하여 HTTP (혹은 HTTPS) 네트워크 서비스를 사용 가능하게 한다. 쿠버네티스 API를 통해 정의한 규칙에 기반하여 트래픽을 다른 백엔드에 매핑할 수 있게 해준다.
    - 쿠버네티스는 공식적으로 인그레스 대신 게이트웨이 사용을 권장한다. 인그레스 API는 동결된 상태로, 더 이상 개발되지 않으며, 앞으로 변경이나 업데이트가 이루어지지 않는다.
    - 단일 YAML 파일에 호스트/경로 규칙을 정의하므로 설정 복잡도가 낮다. 따라서 단순한 웹 애플리케이션 서비스 노출이 필요할 때와 도메인별/경로별로 쿠버네티스 내부 Service로 가볍고 빠르게 연결만 하면 될 때 유리하다.
- Gateway API
    - 게이트웨이 API는 확장 가능하고 역할 지향적이며 프로토콜을 인식하는 구성 메커니즘을 사용하여 네트워크 서비스를 제공한다.
    - 핵심 장점
        - 역할 기반 관리 : 인프라 관리자는 Gateway를 설정하고, 개발자는 HTTPRoute를 통해 본인 서비스의 라우팅만 관리한다.
        - 표준화된 기능 : Ingress에서는 Annotation으로 처리하던 Header 조작, 트래픽 미러링, 가중치 기반 분산(Canary) 등이 API 자체 표준 기능으로 포함되었다.
        - 유연한 프로토콜 지원 : HTTP 뿐만 아니라 gRPC, TCP, UDP 라우팅을 더 직관적으로 지원한다.
        - 공유 및 재사용 : 하나의 Gateway를 여러 개의 네임스페이스에 있는 HTTPRoute가 공유할 수 있다.
        - 미래 지향성 : 향후 서비스 메시와의 통합까지 고려하는 아키텍처이다.
- 이유
    - Ingress는 클러스터 관리자, 인프라 엔지니어, 애플리케이션 개발자 모두 동일한 Ingress YAML 매니페스트를 수정해야 한다. 또한 고급 기능(카나리 트래픽 분할, 속도 제한, URL 재작성)을 사용하려면 비표준 벤더 어노테이션이 필요하다. Gateway API는 인그레스 하나가 하던 일을 세 리소스로 나눈다. 팀마다 게이트웨이는 하나만 두고 팀마다 HTTPRoute만 만들어 붙이면 된다.
    - 오버레이라서 ALB가 Pod로 직접 못 가므로 클러스터 안에서 호스트와 경로로 나눠 줄 진입점이 필요하다.
    - 팀별 경로 소유와 표준 API를 얻는다. Envoy 한 곳이 죽는 위험은 Pod 수, 우선순위, 자원을 따로 잡아서 줄인다. 구현체를 바꾸더라도 Gateway API 표준이라 HTTPRoute는 그대로 쓸 수 있다.

Gateway API 컨트롤러 비교

- 컨트롤러별 특징
    - Cilium Gateway API
        - Cilium이 데이터 플레인 안에서 처리한다. 별도 프록시 Pod 없이 쓸 수 있다.
        - 단점: Cilium 공식 문서가 kube-proxy를 Cilium으로 대체하는 설정을 전제로 적고 있다. Cilium Gateway API는 Cilium CNI 자체의 eBPF 데이터 플레인 및 내장 Envoy 프록시와 긴밀히 결합되어 작동하도록 설계되어 있다. 따라서 Cilium을 CNI로 쓰지 않고 Calico 위에서 Cilium Gateway API를 올리게 되면, Cilium의 핵심 장점인 Zero kube-proxy나 eBPF 기반의 고성능 패킷 처리 및 Identity 연동 등의 이점을 온전히 누리기 어렵다. 우리 서비스는 CNI로 Calico를 선택했기 때문에 적합하지 않다.
    - Istio gateway
        - Gateway API를 지원하고 서비스 메시와 같이 쓸 수 있다. 장점: mTLS, 세밀한 트래픽 제어.
        - 단점: 메시까지 같이 들어오는 무거운 선택이다. 우리는 서비스 메시(mTLS)를 쓰지 않기로 했다.
    - Traefik
        - Gateway API를 지원하는 범용 프록시다. 장점: 설치가 간단하고 대시보드가 있다. 널리 쓰인다.
        - 단점: 원래 설정 방식이 Traefik 자체 CRD(IngressRoute)와 미들웨어 중심이라, 쓰다 보면 표준이 아닌 쪽으로 기울기 쉽다.
    - NGINX Gateway Fabric
        - F5 NGINX가 Gateway API용으로 만든 구현체다. v2에서 NGINX를 써 봐서 낯설지 않다.
        - 단점: 커뮤니티가 유지하던 ingress-nginx와 별개 프로젝트이고 비교적 새롭다. 설정을 Gateway API 리소스로 쓰기 때문에 nginx.conf를 아는 것이 큰 도움이 되지는 않는다.
    - Envoy Gateway
        - Envoy 프록시를 데이터 플레인으로 쓰고 Gateway API를 중심으로 만든 프로젝트다. Gateway를 만들면 컨트롤러가 Envoy Deployment와 Service를 만들어 준다.
        - 장점: 표준 HTTPRoute로 헤더 조작과 가중치 분산을 쓰고, 표준에 없는 기능(재시도, 타임아웃, 서킷 브레이커, JWT, CORS 등)은 BackendTrafficPolicy, ClientTrafficPolicy, SecurityPolicy 같은 정책 리소스로 붙인다. 어노테이션을 쓰지 않는다. WebSocket도 지원한다.
        - 단점: 1.0 정식 출시 이후 얼마 안 된 프로젝트라 자료와 운영 경험이 오래 쓰인 Ingress 컨트롤러보다 적다.
- 이유
    - Cilium, Istio는 위의 설명 그래도 우리의 서비스에 적합하지 않다고 판단했다.
    - Envoy Gateway, Traefik, NGINX Gateway Fabric이 남는다. 셋 다 기준 안에 있고, 아직 우리 서비스로 돌려 본 것이 없어서 기능 차이로 단정할 수는 없다.
    - 이 중에서 Envoy Gateway를 고른 이유는 Gateway API를 중심으로 만든 프로젝트라서다. 표준 리소스 하나로 라우팅을 쓰고, 표준 밖의 기능도 정해진 정책 리소스로 붙여서 설정 방식이 하나로 모인다. Traefik은 자체 CRD 쪽으로, NGINX Gateway Fabric은 NGINX 설정을 아는 것이 도움이 되지 않는다는 점에서 우리에게 줄 이득이 작다고 봤다.
- Trade-off
    - 표준에 없는 기능은 Envoy Gateway 전용 정책 리소스로 쓴다. 구현체를 바꾸면 HTTPRoute는 그대로 쓸 수 있지만 정책 리소스는 다시 써야 한다.
    - 자료와 운영 경험이 적어서 문제가 생기면 공식 문서와 이슈에서 직접 찾아야 한다.
    - 모든 외부 트래픽이 Envoy를 지나서 Envoy가 중요한 단일 경로가 된다.
- 감수하는 이유
    - 라우팅은 표준 HTTPRoute로만 쓰고 정책 리소스는 타임아웃과 재시도처럼 꼭 필요한 것에만 쓴다. 그러면 구현체를 바꿀 때 다시 쓸 양이 작다.
    - 스테이징에서 chat의 WebSocket 유지, 롤링 업데이트 중 끊김, 정책 리소스로 건 타임아웃이 동작하는지 확인한다. 안 맞으면 Traefik이나 NGINX Gateway Fabric을 다시 고려한다.

- 참고자료 : https://kubernetes.io/ko/blog/2025/11/11/ingress-nginx-retirement/
- 참고자료 : https://kubernetes.io/ko/docs/concepts/services-networking/ingress/
- 참고자료 : https://kubernetes.io/docs/concepts/services-networking/gateway/
- 참고자료 : https://kubernetes.io/ko/docs/concepts/services-networking/ingress-controllers/
- 참고자료 : https://hnm1.tistory.com/entry/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-Ingress-vs-API-Gateway-%EC%B0%A8%EC%9D%B4%EC%A0%90-%EC%99%84%EB%B2%BD-%EC%A0%95%EB%A6%AC-2026%EB%85%84-%EC%B5%9C%EC%8B%A0
- 참고자료 : https://tech.ktcloud.com/entry/2026-05-ktcloud-kubernetes-ingress-gateway-%EC%A0%84%ED%99%98-%EB%B6%84%EC%84%9D
- 참고자료 : https://www.linkedin.com/pulse/kubernetes-ingress-controller-vs-gateway-api-kulbhushan-bhalerao-pweae/
- 참고자료 : https://daleseo.com/kubernetes-gateway-api/
- 참고자료 : https://news.hada.io/topic?id=30262
- 참고자료 : https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/
- 참고자료 : https://nuguni.tistory.com/83

외부 진입

- 선택: 인터넷 쪽은 ALB 하나가 받는다. 대상 그룹(instance 유형, 포트는 Envoy의 NodePort)을 general ASG에 붙이고, TLS는 ALB에서 ACM 인증서로 끝낸다.
- 이유
    - WAF를 붙일 수 있다. 회원가입 API 폭주 같은 공격은 요청 제한 규칙으로 앞에서 걸러 낸다.
    - 대상 그룹이 ASG에 붙어 있으면 노드가 늘고 줄 때 ASG가 대상을 알아서 등록하고 해제한다. 그래서 AWS Load Balancer Controller를 설치하지 않아도 된다.
    - ACM은 인증서 갱신을 AWS가 해 줘서 cert-manager가 필요 없다.
- 다른 선택지
    - NLB가 TCP로 받아 Envoy에서 TLS를 끝낸다. 인증서는 cert-manager가 발급한다.
    - 서비스마다 ALB를 둔다.
    - CloudFront 앞단.
- Trade-off
    - NLB는 지연이 낮고 WebSocket에 유리하지만 WAF를 붙일 수 없고 TLS 인증서를 클러스터 안에서 직접 관리해야 한다.
    - 서비스마다 ALB를 두면 장애와 설정 변경 영향이 서비스별로 나뉘지만 비용과 관리 객체가 서비스 수만큼 늘고 WAF 규칙도 반복한다.
    - 공용 ALB 하나는 관리가 편하지만 ALB idle timeout 같은 설정을 서비스별로 못 정하고, ALB 장애가 전체에 영향을 준다.
    - NodePort를 한 번 더 거치는 경로가 늘어난다.
- 감수하는 이유: 우리 서비스는 WAF로 막아야 할 공격을 실제로 겪었다. ALB가 그 문제를 가장 직접적으로 해결한다. ALB 장애는 AWS가 관리하는 영역이고 3 AZ에 걸쳐 있어서 우리가 직접 겪을 가능성은 낮다고 본다.

NodePort를 쓰는 이유와 노출 범위

- 선택: 앱 Service는 모두 ClusterIP이고, NodePort는 Envoy 데이터 플레인 Service 하나에만 쓴다. 노드 보안 그룹은 이 포트를 ALB의 보안 그룹에서 오는 트래픽에만 연다.
- 이유
    - ClusterIP는 노드의 kube-proxy 규칙으로만 존재하는 가상 IP라 클러스터 밖에 있는 ALB가 닿을 수 없다.
    - Pod IP로 바로 보내는 방법은 Pod IP가 VPC에서 라우팅되어야 쓸 수 있는데, 오버레이라서 안 된다(3.5).
    - 그래서 ALB가 닿을 수 있는 주소는 노드 IP뿐이고, 노드에서 클러스터 안으로 들어가는 방법이 NodePort다. type이 LoadBalancer여도 NodePort가 같이 만들어진다.
    - NodePort는 기본으로 모든 노드의 모든 IP에서 열린다. 그래서 ALB를 거치지 않고 노드 IP로 이 포트에 바로 오는 요청은 WAF와 admin 403 규칙을 지나치게 된다. 노드를 private 서브넷에 두는 것과 보안 그룹 제한으로 이 경로를 닫는다.
    - externalTrafficPolicy가 Cluster이면 ALB가 Envoy Pod이 없는 노드로 보내도 kube-proxy가 Envoy가 있는 노드로 넘겨 준다. 그래서 general 노드 전부가 정상 대상이 되고, ASG가 노드를 늘리고 줄여도 대상 그룹 구성이 단순하다. 이 경우 패킷의 출발지 주소가 노드 IP로 바뀌는데, 클라이언트 IP는 어차피 X-Forwarded-For로 받는다.
- 다른 선택지
    - externalTrafficPolicy를 Local로 둔다. 요청을 받은 노드 안의 Pod으로만 보내서 홉이 하나 줄고 출발지 IP가 유지된다. 다만 그 노드에 Ready인 Envoy Pod이 없으면 패킷이 버려지므로, ALB 헬스체크가 Envoy가 없는 노드를 실패로 보고 빼도록 해야 한다.
    - NLB와 AWS Load Balancer Controller로 Pod에 직접 전달한다. Pod IP가 VPC에서 라우팅되는 CNI가 전제라서 3.5의 선택과 맞지 않는다.
    - kube-proxy의 nodePortAddresses로 NodePort를 여는 노드 IP를 제한한다. 보안 그룹과 같은 효과를 내는 두 번째 방어선으로 쓸 수 있다.
- Trade-off
    - NodePort는 노드 전체에 포트가 열려서 보안 그룹이 이 노출을 막는 유일한 장치가 된다. 규칙이 잘못되면 WAF를 우회하는 경로가 생긴다.
    - Cluster 정책은 홉이 하나 늘 수 있고, 노드 사이를 오버레이로 한 번 더 지난다.
    - Local은 홉은 줄지만 Envoy Pod 배치와 헬스체크 설정에 따라 일부 노드로 간 요청이 실패한다. 설정을 틀리면 그대로 장애가 된다.
- 감수하는 이유: Envoy 앞단의 노드 홉 하나는 대상 그룹을 단순하게 두는 이점이 더 크다고 본다. 보안 그룹 규칙은 Terraform에 있어서 PR로 검토된다..

### 3.7. ConfigMap / Secret

**민감하지 않은 정보는 ConfigMap, 민감한 정보는 Vault로 관리한다.**

Kubernetes Secret의 값은 Base64로 인코딩해 표현되지만, 이는 암호화가 아니므로 조회 권한을 획득하면 원래 값을 확인할 수 있다. 따라서 민감한 값들은 외부 시크릿 저장소에 보관하고, 민감하지 않은 값(bucket, db_port등)은 ConfigMap으로 관리한다. 

#### AWS Secrets Manager

- AWS 관리형이고 IAM과 IRSA로 경로별 접근을 나눈다. CloudTrail로 누가 읽었는지 남고, 값의 버전이 관리되고, RDS 비밀번호를 정해진 주기로 바꿔 주는 로테이션이 있다. 운영할 서버가 없다.
- 단점: 로테이션은 비밀번호를 주기적으로 바꾸는 것이고, 요청마다 새 DB 계정을 만들어 짧게 쓰고 없애는 방식(동적 시크릿)은 없다. 시크릿 개수와 호출 수에 따라 과금된다. AWS에 묶인다.

#### ESO

외부 시크릿 관리 시스템의 비밀 정보(API 키, 데이터베이스 패스워드 등)를 쿠버네티스(K8s) 클러스터 내부의 기본 K8s Secret 형태로 자동 주입해주는 오픈소스 프로젝트이다.

VSO도 고려했지만, **비밀값 동기화 도구가 종속적으로 묶이지 않도록 ESO를 선택했다.**

#### Vault vs Infisical vs OpenBao

#### Vault

민감정보를 중앙에서 관리하는 비밀 관리 플랫폼으로 애플리케이션 코드나 설정 파일에 흩어진 민감한 값들을 Vault에 집중해 보안성과 관리 효율성을 높입니다.

#### **장점**

- **강력한 보안:** 민감한 데이터를 암호화하여 저장하고 접근 제어
- **다양한 통합:** 클라우드 환경 및 서드파티 인증 시스템과 원활하게 통합
- **동적 비밀 관리:** 자격 증명의 수명 주기를 자동화
- **고가용성 및 확장성:** 대규모 분산 환경에서 안정적인 작동

#### **단점**

- **초기 학습 곡선:** 설정 및 사용법을 이해하는 데 시간이 필요
- **운영 복잡성:** 고급 설정 및 클러스터 운영 시 추가적인 관리 필요
- **비용:** Vault Enterprise 버전은 추가적인 비용이 발생하지만 현재 우리 서비스에선 시크릿 값을 별도 클러스터로 구성할 필요까진 없기 때문에 이 부분은 사실 의미가 없다.

#### OpenBao

Vault가 거버넌스를 교체하면서 Vault에서 Fork되어 리눅스 재단 산하에서 오픈소스로 관리되는 시크릿 및 암호화 관리 시스템

#### 장점

- **공개 거버넌스와 오픈소스 라이선스:** 공개 거버넌스를 기반으로 운영되어 특정 기업의 정책 변경에 대한 의존도를 줄일 수 있습니다.
- **멀티테넌시 기능 제공:** Vault에서는 Enterprise 기능인 Namespaces를 OpenBao 2.3 계열에서 도입했습니다. 별도 Enterprise 라이선스 없이 하나의 OpenBao 클러스터 안에서 팀별 비밀값, 인증 방식, 접근 정책을 논리적으로 분리할 수 있습니다.

https://openbao.org/docs/concepts/namespaces/

https://wetheflywheel.com/en/comparisons/openbao-vs-hashicorp-vault/

https://ks1171-park.tistory.com/334

https://tech.ktcloud.com/entry/2026-03-ktcloud-vault-eso-csi-%EB%B3%B4%EC%95%88-%EB%8F%84%EC%9E%85

https://wlsdn3004.tistory.com/91

https://www.youtube.com/watch?v=EonWeoFPpvM

#### 테넌시(Tenancy)

<aside>
💡

 소프트웨어 아키텍처나 클라우드 컴퓨팅에서 주로 사용되며, 사용자 또는 사용자 그룹이 시스템이나 서비스를 공유하는 방식을 가르킨다

</aside>

#### 싱글 테넌시 vs 멀티 네넌시

- 싱글 테넌시
    - AWS에서 인스턴스를 만들어서 우리 기업에서만 사용한다.
    - 데이터를 스스로가 완전히 소유하기 때문에 강력한 보안과 성능 독립성이 좋지만
    - 많은 비용 및 확장성 제한에 문제가 있다.
    
- 멀티 테넌시
    - Discord, Slack 같이 자신의 계정으로 플랫폼에 Access하고, 서로 다른 사용자들이 동일한 플랫폼을 공유하면서도 각자의 데이터와 설정을 분리하여 관리한다.
    - 비용이 효율적이고, 싱글 테넌시에 비해 확장이 편할 수 있습니다.
    - 하지만 보안 및 성능 간섭 문제가 있습니다/

#### Infisical

프로젝트와 환경별 비밀값을 중앙에서 관리하고, 로컬 개발부터 CI/CD와 운영 환경까지 전달하는 개발자 중심의 비밀 관리 플랫폼입니다. Cloud 서비스와 자체 호스팅을 모두 제공하며, ESO의 외부 시크릿 저장소로도 사용할 수 있습니다.

#### 장점

- **관리 편의성:** 웹 UI에서 프로젝트, 환경, 폴더 단위로 비밀값을 관리하여 개발, 스테이징, 운영 환경을 구분하기 편리합니다.
- **개발 및 배포 연동:** CLI, SDK, CI/CD 연동을 통해 동일한 보관소의 비밀값을 개발과 배포 과정에서 활용하고, .env 파일을 수동으로 공유하는 작업을 줄일 수 있습니다.
- **협업과 변경 관리:** 비밀값 버전 관리, 접근 권한, 승인 워크플로 등의 기능을 제공하여 여러 팀원이 비밀값을 변경하고 사용하는 과정을 관리할 수 있습니다.

#### 단점

- **자체 운영 부담:** 자체 호스팅 시 Infisical 서버 외에 PostgreSQL과 Redis도 운영해야 하며, 데이터와 암호화 키의 백업, 복구 및 업데이트를 관리해야 합니다.
- **고급 기능 비용:** 동적 비밀값, 감사 로그, 승인 워크 플로 등 필요한 기능의 유료 제공 범위를 확인해야 합니다. 자체 호스팅하더라도 모든 기능이 무료로 제공되는 것은 아니며, 자체 호스팅 요금은 Cloud 요금제와 별도입니다.

우리 서비스는 현재 **민감정보의 암호화와 초기 단계 운영 복잡도를 최대한 줄이는 것이** 우선이므로 **ESO + Vault**를 선택했다. Vault의 축적된 문서와 운영 사례를 활용해 도입과 문제 해결의 부담을 줄이고, ESO로 애플리케이션에 비밀값을 전달하며, `EncryptionConfiguration`으로 Kubernetes Secret의 etcd 저장 암호화도 적용하는 것을 목표로 한다.

정적 값을 읽어 오는 것만 보면 Secrets Manager가 가장 단순하고 운영할 것도 없다. 그래도 Vault를 고른 이유는 시크릿이 한번 유출돼도 오래 쓰이지 않게 하는 쪽으로 갈 수 있어서다. 동적 시크릿은 요청마다 만들어져 TTL 뒤에 사라지므로, 유출된 값이 쓸모없어진다. Secrets Manager의 로테이션은 같은 비밀번호를 여러 Pod이 주기 사이에 계속 쓴다.

### 3.8. Storage

Kubernetes에서 Pod 안의 파일은 기본적으로 컨테이너와 같이 사라진다. 데이터를 남기려면 볼륨을 붙여야 하고, 볼륨은 어디에 있고 누가 만드느냐에 따라 종류가 갈린다. 

영속 볼륨이 필요한 구성 요소는 EBS gp3를 사용한다. 장기 보관하는 로그는 S3에 저장하고, 복구할 데이터가 없는 구성 요소에는 PVC를 만들지 않는다.

#### 볼륨 종류별 특징

- emptyDir
    - Pod가 노드에 배정될 때 만들어지고 Pod가 사라지면 같이 지워지는 임시 디렉터리다. 노드의 디스크를 쓴다. 한 Pod안의 컨테이너끼리 파일을 나누거나 임시 파일을 쓸 때 쓴다.
    - 장점 : 따로 구현해야 할 것이 없고 빠르다.
    - 단점 : Pod가 다른 노드로 옮겨가거나 삭제되면 데이터가 사라진다.
- hostPath
    - 노드의 특정 경로를 Pod에 그대로 붙인다.
    - 단점 : Pod가 해당 노드에 묶이고, 노드의 파일시스템에 접근하는 권한이 생겨서 보안 위험이 된다.
- PersistentVolume(PV), PersistentVolumeClaim(PVC), StorageClass
    - Pod 수명과 분리된 볼륨이다. Pod가 PVC로 요청하면 StorageClass가 정한 방식으로 PV가 만들어져 붙는다. 이 과정을 CSI 드라이버가 AWS API를 불러서 처리한다. kubeadm 클러스터에는 CSI 드라이버가 기본으로 들어있지 않아서 직접 설치하고 운영해야 한다.
    - EBS
        - 블록 디바이스를 하나의 노드에 붙인다. 한 번에 한 노드에서만 읽고 쓸 수 있다.
        - 장점 : 지연이 낮고 DB처럼 디스크를 직접 쓰는 workload에 맞는다. 스냅샷을 찍을 수 있다.
        - 단점 : 특정 AZ에 묶인다. 볼륨이 있는 Pod는 그 AZ의 노드에만 다시 뜰 수 있다. 여러 Pod가 같이 쓸 수 없다.
    - EFS
        - NFS 파일 시스템을 붙인다. 여러 AZ의 여러 Pod가 같이 읽고 쓸 수 있다.
        - 장점 : AZ에 묶이지 않고 공유가 된다.
        - 단점 : 네트워크 파일 시스템이라 EBS보다 지연이 크고, 저장 용량당 비용이 더 비싸다.
    - S3
        - 볼륨이 아니라 API로 읽고 쓰는 저장소다. Pod에 붙이지 않고 코드에서SDK로 쓴다.
        - 장점 : 용량 제한과 AZ 제약이 없고, 클러스터와 수명이 분리된다. 운영할 구성 요소가 없다.
        - 단점 : 파일 시스템처럼 쓸 수 없다. 코드가 S3 API를 쓰도록 만들어져 있어야 한다.

#### 애플리케이션 영역

- Spring Boot 백엔드: Stateless하게 운영하므로 애플리케이션 데이터 저장용 PVC를 만들지 않는다.
- Redis: 캐시와 Pub/Sub 및 Rate Limit 용도로 사용하므로 영속 볼륨을 만들지 않는다.
- 선택: PV, PVC, StatefulSet을 만들지 않는다. EBS CSI, EFS CSI, StorageClass도 설치하지 않는다.
- 이유: 상태는 RDS, S3 이미지는 ECR에 있다. 쓸 곳이 없는 구성 요소를 운영하지 않는다. StatefulSet의 볼륨을 쓰지 않는 이유는 3.4에서 Application별로 따졌다.

#### 모니터링 영역

- Prometheus: 메트릭과 WAL을 EBS에 저장한다.
- Loki: WAL은 EBS에 저장하고, 로그 청크와 인덱스는 S3에 저장한다.

#### **기본 저장소**

선택: 영속 블록 스토리지는 EBS gp3로 통일한다.

- 이유
    - AWS에서 운영하므로 별도 스토리지 클러스터를 구축하지 않고 영속 볼륨을 제공할 수 있다.
    - EC2 인스턴스와 독립적으로 데이터를 유지하므로 노드가 교체되어도 기존 볼륨을 다시 연결할 수 있다.
    - gp3는 용량과 IOPS 및 처리량을 각각 설정할 수 있다. 필요한 성능을 확보하기 위해 저장 용량까지 함께 늘릴 필요가 없다.
- 다른 선택지
    - Ceph: 블록 스토리지와 공유 파일시스템 및 객체 스토리지를 하나의 플랫폼에서 제공한다. 자체 인프라를 활용하고 클라우드 의존도를 줄일 수 있다.
    - OpenEBS Local PV: 노드의 로컬 디스크를 활용한다. 다만 데이터가 해당 노드에 종속된다.
    - OpenEBS Replicated Storage: 여러 노드에 데이터를 복제해 노드 장애 이후에도 볼륨을 사용할 수 있다.
- Trade-off
    - EBS는 AWS에 종속된다.
    - 볼륨과 연결할 노드는 같은 AZ에 있어야 한다. 다른 AZ로 볼륨을 그대로 옮겨 연결할 수는 없다.
- 감수하는 이유
    - 현재 운영 환경은 AWS이며, 필요한 블록 스토리지는 EBS로 제공할 수 있다.
    - Ceph를 도입하면 스토리지 데몬 운영, 복제본 배치, 장애 복구와 업그레이드가 추가된다.
    - OpenEBS도 로컬 볼륨의 노드 종속성을 관리하거나, 복제 볼륨을 위한 자원과 운영을 추가해야 한다.
    - 현재 요구를 충족하기 위해 분산 스토리지 플랫폼까지 새로 운영할 이유가 없으므로 EBS를 선택한다.

#### **Prometheus**

선택: TSDB와 WAL을 EBS gp3에 저장한다.

- 이유
    - 파드가 재생성되어도 기존 메트릭을 유지해야 한다.
    - Prometheus는 메트릭을 파일시스템에 TSDB 형태로 저장한다.
    - EBS는 노드에 블록 디바이스로 연결하고 파일시스템을 구성해 사용할 수 있으므로 이 저장 방식에 적합하다.
    - 로컬 파일시스템을 요구한다는 것은 반드시 노드에 내장된 디스크만 사용해야 한다는 의미는 아니다. EBS도 사용할 수 있다.
- 다른 선택지
    - EFS: NFS 기반이며 Prometheus가 로컬 저장소로 공식 지원하지 않으므로 제외한다.
    - S3: 객체 API로 접근하므로 Prometheus TSDB의 직접 저장 경로로 사용하지 않는다.
    - 노드 로컬 디스크: 노드 교체 시 기존 데이터의 접근과 복구를 별도로 구성해야 한다.
- Trade-off
    - EBS를 사용해도 Prometheus 인스턴스 하나의 장애나 AZ 장애까지 모두 해결되지는 않는다.
- 감수하는 이유
    - EBS는 메트릭의 영속성을 담당한다.
    - 여러 AZ에서 수집을 유지해야 하는 경우에는 Prometheus 인스턴스와 볼륨을 각각 구성해 가용성을 확보한다.

#### **Loki**

- 선택: 로그 청크와 인덱스의 장기 저장소는 S3 Standard를 사용한다. S3로 전송하기 전 데이터를 복구하기 위한 WAL은 EBS gp3에 저장한다.
- 이유
    - EBS에 전부 보관하면 로그 증가에 맞춰 볼륨 용량과 여유 공간을 관리해야 한다. S3를 사용하면 노드의 디스크 크기와 관계없이 로그를 보관할 수 있다.
    - 또한 EBS는 할당한 용량을 기준으로 과금하지만, S3는 실제 저장량과 요청량 등을 기준으로 과금하기 때문에 로그 증가에 대비한 빈 디스크 공간을 계속 확보하는 부담을 줄인다.
    - S3 Standard는 최소 3개 AZ에 데이터를 분산 저장하므로, 하나의 AZ에 연결되는 EBS보다 장기 로그 보관의 장애 범위를 분리하기 좋다.
- EBS와 S3의 역할
    - EBS: 수신한 로그를 WAL에 기록하고, 재시작하면 아직 S3에 저장되지 않은 데이터를 복구한다.
    - S3: Loki가 생성한 로그 청크와 인덱스를 지속적으로 보관한다.
- 다른 선택지
    - EBS에 로그를 모두 저장하는 방식: 구성이 단순하지만 보관량 증가에 따라 볼륨 확장과 과금 비용이 커질 수 있다.
    - Ceph RGW 같은 자체 객체 저장소: 자체 인프라에서 객체 저장소를 제공할 수 있지만, 스토리지의 복제와 용량 확장 및 장애 복구를 직접 운영해야 한다.
    - OpenEBS는 높은 IO속도가 장점이나 데이터가 특정 노드의 로컬 디스크에만 저장되므로, 해당 워커 노드가 다운되면 다른 노드에서 기존 데이터 접근이 불가능하다.

#### **Redis**

선택: 영속 볼륨을 만들지 않는다.

- 이유
    - 캐시는 원본 데이터에서 다시 생성할 수 있다.
    - Pub/Sub은 메시지를 보관했다가 구독자에게 재전송하는 구조가 아니다. 영속 볼륨을 추가해도 메시지 복구 기능이 생기지 않는다.
    - Rate Limit 카운터는 TTL을 가진 일시적인 상태로 취급하고, 재시작 시 초기화를 허용한다.
- 다른 선택지
    - RDB: 특정 시점의 데이터를 스냅샷으로 저장한다. 마지막으로 완료된 스냅샷 이후의 변경은 손실될 수 있다.
    - AOF: 데이터를 변경하는 명령을 기록하고 재시작할 때 재생한다. 디스크 동기화 정책에 따라 복구 가능한 시점이 달라진다.
- Trade-off
    - 재시작하면 캐시를 다시 채워야 하므로 원본 시스템의 요청이 일시적으로 증가한다.
    - Rate Limit 카운터가 초기화되면 해당 시간 구간에 추가 요청이 허용될 수 있다.
- 참고자료 : https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/

#### etcd 디스크

etcd는 디스크 지연 시간에 매우 민감하다. 모든 쓰기 작업은 WAL(Write-Ahead Log)에 기록되고, 모든 커밋 작업은 저장을 위해 fsync를 필요로 한다. 공식 권장 사항은 fsync 지연 시간을 10ms 미만으로 유지하는 것이다. 한편, API 서버는 인증, 권한 부여, 웹훅 접속, 직렬화, 그리고 감시 연결을 처리하느라 CPU와 메모리를 많이 사용한다. 또한 자체 운영을 위해 디스크 I/O 작업도 수행한다.

따라서 아래와 같은 선택을 했다.

- 선택
    - Control Plane 노드마다 etcd 전용 EBS(gp3)를 붙이고 시스템 볼륨과 분리한다. IOPS와 처리량을 명시한다.
    - 스냅샷(etcdctl snapshot save)을 1시간마다 찍어서 S3에 올린다. 클러스터 밖에서 돌아야 해서 control-plane 호스트의 systemd 타이머로 실행한다.
- 이유
    - 디스크 분리: etcd는 변경을 쓸 때마다 디스크에 쓰기가 끝났는지 확인(fsync)하고 나서 응답한다. 디스크가 느려지면 etcd 응답이 느려지고, 리더가 이를 못 따라가면 리더가 바뀌면서 클러스터 전체가 불안정해진다(api 서버 자체가 느려지기 때문에). 시스템 로그나 컨테이너 이미지 디스크와 같이 쓰면 그쪽 IO가 etcd 지연이 된다.
    - gp3의 IOPS와 처리량 한도는 볼륨마다 정해져 있어서, 루트 볼륨 하나에 시스템 로그, 컨테이너 이미지, etcd가 같이 있으면 이 한도를 나눠 쓴다. 이미지를 받거나 로그가 몰릴 때 etcd의 fsync도 같이 느려진다. etcd 전용 볼륨을 따로 붙이면 etcd만의 한도가 생긴다. 루트 볼륨의 IOPS를 올려서 해결할 수도 있지만 etcd가 필요 없는 부분까지 값을 내게 된다.
    - etcd가 요구하는 디스크: etcd 공식 문서는 etcd가 디스크 쓰기 지연에 매우 민감하다고 한다. 쓰기가 끝날 때마다 fsync하는 속도(순차 IOPS) 기준으로 최소 50, 부하가 큰 클러스터는 500을 권한다. 클라우드가 공개하는 IOPS는 동시 IOPS라서 순차 IOPS보다 10배까지 클 수 있다고도 적혀 있다. 우리는 문서의 소형 구간(클라이언트 100 미만, 초당 요청 200 미만, 데이터 100MB 이하, 예시는 노드 50대 클러스터)에 해당한다. 워커 9대에서 시작하니 그보다 작다.
    - 왜 gp3인가: etcd 데이터는 작다(크기 한도가 기본 2GB). gp3는 볼륨 크기와 상관없이 3,000 IOPS, 125MiB/s가 기본으로 나오고 버스트 크레딧을 쓰지 않는다. 작은 볼륨에 맞는 종류다. 같은 SSD 계열인 gp2는 크기당 3 IOPS이고 1TiB 미만 볼륨은 3,000 IOPS까지를 크레딧으로 버스트한다. 작은 볼륨은 평소 성능이 낮고 크레딧이 떨어지면 느려져서, etcd에 버스트형 인스턴스(t 계열)를 쓰지 않는 것과 같은 이유로 뺀다. AWS도 gp3가 GiB당 가격이 gp2보다 20% 낮다고 안내한다.
    - 백업을 밖에서: 클러스터 안의 CronJob은 API 서버와 etcd가 죽으면 같이 멈춘다. 장애 때 가장 필요한 백업이 장애 때 멈춘다.
- 다른 선택지
    - 시스템 볼륨(루트)에 etcd 데이터를 같이 둔다
        - 장점: 볼륨이 하나라 구성이 단순하고 비용이 적다.
        - 단점: 볼륨의 IOPS 한도를 로그, 이미지와 나눠 써서 IO 경합이 etcd 지연이 된다. 경합을 줄이려고 루트 볼륨의 IOPS를 올리면 etcd와 상관없는 부분까지 값을 낸다.
    - 인스턴스 스토어(로컬 NVMe)를 쓴다
        - 장점: 서버에 붙은 로컬 SSD라서 네트워크로 붙는 EBS보다 지연이 낮을 가능성이 크다. 성능만 보면 이쪽이 더 좋다. 다만 우리 환경에서 측정한 값은 없다.
        - 단점: AWS 문서 기준으로 인스턴스를 중지, 종료할 때뿐 아니라 인스턴스 유형을 바꿀 때, 인스턴스 은퇴나 자동 복구가 일어날 때, 디스크가 고장 날 때도 데이터가 지워진다. 재부팅은 유지된다. 볼륨을 떼서 다른 인스턴스에 붙일 수도 없다.
        - 우리 운영과 부딪히는 곳 : 3대 중 1대는 잃어도 복구되지만, 두 대의 데이터가 겹쳐 사라지면 과반수를 잃고 최대 1시간 전 S3 스냅샷으로 돌아간다. EBS는 인스턴스에 문제가 생겨도 볼륨이 남는다. 볼륨 자체의 연간 고장률은 AWS 문서 기준으로 0.2% 이하다.
        - 판단: 우리 규모에서는 etcd가 요구하는 디스크 성능이 작고, gp3가 모자라면 IOPS를 올릴 수 있다. 속도 이득보다 데이터가 인스턴스 수명에 묶이는 비용이 크다고 본다. gp3도 fsync 기준을 못 맞출 때 다시 본다.
    - EBS gp2를 쓴다
        - 단점: 성능이 크기에 묶이고 작은 볼륨은 크레딧으로 버스트한다. 크레딧이 떨어지면 fsync가 느려진다. gp3가 더 싸다.
    - 백업을 클러스터 안 CronJob으로 돌린다
        - 장점: 다른 Application처럼 Git으로 관리된다.
        - 단점: 클러스터가 죽으면 백업도 멈춘다.
    - Velero 같은 백업 도구를 쓴다
        - 장점: 리소스와 PV를 한 도구로 백업하고 복원한다.
        - 단점: API 서버로 리소스를 읽어서 저장하는 방식이라, API 서버가 죽은 상태에서 쓸 수 없다. etcd 자체를 백업하는 도구가 아니다.
- 장애 단계별 복구
    - Control Plane 1대 장애: 3대 중 2대가 살아 있으면 etcd가 동작한다(과반수). 새 노드를 띄워 기존 멤버를 제거하고 새 멤버로 붙이면 다른 멤버에서 데이터를 받아 채운다. 스냅샷이 필요 없다.
    - 2대 이상 장애: 과반수를 잃어서 etcd가 멈춘다. 이때 S3 스냅샷으로 복원한다.
- Trade-off
    - 볼륨 분리는 비용과 구성이 조금 늘고, 호스트 타이머 방식은 노드를 교체할 때 타이머 설정이 같이 따라가야 한다.
    - 스냅샷이 1시간 간격이라 과반수를 잃는 최악의 경우 최대 1시간의 변경을 잃는다.
- 감수하는 이유
    - 클러스터 상태는 대부분 Git(ArgoCD)에서 다시 만들 수 있어서 etcd를 잃어도 큰 손실이 아니다. 잃는 것은 Secret 동기화 상태 같은 일부이고 ESO가 다시 채운다. 그래서 1시간 간격으로 충분하다고 본다.
    - 이 볼륨은 Launch Template에서 붙이는 호스트 볼륨이라 CSI는 필요 없다.

#### Vault 디스크

- 선택: Vault EC2마다 Raft 데이터용 EBS(gp3, 기본 3,000 IOPS, 125MiB/s)를 Launch Template에서 붙인다. 크기는 HashiCorp의 소형 클러스터 권장(100GB 이상)을 시작점으로 잡고 사용량을 보고 조정한다. Raft 스냅샷(vault operator raft snapshot save)은 클러스터 밖에서 도는 호스트 타이머로 S3에 올린다. 간격은 시크릿이 바뀌는 빈도를 보고 정한다.
- 이유
    - Raft 통합 스토리지는 외부 데이터베이스나 공유 스토리지가 필요 없다. 클러스터의 노드마다 Vault 데이터의 복제본을 자기 디스크에 두고, Raft 합의로 복제한다. 그래서 EFS 같은 공유 저장소도, CSI와 StorageClass도 필요 없다. 다만 노드마다 데이터를 쓸 로컬 디스크는 있어야 해서, 여기서 정하는 것은 그 디스크를 무엇으로 할지다.
    - gp3는 HashiCorp가 AWS 소형 클러스터에 권장하는 사양(gp3 3,000 IOPS, 125MB/s)과 기본값이 같다. 크레딧으로 버티는 방식이 아니라서, HashiCorp가 피하라고 한 버스트형 저장소에도 해당하지 않는다.
    - 클러스터가 죽어도 백업이 돌아야 해서 호스트 타이머로 한다. etcd 디스크와 같은 방식이다.

- 참고자료 : https://kubernetes.io/docs/concepts/storage/volumes/
- 참고자료 : https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- 참고자료 : https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- 참고자료 : https://etcd.io/docs/latest/op-guide/hardware/
- 참고자료 : https://developer.hashicorp.com/vault/docs/commands/operator/raft
- 참고자료 : https://www.linkedin.com/pulse/etcd-vs-traditional-databases-why-kubernetes-relies-key-value-sawant-viazf/
- 참고자료 : https://www.kubenatives.com/p/stacked-vs-external-etcd-the-production
- 참고자료 : https://www.kimsehwan96.com/secrets-of-running-etcd-korean-translation/
- 참고자료 : https://developer.hashicorp.com/vault/docs/deploy/kubernetes
- 참고자료 : https://developer.hashicorp.com/vault/tutorials/kubernetes/kubernetes-raft-deployment-guide

### 3.10. Pod Replica

우리는 Pod minReplica를 2개로 시작하고,  maxReplica는 지정해놓지 않는다.

- Deployment로 replica: 3를 설정하여 Pod 복제본의 개수를 고정한다고 가정한다면
    - 문제점 1 : 갑자기 오전 시간 음악 저장 API가 인기를 끌며 트래픽이 10배 증가하면, 3개의 Pod는 과부하에 걸려 응답이 느려지고 결국 장애로 이어진다.
    - 문제점 2 : 트래픽이 거의 없는 시간에도 3개의 Pod는 계속 실행되며 클라우드 비용을 낭비할 수 있다.
- 그렇다고 운영자가 24시간 내내 트래픽을 지켜보며 수동으로
    - `kubectl scale deployment --replicas=10`
    - 같은 명령어를 계속 실행할 수 없다. 이는 적절한 방법이 아니다.

- 그렇기에 우리는 CA + ASG로 EC2를 늘리는 것처럼 Pod의 개수를 자동으로 늘리고 필요 없는 Pod는 줄일 수 있는 도구가 필요하게 되었다.
- 그래서 우리는 Pod AutoScaling 도구인 HPA를 선택하게 되었다.
- HPA는 아래와 같은 역할을 담당한다
    - Metric Server라는 클러스터 애드온을 통해 각 Pod의 현재 CPU 및 메모리 사용량을 주기적으로 수집하고,
    - Deployment에 속한 Pod들의 평균 CPU 사용량과 HPA 설정에 정의한 목표 값을 비교한다.
    - `필요한 파드 수 = 올림((현재 Pod 수 x 현재 메트릭 값)/목표 메트릭 값)` 의 공식을 통해 복제본 수를 계산한다
    - 자신이 제어하는 Deployment의 replica필드 값을 방금 계산한 ‘원하는 Pod 수’로 업데이트한다.

#### 왜 minReplica가 2개인가?

- Replica가 1개뿐일 경우, 해당 Pod에 장애가 발생하거나, 노드가 갑자기 다운되거나 같은 서비스의 중단이 일어날 수 있습니다.
- 그렇기에 Pod Replica는 1개 이상으로 구성하여, 서비스 다운타임을 최소화하도록 설계했습니다.

#### maxReplica를 정하지 않은 이유

- 최대 복제본 수를 정하려면 Pod 하나가 목표 응답시간과 오류율을 유지하면서 처리할 수 있는 요청량을 확인해야 한다. 이를 바탕으로 목표 피크 트래픽을 감당하는 데 필요한 복제본 수를 산정한다.
- 부하테스트에서는 HPA의 확장 동작도 함께 검증한다. 추가 Pod이 Ready 상태가 되어 트래픽을 받기 전까지는 기존 Pod 2개가 증가한 요청을 처리해야 하므로, 기존 Pod이 처리 한계에 도달하기 전에 확장이 시작되는지 확인한다.
- 현재 인프라 상황에서는 하나의 VM에서 OS, Container와 같이 해당 애플리케이션 컨테이너가 다른 프로세스 자원을 공유하고 있기 때문에 현재 클라우드 인프라에서 하나의 컨테이너가 어느정도의 처리량을 가졌는지 검증을 진행해도 정확한 검증이라고 하기 어렵다.
- 측정한 처리량에 목표 피크 트래픽과 장애 시 필요한 여유를 반영하고, 노드 용량과 DB 처리 능력까지 고려해 최종 `maxReplicas`를 확정한다. 실제 HPA 배포 시에는 초기 상한을 지정하고, 부하테스트 결과에 따라 조정한다.
- 확장 신호는 CPU, Memory만 보는 것이 아닌 p95 SLO 달성 및, 큐 길이등과 같은 다양한 조건을 고려하여 선택한다.

#### KEDA(Kubernetes based Event Driven Autoscaler)

<aside>
💡

특정 이벤트를 기반으로 Pod의 Replica를 조절하는 AutoScaling 도구

</aside>

- RabbitMQ와 같은 메시지 큐의 길이, 이벤트 및 메트릭을 기반으로 Pod 복제본 수를 자동으로 조절하는 도구이다. 우리는 RabbitMQ의 큐 길이를 기준으로 메시지를 처리하는 Consumer Pod를 확장하기 위해 KEDA를 선택했다.

#### 왜 사용하는가?

- CPU와 메모리 사용량만으로는 Consumer가 처리해야 할 작업량을 충분히 파악하기 어려울 수 있다
- 예를 들어 우리 서비스에선
    - RebbitMQ에서 Consumer가 DB 응답이나 외부 API 호출을 기다리는 작업이 많다면 CPU 사용률은 낮더라도 RabbitMQ에는 처리하지 못한 메시지가 계속 쌓일 수 있다. 이 경우 CPU 기반 확장 조건에 도달하지 않아 메시지 처리 지연이 길어질 수 있다.
- 따라서 우리는 현재 자원 사용량과 함께, 처리해야 할 메시지가 얼마나 쌓여 있는지를 확장 기준으로 사용할 필요가 있다.
- KEDA는 RabbitMQ 전용 Scaler를 제공하므로, 큐 길이를 수집하고 HPA에 전달하는 구성을 통해 Consumer Pod를 자동으로 확장할 수 있다.

우리는 아래와 같은 이유로 KEDA를 추가 도입하여 사용하기로 했다.

- Prometheus, RabbitMQ와 같은 외부 이벤트를 통한 확장 기능
- 이벤트 규모에 맞춰 동적으로 대응할 수 있는 확장 방식

## 4. Kubernetes 배포 전략 설계

3번에서 클러스터 구성을 정했으므로, 이번에는 그 클러스터에 Application을 어떤 경로로 올리고 어떻게 되돌릴지 정한다. 

설계의 기준은 1.5에서 GitOps를 고른 이유와 같다. 어떤 경로로 배포해도 Git에 기록이 남는가, 그리고 팀 4개가 각자 하루에도 여러 번 배포해도 인프라 팀이 병목이 되지 않는가다.

선택한 흐름은 다음과 같다.

```bash
개발자가 PR 병합 (develop / main)
    ↓
GitHub Actions: 테스트, 커버리지 검사, 이미지 빌드
    ↓
ECR: 변경 불가(immutable) 태그로 이미지 저장
    ↓
배포 저장소의 values 파일에서 이미지 태그 변경
(dev는 자동 커밋, prod는 PR을 만들고 승인 후 병합)
    ↓
ArgoCD: 클러스터 안에서 배포 저장소를 보고 동기화
    ↓
kubeadm 클러스터 (Helm 공통 차트로 만든 매니페스트)
```

### 4.1. CI 도구 비교와 선택

#### Jenkins

<aside>
💡

소프트웨어의 빌드, 테스트, 배포등 반복적인 작업을 자동화하는 오픈소스 자동화 서버이다.

Controller가 작업과 실행 상태를 관리하고, Agent가 할당된 작업을 수행하는 분산 실행 구성을 지원한다.

</aside>

- Controller, Agent, Job, Pipeline, Plugin, User Interface는 Jenkins를 설명하는 주요 개념으로, 모두 독립적으로 배포되는 서버는 아니다.

1. Controller와 Agent는 직접 실행하고,
2. Job과 Pipeline은 작업을 정의하며,
3. Plugin은 기능을 확장하고,
4. User Interface는 이를 관리하는 화면을 제공한다

#### Controller (Master)

<aside>
💡

Controller는 Jenkins의 설정과 작업 실행 상태를 관리하는 중앙 프로세스로, 등록된 Job의 실행 조건을 확인하고 실행할 작업을 대기열에 넣은 뒤 필요한 환경을 갖춘 Agent에 배정한다. 

</aside>

- Backend 빌드에 특정 JDK가 필요하다면 해당 환경을 가진 Agent를 선택하고, 실행 가능한 Agent가 없으면 작업을 대기시키거나 동적 Agent 생성 설정에 따라 새로운 실행 환경을 요청한다. 이후 Agent의 연결 상태와 작업 진행 상황을 관리하면서 실행 로그와 테스트 결과를 Jenkins 화면에서 확인할 수 있도록 제공한다.

#### Plugin

- 다른 개발 툴과 연동할 때 사용한다
    - S3 버킷을 저장소로 두고 Jenkins와 연동한다고 하면 AWS CLI 플러그인만 연동하면 된다
    - 추가 해야함 (예시를)

#### Agent

<aside>
💡

Controller가 할당한 빌드, 테스트, 이미지 생성 등의 작업을 실제로 실행하는 실행 주체로, 작업에 필요한 JDK, 빌드 도구 등의 실행 환경을 갖출 수 있다

</aside>

- 프로젝트별로 필요한 환경을 가진 Agent에 작업을 배정하거나, 여러 Agent에서 작업을 병렬로 수행할 수 있고, kubernetes 플러그인을 사용하면 작업이 발생할 때 Agent Pod를 생성하고, 작업이 완료되면 삭제하도록 구성할 수 있다.
    - SCM(Source Code Management)
        - 코드가 보관되어이 있는 Git 저장소에 코드 변경사항을 감지하여 자동으로 파이프라인을 수행할 수 있다.

#### Job

<aside>
💡

Job은 Jenkins가 수행할 작업을 말한다.

어떤 저장소를 사용할지, 어떤 조건에서 실행할지, 어떤 작업을 수행하고 결과를 어떻게 보관할지 등을 담는다.

</aside>

Jenkins에는 여러 Job 유형이 있는데, Freestyle은 화면에서 작업을 설정하는 방식이고 Pipeline은 코드로 정의한 절차를 실행하는 방식이다. 

#### Pipeline

<aside>
💡

Pipeline은 Job이 수행할 작업의 순서와 실행 조건을 코드로 표현한 것으로, 일반적으로 애플리케이션 저장소의 Jenkinsfile에 작성한다.

</aside>

- Pipeline 안에서 빌드, 테스트, 이미지 생성처럼 의미 있는 작업 묶음을 Stage로 구분하고, 각 Stage 안에 실제 명령이나 플러그인 기능을 호출하는 Step을 배치한다.

#### Jenkins 장단점

#### 장점

- **유연성 및 확장성**
    - 수많은 플러그인을 통해 사용자는 필요에 맞게 다양한 CI 워크플로우를 구축할 수 있다 거의 모든 기술 스택과 플랫폼을 지원하며, 사용자 정의 설정을 통해 복잡한 요구사항도 충족할 수 있다.
- **커뮤니티 지원**
    - 오랫동안 운영되어온 만큼, 풍부한 자료와 경험을 공유하는 활발한 커뮤니티가 형성되어있다.
    - 이는 곧 문제 상황을 빠르게 해결하는데 도움이 된다는 얘기이다.
- **다양한 기술 스택 지원**
    - 모든 언어, 프레임워크, 플랫폼을 지원하며, 다양한 빌드 및 배포 환경을 구축할 수 있다.
    - 이는 Jenkins가 특정 기술에 국한되지 않고 다양한 개발 환경에 적용될 수 있음을 보여줍니다.
- **자체 서버 구축**
    - 사용자는 자체 서버의 Jenkins를 설치하여 운영할 수 있으며, 이를 통해 보안 및 사용자 정의 측면에서 이점을 얻을 수 있다. 이는 민감한 데이터 처리나 특정 보안 요구사항을 충족해야하는 환경에서 유용하다

#### 단점

- **다양한 플러그인 제공**
    - 다양한 기능을 제공하면 당연하게도, 그만큼 설정 및 관리가 복잡합니다.
- **직접 운영에 따른 관리 부담**
    - Jenkins는 Controller와 Agent의 실행 환경을 직접 구성하고 관리해야 하므로, 초기 설치 이후에도 서버 상태 확인과 업데이트, 저장 공간 관리, 장애 대응이 필요하다. 특히 Controller에는 설정과 실행 이력 등의 데이터가 저장되기 때문에 영속 저장소뿐 아니라 백업과 복구 절차도 마련해야 한다.
- **인프라 비용과 자원 경쟁**
    - Jenkins 자체는 오픈소스이지만 Controller와 Agent를 실행할 컴퓨팅 자원, 영속 저장소와 백업 공간에는 비용이 발생한다. 임시 Agent를 사용하면 유휴 자원을 줄일 수 있지만 빌드 중 필요한 자원은 여전히 확보해야 하며, Kubernetes 노드를 사용하면 빌드 부하가 서비스 성능에 영향을 줄 수 있어 자원 제한이나 실행 환경 분리가 필요하다.

#### 대표 사례

- 적합한 시나리오
    - 복잡한 빌드 및 배포 워크플로우가 필요한 경우
    - 다양한 기술 스택 및 플랫폼을 지원해야 하는 경우
    - 자체 서버의 CI/CD 환경을 구축해야하는 경우
    - Jenkins의 다양한 플러그인을 적극적으로 활용하고 싶은 경우

#### Github Actions

<aside>
💡

GitHub 저장소에서 발생하는 Push, Pull Request 등의 이벤트를 기반으로 빌드, 테스트, 배포 작업을 자동화할 수 있는 CI/CD 플랫폼

</aside>

#### Component

<aside>
💡

특정 기능을 수행하는 모듈

</aside>

#### **Workflow**

- Github Actions에서 실행되는 자동화 작업의 집합
- 레포지토리의 .github/workflows **YAML파일로 정의**

#### **Event**

- 워크플로우를 트리거하는 Github 이벤트
- push, pull_request, workflow_dispatch 등이 있음

#### **Job**

- 워크폴로우 내에서 실행 가능한 가장 작은 작업 단위
- 각 잡은 독립적으로 실행되고, 필요하면 의존성을 가질 수 있음

#### **Step**

- 잡 내부에서 순차적으로 실행되는 명령
- 스크립트 명령어나 미리 정의된 액션으로 구성

#### **Action**

- Github Actions에서 실행 가능한 재사용 가능한 작업단위
- 커스텀 액션을 작성하거나 마켓 플레이스에서 다운로드 가능

#### 장점

- **접근성 및 편리성**
    - 현재 우리는 외부 저장소로 Github를 사용하고 있고, CI/CD Pipeline도 구축해놓은 상황이라 제일 간편하다.
- **Action 재사용성**
    - 다양한 액션들을 활용하여 개발자들은 복잡한 빌드 및 배포 단계를 손쉽게 구축할 수 있다.
- **Cloud Native 지원**
    - 컨테이너 기반 빌드 환경을 제공하며 k8s 배포와의 원활한 연동을 통해 개발 배포 지원

#### 단점

- **Hosted-Runner 사용 의존성**
    - Github에서 제공하는 인프라에서 자동으로 실행되기 때문에 Github Server 문제시 배포나 테스트가 안되는 경우가 빈번하게 생길 수 있다.
- **보안 취약점 대처**
    - GitHub 플랫폼이나 사용 중인 외부 Action에 보안 문제가 발생하면, 문제의 근본적인 수정과 정상화 일정에 대한 통제권이 제한된다.
- **사용량과 실행 환경의 제약**
    - Hosted Runner는 요금제와 Runner 유형에 따라 사용량과 실행 제한이 적용되므로, 빌드 빈도와 실행 시간이 증가하면 비용이나 대기 시간이 운영상 부담이 될 수 있다. 특히 비공개 저장소는 포함된 사용량을 초과하면 추가 비용이 발생할 수 있다.

https://www.boannews.com/news/articleView.html?idxno=146301

#### 선택

- 우리는 CI 도구로 GitHub Actions를 선택했다.
- Jenkins도 하나의 애플리케이션이므로 실행에 필요한 리소스를 따로 확보해야 한다. 빌드가 없는 시간에도 서버 비용이 발생하고, 클러스터 안에서 운영하면 빌드 부하가 서비스와 같은 노드의 자원을 사용하게 되어 노드 분리나 자원 제한을 추가로 설계해야 한다. 반면 GitHub Actions는 GitHub이 제공하는 Runner에서 빌드가 실행되므로 우리 인프라의 리소스를 사용하지 않고, 운영할 서버도 없다.

### 4.2. 배포 방식

개발자가 새로운 배포를 하려면 직접 빌드 → 태그 → 푸시 → `kubectl` 명령을 순서대로 실행해야 한다. 이 방식은 배포 자체는 가능하지만 다음 문제가 생긴다.

- 담당자에 따라 명령어 순서나 디테일이 달라진다.
- 실제 클러스터 상태를 알 수가 없다. 클러스터 상태에 따라 이전 설정을 참조해야 하는 경우가 있는데 변경 이력을 알기가 힘들다
- CI 서버에 배포 스크립트를 고정하고 실행 권한을 주려면 kubectl 권한을 CI 서버에 줘야 하는데, 배포할 수 있는 권한은 클러스터 전체에 영향을 줄 수 있는 상당히 큰 권한이다.
- 가장 큰 문제는 깃허브가 “클러스터 상태를 기록하고 있다”고 믿고 있지만(Helm Chart, values.yml, templates/), 실제로는 깃허브에 있는 상태와 실제 클러스터 상태가 일치하지 않을 수 있다.

따라서 아래와 같은 배포 방식을 선택할 수 있다.

Kubernetes에 배포하는 방식은 크게 두 가지다. 누가 배포를 시작하는가가 다르다.

#### CI가 밀어 넣는 방식 (push)

GitHub Actions가 빌드가 끝난 뒤 클러스터에 접속해서 helm upgrade나 kubectl apply를 실행한다. 

```bash
PR 병합 
-> GitHub Actions가 이미지를 빌드해 ECR에 올린다 
-> 같은 워크플로우가 kubeconfig(또는 IAM)로 API 서버에 접속한다
-> helm upgrade --install 실행, rollout status로 완료를 기다린다
```

장점

- 구조가 단순하다. 별도로 설치하고 운영할 컨트롤러가 없고 v2의 CD흐름과 같다.
- 빌드부터 배포 후 테스트까지 한 워크플로우에서 순서대로 쓸 수 있다. 실패하면 그 자리에서 Actions 화면으로 바로 보인다.
- Git에 병합되면 바로 실행되어 반영 지연이 없다.

단점

- CI가 클러스터에 접속해야 한다. API 서버를 퍼블릭에 열지 않기로 했으므로 둘 중 하나가 필요하다.
    - API 서버를 열거나, VPC 안에 self-hosted 러너를 두어야 한다. 러너를 두면 러너가 새로 운영 대상이 되고, 러너가 클러스터 권한을 가지므로 러너가 뚫리면 클러스터가 뚫린다.
    - 어느 쪽이든 클러스터에 배포할 수 있는 자격증명을 CI가 가진다. 저장소와 워크플로가 늘어날수록 이 자격증명이 퍼지는 곳이 늘어난다.
- 파이프라인이 실행되는 순간에만 상태가 맞춰진다. 누군가 kubectl로 바꾼 값이 다음 배포 때까지 남고, 다음 배포가 그 값을 덮어쓸 때야 사라진다.
- 현재 클러스터가 어떤 상태인지에 대한 기준이 Git이 아니라 마지막으로 성공한 워크플로우 실행이다.

#### 클러스터가 당겨오는 방식 (pull, GitOps)

클러스터 안의 컨트롤러가 Git 저장소를 계속 지켜보고, 클러스터의 실제 상태가 Git과 다르면 맞춘다.

```bash
PR 병합
-> GitHub Actions가 이미지를 빌드해 ECR에 올리고, 배포 저장소의 이미지 태그를 바꾼다
-> 클러스터 안의 컨트롤러가 배포 저장소의 변경을 감지한다
-> 컨트롤러가 Git과 클러스터를 비교해 다른 부분을 적용한다
-> 이후에도 계속 비교하면서 어긋나면 알리거나 되돌린다
```

대표적인 도구는 ArgoCD와 Flux다. 

다른 도구도 있지만 후보에서 제외했다. 제외한 이유는 아래와 같다.

- Spinnaker
    - 멀티클라우드 배포 파이프라인 플랫폼. 파이프라인의 스테이지로 배포를 정의해서 밀어 넣는 방식이다.
    - 제외한 이유 : 학습 곡선이 가파르고, 배포 도구 하나가 여러 개의 서비스(파이프라인 실행, 클라우드 연동, 화면 등)로 구성되어 직접 운영해야 하는 컴포넌트가 많다. 클러스터 밖에서 클러스터로 접속하는 push구조라서 API 서버를 비공개하는 우리의 서비스와도 맞지 않는다.
- Jenkins X
    - Kubernetes 위에서 CI와 CD, 환경별 Git 저장소 관리를 한 묶음으로 제공한다.
    - 제외한 이유 : 정해진 방식을 따라야 하는 도구라서 학습이 필요하고, 쓰려면 CI까지 Jenkins X로 옮겨야 한다. 이미 GitHub Actions를 사용하고 있기 때문에 학습 난이도와 불편함을 감수하면서까지 사용할 이유는 없다고 판단했다.
- Weave GitOps
    - Flux위에서 화면과 기능을 얹은 도구다
    - 제외한 이유 : 결국 Flux를 쓰는 것이라 포함된다. 화면 외의 고급 기능을 설정을 더 해야 하고, 만든 회사인 Weaveworks가 사업을 접어 앞으로의 유지가 불확실하다.
- GitLab CI/CD
    - GitLab의 CI와 CD가 통합된 경험을 준다.
    - 제외한 이유 : GitLab의 저장소를 쓸 때 효과가 크다. 우리는 GitHub와 GitHub Actions를 쓰고 있어서 저장소와 CI를 옮겨야 한다.
- Codefresh
    - ArgoCD 기반의 상용 SaaS 배포 플랫폼이다. 통합된 화면을 준다.
    - 제외한 이유 : 내부가 ArgoCD라서 ArgoCD의 기능에 상용 화면과 비용이 붙는 것이다. 외부 SaaS가 우리 클러스터의 배포 권한을 가지게 되고 과금이 생긴다.

#### ArgoCD와 Flux 비교

#### ArgoCD

<aside>
💡

Argo CD는 Git에 저장된 Kubernetes 배포 설정을 기준으로, 클러스터의 실제 상태를 지속적으로 비교하고 동기화하는 GitOps 기반 CD 도구입니다.

</aside>

- ArgoCD는 애플리케이션 배포를 위해 선언적 관리를 사용하는데, 이는 애플리케이션을 배포할 때 명시적으로 원하는 상태를 정의하고, 이를 ArgoCD가 클러스터의 상태와 비교하여 원하는 상태로 유지하도록 한다. 그렇기 때문에 애플리케이션 배포 및 관리 과정에서 발생할 수 있는 실수나 오류를 방지할 수 있다.

Sync

<aside>
💡

Git 의 목표 상태를 클러스터에 적용하는 작업

</aside>

- 예를 들어서 이미지의 버전 변경

```
# Github 에 있는 yaml 파일에서
# image: myrepo/backend:1.1.0
image: myrepo/backend:1.2.0
```

- ArgoCD Sync 를 수행하면, →
    - k8s deployment.yaml 수정

Sync Status

- Git ↔ 클러스터의 상태가 일치하는지를 나타내는 값

| 상태 | 의미 |
| --- | --- |
| `Synced` | Git과 클러스터 상태가 일치합니다. |
| `OutOfSync` | Git과 클러스터 상태가 다릅니다. |
| `Unknown` | 상태를 정상적으로 비교하지 못했습니다. |

Health Status

- 애플리케이션 리소스가 정상적으로 동작하는지 나타냄

| 상태 | 의미 |
| --- | --- |
| `Healthy` | 리소스가 정상적으로 실행되고 있습니다. |
| `Progressing` | 배포나 변경이 진행 중입니다. |
| `Degraded` | 일부 리소스가 비정상 상태입니다. |
| `Missing` | Git에는 있지만 클러스터에 리소스가 없습니다. |
| `Unknown` | 상태를 판단할 수 없습니다. |

ArgoCD 동작 방식

```
1. 개발자가 애플리케이션 코드를 변경

2. CI가 테스트 및 이미지 빌드

3. 컨테이너 이미지를 Registry에 Push

4. Git의 배포 설정에서 이미지 태그 변경

5. Argo CD가 Git 변경을 감지

6. Git과 Kubernetes 상태 비교

7. Kubernetes 리소스 동기화

8. 배포 상태 확인
```

컴포넌트

- `argocd-application-controller`
    - 애플리케이션의 상태를 주기적으로 확인하고, Git에 정의된 상태와 클러스터 상태가 다르면 자동으로 동기화한다.
- `argocd-applicationset-controller`
    - ArgoCD의 ApplicationSet CRD를 관리하는 컨트롤러로, Helm values, Git 디렉터리 구조, Cluster 목록 등 다양한 source를 기반으로 여러 ArgoCD Application 리소스를 동적으로 생성한다.
- `argocd-dex-server`
    - ArgoCD의 SSO를 지원하는 인증 서버 역할로, 다양한 외부 ID Provider와 연동하여 인증을 처리한다.
- `argocd-notifications-controller`
    - ArgoCD 애플리케이션 상태 변경시 Slack, Webhook, Email등의 방식으로 알림을 보낸다.
- `argocd-redis`
    - 빠른 성능을 위해 application 상태나 diff 정보를 Redis에 캐싱하는 내부 캐시 및 상태 저장소 역할을 한다.
- `argocd-repo-server`
    - Git Repository를 다운받고, Helm, Kustomize 등을 사용해 매니페스트를 렌더링 한다.
- `argocd-server`
    - 사용자와 ArgoCD간의 인터페이스 역할을 하는 핵심 컴포넌트로 웹 UI, CLI 명령, API 요청을 처리한다.

장점

- 직관적인 UI/UX
    - 배포된 애플리케이션의 상태, 동기화 이력, 헬스 체크 등을 시각적으로 쉽게 파악할 수 있는 UI 제공
- 다양한 배포 전략 지원
    - 자동/수동 동기화, 사전/사후(Pre/Post) 동기화 훅, 롤백 등 유연한 배포 전략 제공
- 클러스터 관리
    - 단일 ArgoCD 인스턴스로 여러 Kubernetes 클러스터에 애플리케이션 배포 관리 가능
- RBAC
    - 세분화된 접근 제어를 통해 누가 어떤 리소스에 접근하고 어떤 작업을 수행할 수 있는지 정의
- 리소스 헬스 체크
    - 배포된 k8s 리소스의 헬스 상태를 자동으로 감지하고, 시각화하여 문제 발생 시 빠른 대응을 돕습니다

단점

- Kubernetes 외부 자원 관리 제한
    - ArgoCD는 Kubernetes 내부의 리소스 관리에 특화되어 있습니다. S3 버킷, RDS 인스턴스 등 Kubernetes 외부의 클라우드 인프라 자원을 직접 관리하는 데는 제한적
- 배포 전 사전 검증
    - 배포 전에 Helm diff와 같이 대규모 변경이나 위험한 변경사항을 미리 시뮬레이션하거나 확인하기가 번거롭다

#### Flux

<aside>
💡

kubernetes를 위한 GitOps 도구로, Git 저장소에 저장된 구성 파일을 기반으로 클러스터를 자동으로 동기화

</aside>

- GitOps ToolKit이라 불리는 모듈화된 컨트롤러들을 통해 관찰
- Kustomize, Helm, image automation 컨트롤러로 실제 클러스터에 리소스를 적용 및 갱신
- 기능별 컨트롤러(소스 가져오기, Helm 적용, Kustomize 적용, 알림)로 나뉘어 있고, 설정이 모두 Kubernetes 리소스다. 이미지 태그를 Git에 자동으로 써 주는 기능도 있다.

Component

- Source Controller
    - GitRepository, HelmRepository, Bucket 등 외부 소스 변화를 감지
- Kustomize Controller
    - Kustomization CR을 통해 Kustomize 오버레이를 빌드 및 적용
- Helm Controller
    - HelmRelease CR로 Helm 차트를 관리하고, 의존성 차트도 함께 동기화
- Notification Controller
    - Slack, Email 등으로 배포 이벤트를 알림
- Image Automation Controller
    - OCI 레지스트리의 최신 이미지 태그를 검사하고, Git 매니페스트의 이미지 태그를 자동으로 업데이트
- Image Reflector Controller
    - 레지스트리 메타데이터를 kubernetes CR에 반영하여 다른 컨트롤러가 사용할 수 있도록 하며, ImageRepository에 지정한 이미지 저장소를 주기적으로 조회하고 ImagePolicy에 정의한 버전 선택 규칙에 따라 사용할 이미지 태그나 digest를 결정한다.

장점

- 경량 아키텍처
    - 필요한 컨트롤러만 선택적인 설치가 가능하다. 예를 들면
        - Helm 안쓰면 Helm Controller 설치안해도된다.
        - 권한을 팀별 Service Account로 나눠 쓰는 방식이 Kubernetes의 RBAC와 그대로 맞는다.
- 네이티브 이미지 자동 업데이트
    - CI에서 새 이미지를 빌드하면, Flux가 자동으로 감지하여 Git Repository의 매니페스트를 업데이트합니다. 이 기능은 “CI가 이미지를 빌드하면, Flux가 Git에 Commit하고 다시 Flux가 그 커밋을 감지해서 배포” 하는 완전 자동화 루프

단점

- 직관적인 UI 부족
    - ArgoCD와 다르게 기본 웹 UI를 제공하지 않아 CLI 기반으로 상태를 확인해야한다.
    - 화면은 별도 도구를 붙여야 하고, 문제가 생기면 어느 리소스가 어긋났는지 CLI로 찾아야 한다.
- 디버깅 복잡도
    - 여러 컨트롤러가 독립적으로 동작하므로, 문제 발생 시 어떤 컨트롤러에서 이슈가 발생했는지 파악해야합니다.

선택 

- ArgoCD로 당겨 오는 방식을 쓴다.
- 이유
    - 가장 중요하게 생각한 부분은 디버깅 편의성과 직관적인 UI였다.
    - Flux가 리소스 사용량이 적기 때문에 확실한 이점이 있으나, 독립적인 컨트롤러로 인한 디버깅과 CLI를 주로 사용하기 때문에 장애 대응시 불편함이 생길 수 있다. 하지만 ArgoCD는 직관적인 UI를 제공하여 장애 대응시 가시성을 제공하기 때문에 장애대응이 더 편할 수 있다고 생각했다.
    - 서비스가 확장하면서 운영 복잡도가 크게 증가하면서, 얼마나 빠르게 장애를 대응하고 정상적으로 복구할 수 있는지를 중요하게 생각하게 되었고, 이는 기술적인 선택에서도 적용되었다.
    - 3번에서 API 서버를 퍼블릭에 열지 않기로 했다. pull 방식은 클러스터 안의 컨트롤러가 GitHub를 보므로 들어오는 경로가 필요없다. CI가 가진 권한은 ECR에 이미지를 올리는 것과 배포 저장소에 쓰는 것뿐이고, 클러스터에 대한 권한은 없다.
    - Git과 실제 클러스터에 대한 어긋남을 감지하는 것이 핵심이다. ArgoCD는 계속 비교하므로 이런 어긋남이 바로 보이고, selfHeal을 켜면 Git 상태로 되돌린다.
    - Flux도 같은 pull 방식이지만, ArgoCD를 고르는 이유는 팀별 AppProject, 상태를 보는 화면, sync window를 기본으로 쓸 수 있기 때문이다.
- Trade-off
    - Git에 병합한 뒤 클러스터에 반영되기까지 ArgoCD의 확인 주기만큼 지연이 있다(기본 3분). webhook으로 줄일 수 있지만 GitHub가 ArgoCD에 닿아야 해서 클러스터를 밖에 여는 쪽으로 가야해서 쓰지 않는다. 급할 때는 수동 refresh를 한다.
    - ArgoCD가 죽으면 새 배포가 멈춘다. 이미 떠 있는 Pod에는 영향이 없다.
    - 배포 결과가 Actions 화면에 나오지 않는다. 배포가 끝났는지는 ArgoCD화면과 알림으로 봐야 한다. 배포 직후 스모크 테스트도 Actions가 아니라 ArgoCD 쪽이나 별도 워크플로로 옮겨야 한다.
- 감수하는 이유
    - 지연은 하루에 몇 번 배포하는 규모에서 3분이 서비스에 주는 영향이 작다고 판단했고, 급하면 수동으로 실행할 수 있다.
    - ArgoCD가 죽었을 때만 VPN이나 SSM으로 접속해 kubectl로 직접 대응하고, 복구한 뒤 Git에 반영하면 된다.

- 참고자료 : https://aidenslab-newsletter.beehiiv.com/p/119-gitops-pull-push
- 참고자료 : https://www.cloudbro.ai/t/%F0%9F%9A%80-%EC%B6%94%EC%B2%9C-%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5-6%EA%B0%80%EC%A7%80-%EC%B4%9D%EC%A0%95%EB%A6%AC-%EB%A9%B4%EC%A0%91%EB%B6%80%ED%84%B0-%EC%8B%A4%EB%AC%B4%EA%B9%8C%EC%A7%80/3319
- 참고자료 : https://github.com/100-hours-a-week/KTB4-16th-AI/actions
- 참고자료 : https://www.ibm.com/kr-ko/think/insights/kubernetes-deployment
- 참고자료 : https://tech.ktcloud.com/entry/2025-05-ktcloud-kubernetes-gitops-appofapps-%EA%B5%AC%ED%98%84%ED%99%98%EA%B2%BD-%EC%A0%84%EB%9E%B5
- 참고자료 : https://www.computerweekly.com/blog/Open-Source-Insider/CNCF-Argo-CD-is-top-of-the-GitOps-pops-for-Kubernetes?utm_content=340148053&utm_medium=social&utm_source=linkedin&hss_channel=lcp-12893459
- 참고자료 : https://docs.aws.amazon.com/ko_kr/prescriptive-guidance/latest/eks-gitops-tools/comparison.html
- 참고자료 : https://github.com/100-hours-a-week/lulu-til/blob/main/July/2026-07-28.md

### 4.3. 저장소 구성과 ArgoCD 배치

저장소 구성과 ArgoCD 배치를 비교해본다.

#### 앱 코드와 배포 정의를 같은 repo에 둘 때

현재 레포 안에 deploy/ 디렉터리를 만들어 매니페스트를 두는 방식이다.

- 장점
    - 새 환경변수를 쓰는 코드와 배포 설정을 같은 PR에서 리뷰할 수 있다. 코드와 설정이 어긋날 일이 줄어든다.
    - 저장소가 하나라 권한과 PR 흐름을 따로 만들 필요가 없다.
- 단점
    - 커밋이 앱 코드 히스토리에 섞여서 코드 변경 이력을 보기 어려워진다.
    - 코드를 바꿀 수 있는 사람이 곧 prod 설정을 바꿀 수 있는 사람이 된다. ArgoCD에서는 Git에 쓸 수 있는 권한이 배포 권한이다.
    - 개발이 단일 레포에서 이뤄지므로 병합이 잦다. 병합마다 ArgoCD가 확인할 대상이 늘어난다.

#### 배포 저장소를 따로 둘 때

- 장점
    - 위의 단점이 없다. 이미지 태크 변경 커밋은 이 저장소에만 쌓이고, prod 디렉터리에는 따로 승인 규칙을 건다.
    - 이 저장소 하나가 클러스터에 선언된 상태 전체다. 무엇이 어디에 배포되어 있는지 이 저장소만 보면 된다.
- 단점
    - 저장소가 두 곳이 된다. 새 환경변수를 쓰는 코드는 앱 repo로, 그 값을 넣는 설정은 배포 repo로 나뉜다. 코드가 먼저 나가고 설정이 늦으면 Pod가 환경변수가 없어서 실패한다.

선택

- 배포 저장소를 따로 둔다.
- 이유
    - 권한 분리가 가능하다.
    - 저장소가 두 곳이 되는 것 이외에는 배포 저장소의 장점이 더 크다고 판단했다.

#### ArgoCD를 클러스터마다 둘지, 하나로 모을지

- ArgoCD 하나가 여러 클러스터를 관리하는 방식(hub)
    - 장점
        - 중앙에서 멀티 클러스터의 상태를 통합적으로 추적하여 관리하면, 하나의 대시보드에서 모든 클러스터의 애플리케이션 상태를 확인할 수 있고 문제점을 빠르게 파악할 수 있다.
    - 단점
        - ArgoCD가 각 클러스터의 API 서버에 접속해야 한다. API 서버를 비공개로 두었기 때문에, 접속 경로와 자격 증명을 따로 관리해야 한다. 이 ArgoCD가 장애이거나 뚫리면 모든 환경에 영향이 간다. 환경마다 클러스터를 따로 둔 이유가 한 환경의 문제가 다른 환경에 번지지 않게 하려는 것이었는데, 배포 도구가 하나로 묶이면 그 격리가 약해진다.
        - 멀티 클러스터 배포는 네트워크 간의 통신과 접근 권한 같은 추가적인 설정이 필요하다.
- 클러스터마다 ArgoCD를 하나씩 두는 방식
    - 장점
        - 각 클러스터가 자기 안에서 Git만 보면 된다. 클러스터를 지우고 다시 만들어도 ArgoCD 설치로 그 클러스터가 독립적으로 복구된다.
    - 단점
        - ArgoCD가 환경 수만큼 늘어 운영과 업그레이드 대상이 많아진다. 화면도 환경마다 따로다.
        - 관리 클러스터가 많아짐에 따라 각각의 ArgoCD로 모든 클러스터의 상태와 변화를 실시간으로 파악하는 데에 오래 걸린다.
        - 여러 환경의 ArgoCD를 오가며 환경별 상태나 버전 차이와 같은 문제를 빠르게 찾는 것이 쉽지 않다.
- 선택 : 클러스터 마다  ArgoCD를 둔다.
    - 환경 분리와 비공개 API 서버를 그대로 지키는 쪽이다. ArgoCD는 system 노드 그룹에 둔다. 운영 대상이 늘어나는 것은 같은 구성을 Terraform으로 설치하고 같은 저장소의 argocd/ 로 관리해서 줄인다.
    - 또한 현재 클러스터 개수가 많은 것이 아니기 때문에 운영과 업그레이드 대상이 크게 늘어나는 것도 아니고, 화면도 클러스터 개수 만큼만 보면 된다.

- 참고자료 : https://techblog.uplus.co.kr/%ED%86%B5%ED%95%A9-argocd-%EA%B5%AC%EC%B6%95%EA%B8%B0-3bd300074cb5

### **4.4. 매니페스트 작성 도구: YAML, Kustomize, Helm**

Application 한 개를 클러스터에 올리려면 Deployment, Service, HTTPRoute, HPA, ExternalSecret 같은 리소스들이 필요하다. 이것을 어떻게 만들고 환경별로 다르게 할지를 정한다. 

#### 순수 YAML

Application마다, 환경마다 매니페스트 파일을 그대로 작성한다.

- 장점 : 파일이 곧 결과라서 무엇이 적용되는지 읽으면 알 수 있다. 배울 것이 없다.
- 단점 : 구조가 거의 같은 Application 8개를 환경 2개로 복제하면 파일이 크게 늘고, probe나 종료 설정 같은 공통 값을 고칠 때 모든 파일을 고쳐야 한다. 하나를 빠뜨리면 Application마다 표준이 달라진다.

#### Kustomize

<aside>
💡

kubernetes 매니페스트를 커스터마이징하는 도구이다.

</aside>

Base, Overlay

- 모든 환경에서 공통으로 사용되는 리소스 파일을 배치합니다. (예: deployment.yaml)
- production이나 staging과 같은 각 환경을 위한 새로운 디렉터리 (overlay)를 만들고, 여기에는 해당 환경에만 특화된 kustomization.yaml 파일을 둡니다.

Helm과의 차이점: Helm이 정해진 템플릿에 변수 값을 채워 넣어 결과물을 만드는 방식이라면, Kustomize는 원본(base) 매니페스트에 변경 사항을 덧씌우는(Overlay/Patch) 방식으로 동작한다.

예시

```yaml
.
├── base                  # 공통 파일 
│  ├── deployment.yaml
│  └── kustomization.yaml
├── production            #  prod 환경 전용 변경 사항
│   └── kustomization.yaml 
└── staging               # staing 환경 전용 변경 사항
   └── kustomization.yaml 
```

- base 디렉터리에는 모든 환경이 공유하는 핵심 리소스 정의를, overlay 디렉터리에는 각 환경의 고유한 변경 사항을 정의합니다.

- 장점
    - 템플릿 문법이 없어서 base가 순수 YAML이고 읽기 쉽다. kubectl에 내장되어 있다. 환경별 차이를 patch로만 둔다.
    - base와 overlay 구조가 직관적이다
    - 실제로 무엇이 바뀌는지 코드 리뷰에서 확인하기 쉽다.
    - 별도의 템플릿 문법을 거의 배우지 않아도 된다.
- 단점
    - 리소스를 만들지 말지 정하는 조건 분기를 표현하기 어렵다. Application마다 Deployment를 쓸지 CronJob을 쓸지, HPA를 쓸지, KEDA를 쓸지, ExternalSecret이 몇 개인지가 다를 수 있다. 이런 차이는 base를 Application 유형별로 나눠야 해서 base가 여러 개로 갈라진다. 값을 바꿀 수 있는 곳이 patch 대상 경로로 정해져 있어서 팀에게 열어주는 값의 범위를 제한하기도 어렵다.
    - overlay가 너무 많아져 오히려 최종 결과를 추적하기가 어려워질 수 있고, Helm처럼 릴리스 단위의 설치 이력과 롤백을 직접 관리해주지도 않는다.

#### Helm

<aside>
💡

여러 Kubernetes YAML 파일을 하나의 설치 패키지인 `Chart` 로 묶고, 설정값만 바꿔 반복적으로 설치, 업데이트할 수 있게 해주는 Kubernetes 패키지 관리자 입니다.

</aside>

템플릿 차트와 값 파일로 나눈다. 차트에 구조를 한 번 쓰고 Application마다 값만 둔다.

왜 사용하는가?

- kubectl 명령을 해서 생성 및 배포한다
    - Service, pod, configMap
- yaml은 정적 파일이기 때문에 리소스 별로 yaml파일을 만드는데 하나의 환경에선 문제가 없을 수도 있지만, 환경마다 리소스 구조가 같고 값만 다른 것 즉, 반복되는 YAML 구조는 유지보수하기가 까다롭다
- 리소스가 많아짐에 따라 동일한 형태를 같은 환경에 대해 동적으로 생성해주는 Tool이 필요하게 됐다

장점

- 템플릿 기능
    - 복잡한 YAML 파일들을 그대로 두고, 오직 values.yaml이라는 파일 하나의 원하는 설정값만 적어주면 Helm이 알아서 결합하여 배포하기 때문에 그로 인해 환경별 관리가 쉬워집니다
- 쉬운 롤백
    - 만약 새로 업데이트한 애플리케이션에 문제가 생겼다면, helm rollback 명령어로 이전 상태로 빠르게 되돌릴 수 있다.

단점

- 보안 우려
    - Chart의 출처를 신중히 확인해야한다 비공식 레포는 안전하지 않을 수 있다.
- 복잡성
    - Helm Template에 조건문과 반복문이 늘어나면 복잡성이 증가하고 템플릿만 보고서 실제로 어떤 매니페스트가 만들어지는지 바로 알기 어렵고, 단순한 환경 차이만 관리하려는데 구조가 지나치게 커질 우려가 있다.

선택

- Helm 공통 차트와 Application별 values를 쓴다
- 이유
    - 우리 Application은 네임스페이스가 분리되어 있지만, Deployment, Service, NetworkPolicy, ServiceAccount, HPA등과 같이 필요한 리소스의 형태가 유사하다. Kustomize로 관리하면 서비스별 차이와 환경별 차이를 각각 패치해야 하므로 관리할 파일이 크게 늘어난다. 반면 Helm은 공통 차트 하나에 서비스별, 환경별 차이만 values로 분리할 수 있다.
    - Application 별 차이를 Kustomize base로 풀면 유형마다 base가 갈라지고, 순수 YAML이면 중복이 된다. 또한 Application이 늘 때 values 파일 하나가 늘어나는 것으로 끝난다.

### 4.5. Application 배포 전략

새 버전으로 Pod를 바꾸는 방식을 정한다.

#### Recreate

- 기존 Pod를 모두 내린다 → 새 Pod를 모두 띄운다
- 장점 : 구버전과 신버전이 동시에 떠 있는 시간이 없다. 추가 자원이 필요 없다.
- 단점 : 내려가 있는 동안 서비스가 끊긴다. 무중단 배포가 불가능하다.

#### Rolling Update

- 새 Pod를 하나 띄운다 → 새 Pod가 Ready가 되면 기존 Pod를 하나 내린다 → 모두 바뀔 때까지 반복
- 장점 : 교체 중에도 서비스가 유지된다. Kubernetes 기본 방식이라 추가 도구가 필요없다. v2 MIG 롤링 업데이트와 같은 개념이다.
- 단점
    - 구버전과 신버전이 같은 DB와 같은 큐를 쓰는 시간이 생긴다. 스키마 변경은 두 버전이 모두 동작해야 한다.
    - 교체 중에 Pod가 maxSurge만큼 더 떠서 노드 용량이 필요하다. 여러 팀이 동시에 배포하면 노드 용량이 부족해질 수 있다.
    - 카나리 배포에 비해 롤백 복잡도가 높아질 수 있다.
        - **Canary**
            - v1 90%, v2 10% → 문제 발견 → v1 100%, v2 0%로 트래픽을 되돌린다.
            - 기존 버전이 전체 요청을 처리할 수 있는 상태라면, Pod 재생성을 기다리지 않고 트래픽 복귀를 시작할 수 있다.
        - **Rolling Update**
            - 이전 버전으로 롤백하면 이전 Pod 템플릿을 기준으로 다시 교체가 진행된다.
            `kubectl rollout undo`로 실행할 수 있지만, 기존 Pod가 충분히 남아 있지 않으면 재기동과 준비 시간이 필요하다.

#### Blue/Green

- 현재 버전(Blue)는 그대로 둔다 → 새 버전(green) 전체를 따로 띄워서 검증한다 → 트래픽을 한 번에 green으로 바꾼다 → 문제가 있으면 트래픽을 blue로 되돌린다
- 장점 : 전환과 되돌림이 순간적이다. 전환 전에 새 버전 전체를 검증할 수 있다.
- 단점
    - 배포 중에 필요한 자원이 두 배가 된다. 두 버전이 같은 DB를 쓰므로 스키마 호환 문제는 Rolling과 똑같다. 쿠버네티스 기본 기능만으로는 전환을 직접 구현해야 한다. 일반적으로 Argo Rollouts 같은 도구를 쓴다.
    - 여유 노드 자체의 유휴 자원이 크지 않고, Green을 위한 자원을 2배로 유지해야하는 부분에서 운영 비용을 2배로 유지해야한다. 이 부분은 비용을 고려하여 클라우드 이전을 한 우리의 이유와도 맞지 않는다.

### Canary

- 새 버전으로 트래픽의 일부만 보낸다 → 에러율과 지연을 보면서 비율을 단계적으로 올린다 → 문제가 있으면 비율을 0으로 되돌린다
- 장점
    - 초기 유연한 트래픽 분배를 통해 전체 서비스로의 장애 확산을 방지할 수 있고, 장애 발생시 롤백이 간편하다.또한 트래픽 비율을 조절하여 검증 범위를 점차 늘리며 검증해나갈 수 있다.
    - 문제가 있는 버전의 영향이 소수의 사용자에 한정된다. 지표로 판단하므로 헬스 체크를 통과한 기능 오류도 잡는다.
    - Gateway API를 사용하여 버전별 트래픽 분배를 통해 카나리 배포를 진행할 수 있다.
- 단점
    - 트래픽 분할 모니터링, A/B 테스트 로직등과 같은 추가 운영 복잡도가 증가합니다.
    - 에러율과 지연으로 새 버전을 판단하는 기준(SLO)과 지표 수집이 먼저 있어야 한다. 기준이 없으면 단계를 올릴지 말지 사람이 보고 정해야 한다.
    - 트래픽을 나누는 계층이 필요하고, 구현 난이도가 가장 높다.

선택

- 기본은 Rolling Update이고 maxSurge 1, maxUnavailable은 0이다. v2 MIG와 같은 값으로 선정했다.
- 이유
    - 현재는 여유 노드 자원이 제한적이고, 배포 과정에 필요한 추가 자원을 줄이는 것이 중요한데 Rolling Update는 Kubernetes Deployment가 기본 지원하고, `maxSurge`와 `maxUnavailable`을 통해 추가 Pod 수와 배포 중 가용 Pod 수를 조절할 수 있어 현재 운영 환경에 적합하다고 판단했다.
    - 또한 채팅 서비스를 사용하는 우리 서비스에서 WebSocket 기반 채팅은 연결을 장시간 유지하므로, 
    Gateway API의 가중치를 변경하더라도 기존 연결의 처리 버전이 바뀌지 않는다. 따라서 Canary의 트래픽 비율만으로 실제 메시지 처리 비중을 통제하기 어렵고, 문제 발생 시에도 기존 연결의 종료와 재접속을 함께 관리해야 한다.
    - Canary가 필요한 만큼 장애가 큰 손실로 일어나는 서비스가 아니라고 판단했다.
    - Blue/Green은 배포 중에 필요한 자원이 두 배가 되고, 스키마 호환은 Rolling과 똑같이 필요하다. 롤링 방식의 롤백 시간은 현재의 서비스에서 수용할 수 있는 부분으로 결정했다.
    - 운영 인원 4명이 CP까지 맡는 상황에서 컴포넌트를 필요한 만큼만 두고자 한다.
    - 다만 Rolling Update에서도 Pod 종료 시 채팅 연결이 끊길 수 있으므로, 종료할 Pod의 신규 연결 유입을 차단하고 클라이언트의 재접속, 채팅방 재구독, 누락 메시지 복구를 함께 설계한다.

### 4.6. 배포 흐름

!image.png