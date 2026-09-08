<h1>[뮤로] 2단계 설계</h1>
<p>'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.</p>
<h2>이어지는 설계임을 먼저 밝힌다</h2>
<p>1단계에서 정의한 설계 대전제(가정 1~6)와 초기 서비스 규모(DAU 5,000명, MCU 약 18명, 평상시 RPS 1.1, Peak RPS 3.4), 그리고 인프라 구성(e2-medium VM 2대 Active-Standby, Frontend·Backend·AI Server·Nginx 4종 컨테이너, Artifact Registry, GCP Secret Manager)은 이번 2단계에서도 그대로 유지되는 전제이다.</p>
<p>추가로 이번 단계에서 새로 확정해야 하는 팀 전제가 하나 있다.</p>
<ul>
<li>테스트 코드는 v1 출시 시점까지는 작성하지 않기로 팀 내에서 이미 협의를 마쳤다.</li>
</ul>
<p>개발 인원이 2명뿐인 상태에서 v1에 필요한 기능 구현과 테스트 코드 작성을 동시에 끝내는 것은 시간상 불가능하다고 판단했고, 우리는 속도를 위해 테스트 코드 작성을 v1 이후로 미루기로 협의했다.</p>
<h2>[CI(지속적 통합) 파이프라인 설계] (목차)</h2>
<ol>
<li>CI 도입 필요성</li>
<li>CI 도구 선택</li>
<li>CI Trigger 정책 설계</li>
<li>CI Pipeline 설계</li>
<li>Docker Image 관리 전략</li>
<li>실패 처리 정책</li>
</ol>
<h2>1. CI 도입 필요성</h2>
<p>CI/CD는 이제 소프트웨어 개발에서 널리 쓰이는 요소로 자리 잡았다. CI/CD는 빌드, 테스트, 배포 과정을 자동화해서 개발자가 더 빠르고 안정적으로 코드를 내보낼 수 있게 돕는다.</p>
<p>하지만 &quot;널리 쓰인다&quot;는 사실 자체가 우리가 지금 도입해야 할 이유가 되지는 않는다. 1단계에서 서버리스를 검토할 때도 같은 방식으로 접근했다. 콜드 스타트가 뮤로의 핵심 가치인 속도와 충돌한다고 판단해 서버리스를 제외했던 것처럼, 이번에도 &quot;CI가 우리 서비스의 문제를 실제로 해결해주는가&quot;를 먼저 따져야 한다.</p>
<p>우리 상황을 정리하면 다음과 같다.</p>
<ul>
<li>풀스택 개발 인원 2명이 v1 기능 구현을 전담하고 있고, 테스트 코드는 작성하지 않기로 협의했다.</li>
<li>인프라 운영 인원은 2명이며, 이들이 CI 파이프라인을 구축하고 유지보수까지 맡아야 한다.</li>
<li>1단계에서 정한 배포 빈도는 하루 1~3회다.</li>
<li>배포 대상은 VM 2대 위의 Frontend, Backend, AI Server 컨테이너 3종이다.
<ul>
<li>Nginx는 설정 변경이 거의 없어 이미지 재빌드 빈도가 낮을 것이라고 판단했다.</li>
</ul>
</li>
<li>그렇다면 테스트 코드가 없는 상태에서 CI를 구축하는 것이 우리에게 어떤 의미가 있는가?</li>
<li>참고자료 : <a href="https://www.redhat.com/ko/topics/devops/what-is-ci-cd#%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9">https://www.redhat.com/ko/topics/devops/what-is-ci-cd#지속적-통합</a></li>
</ul>
<p>IBM은 테스트가 CI 활동의 최소 1/3을 차지하며, 여러 단계의 테스트를 실행하는 팀에서는 그 비중이 훨씬 커진다고 설명한다. CI 환경에서의 지속적인 테스트는 개발자가 새 코드를 커밋할 때 시작되어 빌드와 자동화된 테스트 프로세스를 트리거하는 방식으로 동작한다.</p>
<p>즉 CI 파이프라인이 우리에게 실질적인 가치를 주는 지점은 크게 두 가지다.</p>
<ol>
<li><strong>자동 빌드</strong> : 사람이 매번 손으로 이미지를 빌드하지 않아도 되게 해준다.</li>
<li><strong>자동 테스트에 의한 조기 문제 발견</strong> : 커밋 시점에 문제를 잡아서, 문제가 있는 코드가 다음 단계로 넘어가지 않게 막아준다.</li>
</ol>
<p>우리는 2번을 아예 갖고 있지 않다.</p>
<p>그렇다면 CI 파이프라인을 구축하는 것이 필요한가? 에 대한 고민을 해보았다.</p>
<ul>
<li>참고자료 : <a href="https://www.ibm.com/kr-ko/think/topics/continuous-integration">https://www.ibm.com/kr-ko/think/topics/continuous-integration</a></li>
<li>참고자료 : <a href="https://circleci.com/ko/continuous-integration/">https://circleci.com/ko/continuous-integration/</a></li>
<li>참고자료 : <a href="https://f-lab.kr/insight/cicd-and-test-code-20251005">https://f-lab.kr/insight/cicd-and-test-code-20251005</a></li>
</ul>
<p>CI 파이프라인을 구축하려면 다음과 같은 작업이 필요하다.</p>
<ul>
<li>CI 도구와 와 GCP IAM, Artifact Registry, Secret Manager를 연동하는 인증 설정</li>
<li>워크플로 파일 작성과 디버깅</li>
<li>Frontend / Backend / AI Server 각각의 빌드 스크립트를 파이프라인에 맞게 정리</li>
<li>이후 컨테이너 구성이 바뀌거나 워크플로가 실패할 때마다 발생하는 유지보수</li>
</ul>
<p>이 작업을 맡을 수 있는 사람은 인프라 운영 2명이다. 이 2명은 1단계에서 설계한 VM, Cloud SQL, Cloud Storage, 방화벽, Secret Manager를 구축해야 한다. 하지만 2명 모두 인프라 설계 및 경험 운영이 있기 때문에 병렬로 작업한다면 풀스택 팀의 개발기간 동안 충분히 작업이 가능할 것이라 판단했다.</p>
<p>또한 CI 가 없는 상태로 하루 1~3번의 빈번한 배포가 이루어진다면 아래와 같은 문제가 발생할 수 있다.</p>
<ul>
<li>Merge 이후 빌드 실패</li>
<li>Docker Image Build 실수</li>
<li>코드를 작성한 즉시 검증하지 않고 배포 때가 되어서야 늦은 버그 발견</li>
<li>각자 오랫동안 수정한 코드를 한 번에 합치려고 할 때 엄청난 양의 코드 충돌이 발생</li>
<li>우리 서비스는 v1 기준 주 기능이 14개인데 개발자에게 기능 구현과 함께 반복적인 통합, 빌드 검증까지 수동으로 수행하도록 하는 것은 출시 초기 개발 속도를 늦출 수 있다.</li>
</ul>
<p>따라서 v1 단계에서 CI 도구를 도입하기로 결정했다.</p>
<ul>
<li>지금 우리 팀의 자원(인프라 2명, 개발 2명)과 우리 서비스의 규모(컨테이너 3종, VM 2대, 테스트 코드 없음)에서는 CI 도구가 해결해줄 문제가 크지 않지만, 코드 변경 사항을 빈번하게 병합하는 것을 용이하고 인프라 인원 2명으로 충분히 설계 및 구현이 가능할 것이라 판단했다.</li>
</ul>
<h2>2. CI 도구 선택</h2>
<p>빠른 설계를 위해 CI 도구를 우리의 서비스 개발 프로세스에 적절한 3가지 후보로 추려서 비교했다.</p>
<p>우리는 이미 GCP를 쓰고 있고 GitHub으로 코드를 관리하고 있으므로, GitHub Actions와 GCP Cloud Build, 인프라 인원 중 한명이 사용해 본 Jenkins 세 가지로 좁혀서 비교했다.</p>
<p><strong>GitHub Actions</strong></p>
<ul>
<li>장점
<ul>
<li>이미 사용 중인 GitHub 저장소에 내장되어 있어 별도 서버나 계정 연동이 필요 없다.</li>
<li>YAML 워크플로 문법이 인프라 팀원들에게 익숙해서 학습 비용이 낮다.</li>
<li>Private 저장소 기준 매달 2,000분의 빌드 시간을 무료로 제공한다.</li>
<li>마켓플레이스에 엄청나게 많은 액션들 존재</li>
</ul>
</li>
<li>단점
<ul>
<li>무료 한도를 초과하면 분당 과금이 발생한다.</li>
<li>GCP 리소스(Artifact Registry, Secret Manager)와 연동하려면 워크로드 아이덴티티 연동 등 별도의 인증 설정이 필요하다.</li>
<li>보안 민감 기업에는 덜 적합</li>
</ul>
</li>
</ul>
<p>참고자료 : <a href="https://docs.github.com/en/enterprise-cloud@latest/billing/concepts/product-billing/github-actions">https://docs.github.com/en/enterprise-cloud@latest/billing/concepts/product-billing/github-actions</a><br>
참고자료 : <a href="https://everhour.com/blog/jenkins-vs-github-actions/">https://everhour.com/blog/jenkins-vs-github-actions/</a></p>
<p><strong>GCP Cloud Build</strong></p>
<ul>
<li>장점
<ul>
<li>이미 사용 중인 GCP 프로젝트, IAM, Artifact Registry와 별도 인증 절차 없이 바로 연동된다.</li>
<li>매달 e2-standard-2 기준 2,500 빌드-분을 무료로 제공한다.</li>
</ul>
</li>
<li>단점
<ul>
<li>GCP 생태계에 종속되어, 추후 CSP를 바꾸게 되면(1단계에서 언급한 AWS MGN 마이그레이션 경로) 파이프라인을 다시 짜야 한다.</li>
<li>GitHub Actions 대비 국내 자료와 커뮤니티 예제가 상대적으로 적다.</li>
</ul>
</li>
</ul>
<p>참고자료 : <a href="https://cloud.google.com/build/pricing">https://cloud.google.com/build/pricing</a></p>
<p><strong>Jenkins</strong></p>
<ul>
<li>장점
<ul>
<li>플러그인 생태계가 가장 넓고, 커스터마이징의 자유도가 높다.</li>
<li>프로파일링을 통해 소스 변경에 따른 성능의 변화 감시 가능</li>
</ul>
</li>
<li>단점
<ul>
<li>수동 설정과 지속적인 유지 관리가 필요하다 . Jenkins를 사용하면 파이프라인 작성 뿐만 아니라 에이전트, 플러그인, 시스템 업데이트, 심지어 실행 인프라까지 관리해야 한다.</li>
<li>최신 YAML 기반 도구에 익숙한 사람이라면 Groovy로 파이프라인을 구성하는 것이 어려울 수 있다.</li>
<li>일부 플러그인은 오래되었거나 더 이상 유지 관리되지 않으며, 업데이트로 인해 충돌이 발생할 수 있다.</li>
<li>빌드 속도 문제 CI/CD 프로세스가 커질수록 서버 부하가 생겨 속도가 느려짐</li>
</ul>
</li>
<li>참고자료 : <a href="https://northflank.com/blog/github-actions-vs-jenkins">https://northflank.com/blog/github-actions-vs-jenkins</a></li>
<li>참고자료 : <a href="https://junesker.tistory.com/109">https://junesker.tistory.com/109</a></li>
</ul>
<p>최종 선택 : <strong>GitHub Actions</strong></p>
<ul>
<li>셋 중 하나를 고른다면 이미 쓰고 있는 도구와의 연동 비용이 가장 적은 GitHub Actions 또는 Cloud Build가 유력하다. Jenkins는 빠른 설계가 필요한 우리 목표와 맞지 않아 가장 먼저 제외했다.</li>
<li>나머지 두 선택지 중 GitHub Actions 를 선택한 이유는 이미 인프라 인원 2명이 사용해 본 도구이고, 이전에 검색했을 때 국내 자료와 커뮤니티 예제도 충분하기 때문에 빠른 설계 및 구현에 더 적합하다고 판단했기 때문이다.</li>
<li>또한 Pull Request, Branch Push, Merge, Tag 생성과 같은 GitHub 이벤트를 기준으로 CI Pipeline을 바로 실행할 수 있다는 점, 현재 우리 프로젝트의 규모가 v1 기준 상대적으로 크지 않아 빌드 과정에도 충분한 기능을 제공할 수 있다고 판단했다.</li>
</ul>
<h2>3. CI Trigger 정책 설계</h2>
<p>GitHub Actions가 지원하는 이벤트는 수십 가지이지만, 현재 단계에서 핵심적으로 필요한 트리거만 사용하려고 한다.</p>
<ul>
<li>pull_request : 풀 리퀘스트가 열리거나 갱신될 때 실행되며, 코드 리뷰 전 검증을 위해 사용한다</li>
</ul>
<ol>
<li>검증되지 않은 코드를 병합하면 안된다. (PR 검증)
<ul>
<li>브랜치 병합 이후에 CI를 하게 되었을때 코드에 문제가 발생하는 경우 다시 롤백을 해야하는 번거로움이 있다.</li>
<li>하지만 Pull Request를 올리고 CI를 하게 되면 브랜치 병합 할때 문제가 생기지 않게 된다.</li>
</ul>
</li>
<li>코드 리뷰와 검증을 동시에
<ul>
<li>사람의 코드 리뷰와 CI의 자동 검사를 하나의 PR 화면에서 함께 확인할 수 있으므로 협업과 코드품질 관리가 편리하다.</li>
</ul>
</li>
</ol>

