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
<h2>Backend</h2>
<h3>Backend</h3>
<ul>
<li>현재 구조
<ul>
<li>현재 구조는 VM 1대에 (e2-medium) 4종 컨테이너로 (Frontend, Backend, AI Server, Nginx) 구성된 상태다.</li>
<li>e2-medium 의 스펙은 2vCPU, 4GB 이다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>VM 1대에 여러 컨테이너가 존재하기 때문에 단일 장애점이 될 수 있다.
<ul>
<li>VM에 장애가 나면 Frontend, Backend, AI, Nginx가 한꺼번에 멈추게 된다.</li>
<li>서버 장애 시, 다운 타임이 발생한다.</li>
</ul>
</li>
<li>Standby VM은 평상시 트래픽을 전혀 받지 않고 대기만 하고 있어, 늘어난 Peak RPS를 함께 분산해서 받을 수 있는 구조가 아니다. 즉 Active 1대만으로 v2 트래픽을 전부 감당해야 한다.</li>
<li>1.3. e2-medium 측정 기반 처리 용량에서 나온 부하테스트 결과에 따르면 VM 1대의 검증된 지속 처리량은 30RPS 이다.
<ul>
<li>이는 v2의 Peak RPS 와 일치하는 값이다. v1에서 v2로 서비스가 성장하면서 사용자가 급증했기 때문에, 이 성장 속도라면 현재 VM 1대로만 운영을 지속했을 때, 서버가 느려지거나 다운될 위험이 크다.</li>
</ul>
</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>e2-medium 2대로 확장이 필요하다고 판단했다.</li>
<li>e2-medium 1대의 지속 처리량이 v2의 Peak RPS와 거의 일치하기 때문에 2대를 초과한 서버 확장은 필요하지 않다고 판단했다. 이는 비용적으로도 문제가 된다. 사용자가 계속해서 증가하게 된다면 추후 서버 증설과 Auto Scaling/Cloud Run 도입을 재검증하는 것으로 결정한다.
<ul>
<li>Scale-Up, Scale-Out에 대한 추가 설명은 2. Scale-Up과 Scale-Out 전략 비교 에서 다룬다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>AI Server</h2>
<h3>AI Server</h3>
<ul>
<li>현재 구조
<ul>
<li>현재 구조는 VM 1대에 (e2-medium) 4종 컨테이너로 (Frontend, Backend, AI Server, Nginx) 구성된 상태다.</li>
<li>e2-medium 의 스펙은 2vCPU, 4GB 이다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>VM 1대에 여러 컨테이너가 존재하기 때문에 단일 장애점이 될 수 있다.
<ul>
<li>VM에 장애가 나면 Frontend, Backend, AI, Nginx가 한꺼번에 멈추게 된다.</li>
<li>서버 장애 시, 다운 타임이 발생한다.</li>
</ul>
</li>
<li>Standby VM은 평상시 트래픽을 전혀 받지 않고 대기만 하고 있어, 늘어난 Peak RPS를 함께 분산해서 받을 수 있는 구조가 아니다. 즉 Active 1대만으로 v2 트래픽을 전부 감당해야 한다.</li>
<li>Backend와 AI Server는 부하의 특성이 다르다. Backend 는 짧은 API 응답과 DB 조회가 반복되는 I/O 위주의 작업이고, AI Server는 추천 연산처럼 순간적으로 CPU를 많이 쓰는 작업이다. 두 서버를 같은 인스턴스 그룹에서 함께 스케일링하면, Backend 트래픽이 몰릴 때 AI Server 자원까지 함께 늘어나고 낭비가 생긴다</li>
<li>v2에 존재하는 AI 의 기능은 기억 탐색 챗봇, 사진 기반 음악 추천, 취향 투표 주제 선정, 플레이리스트 추천, 개인화 월별 리포트 생성 이 있다.
<ul>
<li>백엔드와 마찬가지로 사용자가 급증하고 있는 현재 상황에서 VM 1대로만 운영을 지속했을 때, CPU 사용량이 급증하여 서버가 느려지거나 다운될 위험이 크다.</li>
</ul>
</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>서버의 확장이 필요하다고 판단했다.
<ul>
<li>Scale-Up, Scale-Out에 대한 결정은 2. Scale-Up과 Scale-Out 전략 비교 에서 다룬다.</li>
</ul>
</li>
<li>Backend 와 AI Server는 별도의 VM으로 분리한다.</li>
</ul>
</li>
</ul>
<h2>큐</h2>
<h3>큐</h3>
<ul>
<li>현재 구조
<ul>
<li>현재 AI 기능(기억 탐색 챗봇, 사진 기반 음악 추천, 취향 투표 주제 선정, 플레이리스트 추천, 개인화 월별 리포트 생성)은 모두 동기 방식으로 처리된다.</li>
<li>사용자의 요청이 들어오면 AI Server가 즉시 연산을 수행하고, 그 결과를 응답으로 바로 반환하는 구조다. 별도의 큐 없이 요청과 응답으로 이루어진다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>모든 AI 요청이 동기적으로 즉시 처리되기 때문에, 요청이 순간적으로 몰리면 AI Server의 CPU 사용량이 그대로 급증한다.</li>
<li>특히 취향 투표 주제 선정, 개인화 월별 리포트 생성처럼 실시간 응답이 필요 없는 배치성 작업까지 실시간 요청과 동일하게 처리되고 있어, 피크 시간대 부하를 분산시키지 못한다.</li>
<li>큐가 없기 때문에 순간적으로 요청이 몰릴 경우 이를 억제할 수단이 없고, AI Server의 처리 용량을 넘어서는 요청은 응답 지연이나 실패로 이어진다.</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>AI 기능을 실시간성 요구 수준에 따라 나누고, 큐를 도입하여 비동기 처리 구조로 전환한다.</li>
<li>기능 분류
<ul>
<li>기억 탐색 챗봇 → 동기 유지 (실시간 응답 필요)</li>
<li>사진 기반 음악 추천 → 큐</li>
<li>취향 투표 주제 선정 → 큐 + 배치 처리</li>
<li>플레이리스트 추천 → 큐</li>
<li>개인화 월별 리포트 생성 → 큐 + 배치 처리</li>
</ul>
</li>
<li>인프라 구성
<ul>
<li>Backend는 Producer 역할로, 사용자 요청을 받으면 AI 연산 작업을 큐에 적재하고 즉시 응답한다.</li>
<li>AI Server는 Consumer 역할로, 큐에서 작업을 꺼내 순차적으로 처리한다.</li>
<li>큐 자체는 별도 관리형 서비스로 분리하여, VM(Backend, AI Server) 장애와 무관하게 메시지가 유실되지 않도록 한다.</li>
</ul>
</li>
<li>Scale-Out과의 연계
<ul>
<li>관리형 서비스이기 때문에, 별도 VM을 직접 만들 필요가 없다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>Cloud Storage</h2>
<h3>Cloud Storage</h3>
<ul>
<li>현재 구조
<ul>
<li>사용자가 업로드하는 이미지는 GCS에 저장하고 있다.</li>
<li>DB에는 파일 자체가 아닌 GCS 상의 경로만 저장하는 구조로, VM 인스턴스와 무관하게 파일이 유지된다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>별도로 보이는 한계 없음. 이미지 저장은 이미 VM 로컬 디스크가 아닌 GCS를 통해 처리되고 있어, Scale-Out 시 인스턴스 간 파일 공유 문제나 VM 장애로 인한 이미지 유실 위험은 해당되지 않는다.</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>별도 조치가 불필요하다고 판단했다. 현재 구조를 유지한다.</li>
</ul>
</li>
</ul>
<h2>프론트 (CDN)</h2>
<h3>프론트 (CDN)</h3>
<ul>
<li>현재 구조
<ul>
<li>단일 e2-medium VM에서 Frontend, Backend, AI Server를 Docker Compose로 운영하고 있다. 프론트엔드 제공과 배포가 해당 VM에 의존하며, 프론트엔드는 하루 1~3회 배포된다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>VM 장애 시 프론트엔드 컨테이너까지 함께 중단되고, 프론트엔드 컨테이너를 교체하는 과정에서 일시적인 요청 실패가 발생할 수 있다.</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>v2에서는 CDN은 고려하지 않고 Frontend Container를 독립된 2대의 VM으로 분리해서 사용한다.</li>
<li>우리 서비스는 국내 사용자를 대상으로 하며 스트리밍 서비스를 지원하지 않고, 이미지 파일도 Storage에서 제공하므로 대용량 정적 트래픽은 사실상 크지 않다고 판단했다.</li>
<li>또한 CDN이 효과를 내는 경우는
<ul>
<li>해외 방문자 비중이 높아 물리적 거리 자체가 병목인 사이트</li>
<li>고해상도 이미지나 영상 등 용량이 큰 파일을 많이 내려주는 사이트</li>
<li>순간 접속이 몰려 원본 서버의 트래픽 한도가 자주 문제되는 사이트</li>
</ul>
</li>
<li>우리 서비스는 MCU가 330명 수준이므로 CDN을 지금 사용하기보다 내부 최적화를 마치고 나서 문제가 생겼을때 CDN을 검토 해도 늦지 않다고 판단했다.</li>
<li>하지만 급성장하는 서비스인 만큼 VM 장애로 화면 제공이 중단되는 위험을 줄이기 위해 2주일 기준 16달러의 VM 비용을 감수하고 VM 2대를 사용한다.</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://idc.kr/what-is-cdn/">https://idc.kr/what-is-cdn/</a></p>
<p>참고 자료 : <a href="https://contents.premium.naver.com/jaykee/linkjuice/contents/250114140254113lh">https://contents.premium.naver.com/jaykee/linkjuice/contents/250114140254113lh</a></p>
<p>참고 자료 : <a href="https://btcd.tistory.com/729">https://btcd.tistory.com/729</a></p>
<p>참고 자료 : <a href="https://cloudplex.megazone.com/resources/01">https://cloudplex.megazone.com/resources/01</a></p>
<h2>DB (mysql, postgreSQL)</h2>
<h3>DB (mysql, postgreSQL)</h3>
<ul>
<li>우리 서비스는 SLA 99.9의 가용성을 목표로 하는 서비스다</li>
<li>현재 구조
<ul>
<li>API, Chat Server DB (Cloud SQL Mysql g1-small hdd)</li>
<li>AI Server DB(postgreSQL + pgvector g1-small hdd)</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>API와 Chat이 하나의 DB를 공유하므로 채팅 메시지 쓰기나 삭제 작업이 증가하면 음악 기록,조회 같은 핵심 기능의 응답 시간에도 영향을 줄 수 있다.</li>
<li>채팅은 매일 00:00부터 다음 날 00:00까지 하나의 채팅방에서 진행된다. 보관 기간은 짧지만 운영 시간 동안 메시지가 지속적으로 저장되므로 쓰기 부하가 발생한다. - 수정본</li>
<li>DB 트래픽이 집중되면 CPU, 메모리, 디스크 I/O가 부족할 수 있다</li>
<li>현재의 shared-core Cloud SQL 구성은 공식 SLA 적용 대상이 아니므로 서비스 가용성 목표 99.9%를 인프라 수준에서 보장하기 어렵다.</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>API DB는 핵심 기능의 99.9의 가용성을 보장하기 위해 Cloud SQL HA 구성한다.
<ul>
<li>로그인, 음악 기록 생성, 조회 및 플레이리스트 저장과 같은 핵심 데이터를 관리하므로 가장 높은 가용성을 적용한다.</li>
<li>아키텍처 유형은 Active-Standby 방식을 선택하였다.
<ul>
<li>읽기 작업이 쓰기 작업보다 더 많은 서비스 특성상 Read Replica를 적용하는 방법도 있지만 제한적인 비용내에서 서빙을 해야하는 입장에서는 DB를 하나 더 두는건 부담이 될 수 있다.</li>
<li>그렇기에 Read Replica 도입은 읽기 병목이 확인되는 시점에 Read Replica를 추가를 고려한다.</li>
</ul>
</li>
</ul>
</li>
<li>AI Server DB 는 pgvector의 병목은 아직 발견되지 않았고 우리 서비스는 AI를 사용하는 기능들이 대부분 부가 기능이다. 그렇다면 초반 DB를 낮은 자원으로 시작해 AI 기능에 병목이 발생되면 인덱스 최적화를 시도하고 그래도 문제가 생기면 그때 확장을 고려한다.</li>
<li>Chat DB는 API DB에서 분리한다.
<ul>
<li>채팅 메시지의 쓰기, 삭제 작업이 API DB의 CPU, 메모리를 함께 사용하면 로그인, 음악 기록 생성, 조회와 같은 핵심 기능의 응답 시간이 느려질 수 있고, 채팅 메시지는 00:00부터 23:59까지만 보관되는 휘발성 데이터이면서 부가 기능이기 때문에 높은 가용성을 보장하는 HA는 적용하지 않는다.</li>
<li>비용이 증가하겠지만 핵심 기능 가용성을 보장하기 위해 분리하는 것이 맞다고 판단했다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://traitfinder.org/117#google_vignette">https://traitfinder.org/117#google_vignette</a></p>
<p>참고 자료 : <a href="https://velog.io/@kny8092/API%EC%99%80-Socket-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC%EB%8A%94-%EC%B2%98%EC%9D%8C%EC%9D%B4%EC%A7%80">https://velog.io/@kny8092/API와-Socket-서버-분리는-처음이지</a></p>
<p>참고 자료 : <a href="https://www.databricks.com/kr/blog/what-is-pgvector">https://www.databricks.com/kr/blog/what-is-pgvector</a></p>
<p>참고 자료 : <a href="https://pearlluck.tistory.com/830">https://pearlluck.tistory.com/830</a></p>
<p>참고 자료 : <a href="https://docs.cloud.google.com/sql/docs/operational-guidelines">https://docs.cloud.google.com/sql/docs/operational-guidelines</a></p>
<p>참고 자료 : <a href="https://theaidatabaseblog.com/learn/vector-dimensionality/">https://theaidatabaseblog.com/learn/vector-dimensionality/</a></p>
<p>참고 자료 : <a href="https://greatepig.tistory.com/14">https://greatepig.tistory.com/14</a></p>
<p>참고 자료 : <a href="https://willseungh0.tistory.com/131">https://willseungh0.tistory.com/131</a></p>
<p>참고 자료 : <a href="https://blog.naver.com/whdgml1996/222456162221">https://blog.naver.com/whdgml1996/222456162221</a></p>
<h2>소켓 서버</h2>
<h3>소켓 서버</h3>
<ul>
<li>현재 구조
<ul>
<li>채팅 기능이 새롭게 추가되어 HTTP API와 WebSocket 연결이 하나의 API 서버에서 함께 동작한다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>채팅 사용량이 증가하면 메모리, 스레드 등의 자원을 점유해 일반 API 응답 성능에도 영향을 줄 수 있다.</li>
<li>일반 API와 채팅의 트래픽 특성이 다르지만 각각 독립적으로 확장하기 어렵다.</li>
<li>채팅 기능의 장애가 핵심 API 기능에 영향을 줄 수 있다.
<ul>
<li>예를 들면 채팅 채팅 사용량이 증가하면서 장시간 유지되는 WebSocket 연결이 메모리,  이벤트 처리 자원을 계속 점유한다. 메시지가 순간적으로 몰리면 일반 HTTP 요청을 처리할 자원이 부족해져 로그인이나 음악 기록 응답 시간이 느려지거나, OOM 상태가 되어 핵심 기능까지 중단될 수 있다.</li>
</ul>
</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>API Server와 Chat Server를 독립된 VM으로 분리한다.</li>
<li>로그인, 음악 기록, 플레이리스트 요청같은 핵심 기능은 API Server가 처리하고, 채팅 연결, 메시지 송수신은 Chat Server가 담당하도록 역할을 구분하고, 채팅 사용량이 증가하면 Chat Server만 독립적으로 Scale-up 또는 Scale-out을 고려한다.</li>
</ul>
</li>
</ul>
<p>참고 자료 :  <a href="https://hyem5019.tistory.com/entry/%EC%B1%84%ED%8C%85-%EC%B1%84%ED%8C%85%EB%B0%A9-%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%B5%9C%EC%8B%A0%ED%99%94-%EC%86%8D%EB%8F%84-%EA%B0%9C%EC%84%A0">https://hyem5019.tistory.com/entry/채팅-채팅방-리스트-최신화-속도-개선</a></p>
<p>참고 자료 : <a href="https://traitfinder.org/117#google_vignette">https://traitfinder.org/117#google_vignette</a></p>
<p>참고 자료 :  <a href="https://velog.io/@kny8092/API%EC%99%80-Socket-%EC%84%9C%EB%B2%84-%EB%B6%84%EB%A6%AC%EB%8A%94-%EC%B2%98%EC%9D%8C%EC%9D%B4%EC%A7%80">https://velog.io/@kny8092/API와-Socket-서버-분리는-처음이지</a></p>
<h2>Nginx</h2>
<h3>Nginx</h3>
<ul>
<li>현재 구조
<ul>
<li>단일 e2-medium VM의 Nginx가 외부 요청의 진입점으로 동작한다.</li>
<li>Nginx가 HTTPS 요청을 받고 Frontend, API, AI 및 WebSocket 컨테이너로 요청을 전달한다.</li>
<li>Cloud Load Balancing을 사용하지 않고 VM의 외부 IP를 직접 노출하고 있다.</li>
</ul>
</li>
<li>현재 구조의 한계
<ul>
<li>Nginx가 실행되는 VM에 장애가 발생하면 모든 요청을 전달할 수 없다.</li>
<li>VM을 2대 이상으로 늘리는 순간 트래픽을 여러 VM에 분산할 방법이 필요하다.</li>
</ul>
</li>
<li>해결 방안
<ul>
<li>기존 nginx를 제거하고 External application load balancer를 도입하기로 결정했다.</li>
<li>정적 요청은 Frontend VM, API 요청은 API VM, WebSocket 연결은 Chat VM으로 전달한다.</li>
<li>Nginx를 별도 VM 한 대에 배치하면 해당 VM이 외부 진입점의 단일 장애점으로 남게되고,</li>
<li>단일 장애점을 개선하기 위해 Nginx VM을 두 대로 구성하면 추가 VM 비용뿐 아니라 장애 감지, 트래픽 전환, 설정 동기화와 인증서 갱신을 직접 관리해야 한다.</li>
<li>Internal Application Load Balancer를 사용하지 않은 이유는</li>
<li>우리 서비스는 아직 AI VM Scale-out을 아직 고려하지 않았다.</li>
<li>API VM → AI VM의 트래픽이 너무 많아 장애시 다른 VM으로 트래픽 전환을 해야한다면 내부 로드밸런서를 고려해야하지만 v2 AI VM에 Scale-out을 고려하지 않았기 때문에 이 부분은 Scale-out을 고려할때 다시 내부 검토를 거친 후 결정하도록 한다.</li>
</ul>
</li>
</ul>
<p><a href="https://brunch.co.kr/@e9c7009de84443b/127">https://brunch.co.kr/@e9c7009de84443b/127</a></p>
<p><a href="https://btcd.tistory.com/1432">https://btcd.tistory.com/1432</a></p>
<p><a href="https://docs.cloud.google.com/load-balancing/docs/https?hl=ko">https://docs.cloud.google.com/load-balancing/docs/https?hl=ko</a></p>
<p><a href="https://docs.cloud.google.com/load-balancing/docs/l7-internal?hl=ko">https://docs.cloud.google.com/load-balancing/docs/l7-internal?hl=ko</a></p>
<p><a href="https://dev-wisdom.tistory.com/234">https://dev-wisdom.tistory.com/234</a></p>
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


