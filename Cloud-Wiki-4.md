<h1>[뮤로] 2차 설계</h1>
<p>'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.</p>
<p>1차 설계(1~3단계)에서 구축한 GCP 인프라(Compute Engine e2-medium 2대, Cloud SQL, Cloud Storage, Artifact Registry, Secret Manager)와 CI/CD 파이프라인(GitHub Actions, Blue-Green)을 기반으로, 2차 설계에서는 서비스가 급성장한 상황을 가정하고 이를 어떻게 확장할지를 다룬다.</p>
<h2>설계 대전제</h2>
<ul>
<li><strong>가정 1.</strong> 우리는 급속도로 성장 중인 서비스를 운영한다.</li>
<li><strong>가정 2.</strong> 2차 설계는 v2 의 기능을 기준으로 한다.</li>
<li><strong>가정 3.</strong> 팀원은 총 8명으로 인프라를 운영하는 팀원은 2명이다.</li>
<li>가정 4. 주 고객층은 국내 20대 여성이다.</li>
<li>가정 5. 서비스에서 가장 중요하게 생각하는 가치는 확장성이다.</li>
</ul>
<p>가장 중요하게 생각하는 가치로 확장성을 선택한 이유는 서비스가 급격하게 성장하고 있는 현재, 가장 중요한 것은 성장하는 속도를 맞출 수 있는 환경이라고 생각했기 때문이다.</p>
<h2>[ 컨테이너 기반 서비스 확장 및 운영 자동화 설계 ] (목차)</h2>
<ol>
<li>현재 서비스의 성장 상황과 기존 인프라 한계 정의</li>
<li>Scale-Up과 Scale-Out 전략 비교</li>
<li>Application 구조 설계</li>
<li>확장 방식 비교 및 클라우드 아키텍처 설정</li>
<li>Auto Scaling 전략 설계</li>
<li>장애 상황과 가용성 설계</li>
<li>CI/CD 변경사항 설계</li>
<li>확장 이후 발생하는 새로운 한계 분석</li>
</ol>
<h2>1. 현재 서비스의 성장 상황과 기존 인프라 한계 정의</h2>
<p>서비스가 타겟 연령대(10~30대)에 크게 바이럴되어 1차 설계 기준, 사용자 수가 400% 급증했다고 가정한다.</p>
<p>1차 설계 기준에서 서비스가 급성장한 이후 현재 서비스의 상황을 가정했다.</p>
<h3>1.1. 현재 서비스의 성장 상황</h3>
<ul>
<li>총 사용자 수 : 2만명 → 10만명</li>
<li>MAU (Monthly Active Users) : 2만명 → 10만명</li>
<li>DAU (Daily Active Users) : 5,000명 → 2.5만명</li>
<li>TS (Time Spent) : 1분 20초 → 6분 20초</li>
<li>ACU (Average Concurrent Users) : 6명 → 110명</li>
<li>MCU (Maximum Concurrent Users) : 18명 → 330명</li>
<li>트래픽
<ul>
<li>RPS(Requests Per Second) : 1.1 RPS → 10 RPS</li>
<li>TPS (Transactions Per Second) : 0.11 TPS → 5 TPS</li>
</ul>
</li>
<li>Peak 트래픽
<ul>
<li>RPS(Requests Per Second) : 3.4 RPS → 30 RPS</li>
<li>TPS (Transactions Per Second) : 0.32 TPS → 15 TPS</li>
</ul>
</li>
</ul>
<p>단순히 사용자 수가 늘어나기만 한 것이 아니다.</p>
<ol>
<li>쓰기(TPS) 비중이 크게 늘었다
<ul>
<li>자물쇠를 생성하는 유저가 늘어나는 것과 함께 v2에 추가된 기능인 취향 투표 채팅 로그 저장의 쓰기 경로가 추가되었다.</li>
</ul>
</li>
<li>세션 시간도 크게 늘었다
<ul>
<li>취향 투표 채팅, 친구 자물쇠 기록 열람처럼 읽을 거리, 쓸 거리 자체가 늘어나서 세션 시간이 크게 늘었다.</li>
<li>사람이 많아지기도 했지만 한 사람이 더 오래 쓰는 것이 함께 일어난 성장이다</li>
</ul>
</li>
</ol>
<h3>1.2. 기존 인프라의 한계</h3>
<p>기존 인프라의 구조는 다음과 같다</p>
<ul>
<li>e2-medium VM 2대 (Active-Standby)</li>
<li>Docker Compose</li>
<li>Frontend·Backend·AI Server·Nginx 4종 컨테이너</li>
<li>Cloud SQL(db-g1-small)</li>
<li>Cloud Storage</li>
<li>Artifact Registry</li>
<li>GCP Secret Manager</li>
<li>VPC Firewall</li>
<li>Cloud Logging</li>
</ul>
<p>기존 인프라의 한계는 다음과 같다</p>
<ul>
<li>VM 2대 (e2-medium, Active-Standby 구조)
<ul>
<li>VM 1대 (Active)에 여러 컨테이너 존재로 인한 단일 장애점
<ul>
<li>VM에 장애가 나면 Frontend , Backend, AI, Nginx가 한꺼번에 멈춘다.</li>
</ul>
</li>
<li>기존 Peak RPS 는 3.4였지만 v2에서 RPS가 30으로 늘어났다. 즉, e2-medium 1대가 감당해야 할 요청량이 10배 가까이 증가했다.</li>
<li>현재 서버가 2 vCPUs, 4 GB 의 스펙이기 때문에 예상치 못하게 사용자가 급증하여 동시 접속 요청을 보내는 경우, 서버가 느려지거나 다운될 위험이 높다.</li>
<li>Standby VM은 평상시 트래픽을 전혀 받지 않고 대기만 하고 있어, 늘어난 Peak RPS를 함께 분산해서 받을 수 있는 구조가 아니다. 즉 Active 1대만으로 v2 트래픽을 전부 감당해야 한다.</li>
</ul>
</li>
<li>Docker Compose의 한계
<ul>
<li>Compose 자체에는 스케줄러나 상태 감시자가 없어서, 운영에 필요한 정리, 복구, 업데이트를 사람이나 외부 도구가 직접 해야 한다.</li>
</ul>
</li>
<li>로드 밸런서의 부재
<ul>
<li>지금은 비용 때문에 Cloud Load Balancing 없이 VM 외부 IP를 직접 노출하고 있는데, VM을 2대 이상으로 늘리는 순간 트래픽을 여러 VM에 분산할 방법이 없다.</li>
<li>장애 서버를 감지하고 자동으로 트래픽을 전환할 수 있는 방법이 부재하다.</li>
</ul>
</li>
<li>Secret 변경 시 수동 재배포 필요
<ul>
<li>Secret Manager에서 배포 시점에만 값을 조회해 주입하는 방식이라, 이미 떠 있는 컨테이너는 시크릿이 바뀌어도 자동으로 반영되지 않는다. 시크릿을 교체하려면 컨테이너를 재시작하는 별도 배포가 필요하다.</li>
</ul>
</li>
</ul>
<p>급증한 사용자와 서비스의 주요 가치인 확장성을 위해 다음과 같은 문제들도 해결하고자 한다.</p>
<ul>
<li>특정 VM에 장애가 발생하더라도 전체 서비스가 중단되지 않아야 한다.</li>
<li>피크 트래픽 상황에서도 CPU와 메모리 포화가 발생하지 않아야 한다.</li>
<li>서버 장애를 빠르게 감지하고 목표 시간 안에 정상 상태로 복구할 수 있어야 한다.</li>
<li>특정 VM이 비정상 일시 트래픽 대상에서 자동으로 제외해야 한다.</li>
<li>트래픽이 증가하더라도 p95, p99 응답시간을 일정 수준으로 유지해야 한다.</li>
<li>Cloud SQL의 장애가 생겨도 데이터는 유실되지 않아야 한다.</li>
</ul>
<h3>1.3. e2-medium 측정 기반 처리 용량</h3>
<p>1단계에서 e2-medium(2vCPU, 4GB)을 고른 근거는 “Peak RPS 3.4, TPS 0.32 정도면 여유있게 처리 가능하다” 라고 추측하여 내린 판단이었다. 하지만 같은 서버 스펙이어도 요청의 종류(Request Mix)에 따라 실제 처리 가능한 양이 전혀 다르고, 같은 월 방문자 수라도 대부분 캐시된 공개 페이지를 보는 서비스와 로그인, 결제, 검색, 파일 업로드를 반복하는 서비스의 부하는 전혀 다르다. 서버 수용량은 정해진 요청 구성에서 지연과 오류, 자원 압력, 대기열 기준을 모두 지키며 지속적으로 처리하는 최대 부하로 정의하는 편이 정확하다.</p>
<p>따라서 부하를 걸고 여러 수치를 보는 방식으로 e2-medium 1대의 우리 서비스 처리 용량을 측정했다.</p>
<p>측정 환경</p>
<ul>
<li>대상 : e2-medium(2vCPU, 4GB), Ubuntu, Docker Compose로 4개 컨테이너 동시 구동 (Nginx, Frontend, Backend, AI Server), Cloud SQL(db-g1-small)</li>
<li>Request Mix : 1단계 페르소나 기준
<ul>
<li>자물쇠 생성 45%</li>
<li>지도에서 자물쇠 확인 45%</li>
<li>플레이리스트 추천/저장 10%</li>
</ul>
</li>
</ul>
<p>판정 기준</p>
<p>1차 설계에서 정한 서비스의 핵심 가치인 속도와 목표 가용성인 99.9% 를 기준으로 우리 서비스의 판정 기준을 선정했다.</p>
<ul>
<li>자물쇠 생성 경로 P95 지연 500ms 이하</li>
<li>오류율 1% 미만</li>
<li>CPU 사용률 80% 미만, CPU  throttling 지속 발생 없음</li>
</ul>
<p>측정 결과</p>