브랜치 | 용도 | 병합 대상 | CI 트리거
-- | -- | -- | --
main | 운영 배포 기준 브랜치 | - | Pull Request
develop → main |   |   |  
develop | 개발 통합 브랜치 | main | Pull Request
feature → develop |   |   |  
feature | 기능 개발 브랜치 | develop | Pull Request


<ul>
<li>
<p>feature 브랜치는 빠른 기능 개발을 위한 브랜치일뿐, 운영 및 품질 검증 대상이 아님</p>
</li>
<li>
<p>각 개발자가 로컬 테스트를 수행하되, Lint 오류 같은 단순 실수를 빠르게 인지하기 위한 보조 수단일 뿐</p>
</li>
<li>
<p>참고자료 : <a href="https://docs.github.com/ko/actions/reference/workflows-and-actions/events-that-trigger-workflows">https://docs.github.com/ko/actions/reference/workflows-and-actions/events-that-trigger-workflows</a></p>
</li>
<li>
<p>참고자료 : <a href="https://wikidocs.net/403830">https://wikidocs.net/403830</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#merge_group">https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#merge_group</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.github.com/ko/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request">https://docs.github.com/ko/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request</a></p>
</li>
<li>
<p>참고자료 : <a href="https://velog.io/@khn1346/GitHub-Actions%EC%97%90%EC%84%9C-%EC%82%AC%EC%9A%A9%EB%90%98%EB%8A%94-%ED%8A%B8%EB%A6%AC%EA%B1%B0Trigger-%EC%9C%A0%ED%98%95-mh1k5zir">https://velog.io/@khn1346/GitHub-Actions에서-사용되는-트리거Trigger-유형-mh1k5zir</a></p>
</li>
<li>
<p>참고자료 : <a href="https://kwakscomputerengineering.tistory.com/75">https://kwakscomputerengineering.tistory.com/75</a></p>
</li>
<li>
<p>참고자료 : <a href="https://junesker.tistory.com/159">https://junesker.tistory.com/159</a></p>
</li>
</ul>
<h2>4. CI Pipeline 설계</h2>
<p><img src="attachment:8311ad92-58a5-4f3a-979f-e35a868ff786:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-09-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.38.47.png" alt="스크린샷 2026-09-07 오후 7.38.47.png"></p>
<p><img src="attachment:d533dc82-6556-4ca6-90de-e57082cab88d:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-09-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.42.04.png" alt="스크린샷 2026-09-07 오후 7.42.04.png"></p>
<p><img src="attachment:9fb6a917-d46e-45d8-b4d8-128305f2b278:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-09-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_7.43.26.png" alt="스크린샷 2026-09-07 오후 7.43.26.png"></p>
<ul>
<li>
<p>트리거는 각 브랜치 단위(Frontend / Backend / AI Server ) 로 나눠서 불필요한 전체 빌드를 막는다.</p>
</li>
<li>
<p>현재 테스트 코드가 없기 때문에 빌드 단계만 정의했다. 추후 테스트 코드가 추가되면 Pipeline에 테스트 단계를 추가할 예정이다.</p>
</li>
<li>
<p>현재 파이프라인으로 운영을 하며, 프로젝트 상황에 맞는 파이프라인 구성으로 지속적으로 발전해 나가는 것이 목표이다.</p>
</li>
<li>
<p>Lint Test</p>
<ul>
<li>
<p>v1에서는 별도의 고급 정적 분석 플랫폼을 도입하지 않고, 언어 및 프레임워크에서 제공하는 기본 Lint 또는 Formatter를 이용해 코드 스타일의 일관성을 검사한다.</p>
</li>
<li>
<p>예시</p>
<ul>
<li>들여쓰기와 공백</li>
<li>세미콜론 및 따옴표 규칙</li>
<li>코드 가독성 등</li>
<li>휴먼 에러들만 확인한다.</li>
</ul>
</li>
<li>
<p>Backend</p>
<ul>
<li>Checkstyle
<ul>
<li>Java 소스 코드 스타일 검사에 특화되어있다.</li>
<li>별도의 분석 서버가 필요 없다.</li>
<li>참고자료 : <a href="https://checkstyle.org/">https://checkstyle.org/</a></li>
</ul>
</li>
</ul>
</li>
<li>
<p>Frontend</p>
<ul>
<li>ESLint + Prettier
<ul>
<li>ESLint : 잘못된 코드 패턴, 미사용 변수 같은 코드 품질 향상</li>
<li>Prettier: 들여쓰기, 따옴표, 세미콜론, 줄바꿈 등 코드 가독성</li>
</ul>
</li>
</ul>
<p><a href="https://dilution0216.tistory.com/185">https://dilution0216.tistory.com/185</a></p>
<p><a href="https://velog.io/@sjoleee_/CICD-Github-Actions%EB%A1%9C-CI-%EC%84%B8%ED%8C%85%ED%95%98%EA%B8%B0Prettier-ESLint-TSC">https://velog.io/@sjoleee_/CICD-Github-Actions로-CI-세팅하기Prettier-ESLint-TSC</a></p>
</li>
<li>
<p>AI</p>
<ul>
<li>Ruff
<ul>
<li>Linter와 Formatter를 모두 제공</li>
<li>참고자료 : <a href="https://docs.astral.sh/ruff/linter/#rule-selection">https://docs.astral.sh/ruff/linter/#rule-selection</a></li>
<li>참고자료 :<a href="https://docs.astral.sh/ruff/formatter/">https://docs.astral.sh/ruff/formatter/</a></li>
</ul>
</li>
</ul>
</li>
<li>
<p>다른 고급 정적 분석 도구를 사용하지 않은 이유는 초기 v1 서비스 기준 우리가 버퍼 오버플로, 버그 같은 보안을 강화하면서 서비스를 배포해야하는가는 중요하지 않은 부분이라고 판단했습니다. 고급 정적분석 도구를 도입하면서까지 보안성을 고려해야 하는건 우리 서비스와 상황엔 맞지 않다고 생각합니다.</p>
</li>
<li>
<p>환경 및 라이브러리 설치보다 Lint Test를 먼저 하는 이유</p>
<ul>
<li>빠른 실패 보장
<ul>
<li>간단한 휴먼 에러를 방지하기 위함으로 Lint Test를 추가했는데 의존성을 먼저 설치하고 기다리는 시간이 굳이 필요없다는 판단을 했습니다.</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>
<p>컴파일 및 타입 검증</p>
<ul>
<li>컴파일 및 타입 검증은 소스 코드가 언어 규칙에 맞으며, 타입과 참조 관계가 서로 일치하는지 확인하는 게 목표</li>
<li>예시
<ul>
<li>문법 오류</li>
<li>선언되지 않은 변수나 함수 사용</li>
<li>존재하지 않는 클래스 또는 모듈 참조 등</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Branch 마다 Pipeline이 다른 이유</p>
<ul>
<li>feature
<ul>
<li>개발자가 코드 스타일 문제를 바로 확인</li>
<li>기능별 독립적인 테스트 가능</li>
<li>Develop PR 이전에 기본 규칙 위반 수정</li>
</ul>
</li>
<li>Develop
<ul>
<li>최신 Develop과 Merge된 결과의 컴파일 가능 여부 확인</li>
<li>공유 브랜치에 컴파일 불가능한 코드가 들어오는 것 방지</li>
</ul>
</li>
<li>Main
<ul>
<li>배포 기준 빌드 가능 여부</li>
<li>정적 리소스 및 빌드 산출물 생성 여부</li>
</ul>
</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://velog.io/@onlyone0608/git-feature%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5">https://velog.io/@onlyone0608/git-feature브랜치-전략</a></p>
</li>
<li>
<p>참고자료 : <a href="https://yozm.wishket.com/magazine/detail/2827/">https://yozm.wishket.com/magazine/detail/2827/</a></p>
</li>
<li>
<p>참고 자료: <a href="https://explorer89.tistory.com/213">https://explorer89.tistory.com/213</a></p>
</li>
<li>
<p>참고자료 : <a href="https://tech.osci.kr/cicd-architecture/">https://tech.osci.kr/cicd-architecture/</a></p>
</li>
<li>
<p>참고자료 :<a href="https://pangil-log.tistory.com/448">https://pangil-log.tistory.com/448</a></p>
</li>
<li>
<p>참고자료: <a href="https://conding-note.tistory.com/206">https://conding-note.tistory.com/206</a></p>
</li>
<li>
<p>참고자료: <a href="https://www.linkedin.com/pulse/static-code-analysis-key-cleaner-safer-more-efficient-adorsys-dptce/">https://www.linkedin.com/pulse/static-code-analysis-key-cleaner-safer-more-efficient-adorsys-dptce/</a></p>
</li>
</ul>
<h2>5. Docker Image 관리 전략</h2>
<ul>
<li>1단계 설계에서 Registry를 GCP의 Artifact Registry로 선정했다.</li>
<li>Tag 정책은 1단계에서 정한 Semantic Versioning 태그 정책을 사용한다.</li>
<li>Repository는 AI, Backend, Frontend 3개의 Repo로 구성된다
<ul>
<li>모놀리식 아키텍처를 사용하여 개발하는 가장 큰 장점은 애플리케이션이 하나의 코드 베이스에 기반을 두어서 단순하기 때문에 개발 속도가 빠르다는 것이다.</li>
<li>추후 서비스가 커질 경우 기능별 Repo로 분리하는 것을 고려</li>
<li>Frontend, Backend, AI Server는 변경 주기와 Rollback 시점이 서로 다를 수 있으므로 Repository를 세 개로 분리한다.</li>
</ul>
</li>
</ul>
<p>Artifact Registry 비용을 줄이는 방법 중 하나는 사용하지 않는 오래된 이미지 버전을 자동으로 삭제하는 '정리 정책(Cleanup Policies)'을 도입하는 것이다. 프로젝트의 생명 주기에 맞춰 보관 기간이나 개수를 제한하지 않으면 저장소 비용은 매달 늘어날 수밖에 없다.</p>
<p>매일 1~3번 배포를 진행하기 때문에 수동 삭제가 아닌 Artifact Registry에서 제공하는 자동 정리 정책을 활용해 오래된 이미지 태그를 주기적으로 삭제한다.</p>
<p>규칙</p>
<ul>
<li>
<p>30일이 지난 태그가 없는 이미지 삭제</p>
<ul>
<li>태그가 없는 이미지의 경우 짧은 주기인 30일을 기준으로 삭제한다.</li>
</ul>
</li>
<li>
<p>30일이 지난 개발 태그가 붙은 이미지 삭제</p>
<ul>
<li>태그가 없는 이미지의 경우 짧은 주기인 30일을 기준으로 삭제한다.</li>
</ul>
</li>
<li>
<p>90일이 지난 프로덕션 태그가 붙은 이미지 삭제</p>
<ul>
<li>90일이 지난 이미지들은 삭제한다.</li>
</ul>
</li>
<li>
<p>기준으로 세운 30일과 90일은 이미지 개수의 변동을 알 수 없는 설계 단계에서 임의로 세운 것이며, 운영 단계에서 Artifact Registry의 이미지 개수에 따라 유동적으로 조정할 예정이다.</p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy?hl=ko">https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://peasy.tistory.com/1591">https://peasy.tistory.com/1591</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.atlassian.com/ko/microservices/microservices-architecture/microservices-vs-monolith">https://www.atlassian.com/ko/microservices/microservices-architecture/microservices-vs-monolith</a></p>
</li>
</ul>
<h2>6. 실패 처리 정책</h2>
<ul>
<li>Lint 테스트 혹은 빌드 실패 시, 아래와 같은 과정을 수행한다
<ul>
<li>슬랙으로 해당 Repository 담당의 팀원 2명에게 빌드 결과 알린다.</li>
<li>Pull Request 를 닫고 코멘트를 등록한다</li>
</ul>
</li>
</ul>
<!-- notionvc: fe87076b-1a6c-4ca4-8089-94b7eba1eb74 -->