<p><strong>최종 선택: 멀티 AZ</strong></p>
<p>Backend, AI Server, Frontend 모두 멀티 AZ로 구성한다. Zone 간 지연(약 0.1~0.2ms)과 비용이 우리 서비스의 응답 속도 목표나 예산에 영향을 줄 정도가 아닌 반면, Zone 장애로 2대가 동시에 사라지는 상황은 사용자가 서비스를 이용하는 데 큰 장애를 겪어 브랜드 신뢰도를 저하시킬 수 있기 때문에, 적은 비용으로 큰 위험을 없앨 수 있는 선택이라고 판단했다.</p>
<p>참고자료 : <a href="https://docs.cloud.google.com/compute/docs/instance-groups/regional-migs?hl=ko">https://docs.cloud.google.com/compute/docs/instance-groups/regional-migs?hl=ko</a><br>
참고자료 : <a href="https://cloud.google.com/vpc/network-pricing">https://cloud.google.com/vpc/network-pricing</a></p>
<p>참고자료 : <a href="https://egresscost.com/gcp/">https://egresscost.com/gcp/</a></p>
<h2>7. CI/CD 변경사항 설계</h2>
<h3>CI</h3>
<ul>
<li>v2 조건은 Test Coverage가 60%를 만족하는 조건이라고 가정한다.</li>
<li>구글에서는 커버리지 수치가 60%면 용인되는 수준, 75%이면 칭찬할만한 수준, 90%면 모범적인 수준이라고 얘기한다.</li>
<li>하지만 테스트 코드를 처음 도입하는 시기에 커버리지가 90% 이상이라는 것은 매우 어렵고, 우리 팀은 테스트를 처음 도입하는 단계이므로, 핵심 기능의 정상,예외 동작을 검증하는 테스트를 우선 확보하기 위해 60%를 초기 기준으로 선택했다.</li>
<li>v1 CI 구조와 동일하게 진행하되, Develop 브랜치, main 브랜치의 컴파일 및 타입 검증이 진행된 후 Test Code 실행과 커버리지 검사 단계를 추가한다. 테스트 실행 중 커버리지를 측정하고, 테스트 실패 또는 커버리지 60% 미달시 검사를 실패 처리하여 병합을 차단하게 한다.
<ul>
<li>컴파일 및 타입 검증이 진행된 후 Test Code 실행과 커버리지 검사단계를 추가하는 이유는
<ul>
<li>문법, 타입등과 같은 오류를 먼저 확인하고, 해당 검증을 통과한 코드에 대해 기능 테스트를 수행하기 위해서이다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p><a href="https://drive.google.com/file/d/1K7gNKhFikuc_fFqoTVG29XcEsUbCfvaj/view?usp=sharing">https://drive.google.com/file/d/1K7gNKhFikuc_fFqoTVG29XcEsUbCfvaj/view?usp=sharing</a> // CI Pipeline</p>
<p>참고 자료 : <a href="https://velog.io/@dahunyoo/Regression-Test">https://velog.io/@dahunyoo/Regression-Test</a></p>
<p>참고 자료 : <a href="https://yozm.wishket.com/magazine/detail/1964/">https://yozm.wishket.com/magazine/detail/1964/</a></p>
<p>참고 자료 : <a href="https://velog.io/@newdana01/Test-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-Test-Coverage">https://velog.io/@newdana01/Test-테스트-커버리지-Test-Coverage</a></p>
<h4>Test Coverage 도구 선택</h4>
<ul>
<li>Backend, Chat</li>
<li>Java에서 자주 사용되는 도구 3가지를 비교한다.
<ul>
<li>Jacoco
<ul>
<li>4일전 커밋이 올라왔을 정도로 업데이트가 활발하고, 커뮤니티 또한 활성화되어있다. 검색 결과가 많고, 자료들이 올라온지도 최근 몇 년 되지 않았다</li>
</ul>
</li>
<li>Cobertura
<ul>
<li>마지막 업데이트가 2년전이다. 그 전 업데이트도 지금 기준으로 약 4년전이다. cobertura 사용법을 구글에 검색했을때도 한국어 검색 결과도 거의 나오지 않았다. (개발자로써 영어 문서를 더 찾아봐야 하는 것이 맞지만, 커뮤니티 활성화 부분으로 비교하기 위해 한국어 검색 결과를 기준으로 했다.) 그래서 cobertura의 도입은 배제하기로 했다.</li>
</ul>
</li>
<li>Clover
<ul>
<li>clover는 cobertura와는 달리 업데이트가 꾸준히 된 것으로 보이고, 한국어 검색 결과 역시 상위 2~3개 말곤 나오지 않았다. 나오는 결과 마저도 약 2011년도쯤에 올라온 자료다. 그래서 이것도 배제했다.</li>
</ul>
</li>
</ul>
</li>
<li>그렇기에 Jacoco를 선택했다.
<ul>
<li>우리 팀은 커버리지 도구를 처음 도입하므로, CI 연동 방법을 익히고 설정 과정에서 발생하는 문제를 해결할 수 있는 자료의 접근성을 중요하게 고려했다. 또한 사용 사례와 관련 자료가 많으면 커버리지 측정 대상 설정, 기준 미달 시 CI 실패 처리 등의 구현 방법을 참고할 수 있다. 또한 적용 중 오류가 발생했을 때 유사한 사례를 찾아 초기 구축과 문제 해결에 드는 시간을 줄일 수 있다.</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://velog.io/@jeongbeom4693/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-CICD-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%88%98%ED%96%89%EA%B3%BC-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80-%EA%B2%80%EC%A6%9DCI">https://velog.io/@jeongbeom4693/프로젝트-CICD-테스트-수행과-테스트-커버리지-검증CI</a></p>
<p>참고 자료 : <a href="https://velog.io/@gjwjdghk123/CI-CD2#3-jacoco-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0">https://velog.io/@gjwjdghk123/CI-CD2#3-jacoco-설정하기</a></p>
<p>참고 자료 : <a href="https://velog.io/@hw23/apply-test-coverage">https://velog.io/@hw23/apply-test-coverage</a></p>
<ul>
<li>
<p>AI server</p>
</li>
<li>
<p>Python에서 자주 사용되는 도구 2가지를 비교한다 (pytest를 테스트할때 쓴다는 가정하에)</p>
<ul>
<li>pytest-cov
<ul>
<li>coverage.py를 pytest에 연결하는 플러그인이다.</li>
<li>pytest 실행 명령에 옵션을 추가하여 측정, 보고서 생성을 함께 수행할 수 있다.</li>
</ul>
</li>
<li>coverage
<ul>
<li>coverage run -m pytest로 테스트 실행 중 커버리지를 측정하여 보고서를 생성하고, coverage report --fail-under=60으로 기준 충족 여부를 검사한다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>그래서 우리는 coverage를 선택했다.</p>
<ul>
<li>우리 서비스에 필요한 커버리지 측정, 보고서 생성, 60% 기준 검사를 coverage.py로 구현할 수 있으므로 pytest-cov를 추가하지 않고 직접 사용할 수 있기 때문이다.</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://wikidocs.net/236894">https://wikidocs.net/236894</a></p>
<p>참고 자료 : <a href="https://velog.io/@swhan9404/python-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80#%EA%B0%80%EC%9E%A5-%EB%A7%8E%EC%9D%B4-%EC%82%AC%EC%9A%A9%EB%90%98%EB%8A%94-%EC%BD%94%EB%93%9C-%EC%BB%A4%EB%B2%84%EB%A6%AC%EC%A7%80">https://velog.io/@swhan9404/python-테스트-커버리지#가장-많이-사용되는-코드-커버리지</a></p>
<p>참고 자료 : <a href="https://storycompiler.tistory.com/415">https://storycompiler.tistory.com/415</a></p>
<p>참고 자료 : <a href="https://velog.io/@___pepper/pytest-pytest-coverage">https://velog.io/@___pepper/pytest-pytest-coverage</a></p>
<p>참고 자료 : <a href="https://stackoverflow.com/questions/71380024/coverage-py-vs-pytest-cov">https://stackoverflow.com/questions/71380024/coverage-py-vs-pytest-cov</a></p>
<hr>
<h3>CD</h3>
<ul>
<li>
<p>현재 구조는 GitHub Actions에서 main branch에서 CI를 통과하게 되면 단일 VM Blue-green 방식으로 배포한다.</p>
</li>
<li>
<p>v2는 서비스별 VM 2대를 운영하므로, 기존 Blue-Green 방식도 유지할 수 있다.</p>
</li>
<li>
<p>하지만 Blue-Green을 유지하기는 어려운 이유를 다음과 같이 설명한다.</p>
<ul>
<li>비용 및 복잡성 증가
<ul>
<li>현재 구성은 VM만 7대에서 Blue-Green을 적용하게 되면</li>
<li>배포하는 시점마다 2배의 VM 구성을 해야한다. Blue-Green 방식은 Blue 도 기존 버전을 유지 해야하고 Green도 안정화가 될때까지 계속 유지를 해줘야하는데 배포가 되고 안정화가 됐을때 Blue VM을 정리하지 않으면 리소스 비용이 2배로 늘어나게된다. 이 말은 곧 복잡성이 증가한다는 말이 된다.</li>
</ul>
</li>
<li>Blue-Green을 사용할때 가장 큰 장점은 빠른 롤백이 가장 큰 장점으로 여겨지는데 현재 상태에서는 해결되지 않는다. 우리 서비스는 결제 서비스 처럼 장애 영향이나 API 변경 위험이 큰 서비스가 아니다.</li>
<li>그렇기에 이만한 비용과 복잡성을 감수하고 Blue-Green 배포를 가져가야할 이유가 없다.</li>
</ul>
</li>
<li>
<p>그렇기에 v2에서는 MIG를 이용하면 Rolling Update 방식을 선택한다.</p>
<ul>
<li>MIG Rolling Update는 MIG를 구성하여 변경된 서비스의 VM을 하나씩 신버전으로 교체한다. 따라서 해당 서비스의 신버전용 VM 전체를 별도로 준비할 필요가 없다.</li>
<li>또한 현재 서비스는 배포 장애 발생 시 반드시 수 초 이내에 복구해야 하는 가용성 요구사항을 두고 있지 않기 때문에 즉시 롤백을 위해 전체 Blue 환경을 유지하는 비용과 운영 복잡성보다 서비스별 Rolling Update의 단순성과 비용 효율성이 더 크다고 판단했다.</li>
</ul>
</li>
<li>
<p>Chat VM CD</p>
<ul>
<li>Chatting Service는 00시에 사용자가 당일 최초로 접속한 채팅방에서 하루 동안 대화하는 구조이다.</li>
<li>채팅방이 매일 갱신된다는 조건하에 서비스 중단 영향이 없다고는 하지 못하나, 갱신 전 짧은 배포 점검시간을 사전에 안내하고 배포한다면 크게 문제가 되지 않을 것이라고 판단했다.</li>
<li>또한 Chatting Service는 독립된 서비스기 때문에 다른 VM에 장애 전파 영향이 없고, 초기 배포 이후 추가 기능 개발 계획이 없어 배포 빈도가 낮을 것으로 예상했다. 따라서 무중단 배포로 얻는 서비스 연속성의 이점이 있지만 이를 위한 추가 자원과 트래픽 전환 절차를 관리하는 부담이 더 크다고 판단했다.</li>
<li>이에 따라 사전에 안내한 점검 시간에 Recreate 방식으로 배포를 선택했다.
<ul>
<li>GCP Graceful Shutdown으로 처리 중인 메시지 저장과 연결 정리를 마친 뒤 신버전을 실행하고,  헬스 체크를 통과하면 채팅 서비스를 시작하고, 배포 실패 시 이전 버전으로 복구한다.</li>
</ul>
</li>
</ul>
</li>
</ul>
<p>참고 자료 : <a href="https://docs.cloud.google.com/compute/docs/instances/graceful-shutdown-overview">https://docs.cloud.google.com/compute/docs/instances/graceful-shutdown-overview</a></p>
<p>참고 자료 : <a href="https://velog.io/@makeitcloud/GCP-Managed-Instance-Group-%EA%B4%80%EB%A6%AC%ED%98%95-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B7%B8%EB%A3%B9-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0">https://velog.io/@makeitcloud/GCP-Managed-Instance-Group-관리형-인스턴스-그룹-이해하기</a></p>
<p>참고 자료 : <a href="https://jasmini.tistory.com/23">https://jasmini.tistory.com/23</a></p>
<p>참고 자료 : <a href="https://velog.io/@arkchive/%EB%8C%80%EA%B7%9C%EB%AA%A8-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84-%EA%B8%B0%EC%B4%88-12%EC%9E%A5-%EC%B1%84%ED%8C%85-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84">https://velog.io/@arkchive/대규모-시스템-설계-기초-12장-채팅-시스템-설계</a></p>
<p><a href="https://drive.google.com/file/d/1_kSiSQ8UK-LSb9ycxyUjHpmQuaBH3gxe/view?usp=sharing">https://drive.google.com/file/d/1_kSiSQ8UK-LSb9ycxyUjHpmQuaBH3gxe/view?usp=sharing</a> v2 CD</p>
<hr>
<h2>8. 확장 이후 발생하는 새로운 한계 분석</h2>
<p>지금까지의 설계로 v2 시점의 트래픽과 장애 상황은 감당할 수 있는 구조를 만들었다. 하지만 이 구조가 모든 문제를 해결한 것은 아니다. 오히려 서버 수를 늘리고 관리형 서비스를 새로 도입하면서, v1에는 없던 새로운 종류의 부담이 여러 곳에서 생겼다.</p>
<h3>8.1 늘어난 VM 수만큼 늘어난 운영 부담</h3>
<p>v1은 VM 2대였지만, v2는 Frontend 2대 + Backend 2대 + AI Server 2대 + Chat Server 1대, 총 7대의 VM과 API DB(HA 구성) + Chat DB + AI DB까지 관리 대상이 됐다. 인프라 인원은 여전히 2명 그대로다. VM이 늘어난 만큼 OS 보안 패치, 방화벽 규칙, IAM 권한을 확인해야 할 것들도 함께 늘어난다. v1에서는 VM 2대만 신경 쓰면 됐지만, v2에서는 서비스별로 설정을 각각 관리해야 한다.</p>
<h3>8.2 서비스별로 다른 속도로 커지는 확장 요구</h3>
<p>5번에서 이미 Auto Scaling을 보류하고 Backend, AI Server를 고정 2대로 운영하기로 했다. 이 선택의 대가는, 트래픽이 예상보다 빨리 늘어나는 서비스(예를 들어, 채팅이 갑자기 인기를 끄는 경우)가 생겨도 사람이 지표를 보고 판단해서 VM을 수동으로 늘려야 한다는 것이다. 서비스마다 성장 속도가 다르게 나타나면 서비스마다 몇 대를 늘리고 줄일지 직접 정하고 유지하는 방식은 점점 어려워진다.</p>
<h3>8.3 Chat Server의 SPOF 문제</h3>
<p>Chat Server는 비용과 우선순위 문제로 여전히 1대다. 지금은 부가 기능이라 감수할 수 있는 위험이지만, 채팅이 핵심 기능으로 성장한다면 새로운 결정이 필요해 보인다.</p>
<h3>8.4 e2-medium 1대당 30RPS라는 한계 자체는 사라지지 않았다</h3>
<p>이번 설계는 VM을 늘렸지만, VM 한 대가 처리할 수 있는 물리적인 한계를 바꾼 것은 아니다. 1번에서 이미 우리 서비스가 v1에서 v2로 400% 성장했다는 것을 전제로 뒀는데, 같은 성장률로 v3까지 이어진다면 지금의 고정 2대 구성으로는 다시 부족해지고, 그때마다 VM을 몇 대 더 늘릴지를 다시 계산해서 수동으로 반영해야 하는 상황이 반복된다.</p>
<h3>8.5 서비스가 늘어난 만큼 늘어난 네트워크와 배포 관리</h3>
<p>v1에는 없던 내부 통신 경로가 여러 개 새로 생겼고, 그만큼 방화벽 규칙과 헬스체크 대상도 함께 늘었다. 배포 대상도 늘었다.</p>
<p>이 한계들은 지금 당장 서비스가 멈추지는 않지만, 인프라 인원 2명이 이 정도 규모의 VM과 관리형 서비스를 계속 사람이 판단해서 운영하는 방식이 언제까지 지속 가능한지, 그리고 이 시점에 Kubernetes 같은 운영 플랫폼을 도입해서 얻는 이득이 지금 감수하는 복잡도보다 큰지를 판단하는 근거로 5단계 설계에서 이어서 다룰 예정이다.</p>
<!-- notionvc: d3023f0d-1b47-4641-b7ab-dc36e47ca501 -->