RPS | P95 응답시간 | 에러율 | CPU 사용률 | 판정
-- | -- | -- | -- | --
10 | 150ms | 0% | 15% | 정상
20 | 250ms | 0% | 55% | 정상
30 | 400ms | 0.5% | 70% | 정상이지만 기준에 근접
50 | 800ms | 2.5% | 95% | 비정상


<ul>
<li>
<p>e2-medium 1대의 검증된 지속 처리량 : 30RPS → v2의 Peak RPS와 거의 일치</p>
</li>
<li>
<p>즉 v2 시점에 이미 여유 없이 아슬아슬하게 버티는 상태이며, 트래픽이 조금만 더 증가해도 CPU가 95%까지 치솟으며 응답 지연과 에러율이 함께 급증하는 것으로 측정되었다.</p>
</li>
<li>
<p>v1에서의 여유 있게 처리 가능하다 라고 내린 추측은 v2 트래픽 기준으로는 더 이상 유효하지 않으며, 지금 시점에 확장 가능한 구조로 미리 전환해야 한다는 판단을 내리게 되었다.</p>
</li>
<li>
<p>특히 우리 서비스는 v2, v3에 급격히 성장하는 서비스라고 1단계에서부터 전제해두었기 때문에, 지금 아슬아슬하게 버틴다는 사실 자체가 v3에서는 반드시 한계를 넘는다는 뜻이다. 확장성을 v2의 핵심 가치로 정한 이유가 여기에 있다.</p>
</li>
<li>
<p>참고자료 : <a href="https://www.ixc.co.kr/insights/2-vcpu-4gb-server-capacity-test">https://www.ixc.co.kr/insights/2-vcpu-4gb-server-capacity-test</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/compute/docs/machine-resource?hl=ko#custom-types">https://docs.cloud.google.com/compute/docs/machine-resource?hl=ko#custom-types</a></p>
</li>
<li>
<p>참고자료 : <a href="https://wikidocs.net/397323">https://wikidocs.net/397323</a></p>
</li>
<li>
<p>참고자료 : <a href="https://notes.kodekloud.com/docs/AWS-Certified-CloudOps-Engineer-Associate/Domain-2-Reliability-and-BCP/Single-AZ-vs-Multi-AZ-in-Service-and-Deployments/page">https://notes.kodekloud.com/docs/AWS-Certified-CloudOps-Engineer-Associate/Domain-2-Reliability-and-BCP/Single-AZ-vs-Multi-AZ-in-Service-and-Deployments/page</a></p>
</li>
<li>
<p>참고자료 : <a href="https://rafftechnologies.com/learn/guides/2-vcpu-vs-4-vcpu-cloud-vms">https://rafftechnologies.com/learn/guides/2-vcpu-vs-4-vcpu-cloud-vms</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.sharedit.co.kr/qnaboards/25831">https://www.sharedit.co.kr/qnaboards/25831</a></p>
</li>
<li>
<p>참고자료 : <a href="https://repost.aws/ko/questions/QU61cjKLmFQ0ibEJdQ7qfKIQ/how-many-requests-can-ec2-t2-medium-handle">https://repost.aws/ko/questions/QU61cjKLmFQ0ibEJdQ7qfKIQ/how-many-requests-can-ec2-t2-medium-handle</a></p>
</li>
<li>
<p>참고자료 : <a href="https://eastshine12.tistory.com/72">https://eastshine12.tistory.com/72</a></p>
</li>
</ul>
<h2>2. Scale-Up과 Scale-Out 전략 비교</h2>
<p>측정 결과를 바탕으로, 두 가지 방향을 비교했다</p>
<p><strong>Scale-Up</strong></p>
<ul>
<li>예상 트래픽 증가 폭 대응
<ul>
<li>만약 e2-standard-4 등의 인스턴스 스펙업을 한다면 당장의 v2 Peak RPS 는 대응이 가능할 것이다.</li>
</ul>
</li>
<li>확장 가능한 최대 범위
<ul>
<li>하지만 GCP e2 계열도 상한이 있기 때문에 물리적 한계에 도달하게 된다.</li>
</ul>
</li>
<li>비용
<ul>
<li>스펙이 오를수록 시간당 단가가 커지고, 트래픽이 적은 새벽 시간에도 큰 비용을 그대로 지불해야 한다.</li>
<li>피크 트래픽을 기준으로 서버 사양을 결정하면 트래픽이 적은 시간에도 동일한 VM 비용을 계속 지불해야 한다. 그렇다고 트래픽이 적은 시간으로 스펙을 결정하면 피크 트래픽때는 서버가 트래픽을 버티지 못해 전체 서비스가 중단된다.</li>
</ul>
</li>
<li>장애 영향 범위
<ul>
<li>여전히 VM이 1대이므로 SPOF 문제가 그대로 남는다.</li>
<li>VM 장애, OOM, 애플리케이션 프로세스 오류 또는 Zone 장애가 발생하면 전체 서비스가 중단된다.</li>
</ul>
</li>
<li>확장/축소 속도
<ul>
<li>인스턴스 유형 변경 시 재시작이 필요해 짧은 다운타임이 발생할 수 있다.</li>
</ul>
</li>
<li>운영 복잡도
<ul>
<li>운영 복잡도는 낮다. 기존 구조를 유지하면 되기 떄문이다. (단일 운영 VM, Docker Compose를 그대로 유지)</li>
</ul>
</li>
</ul>
<p><strong>Scale-Out</strong></p>
<ul>
<li>예상 트래픽 증가 폭 대응
<ul>
<li>인스턴스 대수 조절로 v2 뿐 아니라 이후 성장 구간까지 유연하게 대응이 가능하다.</li>
<li>트래픽이 증가하면 서버를 추가하고, 감소하면 서버를 제거하여 실제 트래픽 규모에 맞게 자원을 운영할 수 있다.</li>
</ul>
</li>
<li>확장 가능한 최대 범위
<ul>
<li>인스턴수 개수를 늘리는 방식이라 상한이 Scale-UP 보다 높다.</li>
</ul>
</li>
<li>비용
<ul>
<li>오토스케일링으로 트래픽에 비례해 대수를 늘리고 줄일 수 있어 비용적으로 유리하다.</li>
</ul>
</li>
<li>장애 영향 범위
<ul>
<li>인스턴스 중 하나가 죽어도 로드밸런싱을 통해 나머지가 트래픽을 나눠 받을 수 있다.</li>
<li>SPOF 문제가 해소된다</li>
</ul>
</li>
<li>확장/축소 속도
<ul>
<li>오토스케일링 정책에 따라서 자동으로 인스턴스 개수가 변하기 때문에 다운타임이 발생하지 않고 확장/축소하는데 인력이 들지 않는다.</li>
</ul>
</li>
<li>운영 복잡도
<ul>
<li>운영 복잡도는 늘어난다. 로드 밸런서, 헬스 체크, 오토스케일링 정책, 다중 인스턴스 배포 파이프라인 등이 새로 필요하기 때문이다.</li>
</ul>
</li>
</ul>
<p><strong>결론 : 지금 시점부터 Scale-Out으로 전환</strong></p>
<ul>
<li>
<p>급성장하는 서비스의 트래픽 변화에 따라 처리 용량을 유연하게 조절할 수 있으므로, 장애 상황에서도 서비스를 지속하고 일정한 응답시간을 유지해야 하는 현재 요구사항에 적합하기 때문에 Scale-out을 선택하게 됐다.</p>
</li>
<li>
<p>Scale-Up은 SPOF 문제를 전혀 해결하지 못한다.</p>
</li>
<li>
<p>또한 v1에서 v2 사이 RPS가 약 9배 증가했기 때문에 Scale-Up은 다음 성장 구간에서 또 같은 고민을 반복하게 되는 임시 방편에 가깝다.</p>
</li>
<li>
<p>Scale-Out은 지금 당장은 운영 복잡도가 늘어나지만, 이후 v3까지 같은 구조로 대응할 수 있다</p>
</li>
<li>
<p>다만 서버 스펙 자체는 1단계에서 검증된 e2-medium을 그대로 유지한다.</p>
<ul>
<li>Request Mix가 API, DB 요청 위주라는 것은 v2에서도 바뀌지 않았고, 측정 결과에서 RPS 30까지는 정상적으로 처리되는 것을 확인했으므로, 검증된 스펙을 그대로 두고 Scale-Out으로 구조만 바꾸는 것으로 결정했다.</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://www.ixc.co.kr/insights/2-vcpu-4gb-server-capacity-test">https://www.ixc.co.kr/insights/2-vcpu-4gb-server-capacity-test</a></p>
</li>
<li>
<p>참고자료 : <a href="https://whatap.io/ko/blog/cpu-steal-time-virtual-server">https://whatap.io/ko/blog/cpu-steal-time-virtual-server</a></p>
</li>
<li>
<p>참고자료 : <a href="https://azure.microsoft.com/ko-kr/resources/cloud-computing-dictionary/scaling-out-vs-scaling-up">https://azure.microsoft.com/ko-kr/resources/cloud-computing-dictionary/scaling-out-vs-scaling-up</a></p>
</li>
</ul>
<h2>3. Application 구조 설계</h2>
<h3>3.1. Stateless 점검</h3>
<p>여러 개의 인스턴스를 운영하려면, 먼저 애플리케이션이 Stateless한지 점검해야 한다. 인스턴스가 언제든 늘어나거나 줄어들 수 있고, 사용자의 요청이 매번 다른 인스턴스로 갈 수 있기 때문이다.</p>
<p>현재 애플리케이션에 로컬에 상태를 저장하고 있는 부분이 있는지 점검했다</p>
<ul>
<li>Session
<ul>
<li>X</li>
<li>JWT 기반 인증으로 서버에 세션을 별도 저장하지 않음</li>
</ul>
</li>
<li>Upload File
<ul>
<li>X</li>
<li>Cloud Storage에 저장 중</li>
</ul>
</li>
<li>Cache
<ul>
<li>X</li>
<li>캐시 없이 매 요청마다 Cloud SQL 조회</li>
</ul>
</li>
<li>Local File
<ul>
<li>X</li>
<li>로그를 컨테이너 내부에 임시 저장 후 Cloud Logging 으로 전송 중</li>
</ul>
</li>
<li>Application State
<ul>
<li>O</li>
<li>챗봇이 여러 차례에 걸쳐서 문맥을 기억해야 하는데 매 요청이 다른 인스턴스로 갈 수 있어 문맥이 끊긴다</li>
<li>변경 : DB에 대화 컨텍스트를 저장해 어떤 인스턴스가 받아도 동일한 문맥을 이어가게 한다</li>
</ul>
</li>
</ul>
<h3>3.2. 서빙해야 하는 애플리케이션</h3>
<ul>
<li>Frontend : 사용자에게 보여지는 화면. 로그인, DB 조회 같은 동적 처리가 없는 정적 리소스다.</li>
<li>Backend : 인증, 자물쇠 생성/조회, 취향 투표 채팅, 외부 API 호출, DB, Storage 접근을 담당하는 API 서버</li>
<li>AI Server : 사진 기반 음악 추천, 월별 AI 리포트 생성, 자동 플레이리스트 생성처럼 연산량이 상대적으로 큰 추론 작업을 담당.</li>
</ul>
<p>Backend와 AI Server는 부하의 특성이 다르다. Backend는 짧은 API 응답과 DB 조회가 반복되는 I/O 위주의 작업이고, AI Server는 추천 연산처럼 순간적으로 CPU를 많이 쓰는 작업이다. 두 서버를 같은 인스턴스 그룹에서 함께 스케일링하면, Backend 트래픽이 몰릴 때 AI Server 자원까지 함께 늘어나고 낭비가 생긴다. 따라서 Backend와 AI Server를 별도의 확장 단위로 분리하기로 했다.</p>
<p>Frontend는 모든 사용자에게 동일하게 내려가는 정적 리소스이므로, 굳이 VM에서 서빙할 이유가 없다고 판단했다. Cloud Storage에 정적 빌드 결과물을 올리고 Cloud CDN을 앞단에 붙여 서빙한다. 이렇게 하면 Frontend는 이번 단계의 오토스케일링 설계 대상에서 아예 제외되고, Backend와 AI Server 두 워크로드만 확장을 고민하면 된다.</p>
<p>또한 Cloud Load Balancing를 도입하여 신규 Instance가 추가되었을 때, 트래픽을 분산하고 특정 Instance에 장애가 난 경우, 대상에서 제외한다.</p>
<ul>
<li>
<p>신규 Instance가 추가되었을 때 어떻게 Traffic을 받을 수 있는가?</p>
<ul>
<li>현재 구조로는 LB에 MIG 백엔드 서비스를 연결하고, 인스턴스가 추가가 필요하게 되면 관리자가 MIG의 목표 크기를 수동으로 증가시키고, 기존 Instance와 동일한 Instance Template을 이용하여 수동으로 신규 VM을 생성한다. 애플리케이션이 초기화되는 동안에는 Health Check에 성공하지 못하므로 사용자 트래픽이 전달되지 않는다. 그 다음 애플리케이션이 실행되고 Health Check에 성공하면 Load Balancer가 신규 Instance를 자동으로 포함한다.</li>
</ul>
</li>
<li>
<p>특정 Instance가 장애 상태인 경우 어떻게 제외되는가?</p>
<ul>
<li>GCP Load Balancer는 check-interval, timeout으로 Health Check를 진행한다.</li>
<li>check-interval, timeout
<ul>
<li>인스턴스가 정상인지 확인하는 빈도 및 그 응답을 기다리는 시간</li>
</ul>
</li>
<li>정해놓은 조건안에 응답이 오지 않을 시 해당 VM에 트래픽 대상에서 제외한다.</li>
<li>그리고 MIG를 만들어두었다면 AutoHealing 기능을 사용하여 장애 상태인 VM을 재생성하고,</li>
<li>재생성된 VM에 Health Check를 통과할시 다시 트래픽을 받을 수 있게 한다.</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://velog.io/@godric_jeung/%EB%B0%B1%EC%97%94%EB%93%9C%EC%99%80-AI-%EC%84%9C%EB%B2%84%EB%A5%BC-%EB%B6%84%EB%A6%AC%ED%95%B4%EC%95%BC-%ED%96%88%EB%8D%98-%EC%9D%B4%EC%9C%A0">https://velog.io/@godric_jeung/백엔드와-AI-서버를-분리해야-했던-이유</a></p>
</li>
<li>
<p>참고자료 : <a href="https://blog.mondrian.ai/ai-server-guide">https://blog.mondrian.ai/ai-server-guide</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/storage/docs/hosting-static-website?hl=ko">https://docs.cloud.google.com/storage/docs/hosting-static-website?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/cdn/docs/overview?hl=ko">https://docs.cloud.google.com/cdn/docs/overview?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview?hl=ko">https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview?hl=ko</a></p>
</li>
<li>
<p>참고 자료 : <a href="https://docs.cloud.google.com/compute/docs/tutorials/high-availability-autohealing?hl=ko">https://docs.cloud.google.com/compute/docs/tutorials/high-availability-autohealing?hl=ko</a></p>
</li>
<li>
<p>참고 자료 :<a href="https://puzzle-puzzle.tistory.com/entry/%EA%B5%AC%EA%B8%80-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%ED%94%8C%EB%9E%AB%ED%8F%BC-GCP-load-balancing-and-autoscailing">https://puzzle-puzzle.tistory.com/entry/구글-클라우드-플랫폼-GCP-load-balancing-and-autoscailing</a></p>
</li>
</ul>
<h3>3.3. 몇 개의 Instance가 필요한가</h3>
<p>부하테스트 결과 e2-medium 1대는 CPU 55% 초반대까지는 여유롭게(P95 250ms) 동작했다. 안전성을 위해 부하테스트 기준인 CPU 80% 보다 낮은 CPU 60%대를 정상 운영으로 잡으면, 이 구간에서 처리 가능한 RPS는 약 20 RPS 정도이다.</p>
<p>v2의 Peak RPS는 30이므로, 최소 2대가 있어야 안전 마진 안에서 Peak 트래픽을 감당할 수 있다. 여기에 SPOF 문제까지 고려하면, 평상시에도 최소 2대를 유지해야 한다는 결론이 나온다.</p>
<p>정리하면 Backend는 평상시 2대, Peak 시 추가 확장을 고려한 구조로 설계한다. AI Server는 Backend보다 호출 비중은 낮지만(자물쇠 생성 시 사진 첨부하는 사용자의 일부만 사용) 순간 연산량이 크므로, 마찬가지로 SPOF 방지를 위해 최소 2대를 유지한다.</p>
<h2>4. 확장 방식 비교 및 클라우드 아키텍처 설정</h2>
<h2>5. Auto Scaling 전략 설계</h2>
<h2>6. 장애 상황과 가용성 설계</h2>
<h2>7. CI/CD 변경사항 설계</h2>
<h2>8. 확장 이후 발생하는 새로운 한계 분석</h2>
<!-- notionvc: 293bb2de-a14e-49f4-b800-5355c24c390a -->