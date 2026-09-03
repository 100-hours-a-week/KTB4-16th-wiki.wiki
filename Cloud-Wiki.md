<h1>[뮤로] 1차 설계</h1>
<p>'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.</p>
<h2>설계 대전제</h2>
<ul>
<li><strong>가정 1.</strong> 우리는 초기 스타트업이고 작은 서비스를 배포한다.</li>
<li><strong>가정 2.</strong> 1차 설계는 서비스 출시 초기를 가정한다.</li>
<li><strong>가정 3.</strong> 우리 서비스를 이용하는 사용자는 많지 않고, 팀원은 총 6명으로 인프라를 운영하는 팀원은 2명이다.</li>
<li>가정 4. 초기 자본금은 30만원이다.</li>
<li>가정 5. 주 고객층은 국내 20대 여성이다.</li>
<li>가정 6. 서비스에서 가장 중요하게 생각하는 가치는 속도이다.</li>
</ul>
<p>위치 기반 감성 소셜 서비스 (Location-based Social Memory Service) 카테고리에 해당하는 뮤로(Muro)는 &quot;그 장소, 그 순간의 감정을 음악과 함께 기록하고 싶다&quot;는 마음으로 추억을 특별하게 남기고 싶고 새로운 장소를 발견하고 싶은 사용자에게 단순 사진/일기 기록 앱이나 인스타그램 위치 태그 기능과 달리 장소에 음악을 “자물쇠”라는 명칭의 저장단위로 걸어두고, '공간×시간×음악x감정'의 잠금 경험을 제공하며, 동네별 음악 히트맵으로 우리 동네의 숨은 감성까지 발견할 수 있다는 차별점이 있고, AI 기억 검색 챗봇, 월별 AI 분석 리포트, 자동 플레이리스트 생성 기능을 제공한다.</p>
<p>서비스에서 가장 중요하게 생각하는 가치가 속도인 이유는 다음과 같다.</p>
<p><strong>뮤로의 핵심 가치는 &quot;그 장소, 그 순간의 감정&quot;을 기록하는 것이다. 사용자가 그 순간을 느끼고 앱을 켜는 짧은 시간이 지나면 기록하고 싶은 동기 자체가 사라진다. 즉 속도는 개발, 배포 프로세스 뿐 아니라 앱의 실제 응답 속도(로딩, API 반응 시간)에도 그대로 적용되는 서비스 본질적 가치이다. &quot;느린 일상 기록 앱&quot;은 뮤로의 컨셉과 모순된다.</strong></p>
<p><strong>목표:</strong> 작은 비용과 운영 복잡도로 서비스를 빠르게 출시할 수 있는 환경을 만들 것</p>
<h2>[초기 서비스 규모 정의] (목차)</h2>
<ol>
<li>예상 사용자 수</li>
<li>예상 Peak Traffic</li>
<li>서버 구성요소</li>
<li>배포 빈도</li>
<li>장애 허용 수준</li>
<li>예상 인프라 비용</li>
</ol>
<h2>참고: 벤치마크 서비스 - 셋로그(Setlog)</h2>
<p>셋로그 앱의 MAU는 778만 명으로 여성 76.2%, 10대 23.6%, 20대 45.1%, 30대 22.5%의 비율을 차지하고 있다. 셋로그(Setlog)는 정해진 시간에 짧은 영상을 촬영해 친구들과 공유하는 폐쇄형 일상 기록 SNS 앱이다. 별도의 편집 없이도 일기 같은 영상을 만들 수 있다는 점이 특징이다.</p>
<p>사진, 영상 중심의 공개형 SNS에서 벗어나 실시간으로 일상을 공유하고 기록하는 형태의 서비스라는 점에서 우리의 서비스와 공통점이 존재한다.</p>
<p>우리의 서비스는 별도의 편집 요소가 거의 없으며 음악만 선택하면 자동으로 그 순간의 나의 음악과 장소, 상태(선택)를 기록할 수 있다.</p>
<p>우리의 서비스 역시 일상과 음악을 결합하여 기록하고 공유한다는 점에서 10, 20대 여성층을 주 타겟 사용자로 삼았다.</p>
<p>“지도” 라는 특성이 있는 서비스로, 지역적인 음악 공감대를 형성하기 때문에 글로벌 사용자를 목표로 하지 않는다. 국내 사용자를 주 타겟 사용자로 삼는다.</p>
<p><strong>초기 마케팅은 어떻게 할 것인가?</strong></p>
<p>인스타그램 릴스를 통해 홍보를 할 예정이다. 리포트 공유 등의 이미지 다운로드를 진행하여 (인스타그램 스토리 바이럴 + 릴스 홍보) 초기 주 타겟 사용자들을 확보할 예정이다.</p>
<p><strong>참고 지표</strong></p>
<ul>
<li>국내 인스타그램 MAU : 2,353만 명</li>
<li>주요 국내 음악 앱(합계) MAU : 2,627만 명</li>
<li>셋로그 MAU : 778만 명</li>
<li>셋로그 출시 3개월 이후 사용자 수 : 4.5만 명</li>
</ul>
<p>참고 자료 : <a href="https://www.openads.co.kr/content/contentDetail?contsId=16793">https://www.openads.co.kr/content/contentDetail?contsId=16793</a></p>
<p>첫 출시 이후 3개월 이후 예상 사용자 수를 정의했다.</p>
<h2>1. 예상 사용자 수 정의</h2>
<h3>총 사용자 : 2만 명</h3>
<p>첫 출시 이후, 3개월 안에 다음과 같은 사용자가 발생할 것이라 가정했다.</p>
<p><strong>1) 인스타그램 릴스를 통한 홍보</strong><br>
(10대 대상, 20대 대상, 30대 대상, 밈적인 요소만 넣은 영상 대략 10개 제작)로 총 조회수 200만 회 기록</p>
<ul>
<li>전환율 0.5% 적용 (팔로워가 없는 신규 계정의 콜드 트래픽 전환율은 통상 0.1~1% 범위이며, 그 중간값으로 보수적으로 산정)</li>
<li>200만 회 × 0.5% = 10,000명</li>
<li>셋로그의 경우, 초기 릴스 12개의 누적 조회수 450만 회 (1개의 릴스가 바이럴되어 422만 회 기록)</li>
</ul>
<p>참고 자료 : <a href="https://clicksgeek.com/website-conversion-rate-benchmarks/">https://clicksgeek.com/website-conversion-rate-benchmarks/</a></p>
<p><strong>2) 초기 캠페인 반응을 바탕으로 추가 콘텐츠 15편 제작</strong> → 누적 조회수 약 100만 회 예상</p>
<ul>
<li>영상이 바이럴되면 알고리즘이 해당 계정의 '콘텐츠 점수(지수)'를 높게 평가합니다. 따라서 다음 영상을 올렸을 때 비팔로워에게 노출되는 탐색(Explore) 피드나 릴스 탭 버프를 받기 쉬워진다. 따라서 바이럴 직후 몇 개의 영상은 비교적 높은 조회수를 기록하겠지만, 그 이후 반복되는 주제의 영상 업로드로 사용자의 초반 3초 이탈율 50% 이상을 기록하거나, 완주율(시청 지속 시간)이 낮아져 알고리즘은 즉시 도달 확장을 멈출 것으로 예상. 그래서 초기 조회수보다 낮게 가정.</li>
<li>전환율 0.4% 적용 (팔로워 기반 채널로 확장되며 도달 대비 관심도가 다소 낮아질 것으로 가정해 1번보다 낮게 책정)</li>
<li>100만 회 × 0.4% = 약 4,000명</li>
</ul>
<p>참고 자료 : <a href="https://1point.kr/blog/insights/2026-reels-algorithm-guide/">https://1point.kr/blog/insights/2026-reels-algorithm-guide/</a></p>
<p>참고 자료 : <a href="https://buffer.com/resources/instagram-algorithms/#how-the-instagram-reels-algorithm-works">https://buffer.com/resources/instagram-algorithms/#how-the-instagram-reels-algorithm-works</a></p>
<p><strong>3) 사용자가 AI 생성 리포트·일기 형태의 기록을 본인 SNS 스토리에 공유하거나 릴스를 다른 사용자에게 공유하는 행위를 통한 2차 확산</strong></p>
<ul>
<li>사용자 중, 자물쇠 생성 시 함께 제공되는 AI 리포트 카드나 감성 이미지가 공유하고 싶은 형태로 설계되어 있다는 점을 고려해, 일반적인 소셜 공유 참여율(통상 5~10%)보다는 다소 높은 20%가 3개월 내 최소 1회 이상 공유한다고 가정
<ul>
<li>14,000명 × 20% = 2,800건</li>
</ul>
</li>
<li>서비스 타겟 연령대(10~30대)의 인스타그램 평균 팔로워 수를 200~400명 구간으로 가정</li>
<li>평균적인 스토리 조회율(팔로워 대비) 10~20% 구간 중 중간값인 15%로 적용
<ul>
<li>200~400명 × 15% = 도달 범위 30~60명 → 중간값 45명으로 산정</li>
</ul>
</li>
<li>지인 기반 공유는 광고성 릴스보다 신뢰도가 높아 전환율이 더 높을 것으로 가정하되, 과도한 낙관은 지양해 지인 추천 전환율의 평균 통계인 2%~10% 중 중간값인 6%로 적용
<ul>
<li>2,800건 × 45명 × 6% = 약 7,500명</li>
</ul>
</li>
</ul>
<p><strong>총 사용자 수 = 10,000명 + 4,000명 + 7,500명 = 약 2만 명</strong></p>
<ul>
<li>셋로그의 경우 출시 3개월 이후 사용자 수가 4.5만 명인데, 셋로그와 비슷한 경향의 일상 기록형 앱에 음악이라는 특수성이 붙은 서비스이기 때문에 셋로그의 사용자보다는 절반 정도 적은 사용자 수로 가정했다.</li>
<li>또한 v2, v3에 급격히 성장하는 서비스라고 사전에 가정해두었기 때문에 v1 배포 때도 1만 명이 넘는 초기 사용자가 있을 것이라고 가정했다.</li>
</ul>
<p>참고 자료 : <a href="https://www.i-boss.co.kr/ab-6141-71439">https://www.i-boss.co.kr/ab-6141-71439</a></p>
<p>참고 자료 : <a href="https://www.iconsumer.or.kr/news/articleView.html?idxno=26831">https://www.iconsumer.or.kr/news/articleView.html?idxno=26831</a></p>
<p>참고 자료 : <a href="https://gogumafarm.kr/%EB%A7%A4%EB%85%84-%EA%B4%91%EA%B3%A0%EC%A0%9C-%EC%88%98%EC%83%81%EC%9D%84-%EB%B6%80%EB%A5%B4%EB%8A%94-%EC%9D%B8%ED%84%B0%EB%9E%99%ED%8B%B0%EB%B8%8C-%EC%BD%98%ED%85%90%EC%B8%A0%EB%8A%94-%EB%AD%90/">https://gogumafarm.kr/매년-광고제-수상을-부르는-인터랙티브-콘텐츠는-뭐/</a></p>
<p>참고 자료 : <a href="https://www.socialinsider.io/social-media-benchmarks/instagram-stories-benchmarks">https://www.socialinsider.io/social-media-benchmarks/instagram-stories-benchmarks</a></p>
<p>참고 자료 : <a href="https://thunderbit.com/ko/blog/referral-marketing-stats">https://thunderbit.com/ko/blog/referral-marketing-stats</a></p>
<h3>MAU (Monthly Active Users) : 2만 명</h3>
<p>총 사용자 수와 MAU가 동일한 이유는 초기 사용자의 경우 재방문 비율이 높을 것으로 예상하여, 재방문 비율을 70%로 가정했고, 신규 사용자 수를 30%로 가정했다.</p>
<ul>
<li>재방문 비율을 높게 가정한 이유는 첫 3개월 내의 가입한 사용자이기 때문에 70% 이상의 사용자가 그 달에도 활동한다고 가정했다.</li>
<li>초기 3개월, 사용자가 2만 명인 빠르게 성장하고 있는 서비스라고 가정하여 신규 사용자 수도 30% 비율로 가정했다.</li>
</ul>
<h3>DAU (Daily Active Users) : 5,000명</h3>
<p>일반 유틸리티 앱: DAU/MAU 10~20%, 초고빈도 소셜 앱(인스타그램 등): 50~60%, 일상 기록 앱(매일 한 번씩 기록하는 습관 기반 서비스): 통상 20~30%</p>
<p>뮤로는 그 순간의 음악을 기록하는 습관형 서비스지만 하루 종일 여러 번 들어오는 서비스는 아니므로, 일상 기록 앱 벤치마크의 중간값 25%를 적용했다.</p>
<p><strong>DAU = MAU(20,000명) × 25% = 5,000명</strong></p>
<h3>TS (Time Spent) : 1분 20초</h3>
<p>사용자들의 주 이용 기능</p>
<ul>
<li>목업 html을 활용해서 직접 테스트 진행
<ul>
<li>현재 듣고 있는 음악 기록(자물쇠 생성) : 45초
<ul>
<li>로그인 → 자물쇠 만들기 → 사진 추가 → 음악 추가 → 기분 → 하고싶은 말 한마디 → 자물쇠 저장</li>
</ul>
</li>
<li>인기 음악/내 음악 기록 확인(지도에서 자물쇠 확인) : 20초
<ul>
<li>로그인 → 섹터별 인기 음악 확인 → 확대하거나 축소하여 인기음악 확인 → 내 자물쇠보기 토글로 내 자물쇠만 직접 확인</li>
</ul>
</li>
<li>플레이리스트 추천 및 플레이리스트 저장 : 10초
<ul>
<li>로그인 → 플레이리스트 추천 확인 → 내 계정에 저장하기</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>ACU (Average Concurrent Users) : 약 6명</h3>
<p>(DAU × 평균 세션 시간) ÷ 하루 활동 시간</p>
<h3>MCU (Maximum Concurrent Users) : 약 18명</h3>
<p>ACU × 피크 배수</p>
<p>피크 배수를 3배로 지정</p>
<ul>
<li>피크 배수는 1배~50배 이상으로 서비스 유형/상황별로 크게 달라지기 때문에 정확한 배수를 측정하기가 어렵다고 판단했다. 또한 일상 기록 앱의 특성상 특정 시간대, 특정 날짜에 급격하게 트래픽이 증가하는 경우는 거의 없을 것이라 판단해서 피크 배수를 3배로 보수적으로 책정했다.</li>
<li>참고자료 :  <a href="https://www.careerdawn.kr/blog/examples/Musinsa/Backend_Dev">https://www.careerdawn.kr/blog/examples/Musinsa/Backend_Dev</a></li>
<li>참고자료 : <a href="https://medium.com/geekculture/estimating-peak-web-traffic-for-e-commerce-websites-25b7368c2051">https://medium.com/geekculture/estimating-peak-web-traffic-for-e-commerce-websites-25b7368c2051</a></li>
</ul>
<h2>2. 예상 Traffic과 Peak Traffic</h2>
<h3>세션당 평균 요청 수 계산</h3>
<p>“사용자 페르소나 : 바쁜 20대 중반의 여성으로 퇴근길에 현재의 음악을 기록하고 플레이리스트를 추천하기 위해 1번 접속하여 주요 기능인 지도 확인 및 현재를 기반으로 자물쇠 생성, 플레이리스트를 추천받고 저장하고 앱을 종료한다”</p>
<p><strong>자물쇠 생성</strong></p>
<ul>
<li>GPS 위치 조회: 1회 (화면 진입 시 자동)</li>
<li>날씨 정보 조회: 1회 (화면 진입 시 자동)</li>
<li>사진 업로드: 평균 0.5회 (사진은 선택 항목이라, 사용자의 약 50%만 첨부한다고 가정)</li>
<li>AI 사진 기반 음악 추천: 평균 0.3회 (사진을 첨부한 사용자 중 일부만 이 버튼을 누른다고 가정)</li>
<li>음악 검색: 3회 (한 번에 원하는 곡을 찾지 못하고 검색어를 수정하는 경우를 고려)</li>
<li>자물쇠 저장(쓰기): 1회</li>
<li><strong>소계: 약 6.8회 (쓰기 1회)</strong></li>
</ul>
<p><strong>지도에서 자물쇠 확인</strong></p>
<ul>
<li>지도 초기 로드(마커·밀도 데이터): 1회</li>
<li>지역 클릭 → 인기 음악 바텀시트 조회: 평균 3회 (여러 지역을 눌러본다고 가정)</li>
<li>&quot;내 자물쇠 보기&quot; 토글 전환: 1회</li>
<li>자물쇠 상세 조회(목록에서 클릭): 평균 2회</li>
<li><strong>소계: 약 7회 (쓰기 0회)</strong></li>
</ul>
<p><strong>플레이리스트 추천 및 저장</strong></p>
<ul>
<li>AI 추천 플레이리스트 요청: 1회</li>
<li>Spotify/YouTube에 저장: 평균 0.4회 (추천받은 사용자 중 약 40%만 실제로 저장한다고 가정)</li>
<li><strong>소계: 약 1.4회 (쓰기 0.4회)</strong></li>
</ul>
<h3>예상 트래픽 (평상시, ACU 28명 기준)</h3>
<ul>
<li><strong>RPS(Requests Per Second) : 1.1 RPS</strong>
<ul>
<li>ACU × (세션당 평균 요청 수 ÷ 세션 시간(초))</li>
</ul>
</li>
<li><strong>TPS (Transactions Per Second) : 0.11 TPS</strong>
<ul>
<li>ACU × (세션당 트랜잭션 수 ÷ 세션 시간(초))</li>
</ul>
</li>
</ul>
<h3>예상 Peak Traffic (피크 시간대, MCU 84명 기준)</h3>
<ul>
<li><strong>RPS(Requests Per Second) : 3.4 RPS</strong>
<ul>
<li>MCU × (세션당 평균 요청 수 ÷ 세션 시간(초))</li>
</ul>
</li>
<li><strong>TPS (Transactions Per Second) : 0.32 TPS</strong>
<ul>
<li>MCU × (세션당 트랜잭션 수 ÷ 세션 시간(초))</li>
</ul>
</li>
</ul>
<h2>3. 서버 구성요소</h2>
<h3>3.1. 서버 옵션</h3>
<p><strong>온프레미스 서버</strong></p>
<ul>
<li>사업장 내부에 직접 설치하는 물리 서버</li>
</ul>
<p>장점</p>
<ul>
<li>서버 하드웨어와 소프트웨어를 완전히 제어할 수 있어 비즈니스 요구에 맞게 구성할 수 있다</li>
<li>서버에 물리적으로 직접 접근할 수 있어 보안 정책과 프로토콜을 적용할 수 있다</li>
<li>초기 구매 후에는 별도의 구독료가 발생하지 않아 장기적으로 비용 효율적이다</li>
<li>데이터를 로컬에 저장하여 외부 경로를 통한 데이터 유출 위험을 줄일 수 있다</li>
</ul>
<p>단점</p>
<ul>
<li>초기 비용이 상당하여 예산이 부족한 중소기업에게는 부담스러운 금액이다</li>
<li>서버를 유지, 관리하기 위한 전문 인력이 필요하다</li>
<li>리소스를 확장하려면 추가 하드웨어 구매가 필요할 수 있어, 비용이 많이 들고 과정이 복잡하다</li>
<li>물리적인 서버 전용 공간과 적절한 환경 조건을 갖춰야 한다</li>
</ul>
<p><strong>클라우드 서버</strong></p>
<ul>
<li>제3자 공급업체가 운영하는 가상 서버</li>
</ul>
<p>장점</p>
<ul>
<li>새 하드웨어에 투자하지 않고도 비즈니스 필요에 따라 리소스를 자유롭게 늘리거나 줄일 수 있다</li>
<li>초기 비용이 낮고, 사용량에 따라 비용을 지불할 수 있다</li>
<li>유지보수, 업데이트, 문제 해결은 클라우드 서비스 공급업체가 담당한다</li>
<li>인터넷만 연결되어 있으면 어디서든 접속할 수 있다. 높은 접근성 덕분에 원격 근무와 협업을 용이하게 한다</li>
</ul>
<p>단점</p>
<ul>
<li>서버의 구독료는 시간이 지날수록 누적되어, 부담이 될 수 있다</li>
<li>클라우드 공급업체가 강력한 보안을 제공하더라도, 데이터를 외부에 저장하는 것은 고유한 위험을 수반할 수 있다</li>
</ul>
<p><strong>최종 선택: 클라우드 서버</strong></p>
<ul>
<li>온프레미스 인프라의 가장 큰 부담은 초기 투자비용이다.</li>
</ul>
<p>일반적인 비용 예시 (추정치)</p>
<ul>
<li>주의: 아래는 업계 평균을 기반으로 한 추정치이며 실제는 기업마다 다를 수 있다.</li>
</ul>
<p>[클라우드 월 500만 원 사용 기업의 온프레미스 전환 시]</p>

항목 | 비용 | 비고
-- | -- | --
초기 서버 구매 | 약 5,000만원 | 서버 10대 기준
IDC 공간 임대 | 월 150만원 | 서울 기준
전기/냉방 | 월 100만원 |  
전담 인력 2명 | 월 600만원 | 연봉 3,600만원 기준
유지보수 | 월 50만원 |  


<ul>
<li>참고자료 : <a href="https://www.boannews.com/news/articleView.html?idxno=139937">https://www.boannews.com/news/articleView.html?idxno=139937</a></li>
<li>참고자료 : <a href="https://www.speedykorea.com/blog/server-redundancy-availability-sla-difference">https://www.speedykorea.com/blog/server-redundancy-availability-sla-difference</a></li>
</ul>
<p>가용성을 위해 구성 요소들을 이중화하는 것은 인프라 설계 시간과 인프라 비용이 많이 든다. 시간과 예산이 절대적으로 부족한 우리의 입장에서 어느정도의 가용성이 필요할 지를 측정하기 위해, 사용자 관점과 우리의 스타트업 관점에서 각 질문을 통해 우리 서비스의 중요도를 체크했다. (행정안전부의 정보시스템 안정성 체크 질문 참고)</p>
<p>사용자의 관점</p>
<ul>
<li>서비스 중단 시에 사용자의 생명, 안전, 재산에 즉각적이고 직접적인 피해를 주는가?
<ul>
<li>전혀 아니다</li>
</ul>
</li>
<li>사용자의 생명, 안전, 재산 등에 간접적, 잠재적 피해 발생이 우려되는가?
<ul>
<li>전혀 아니다</li>
</ul>
</li>
<li>사용자가 생활에 필수적인 서비스를 이용하지 못해, 사회적, 경제적 활동에 큰 불편을 초래하는가?
<ul>
<li>전혀 아니다. 사용자가 불편함을 느낄 수는 있지만, 생활에 필수적인 서비스가 아닌 부가적인 서비스이기 때문에 사회적, 경제적 활동에 큰 불편을 초래하지 않는다.</li>
</ul>
</li>
<li>대체할 수 있는 서비스가 존재하는가?
<ul>
<li>어느정도 그렇다. 불편함을 감수하고 SNS에 음악과 장소, 코멘트를 직접 태그하고 작성하여 업로드할 수 있다.</li>
</ul>
</li>
</ul>
<p>스타트업 관점</p>
<ul>
<li>재난, 재해 발생 시에도 중단없이 운영되어야 할 서비스인가?
<ul>
<li>아니다. 긴급 구조 및 보건 의료, 중요 행정, 금융 등의 서비스처럼 재난, 재해 발생 시에도 중단없이 운영되어야 하는 서비스가 아니기 때문이다.</li>
</ul>
</li>
<li>국가 안보와 기반시설 운영에 치명적 영향을 줄 수 있는가?
<ul>
<li>전혀 아니다.</li>
</ul>
</li>
<li>장애 발생 시, 브랜드 신뢰도에 치명적인가?
<ul>
<li>그렇다. 기업에 대한 신뢰도 형성에 있어, 예기치 않은 문제에도 제품과 서비스의 일관된 공급이 ‘매우 중요하다’ 라고 답한 소비자가 57%인 설문 결과가 있다. 특히, 대부분의 사용자가 신규 사용자인 스타트업의 입장에서 브랜드 신뢰도가 쌓이기 전에 장애가 발생하여 서비스 공급이 중단되는 것은 치명적이라고 생각한다.</li>
</ul>
</li>
<li>장애 발생 시, 경제적으로 큰 손실이나 법적 제재가 우려되는가?
<ul>
<li>아니다. 일상 기록 서비스이기 때문에 결제 시스템, 인증 서버, 핵심 인프라처럼 1분의 중단도 큰 손실로 이어지는 서비스가 아니다.</li>
</ul>
</li>
</ul>
<p>결론 : 브랜드의 신뢰도를 위해 일정 수준 이상의 가용성 보장은 필요하다. 하지만 일상 기록이라는 서비스의 특성상, 미션 크리티컬한 서비스들과 같이 높은 등급의 가용성이 필요하지 않다. 따라서 99.9% 가용성을 목표로 설계를 진행할 예정이다.</p>
<p>참고자료 : <a href="https://www.pwc.com/kr/ko/insights/industry-focus/voice-of-the-consumer-survey.html">https://www.pwc.com/kr/ko/insights/industry-focus/voice-of-the-consumer-survey.html</a></p>
<p><a href="attachment:4019c764-842d-4839-b5f1-c69e71711486:%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%86%E1%85%B5%E1%86%BE_%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%87%E1%85%A9%E1%84%89%E1%85%B5%E1%84%89%E1%85%B3%E1%84%90%E1%85%A6%E1%86%B7_%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5(%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%AB%E1%84%87%E1%85%AE_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5_%E1%84%8C%E1%85%A62026-23%E1%84%92%E1%85%A9).pdf">행정기관 및 공공기관 정보시스템 안정성 고시(행정안전부 고시 제2026-23호).pdf</a></p>
<h2>6. 예상 인프라 비용</h2>
<ul>
<li>GCP를 사용하고, 인스턴스는 e2-medium, CloudSQL을 사용한다면 예상 한달 비용은
<ul>
<li><strong>e2-medium: 32.68$</strong></li>
<li><strong>db-g1-small : 42.03$</strong></li>
</ul>
</li>
<li><strong>총 : 74.71$</strong></li>
</ul>
<h3>처음부터 높은 스펙을 사용하면 안되는 이유</h3>
<ul>
<li>처음부터 높은 스펙으로 시작하면 코드가 비효율적이거나 인프라 설계가 안좋은데도 서버 성능으로 커버가 되기도하고, 비용도 스펙이 올라간 만큼 추가된다. 우리 서비스의 목표인 작은 비용으로 서비스를 빠르게 출시한다는 뜻에 위배되기 때문에 최저스펙으로 잡아두고 스케일업을 한다던지 스케일 아웃을 한다던지 고민을 하는게 합리적이다.</li>
<li>하지만 최저 스펙으로 시작하면 애플리케이션이 실제 서비스가 구동될때 CPU와 메모리를 얼마나 먹는지, 트래픽이 들어왔을때 어디서부터 문제가 생겼는지를 파악할 수 있다. 이렇게 문제를 미리 파악하게 된다면 운영환경에서 인스턴스를 구성을 시작할때 정확한 스펙을 산정할 수 있습니다.</li>
<li>참고자료 : <a href="https://rafftechnologies.com/learn/guides/choosing-right-vm-size">https://rafftechnologies.com/learn/guides/choosing-right-vm-size</a></li>
<li>참고 자료 : <a href="https://www.youtube.com/watch?v=QZ8PmZjF9vw">https://www.youtube.com/watch?v=QZ8PmZjF9vw</a></li>
</ul>
<h2>[Docker 컨테이너 구성 설계] (목차)</h2>
<ul>
<li>인프라 구성 요소</li>
<li>Docker 컨테이너 구성 설계</li>
<li>Docker Compose 기반 배포 구조 설계</li>
<li>현재 구조의 한계 정의</li>
</ul>
<p>현재 가장 중요한 가치는 속도로, 빠른 설계와 배포가 필요하다. 그렇기 때문에 모든 부분에서 세세한 항목을 빠지는 것은 불필요하다고 판단했다. 따라서 컨테이너 엔진은 인프라 팀원이 사용해본 Docker를 사용하고, GCP에서 최소한으로 필요한 인프라 구성요소들을 선택하여 아키텍처를 설계했다.</p>
<h2>1.  인프라 구성 요소</h2>
<h3>1.1. Compute Engine</h3>
<p>전제 조건</p>
<ul>
<li>최저 비용으로 CPU/메모리 요구 사항을 충족하면서 필요한 가용성(99.9%)를 만족하는 최소한의 것
<ul>
<li>가장 중요한 가치는 속도이기 때문에 사용자가 서비스를 사용할 때, 응답 속도(로딩, API 반응 시간)가 느려서는 안된다.</li>
<li>자본금이 100만원이기 때문에 요구사항을 만족하는 최소한의 비용을 만족해야 한다.</li>
<li>브랜드 신뢰도를 위해서 목표 가용성(99.9%)을 만족해야 한다.</li>
<li>빠른 설계와 배포를 위해 초기 단계에서 너무 많은 서비스를 고려하지 않는다.</li>
</ul>
</li>
</ul>
<p>서버리스를 고려할 것인가?</p>
<ul>
<li>서버 리스의 장점
<ul>
<li><strong>압도적인 비용 효율성 (Pay-per-use)</strong></li>
<li>이것이 서버리스를 채택하는 가장 큰 이유이다. 전통적인 서버(Kubernetes Pod 포함)는 트래픽이 없어도 24시간 실행되며 고정 비용을 발생시킨다. 하지만 서버리스는 호출이 있을 때만 실행되고, 정확히 실행된 시간(보통 100ms 단위)만큼만 비용을 지불한다.</li>
</ul>
</li>
<li>서버리스의 단점
<ul>
<li>콜드 스타트(Cold Start): 인스턴스가 0인 상태에서 첫 요청이 들어오면 컨테이너를 프로비저닝하고 부팅하는 지연이 발생한다. 최소 인스턴스를 1 이상으로 설정해 콜드 스타트를 없앨 수는 있지만, 그 순간부터 유휴 시간에도 비용이 발생해 서버리스의 핵심 장점인 Pay-per-use 효과가 사라진다.</li>
<li>뮤로의 핵심 가치(속도)와 충돌: 가정 6에서 &quot;서비스에서 가장 중요하게 생각하는 가치는 속도&quot;라고 이미 정의했다. 사용자가 순간을 느끼고 앱을 켜는 짧은 시간 안에 자물쇠를 만들어야 하는데, 콜드 스타트로 첫 응답이 늦어지면 뮤로의 컨셉 자체와 모순된다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://wikidocs.net/299448">https://wikidocs.net/299448</a></li>
<li>참고자료 : <a href="https://blog.frec.kr/cloud/serverless_and_cold_start/">https://blog.frec.kr/cloud/serverless_and_cold_start/</a></li>
<li>참고자료 : <a href="https://docs.cloud.google.com/run/docs/configuring?hl=ko">https://docs.cloud.google.com/run/docs/configuring?hl=ko</a></li>
</ul>
<p>최종 선택: e2-medium, VM 2대</p>
<ul>
<li>e2-medium(2vCPU, 4GB)인 이유
<ul>
<li>v1의 서버 작업은 인증, 자물쇠 생성/조회, 외부 API 호출(날씨·음악), DB 조회 결과 반환처럼 고성능 연산이 아니라 API·DB 요청 처리 위주이다. 이런 작업은 상시 고사양보다 버스터블 인스턴스가 적합하다고 판단했다.</li>
<li>예상 Peak Traffic이 RPS 3.4 / TPS 0.32 수준으로 매우 낮다. 이 정도 요청량은 2vCPU, 4GB로도 여유 있게 처리 가능하다고 판단했다.</li>
<li>하나의 VM 안에서 Frontend, Backend, AI Server와 같은 여러 컨테이너를 동시에 띄워야 하므로, 최소 사양(e2-small 등)보다는 한 단계 위인 e2-medium 정도의 메모리 여유가 필요하다고 봤다.
<ul>
<li>각 컨테이너를 여러 VM 안에 띄우는 것은 빠른 설계와 배포를 목표로 하는 팀의 설정과 맞지 않다고 판단했다.</li>
</ul>
</li>
<li>e2-medium의 CPU 버스팅(120초)이 우리 서비스 핵심 기능 사용 시간(80초, TS 기준)보다 길어, 순간적으로 여러 컨테이너가 동시에 부하를 받아도 무료 버스팅 구간 안에서 대응 가능하다.</li>
<li>참고자료 : <a href="https://docs.cloud.google.com/compute/docs/general-purpose-machines?hl=ko">https://docs.cloud.google.com/compute/docs/general-purpose-machines?hl=ko</a></li>
<li>참고자료 : <a href="https://docs.cloud.google.com/compute/docs/machine-resource?hl=ko">https://docs.cloud.google.com/compute/docs/machine-resource?hl=ko</a></li>
<li>참고자료 : <a href="https://seill.tistory.com/1432">https://seill.tistory.com/1432</a></li>
<li>참고자료 : <a href="https://myinfo60569.tistory.com/12">https://myinfo60569.tistory.com/12</a></li>
</ul>
</li>
<li>1대가 아니라 2대인 이유
<ul>
<li>5번 장애 허용 수준에서 99.9% 가용성을 목표로 정했고, VM을 1대만 운영하면 그 VM 장애가 곧 전체 서비스 장애로 이어져, 우리가 스스로 세운 목표 가용성과 맞지 않는다.</li>
<li>따라서 e2-medium을 평상시 트래픽을 받는 Active 1대 + 장애 시 전환할 Standby 1대, 총 2대 구성으로 운영한다.</li>
<li>비용은 e2-medium 1대 기준 32.68였던 것이 2대구성으로 약 65.36/월로 늘어나지만, GCP 지원금 300$ 내에서는 충분히 감당 가능한 수준이라고 판단했다.</li>
</ul>
</li>
</ul>
<h3>1.2. Cloud SQL</h3>
<ul>
<li>3번 서버 구성요소에서 이미 다룬 것처럼, DB를 VM 안에 직접 넣거나 별도 VM으로 운영하는 방식은 트래픽이 늘어 서버를 여러 대로 늘려야 할 때 DB가 특정 VM에 종속되어 단일 장애점이 된다는 문제가 있었다.</li>
<li>그래서 일단은 안정적인 배포를 우선하기 위해 관리형 서비스인 Cloud SQL(db-g1-small)을 사용하고, 추후 트래픽과 비용 구조를 보고 VM 내부 DB로의 마이그레이션 여부를 다시 판단하기로 했다.</li>
<li>Compute Engine과 마찬가지로 6번 항목에서 이미 비용을 계산해두었다(월 42.03$).</li>
</ul>
<h3>1.3. Cloud Storage</h3>
<ul>
<li>자물쇠 생성 시 사용자가 첨부하는 사진을 저장할 오브젝트 스토리지가 필요하다.</li>
<li>VM 로컬 디스크에 사진을 직접 저장하는 방식은 VM이 교체되거나 장애가 나면 사진 데이터가 함께 유실될 위험이 있고, 디스크 용량이 늘어날수록 VM 스펙 자체를 올려야 한다.</li>
<li>Cloud Storage는 저장한 용량만큼만 과금되는 완전관리형 오브젝트 스토리지라, V1처럼 사진 업로드량을 정확히 예측하기 어려운 초기 단계에 적합하다고 판단했다.</li>
<li>참고자료 : <a href="https://cloud.google.com/storage/pricing?hl=ko">https://cloud.google.com/storage/pricing?hl=ko</a></li>
</ul>
<h3>1.4. Artifact Registry</h3>
<p>여러 서비스를 비교하고 선정했다.</p>
<ul>
<li>
<p>Github Packages</p>
<ul>
<li>장점
<ul>
<li>별도 인증 설정 없이 토큰으로 push/pull</li>
<li>저장소 코드와 이미지를 같은 인터페이스에서 관리</li>
<li>개인/오픈소스 프로젝트는 퍼블릭 이미지 무료</li>
<li>Docker 이미지 외 npm, Maven, NuGet, RubyGems 패키지도 지원</li>
<li>뛰어난 개발자 경험과 공식 문서</li>
</ul>
</li>
<li>단점
<ul>
<li>스토리지 및 데이터 전송 비용 발생 (GitHub 계정 포함 용량 초과 시)</li>
<li>고급 보안 스캔은 GitHub Advanced Security 구독 필요</li>
<li>AWS/GCP/Azure 클라우드 네이티브 통합은 ECR/GCR보다 미약</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Docker Hub</p>
<ul>
<li>장점
<ul>
<li>업계 최대 퍼블릭 이미지 카탈로그 (공식 이미지들의 본거지)</li>
<li>강력한 이미지 탐색/검색 기능</li>
<li>2026년 기준 AI 모델, MCP 서버, 하드닝 이미지 큐레이션 카탈로그 추가</li>
<li>Docker Scout를 통한 취약점 스캔 통합</li>
</ul>
</li>
<li>단점
<ul>
<li>무료 플랜은 퍼블릭 이미지 1개 제한있음</li>
<li>엔터프라이즈에는 비용이 상당히 높아질 수 있음</li>
<li>특정 클라우드와의 네이티브 통합 없음</li>
</ul>
</li>
</ul>
</li>
<li>
<p>AWS ECR</p>
<ul>
<li>장점
<ul>
<li>IAM을 통한 세밀한 접근 제어 (AWS 리소스와 동일한 권한 모델)</li>
<li>같은 리전 내 EC2/ECS 데이터 전송 무료</li>
<li>ECR Public Gallery로 퍼블릭 이미지 무료 배포 가능</li>
<li>Amazon Inspector 통한 자동 취약점 스캔</li>
<li>크로스 리전 복제 지원</li>
</ul>
</li>
<li>단점
<ul>
<li>AWS 외부에서의 사용은 데이터 전송 비용 발생</li>
<li>GitHub Actions 등 외부 CI/CD에서 인증 설정이 복잡</li>
<li>AWS 생태계에 강한 종속</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Artifact Registry</p>
<ul>
<li>장점
<ul>
<li>GCP IAM 기반 세분화된 권한 제어 가능</li>
<li>동일한 Image로 VM을 재생성할 수 있다.</li>
</ul>
</li>
<li>단점
<ul>
<li>저장 비용이 발생한다.</li>
<li>Image를 Push하는 사용자나 빌드 계정에는 Writer 권한이 필요하다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>최종 선택 : Artifact Registry</p>
<ul>
<li>1GB 이미지를 저장한다고 해도  저장 비용은 월 1달러 정도라 크게 문제가 없다. 많이 이미지를 빌드하게 된다고 해도 자동 정리 정책을 설정해서 정리할 수 있다.</li>
<li>다른 Registry를 사용하려면 토큰을 VM에 등록하고 관리해야하는 부담이 생김</li>
<li>GCP 대시보드에서 통합 관리가 가능함</li>
</ul>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy?hl=ko">https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://cloud.google.com/artifact-registry/pricing?hl=ko">https://cloud.google.com/artifact-registry/pricing?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://docs.cloud.google.com/artifact-registry/docs/repositories?hl=ko">https://docs.cloud.google.com/artifact-registry/docs/repositories?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://smoh.tistory.com/290">https://smoh.tistory.com/290</a></p>
</li>
<li>
<p>참고자료 : <a href="https://knightk.tistory.com/556">https://knightk.tistory.com/556</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.youtube.com/watch?v=712Y0KpeHok">https://www.youtube.com/watch?v=712Y0KpeHok</a></p>
</li>
</ul>
<h3>1.5. <strong>Secret Manager</strong></h3>
<ul>
<li>GCP secret manager를 사용</li>
<li>DB 접속 정보, 외부 API 키(날씨, 음악 검색 등) 같은 민감 정보를 컨테이너 이미지나 코드에 직접 넣지 않고 Secret Manager에 저장한다.</li>
<li>우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 최소 수준의 Secret 관리가 필요하다.</li>
<li>이미 GCP를 사용하고 있어 Compute Engine 서비스 계정과 IAM 을 그대로 사용할 수 있고, 별도의 Vault나 AWS SSM을 도입할 때 얻는 이익보다 관리 대상과 인증 과정이 늘어나는 부담이 크므로 GCP Secret Manager를 사용하려고 한다.</li>
<li>무료 사용량 한도 안에서(보안 비밀 버전 6개, 월 액세스 작업 10,000건까지 무료) 우리 규모의 시크릿 개수는 충분히 감당할 수 있다고 판단했다. 다만 버전이 계속 쌓이면 버전당 월 0.06$가 과금되므로, 오래된 버전은 주기적으로 삭제할 필요가 있다고 생각한다.</li>
<li>참고자료 : <a href="https://cloud.google.com/secret-manager/pricing?hl=ko">https://cloud.google.com/secret-manager/pricing?hl=ko</a></li>
<li>참고자료 : <a href="https://soondububu.tistory.com/58">https://soondububu.tistory.com/58</a></li>
<li>참고자료 : <a href="https://cloud.google.com/security/products/secret-manager?hl=ko#features">https://cloud.google.com/security/products/secret-manager?hl=ko#features</a></li>
<li>참고자료 : <a href="https://rang-dev.tistory.com/26">https://rang-dev.tistory.com/26</a></li>
<li>참고자료 : <a href="https://docs.cloud.google.com/secret-manager/docs/authentication">https://docs.cloud.google.com/secret-manager/docs/authentication</a></li>
</ul>
<h2>2.  <strong>Docker 컨테이너 구성 설계</strong></h2>
<p>인프라 구성요소를 바탕으로 우리 서비스에서 어떤 구성요소를 컨테이너화할지 결정했다.</p>
<ul>
<li>
<p>Frontend</p>
<ul>
<li>컨테이너화</li>
<li>하루 1~3회로 잦은 배포가 예정되어 있어, 빌드→이미지 push→배포 과정을 매번 동일하게 반복할 수 있는 컨테이너가 필요하다.</li>
</ul>
</li>
<li>
<p>Backend</p>
<ul>
<li>컨테이너화</li>
<li>하루 1~3회로 잦은 배포가 예정되어 있어, 빌드→이미지 push→배포 과정을 매번 동일하게 반복할 수 있는 컨테이너가 필요하다.</li>
</ul>
</li>
<li>
<p>AI Server</p>
<ul>
<li>컨테이너화</li>
<li>장애가 나도 핵심 API(Backend)까지 함께 죽지 않도록 분리한다.</li>
<li>참고자료 : <a href="https://wikidocs.net/298460">https://wikidocs.net/298460</a></li>
</ul>
</li>
<li>
<p>Nginx</p>
<ul>
<li>컨테이너화</li>
<li>VM 하나 안에 여러 컨테이너를 함께 띄우는 구조이므로, 외부에서 들어온 요청을 경로별로 나눠주는 리버스 프록시 역할이 필요하다</li>
</ul>
</li>
<li>
<p>개발자들은 다양한 프로그래밍 언어와 프레임워크, 라이브러리의 버전, 운영체제의 설정까지 수많은 요소를 고려해야하는데 이러한 복잡성은 개발과 운영 간의 불일치를 초래하게 되고 배포 환경에서 예기치 못한 오류나 시스템의 불안정성을 유발하기도 한다.</p>
</li>
<li>
<p>코드가 올바르게 동작하기 위해선 특정 버전의 프로그래밍 언어 런타임(JDK, Python등), 외부 라이브러리등 수많은 종속성이 필요하다.</p>
</li>
<li>
<p>그렇기에 라이브러리, 설정 파일 등 하나의 패키지로 묶어 어디서나 동일하게 동작하게끔 만들어주어야한다.</p>
</li>
<li>
<p>참고자료 : <a href="https://www.cncf.co.kr/ebook/kubernetes/part-1-introduction-to-cloud-native-and-containers/chapter-2-understanding-and-utilizing-container-technology/2-1-background-of-container-technology/2-1-3-necessity-and-benefits-of-containerization/">https://www.cncf.co.kr/ebook/kubernetes/part-1-introduction-to-cloud-native-and-containers/chapter-2-understanding-and-utilizing-container-technology/2-1-background-of-container-technology/2-1-3-necessity-and-benefits-of-containerization/</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.openmaru.io/%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EC%88%A0-%EC%86%8C%EA%B0%9C/">https://www.openmaru.io/컨테이너-기술-소개/</a></p>
</li>
</ul>
<h2>3.  <strong>Docker Compose 기반 배포 구조 설계</strong></h2>
<h4><strong>VPC Firewall</strong></h4>
<ul>
<li>MVP 개발 목적은 빠르게 배포하여 시장에 들어가 사용자 피드백과 패턴을 분석하는데 의의를 둔다.</li>
<li>그렇기에 1차부터 보안적인 부분이나 관리적인 부담을 덜기 위해서 VPC 보안 그룹을 필요한 프로토콜과 포트만 허용하도록 한다. 사용자 트래픽은 GCP ALB의 443 포트로만 받고, Frontend의 3000 포트와 Backend의 8080 포트는 GCLB 프록시와 헬스 체크 범위만 접근을 허용한다.</li>
<li>SSH는 인터넷 전체에 공개하면 악의적인 트래픽이 서버에 장애를 유발 시킬 수 있다. 그렇기에 SSH 접속은 모든 트래픽을 열어두지 않고 허용 IP를 따로 결정하여 해당 IP로만 SSH 접속을 허용하게 한다.</li>
<li>마찬가지로 Cloud SQL 포트도 외부로 공개할 이유가 없다.</li>
<li>외부 AI·음악 API 및 GCP API 호출이 필요하므로 V1 아웃바운드는 TCP 443을 허용한다.</li>
<li>참고자료 : <a href="https://www.dvn.ci/blog/%EC%B5%9C%EC%86%8C-%EA%B8%B0%EB%8A%A5-%EC%A0%9C%ED%92%88mvp-%EB%9C%BB%EB%B6%80%ED%84%B0-%EB%AA%A9%EC%A0%81-%EA%B0%9C%EB%B0%9C-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-35499">https://www.dvn.ci/blog/최소-기능-제품mvp-뜻부터-목적-개발-프로세스-35499</a></li>
<li>참고자료 : <a href="https://docs.cloud.google.com/firewall/docs/firewalls?hl=ko">https://docs.cloud.google.com/firewall/docs/firewalls?hl=ko</a></li>
<li>참고자료 : <a href="https://newbiecs.tistory.com/414">https://newbiecs.tistory.com/414</a></li>
<li>참고자료 : <a href="https://velog.io/@jaemin03/HTTP%EB%8A%94-%EC%99%9C-%EC%9C%84%ED%97%98%ED%95%A0%EA%B9%8C-HTTPS%EA%B0%80-%ED%95%84%EC%9A%94%ED%95%9C-%EC%9D%B4%EC%9C%A0">https://velog.io/@jaemin03/HTTP는-왜-위험할까-HTTPS가-필요한-이유</a></li>
</ul>
<h4><strong>Compute Engine 구성</strong></h4>
<ul>
<li>e2-medium VM 1대 위에 Docker Compose로 Frontend, Backend, AI Server, Nginx 컨테이너를 함께 올린다.</li>
<li>1.1. Compute Engine 에서 말했듯, 예상 Peak Traffic(RPS 3.4 / TPS 0.32) 수준에서는 VM 1대로 충분히 감당 가능하다고 판단했다.</li>
</ul>
<h4><strong>Docker Network</strong></h4>
<ul>
<li>사용자 정의 브리지 네트워크를 만들어 모든 컨테이너를 여기에 소속시킨다.</li>
<li>같은 네트워크 안에서는 서비스명으로 서로를 찾을 수 있어 별도 IP 관리가 필요 없다.</li>
<li>참고자료 : <a href="https://somaz.tistory.com/356https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1%20%EB%B2%84%EC%A0%84"><a href="https://somaz.tistory.com/356https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1">https://somaz.tistory.com/356https://namu.wiki/w/시맨틱</a> 버전</a></li>
</ul>
<h4><strong>Container 간 통신</strong></h4>
<ul>
<li>Nginx → Frontend / Backend / AI Server : 내부 HTTP 통신, 외부에는 Nginx만 노출한다.</li>
<li>Backend와 AI Server : 자물쇠 생성 시 사진 기반 음악 추천 등을 요청하는 내부 REST 호출.</li>
<li>Backend → Cloud SQL, Cloud Storage : Docker 네트워크 바깥의 서비스이므로, VPC 방화벽 규칙으로 통신을 허용하여 통신한다.</li>
<li>참고자료 : <a href="https://yoon4360.tistory.com/50">https://yoon4360.tistory.com/50</a></li>
</ul>
<h4><strong>외부 진입 경로</strong></h4>
<ul>
<li>사용자 → VM 외부 (Nginx 컨테이너) → 경로별 라우팅 (Front, Back, AI)</li>
<li>Cloud Load Balancing은 포함하지 않았다. VM 1대만 운영하는 v1 단계에서는 로드밸런서 없이 VM 외부 IP를 노출하고 Nginx가 라우팅·SSL(Let's Encrypt)까지 처리하는 것이 목표(작은 비용)에 맞다고 판단했다. VM 을 여러대로 늘려 Front, Back, AI를 분리하고 서버를 이중화하는 것은 비용적으로 현재 상황에 맞지 않다고 판단했다. VM을 여러 대로 늘려야 하는 시점에 Cloud Load Balancing 도입을 다시 검토한다.</li>
</ul>
<h4><strong>Volume</strong></h4>
<ul>
<li>개발팀도 애플리케이션 문제로 올라가지 않은 컨테이너가 있다면 로그를 확인하고 문제를 해결해야한다. (<a href="https://app.notion.com/p/IAM-Cloud-Logging-3d0d286a92bc80b5ad1bcee49d5cfa29?pvs=21">IAM 및 Cloud Logging</a> )</li>
<li>개발 환경에서는 컨테이너당 최대 100MB만 수집하여 디버깅용 로그로만 유지할 수 있도록 하고</li>
<li>운영환경은 컨테이너 로그들을 Cloud Logging으로 옮겨 수집하도록 한다.</li>
<li>volume을 설정하면 개발팀이 VM 직접 접근하게 권한을 주고 직접 확인까지하는데 그러다가 개발팀이 이해되지 않는 실수를 한다면 인프라 전체가 문제가 생길 수 있음</li>
<li>참고자료 : <a href="https://rainbound.tistory.com/1374">https://rainbound.tistory.com/1374</a></li>
<li>참고자료 : <a href="https://www.speedykorea.com/blog/cloud-log-management-analysis-guide">https://www.speedykorea.com/blog/cloud-log-management-analysis-guide</a></li>
<li>참고자료 : <a href="https://cloud.google.com/products/observability/pricing?hl=ko">https://cloud.google.com/products/observability/pricing?hl=ko</a></li>
</ul>
<h4><strong>Environment Variable</strong></h4>
<ul>
<li>서비스별 env 파일을 나눠 docker-compose.yml 의 env_file 로 주입한다.</li>
<li>이미지 자체에는 값을 하드코딩하지 않고 배포 시점에 외부에서 주입하는 것을 원칙으로 한다.</li>
</ul>
<h4><strong>Secret 관리</strong></h4>
<ul>
<li>GCP secret manager를 사용하기로 했다.</li>
<li>우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 최소 수준의 Secret 관리가 필요하다.</li>
<li>이미 GCP를 사용하고 있어 Compute Engine 서비스 계정과 IAM 을 그대로 사용할 수 있고, 별도의 Vault나 AWS SSM을 도입할 때 얻는 이익보다 관리 대상과 인증 과정이 늘어나는 부담이 크므로 GCP Secret Manager를 사용하려고 한다.</li>
<li>참고자료 : <a href="https://soondububu.tistory.com/58">https://soondububu.tistory.com/58</a></li>
<li>참고자료 : <a href="https://cloud.google.com/security/products/secret-manager?hl=ko#features">https://cloud.google.com/security/products/secret-manager?hl=ko#features</a></li>
<li>참고자료 : <a href="https://rang-dev.tistory.com/26">https://rang-dev.tistory.com/26</a></li>
<li>참고자료 : <a href="https://docs.cloud.google.com/secret-manager/docs/authentication">https://docs.cloud.google.com/secret-manager/docs/authentication</a></li>
</ul>
<h4><strong>Container Restart 정책</strong></h4>
<ul>
<li>no : restart 하지 않음 (default)</li>
<li>on-failure[:max-retries] : 에러로 종료됐을 경우, 원하는 만큼 재시작</li>
<li>always: 컨테이너가 멈추면 항상 재시작하는 옵션이다. 수동으로 멈췄으면 도커 데몬이 재시작했을 경우에만 재시작된다.</li>
<li>unless-stopped: always와 동일하지만, 도커 데몬을 재시작하더라도 재시작되지 않는다.</li>
</ul>
<p>결론</p>
<ul>
<li>Frontend, Backend, AI Server, Nginx : restart : unless-stopped
<ul>
<li>비정상 종료와 VM 재부팅 시에는 컨테이너를 자동으로 복구하지만, 장애 대응을 위해 인프라팀이 명시적으로 중지한 컨테이너는 VM 재부팅 이후에도 정지 상태를 유지하기 위해서 Frontend와 Backend 컨테이너에 unless-stopped를 적용한다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://velog.io/@alstn5038/Docker-restart-policy">https://velog.io/@alstn5038/Docker-restart-policy</a></li>
<li>참고자료 : <a href="https://insfa.kr/docker-compose%EC%9D%98-restartalways-%EC%A0%95%EC%B1%85%EC%9D%B4-%EC%9C%84%ED%97%98%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8A%94-%EC%83%81%ED%99%A9/">https://insfa.kr/docker-compose의-restartalways-정책이-위험할-수-있는-상황/</a></li>
<li>참고자료 : <a href="https://www.youtube.com/watch?v=Z0jEYvjoW6U">https://www.youtube.com/watch?v=Z0jEYvjoW6U</a></li>
</ul>
<h4><strong>Image Registry</strong></h4>
<ul>
<li>인프라 구성요소에서 설정한대로 Artifact Registry를 사용한다.</li>
</ul>
<h4><strong>Image Tag 정책</strong></h4>
<ul>
<li>Semantic Versioning 방식으로 결정</li>
<li>어떤 버전이 최신인지, 어떤 버전으로 업그레이드 해야하는지 의미적 정보를 버전명만보고 유추가 가능함.</li>
<li>v1 기준 Tag 정책은 가장 쉽고 개발자 시장에서 가장 널리 쓰이는 버전 체계로 도입하여 쉽게 설정하려고 했다.</li>
<li>참고자료 : <a href="https://somaz.tistory.com/356">https://somaz.tistory.com/356</a></li>
<li>참고자료 : <a href="https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1%20%EB%B2%84%EC%A0%84">https://namu.wiki/w/시맨틱 버전</a></li>
</ul>
<h4>IAM 및 Cloud Logging</h4>
<ul>
<li>
<p>Root 권한으로 팀원들이 공유하게 되면 아래와 같은 문제들이 생긴다</p>
<ul>
<li>Access Key Github 노출 = 계정 탈취</li>
<li>무제한 적인 액세스를 제공하기 때문에 인간의 실수로 나오는 문제가 인프라 전체를 위협
<ul>
<li>VM 삭제, 종료등</li>
</ul>
</li>
<li>위와 같은 문제 들로 인해 Root 계정으로 모든 팀원들이 사용하면 안된다</li>
</ul>
</li>
<li>
<p>따라서 개발팀과 운영팀의 권한을 다르게 가져야한다. 예를 들면</p>
<ul>
<li>우리 서비스에서 자원 사용량은 정상인데 DB에 데이터 내용이 제대로 저장되지 않는 것과 같은 서버에 문제가 아닌 코드레벨에 문제가 생길 수 있음</li>
<li>현재 인프라팀은 배포가 완료되었을때 문제가 생기면 개발팀에서 어떤 코드를 짰는지 인프라팀에서는 알기 어렵기 때문에 개발팀에서 해결해주어야 하는 문제들이 존재함</li>
<li>응답 시간 및 리소스 활용률과 같은 성능 지표를 개발팀에서 확인 한다던지</li>
<li>단일 요청이 애플리케이션에서 다양한 서비스와 구성요소를 거치는 과정을 확인해야한다던지 등</li>
</ul>
</li>
<li>
<p>그렇기에 개발팀에게 Cloud Logging에 접근할 수 있는 권한을 부여하여 개발팀이 배포가 완료된 후 개발 코드단에서 문제가 있는지 확인하고 확인되면 인프라팀에게 롤백을 요청한다던지와 같은 일을 해야함(책임 분리)</p>
</li>
<li>
<p>그렇기에 Cloud Logging을 사용할 수 있는 최소권한의 IAM을 개발팀에게 부여하기로 결정함</p>
</li>
<li>
<p>참고자료 : <a href="https://cloud.google.com/products/observability/pricing?hl=ko">https://cloud.google.com/products/observability/pricing?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://blog.naver.com/classmethodkr/224095701043">https://blog.naver.com/classmethodkr/224095701043</a></p>
</li>
<li>
<p>참고자료 : <a href="https://cloud.google.com/discover/what-is-application-monitoring?hl=ko">https://cloud.google.com/discover/what-is-application-monitoring?hl=ko</a></p>
</li>
<li>
<p>참고자료 : <a href="https://whoamixzerone.tistory.com/79">https://whoamixzerone.tistory.com/79</a></p>
</li>
<li>
<p>참고자료 : <a href="https://aws.amazon.com/ko/what-is/unit-testing/">https://aws.amazon.com/ko/what-is/unit-testing/</a></p>
</li>
<li>
<p>참고자료 : <a href="https://www.youtube.com/watch?v=pDg7qxQMNFo&amp;t=94s">https://www.youtube.com/watch?v=pDg7qxQMNFo&amp;t=94s</a></p>
</li>
</ul>
<h2>4.  현재 구조의 한계</h2>
<ul>
<li>VM 1대에 여러 컨테이너 존재로 인한 단일 장애점
<ul>
<li>현재 수준에서는 e2-medium 한 대로 충분하지만, 이 VM에 장애가 나면 Frontend, Backend, AI Server가 한꺼번에 멈춘다. 트래픽이 늘어 여러 대로 나눠야 하는 시점이 오면, Docker Compose만으로는 여러 VM에 흩어진 컨테이너의 배치·장애 복구를 자동화하기 어려워 보인다. 이 시점에 GKE(Google Kubernetes Engine)나 Cloud Run 같은 오케스트레이션 서비스로의 전환이 필요해 보인다.</li>
</ul>
</li>
<li>로드 밸런서의 부재
<ul>
<li>지금은 비용 때문에 Cloud Load Balancing 없이 VM 외부 IP를 직접 노출하고 있는데, VM을 2대 이상으로 늘리는 순간 트래픽을 여러 VM에 분산할 방법이 필요하다. 확장이 필요해지는 시점에 Cloud Load Balancing 도입이 필요하다.</li>
</ul>
</li>
<li>Secret 변경 시 수동 재배포 필요
<ul>
<li>Secret Manager에서 배포 시점에만 값을 조회해 주입하는 방식이라, 이미 떠 있는 컨테이너는 시크릿이 바뀌어도 자동으로 반영되지 않는다. 시크릿을 교체하려면 컨테이너를 재시작하는 별도 배포가 필요하다.</li>
</ul>
</li>
<li>무중단 배포 불가
<ul>
<li>Docker Compose는 롤링 업데이트나 blue-green 배포를 기본 지원하지 않아, 컨테이너를 재시작하는 짧은 순간 요청이 실패할 수 있다. 특히 Frontend는 하루 1~3회로 배포가 잦아, 배포 시점에 접속한 사용자가 순간적인 오류를 겪을 가능성이 있다. 하지만 Nginx 와 연동하여 블루-그린(Blue-Green) 전략으로 무중단 배포를 구현할 수 있다.</li>
</ul>
</li>
<li>참고자료 : <a href="https://medium.com/google-cloud/cloud-run-hot-reload-your-secret-manager-secrets-ff2c502df666">https://medium.com/google-cloud/cloud-run-hot-reload-your-secret-manager-secrets-ff2c502df666</a></li>
<li>참고자료 : <a href="https://jay-ji.tistory.com/99">https://jay-ji.tistory.com/99</a></li>
<li>참고자료 : <a href="https://dongker.tistory.com/entry/DevOps-Nginx-Docker-Compose%EB%A1%9C-%EA%B5%AC%ED%98%84%ED%95%9C-Blue-Green-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5">https://dongker.tistory.com/entry/DevOps-Nginx-Docker-Compose로-구현한-Blue-Green-배포-전략</a></li>
</ul>
<!-- notionvc: 3820338d-0214-4a6d-a7fc-ceeb125c792f --># [뮤로] 1차 설계

'우리 서비스에 왜 필요한지, 우리 서비스에 어떻게 적용해야 할지'에 대해서 '서비스 기준'으로 설계를 진행했다.

## 설계 대전제

- **가정 1.** 우리는 초기 스타트업이고 작은 서비스를 배포한다.
- **가정 2.** 1차 설계는 서비스 출시 초기를 가정한다.
- **가정 3.** 우리 서비스를 이용하는 사용자는 많지 않고, 팀원은 총 6명으로 인프라를 운영하는 팀원은 2명이다.
- 가정 4. 초기 자본금은 30만원이다.
- 가정 5. 주 고객층은 국내 20대 여성이다.
- 가정 6. 서비스에서 가장 중요하게 생각하는 가치는 속도이다.

위치 기반 감성 소셜 서비스 (Location-based Social Memory Service) 카테고리에 해당하는 뮤로(Muro)는 "그 장소, 그 순간의 감정을 음악과 함께 기록하고 싶다"는 마음으로 추억을 특별하게 남기고 싶고 새로운 장소를 발견하고 싶은 사용자에게 단순 사진/일기 기록 앱이나 인스타그램 위치 태그 기능과 달리 장소에 음악을 “자물쇠”라는 명칭의 저장단위로 걸어두고, '공간×시간×음악x감정'의 잠금 경험을 제공하며, 동네별 음악 히트맵으로 우리 동네의 숨은 감성까지 발견할 수 있다는 차별점이 있고, AI 기억 검색 챗봇, 월별 AI 분석 리포트, 자동 플레이리스트 생성 기능을 제공한다.

서비스에서 가장 중요하게 생각하는 가치가 속도인 이유는 다음과 같다.

**뮤로의 핵심 가치는 "그 장소, 그 순간의 감정"을 기록하는 것이다. 사용자가 그 순간을 느끼고 앱을 켜는 짧은 시간이 지나면 기록하고 싶은 동기 자체가 사라진다. 즉 속도는 개발, 배포 프로세스 뿐 아니라 앱의 실제 응답 속도(로딩, API 반응 시간)에도 그대로 적용되는 서비스 본질적 가치이다. "느린 일상 기록 앱"은 뮤로의 컨셉과 모순된다.**

**목표:** 작은 비용과 운영 복잡도로 서비스를 빠르게 출시할 수 있는 환경을 만들 것 

## [초기 서비스 규모 정의] (목차)

1. 예상 사용자 수
2. 예상 Peak Traffic
3. 서버 구성요소
4. 배포 빈도
5. 장애 허용 수준
6. 예상 인프라 비용

## 참고: 벤치마크 서비스 - 셋로그(Setlog)

셋로그 앱의 MAU는 778만 명으로 여성 76.2%, 10대 23.6%, 20대 45.1%, 30대 22.5%의 비율을 차지하고 있다. 셋로그(Setlog)는 정해진 시간에 짧은 영상을 촬영해 친구들과 공유하는 폐쇄형 일상 기록 SNS 앱이다. 별도의 편집 없이도 일기 같은 영상을 만들 수 있다는 점이 특징이다. 

사진, 영상 중심의 공개형 SNS에서 벗어나 실시간으로 일상을 공유하고 기록하는 형태의 서비스라는 점에서 우리의 서비스와 공통점이 존재한다.

우리의 서비스는 별도의 편집 요소가 거의 없으며 음악만 선택하면 자동으로 그 순간의 나의 음악과 장소, 상태(선택)를 기록할 수 있다.

우리의 서비스 역시 일상과 음악을 결합하여 기록하고 공유한다는 점에서 10, 20대 여성층을 주 타겟 사용자로 삼았다. 

“지도” 라는 특성이 있는 서비스로, 지역적인 음악 공감대를 형성하기 때문에 글로벌 사용자를 목표로 하지 않는다. 국내 사용자를 주 타겟 사용자로 삼는다.

 

**초기 마케팅은 어떻게 할 것인가?**

인스타그램 릴스를 통해 홍보를 할 예정이다. 리포트 공유 등의 이미지 다운로드를 진행하여 (인스타그램 스토리 바이럴 + 릴스 홍보) 초기 주 타겟 사용자들을 확보할 예정이다.

**참고 지표**

- 국내 인스타그램 MAU : 2,353만 명
- 주요 국내 음악 앱(합계) MAU : 2,627만 명
- 셋로그 MAU : 778만 명
- 셋로그 출시 3개월 이후 사용자 수 : 4.5만 명

참고 자료 : https://www.openads.co.kr/content/contentDetail?contsId=16793

첫 출시 이후 3개월 이후 예상 사용자 수를 정의했다.

## 1. 예상 사용자 수 정의

### 총 사용자 : 2만 명

첫 출시 이후, 3개월 안에 다음과 같은 사용자가 발생할 것이라 가정했다.

**1) 인스타그램 릴스를 통한 홍보**
(10대 대상, 20대 대상, 30대 대상, 밈적인 요소만 넣은 영상 대략 10개 제작)로 총 조회수 200만 회 기록

- 전환율 0.5% 적용 (팔로워가 없는 신규 계정의 콜드 트래픽 전환율은 통상 0.1~1% 범위이며, 그 중간값으로 보수적으로 산정)
- 200만 회 × 0.5% = 10,000명
- 셋로그의 경우, 초기 릴스 12개의 누적 조회수 450만 회 (1개의 릴스가 바이럴되어 422만 회 기록)

참고 자료 : https://clicksgeek.com/website-conversion-rate-benchmarks/

**2) 초기 캠페인 반응을 바탕으로 추가 콘텐츠 15편 제작** → 누적 조회수 약 100만 회 예상

- 영상이 바이럴되면 알고리즘이 해당 계정의 '콘텐츠 점수(지수)'를 높게 평가합니다. 따라서 다음 영상을 올렸을 때 비팔로워에게 노출되는 탐색(Explore) 피드나 릴스 탭 버프를 받기 쉬워진다. 따라서 바이럴 직후 몇 개의 영상은 비교적 높은 조회수를 기록하겠지만, 그 이후 반복되는 주제의 영상 업로드로 사용자의 초반 3초 이탈율 50% 이상을 기록하거나, 완주율(시청 지속 시간)이 낮아져 알고리즘은 즉시 도달 확장을 멈출 것으로 예상. 그래서 초기 조회수보다 낮게 가정.
- 전환율 0.4% 적용 (팔로워 기반 채널로 확장되며 도달 대비 관심도가 다소 낮아질 것으로 가정해 1번보다 낮게 책정)
- 100만 회 × 0.4% = 약 4,000명

참고 자료 : https://1point.kr/blog/insights/2026-reels-algorithm-guide/

참고 자료 : https://buffer.com/resources/instagram-algorithms/#how-the-instagram-reels-algorithm-works

**3) 사용자가 AI 생성 리포트·일기 형태의 기록을 본인 SNS 스토리에 공유하거나 릴스를 다른 사용자에게 공유하는 행위를 통한 2차 확산**

- 사용자 중, 자물쇠 생성 시 함께 제공되는 AI 리포트 카드나 감성 이미지가 공유하고 싶은 형태로 설계되어 있다는 점을 고려해, 일반적인 소셜 공유 참여율(통상 5~10%)보다는 다소 높은 20%가 3개월 내 최소 1회 이상 공유한다고 가정
    - 14,000명 × 20% = 2,800건
- 서비스 타겟 연령대(10~30대)의 인스타그램 평균 팔로워 수를 200~400명 구간으로 가정
- 평균적인 스토리 조회율(팔로워 대비) 10~20% 구간 중 중간값인 15%로 적용
    - 200~400명 × 15% = 도달 범위 30~60명 → 중간값 45명으로 산정
- 지인 기반 공유는 광고성 릴스보다 신뢰도가 높아 전환율이 더 높을 것으로 가정하되, 과도한 낙관은 지양해 지인 추천 전환율의 평균 통계인 2%~10% 중 중간값인 6%로 적용
    - 2,800건 × 45명 × 6% = 약 7,500명

**총 사용자 수 = 10,000명 + 4,000명 + 7,500명 = 약 2만 명**

- 셋로그의 경우 출시 3개월 이후 사용자 수가 4.5만 명인데, 셋로그와 비슷한 경향의 일상 기록형 앱에 음악이라는 특수성이 붙은 서비스이기 때문에 셋로그의 사용자보다는 절반 정도 적은 사용자 수로 가정했다.
- 또한 v2, v3에 급격히 성장하는 서비스라고 사전에 가정해두었기 때문에 v1 배포 때도 1만 명이 넘는 초기 사용자가 있을 것이라고 가정했다.

참고 자료 : https://www.i-boss.co.kr/ab-6141-71439

참고 자료 : https://www.iconsumer.or.kr/news/articleView.html?idxno=26831

참고 자료 : https://gogumafarm.kr/%EB%A7%A4%EB%85%84-%EA%B4%91%EA%B3%A0%EC%A0%9C-%EC%88%98%EC%83%81%EC%9D%84-%EB%B6%80%EB%A5%B4%EB%8A%94-%EC%9D%B8%ED%84%B0%EB%9E%99%ED%8B%B0%EB%B8%8C-%EC%BD%98%ED%85%90%EC%B8%A0%EB%8A%94-%EB%AD%90/

참고 자료 : https://www.socialinsider.io/social-media-benchmarks/instagram-stories-benchmarks

참고 자료 : https://thunderbit.com/ko/blog/referral-marketing-stats

### MAU (Monthly Active Users) : 2만 명

총 사용자 수와 MAU가 동일한 이유는 초기 사용자의 경우 재방문 비율이 높을 것으로 예상하여, 재방문 비율을 70%로 가정했고, 신규 사용자 수를 30%로 가정했다.

- 재방문 비율을 높게 가정한 이유는 첫 3개월 내의 가입한 사용자이기 때문에 70% 이상의 사용자가 그 달에도 활동한다고 가정했다.
- 초기 3개월, 사용자가 2만 명인 빠르게 성장하고 있는 서비스라고 가정하여 신규 사용자 수도 30% 비율로 가정했다.

### DAU (Daily Active Users) : 5,000명

일반 유틸리티 앱: DAU/MAU 10~20%, 초고빈도 소셜 앱(인스타그램 등): 50~60%, 일상 기록 앱(매일 한 번씩 기록하는 습관 기반 서비스): 통상 20~30%

뮤로는 그 순간의 음악을 기록하는 습관형 서비스지만 하루 종일 여러 번 들어오는 서비스는 아니므로, 일상 기록 앱 벤치마크의 중간값 25%를 적용했다.

**DAU = MAU(20,000명) × 25% = 5,000명**

### TS (Time Spent) : 1분 20초

사용자들의 주 이용 기능

- 목업 html을 활용해서 직접 테스트 진행
    - 현재 듣고 있는 음악 기록(자물쇠 생성) : 45초
        - 로그인 → 자물쇠 만들기 → 사진 추가 → 음악 추가 → 기분 → 하고싶은 말 한마디 → 자물쇠 저장
    - 인기 음악/내 음악 기록 확인(지도에서 자물쇠 확인) : 20초
        - 로그인 → 섹터별 인기 음악 확인 → 확대하거나 축소하여 인기음악 확인 → 내 자물쇠보기 토글로 내 자물쇠만 직접 확인
    - 플레이리스트 추천 및 플레이리스트 저장 : 10초
        - 로그인 → 플레이리스트 추천 확인 → 내 계정에 저장하기

### ACU (Average Concurrent Users) : 약 6명

(DAU × 평균 세션 시간) ÷ 하루 활동 시간

### MCU (Maximum Concurrent Users) : 약 18명

ACU × 피크 배수

피크 배수를 3배로 지정

- 피크 배수는 1배~50배 이상으로 서비스 유형/상황별로 크게 달라지기 때문에 정확한 배수를 측정하기가 어렵다고 판단했다. 또한 일상 기록 앱의 특성상 특정 시간대, 특정 날짜에 급격하게 트래픽이 증가하는 경우는 거의 없을 것이라 판단해서 피크 배수를 3배로 보수적으로 책정했다.
- 참고자료 :  https://www.careerdawn.kr/blog/examples/Musinsa/Backend_Dev
- 참고자료 : https://medium.com/geekculture/estimating-peak-web-traffic-for-e-commerce-websites-25b7368c2051

## 2. 예상 Traffic과 Peak Traffic

### 세션당 평균 요청 수 계산

“사용자 페르소나 : 바쁜 20대 중반의 여성으로 퇴근길에 현재의 음악을 기록하고 플레이리스트를 추천하기 위해 1번 접속하여 주요 기능인 지도 확인 및 현재를 기반으로 자물쇠 생성, 플레이리스트를 추천받고 저장하고 앱을 종료한다”

**자물쇠 생성**

- GPS 위치 조회: 1회 (화면 진입 시 자동)
- 날씨 정보 조회: 1회 (화면 진입 시 자동)
- 사진 업로드: 평균 0.5회 (사진은 선택 항목이라, 사용자의 약 50%만 첨부한다고 가정)
- AI 사진 기반 음악 추천: 평균 0.3회 (사진을 첨부한 사용자 중 일부만 이 버튼을 누른다고 가정)
- 음악 검색: 3회 (한 번에 원하는 곡을 찾지 못하고 검색어를 수정하는 경우를 고려)
- 자물쇠 저장(쓰기): 1회
- **소계: 약 6.8회 (쓰기 1회)**

**지도에서 자물쇠 확인**

- 지도 초기 로드(마커·밀도 데이터): 1회
- 지역 클릭 → 인기 음악 바텀시트 조회: 평균 3회 (여러 지역을 눌러본다고 가정)
- "내 자물쇠 보기" 토글 전환: 1회
- 자물쇠 상세 조회(목록에서 클릭): 평균 2회
- **소계: 약 7회 (쓰기 0회)**

**플레이리스트 추천 및 저장**

- AI 추천 플레이리스트 요청: 1회
- Spotify/YouTube에 저장: 평균 0.4회 (추천받은 사용자 중 약 40%만 실제로 저장한다고 가정)
- **소계: 약 1.4회 (쓰기 0.4회)**

### 예상 트래픽 (평상시, ACU 28명 기준)

- **RPS(Requests Per Second) : 1.1 RPS**
    - ACU × (세션당 평균 요청 수 ÷ 세션 시간(초))
- **TPS (Transactions Per Second) : 0.11 TPS**
    - ACU × (세션당 트랜잭션 수 ÷ 세션 시간(초))

### 예상 Peak Traffic (피크 시간대, MCU 84명 기준)

- **RPS(Requests Per Second) : 3.4 RPS**
    - MCU × (세션당 평균 요청 수 ÷ 세션 시간(초))
- **TPS (Transactions Per Second) : 0.32 TPS**
    - MCU × (세션당 트랜잭션 수 ÷ 세션 시간(초))

## 3. 서버 구성요소

### 3.1. 서버 옵션

**온프레미스 서버**

- 사업장 내부에 직접 설치하는 물리 서버

장점

- 서버 하드웨어와 소프트웨어를 완전히 제어할 수 있어 비즈니스 요구에 맞게 구성할 수 있다
- 서버에 물리적으로 직접 접근할 수 있어 보안 정책과 프로토콜을 적용할 수 있다
- 초기 구매 후에는 별도의 구독료가 발생하지 않아 장기적으로 비용 효율적이다
- 데이터를 로컬에 저장하여 외부 경로를 통한 데이터 유출 위험을 줄일 수 있다

단점

- 초기 비용이 상당하여 예산이 부족한 중소기업에게는 부담스러운 금액이다
- 서버를 유지, 관리하기 위한 전문 인력이 필요하다
- 리소스를 확장하려면 추가 하드웨어 구매가 필요할 수 있어, 비용이 많이 들고 과정이 복잡하다
- 물리적인 서버 전용 공간과 적절한 환경 조건을 갖춰야 한다

**클라우드 서버**

- 제3자 공급업체가 운영하는 가상 서버

장점

- 새 하드웨어에 투자하지 않고도 비즈니스 필요에 따라 리소스를 자유롭게 늘리거나 줄일 수 있다
- 초기 비용이 낮고, 사용량에 따라 비용을 지불할 수 있다
- 유지보수, 업데이트, 문제 해결은 클라우드 서비스 공급업체가 담당한다
- 인터넷만 연결되어 있으면 어디서든 접속할 수 있다. 높은 접근성 덕분에 원격 근무와 협업을 용이하게 한다

단점

- 서버의 구독료는 시간이 지날수록 누적되어, 부담이 될 수 있다
- 클라우드 공급업체가 강력한 보안을 제공하더라도, 데이터를 외부에 저장하는 것은 고유한 위험을 수반할 수 있다

**최종 선택: 클라우드 서버**

- 온프레미스 인프라의 가장 큰 부담은 초기 투자비용이다.

일반적인 비용 예시 (추정치)

- 주의: 아래는 업계 평균을 기반으로 한 추정치이며 실제는 기업마다 다를 수 있다.

[클라우드 월 500만 원 사용 기업의 온프레미스 전환 시]

| **항목** | **비용** | **비고** |
| --- | --- | --- |
| **초기 서버 구매** | 약 5,000만원 | 서버 10대 기준 |
| **IDC 공간 임대** | 월 150만원 | 서울 기준 |
| **전기/냉방** | 월 100만원 |  |
| **전담 인력 2명** | 월 600만원 | 연봉 3,600만원 기준 |
| **유지보수** | 월 50만원 |  |

서버 1대 기준으로, 동일 가격대(500만원) 기준 AWS EC2 가격을 비교해 계산해보았다. 

- m7i.xlarge (4vCPU, 16 GiB 메모리)
- 인스턴스 스펙을 직접 비교하여 결정했습니다. + EBS gp3 추가
- 계산을 해보면 EC2 한대당 약 30만원이 나온다.
- 하지만 클라우드 서버는 “대여”를 한다는 조건이고 온프레미스 서버는 회사가 “소유”하여 자산으로 책정된다는 점이 다르다.

저렴한 장비를 구매한다고 하더라도 자본금이 100만원인 스타트업의 특성상 온프레미스 서버는 초기 비용을 감당할 수 없고, 6명의 팀원 중 관리하기 위한 전문 인력도 없을 뿐더러 추가로 인력을 뽑을 비용이 부족하다. 클라우드 서버의 낮은 초기 비용과 간편한 유지보수 및 편리한 확장성이 우리의 서비스에 더 적합한 선택지라고 판단했다. 

클라우드 사용 시 예상 인프라 비용은 6번 항목에서 다루었다.

 참고 자료 : https://www.speedykorea.com/blog/moving-from-cloud-to-onpremises

참고 자료 : https://wikidocs.net/341014

참고 자료 : https://www.dell.com/ko-kr/shop/%EC%84%9C%EB%B2%84-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80-%EB%B0%8F-%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%82%B9/poweredge-t160-%ED%83%80%EC%9B%8C-%EC%84%9C%EB%B2%84/spd/poweredge-t160/pet16010a

### 3.2. CSP 비교

2025년 기준 세계 IaaS 시장 상위 3개 기업을 비교 분석했다. 더 많은 기업을 비교할 수 있겠지만, 빠르게 작은 서비스를 출시 해야하는 스타트업의 관점에서 시간이 가장 중요한 요소 중 하나이기 때문에 가용성, 보안성, 확장성 등이 이미 검증된 상위 기업만 비교 후 선택했다. 

- 참고자료 : https://www.sphericalinsights.com/ko/blogs/top-50-companies-in-infrastructure-as-a-service-iaas-market-in-the-world-in-2025-market-research-report-2024-2035

국내 주 CSP(Naver Cloud, NHN Cloud, kt Cloud)를 고려하지 않은 이유는 감사 로그의 포괄성, 비용 모니터링의 준실시간성 및 이상탐지, 다계층 자동 보안 이벤트 모니터링과 같은 보안 및 모니터링 관련 서비스에 대해 AWS와 비교하여 가시성 및 추적성에서 떨어지는 면을 보여 제외했다. 

- 참고자료 : ACK 2025 학술발표대회 논문집 (32권 2호), AWS와 국내 CSP의 서비스 비교를 통한 국내 CSP 침해대응 가시성 및 추적성 분석

[KIPS_C2025B0329F.pdf](attachment:3095c309-f4df-4d6a-a99f-67faf9f7748a:KIPS_C2025B0329F.pdf)

**AWS**

현재 가장 인기있는 클라우드 서비스 제공업체 중 하나. 뛰어난 성능과 다양한 서비스를 제공하여 전 세계적으로 많은 기업들이 선택

장점

- 다양한 서비스 및 툴 : 200개가 넘는 서비스와 툴을 제공한다. 이로 인해 기업은 필요한 기능을 쉽게 선택할 수 있다
- 글로벌 데이터 센터 : 전 세계에 데이터 센터를 운영하여 낮은 레이턴시를 자랑한다
- 높은 안정성
- 강력한 커뮤니티 및 지원 시스템
- EC2 인스턴스를 통해 유연하고 확장 가능한 컴퓨팅 리소스를 제공

단점

- 다양한 서비스로 인해 사용자가 적응하는 데 시간이 걸릴 수 있다
- 상대적으로 높은 가격

**Azure**

엔터프라이즈 솔루션에 특히 강점을 보이는 클라우드 서비스이다. 마이크로소프트 제품과의 통합이 용이하여 Windows 환경에서 최적의 성능을 발휘한다

장점

- Active Directory(Entra ID), Microsoft 365, Windows Server, 기존 엔터프라이즈 라이선스(EA)와의 통합·할인에서 유리하다.
- 하이브리드 클라우드 지원 : 온프레미스와 클라우드를 함께 사용하는 하이브리드 환경을 쉽게 구축할 수 있다.
- 다양한 보안 인증을 보유하고 있으며, 기업의 규정 준수를 지원합니다.
- Windows Server와의 높은 호환성을 자랑한다.

단점

- 상대적으로 높은 가격
- 상대적으로 적은 서비스 수 제공 (AWS 대비)

**GCP**

데이터 분석과 머신러닝에 특화된 솔루션을 제공하는 서비스이다. 데이터 중심의 비즈니스에 강력한 도구를 제공한다

장점

- 우수한 데이터 분석 툴 : BigQuery 등을 활용하여 대량의 데이터를 빠르게 처리할 수 있다
- 개발자 친화적 : API와 도구가 잘 구성되어 있어 개발자들이 쉽게 접근할 수 있다

단점

- 인지도가 상대적으로 낮아 일부 기업에서는 선호하지 않을 수 있다
- 특히 엔터프라이즈 솔루션에서 AWS나 Azure에 비해 서비스 수가 적다

|  | AWS | Azure | GCP |
| --- | --- | --- | --- |
| 무료 제공 서비스 | 12개월 프리티어 제한적 사용 | 12개월 제한적 사용 +
일정금액 제공 | 12개월 일정금액 제공 |
| UI, 접근성 
(인프라팀 기준) | 매우 높음 
(인프라팀이 사용해 봄) | 보통 | 높음 
(구글 기능 쓰는 사람에게는 편함) |

### 비용적인 측면에서 뭐가 더 우위인지 확인해보자

- 같은 스펙으로 한달동안의 비용을 계산해보았다.
1. 고성능 인스턴스의 경우
    - AWS m7i.xlarge: 272,786원
    - GCP n2-standard-4 : 219,670원
    - Azure D4s v5 : 259,797원
2. 일반적인 인스턴스의 경우
    - AWS EC2 t3.medium (2vCPU, 4GB RAM) → 약 $30.37/월
    - Azure B2s (2vCPU, 4GB RAM) → 약 $31/월
    - GCP e2-medium (2vCPU, 4GP RAM) → 약 $29/월

### 버스터블이 가능한 인스턴스를 선택한 이유(e2 시리즈, t 시리즈)

- 우리 서비스는 평균 트래픽이 낮고 짧은 스파이크가 많은 서비스이다. e2.medium은 지속 cpu 성능을 제공하는 VM이고, 순간적인 부하에서는 CPU 버스팅 기능을 무료로 제공해 VM에서 원래 할당된 것보다 많은 CPU를 제공할 수도 있다.
- e2-medium 버스팅 시간 120초, 우리 서비스 핵심기능 사용시간 80초
- T시리즈는 크레딧 소모, CPU 크레딧을 전부 소모하면 비용 발생
- 그래서 평상시에도 낮은 비용에 짧은 스파이크에 대응할 수 있는 e2로 결정하게 되었다.

참고 자료 : https://www.ncloud.com/charge/price/ko

참고 자료 : https://www.nhncloud.com/kr/pricing/calculator?c=compute&s=instance

참고 자료 : https://cloud.kt.com/product/productDetail?prodId=P000000005

참고 자료 : https://cloud.google.com/products/compute/pricing/general-purpose?hl=ko

참고 자료 : https://azure.microsoft.com/ko-kr/pricing/details/virtual-machines/linux/

참고 자료 : https://aws.amazon.com/ec2/pricing/on-demand/

참고 자료 : https://www.quora.com/What-are-the-different-types-of-instances 

참고 자료 : https://docs.cloud.google.com/compute/docs/general-purpose-machines?hl=ko#e2-shared-core

참고 자료 : https://docs.cloud.google.com/architecture?hl=ko&category=aiandmachinelearning

참고 자료 : https://aws.amazon.com/ko/architecture/compute-hpc/

참고 자료 : https://www.ncloud.com/intro/architecture?page=1

- 그렇다면 비용적으로 가장 우수한건
    - GCP → Azure → AWS

**최종 선택: Google Cloud Platform(GCP)**

- GCP 지원금 300$에 이점이 매우 크다.
- v3 기준 총 사용자 수 2만명에 비례해 인스턴스 비용이 매우 커질것을 우려하여 GCP를 사용하기로 결정했다.
- 나중에 300달러를 다 사용했다고 가정하면 AWS MGN을 사용해서 AWS로 마이그레이션 또한 가능하다.

참고 자료 : https://www.youtube.com/watch?v=oZOH9luR5rI&t=1s

### 운영체제

- CentOS
    - 공식 지원 종료로 인한 극심한 보안 문제가 존재하기 때문에 제외
- Rocky Linux
    - 장점
        - 장애 발생 시 보안 정책과 절차 기반 대응이 가능하다.
        - 설정 변경 빈도가 거의 동일하기 때문에 예측이 가능
        - 기본 10년 이상 보안 지원
    - 단점
        - AI 드라이버 설치 설정이 복잡하다(Secure Boot 해제 필요)
        - 공식 지원이 적어 수동 설치가 필요하다
        - Docker 기반 AI 환경에 일부 도구 호환 불가 또는 제한적
- Ubuntu
    - 장점
        - 자유롭고 최신 기술 반영이 빠르다
        - AI 프레임 워크 최신 버전으로 지원, PyTorch 등등
        - 관련 자료가 커뮤니티 예제가 풍부하기 때문에 초보자도 검색을 통해 해결이 가능하다.
        - 장애 발생 시 자가 복구 기능
    - 단점
        - 설정 변경 빈도가 자주 바뀐다 (버전마다 차이가 크다)
- Red Hat
    - 장점
        - 기본 10년 수명주기 제공
        - 안정적인 변경 정책
    - 단점
        - 비용 발생, 시간당 0.0144, 한달에 21달러 사용

참고 자료 : https://cloud.google.com/compute/disks-image-pricing?hl=ko

참고 자료 : https://docs.cloud.google.com/compute/docs/images/premium/rhel-faq?hl=ko

참고 자료 : https://idea9329.tistory.com/504

- 운영체제들의 장단점을 비교 했을때 비용이 들지 않으며, 장애 복구가 비교적 쉬운 Ubuntu를 선택했다.

### VM 스펙 정하기

- 우리 v1의 목표는 작은 비용과 운영 복잡도로 서비스를 빠르게 출시할 수 있는 환경을 만드는게 목적
    - v1에서의 서버 작업 기준 API 호출
        - 인증, 권한 확인
        - 자물쇠 생성 및 조회
        - 외부 API 호출(날씨, 음악 등)
        - DB 조회 결과 반환등
        - 우리 서비스는 v1 기준 API와 DB 요청 처리가 대부분이므로 고성능 연산보다 비용을 최적화해서 서빙할 수 있는 E2 계열의 standard 설정
        - 과도한 트래픽 방지를 위해 오토스케일링 고민
    

#### Cloud SQL

- 장점 :
    - 관리 부담의 차이가 있다.
        - 직접 설치한 RDB는 보안 패치, 백업 스케줄링, 장애 복구까지 전부 운영자가 직접 해야한다.
        - 하지만 Cloud SQL를 사용하면 이런 운영 업무들의 상당 부분을 GCP가 관리형 서비스로 대신 처리한다.
    - 초기 프로젝트에는 개발 속도에 임팩트가 더 중요하다.
        - 트래픽이 늘게 되어 프론트엔드, 백엔드 서버를 여러 대로 늘려야 하는 상황에서 특정 VM 안에서 실행되는 DB 컨테이너는 해당 서버에 종속되고, 단일 장애 지점이 된다.
        - **데이터베이스 VM 더 늘리면 되는거 아닌가?**
            - 백엔드 서버처럼 VM를 추가한다고 해서 데이터베이스는 확장 되지 않는다.
            - 두 개의 DB를 동일하게 유지하려면
                - Primary-Replica 복제
                - 백업 검증
                - 읽기 요청 분산 등등 정합성을 위해 설정해야할 것이 너무 많다.
                - 이 방식은 운영의 복잡도를 증가시키는 트리거가 될 수 있다.
- 단점 :
    - 각각의 서버를 관리해야 하므로 시스템 관리가 복잡하다.

→ 일단 안정적인 배포를 가져간다음 별도 VM내부의 DB로 마이그레이션 하는 방법이 더 좋다고 생각한다.

## 4. 배포 빈도

DevOps 연구 및 평가(DORA)팀은 DevOps 성능을 측정하는 네 가지 메트릭을 확인했다. 두 가지 핵심 DevOps 영역으로 나뉜다.

- 팀의 속도 : 배포 빈도 및 변경 소요 시간
- 안정성 : 변경 실패율 및 서비스 복구 시간
- 참고자료 : https://gitlab-docs.infograb.net/ee/user/analytics/dora_metrics.html

서비스 초기 배포 상황이기 때문에 서비스가 안정화된 상태가 아니어서, 사용자 요구사항과 버그들이 끊임없이 발생할 것으로 보인다. 따라서 변경사항이 많을 것으로 보인다. 그러면 두 가지 선택지가 생긴다.

1. 배포 빈도를 줄이고 더 큰 규모의 변경을 단행한다
2. 배포 빈도를 높이고 변경 사항을 줄인다. 

일상 기록이 주기능인 우리의 서비스에서 초기 사용자 유치는 굉장히 중요한 부분이다. 따라서 버그 발생과 같이 사용자 이탈율을 높이는 요소는 빠르게 해결되어야 한다. 또한 주 고객층인 MZ 세대 세대의 소비자들은 감성적인 디자인의 장기적인 브랜드 신뢰 및 충성도를 구축하는 데 중요한 역할을 하기 때문에 빠르게 변화하는 트렌드에 맞춰 디자인적인 요소도 지속적으로 수정되어야 한다. (빠르게 서비스를 구축해야 하고, 디자이너가 없는 스타트업의 상황이기 때문에 디자인 수정이 잦을 것으로 보인다)

따라서 2. 배포 빈도를 높이고 변경 사항을 줄이는 것의 우리의 서비스 상황에 맞다고 판단했다. 

DORA 팀의 Accelerate State of DevOps 2021 보고서에 따르면 아래의 벤치마크를 찾을 수 있다.

- 배포 빈도
    - 엘리트 팀: 하루에 여러 번
    - 고성과 팀: 주 1회 ~ 월 1회
    - 중간성과 팀: 한 달에 한 번 ~ 6개월에 한 번
    - 저성과 팀: 6개월에 1회 미만
- 우리 팀의 최종 결정
    - 배포 빈도 : 하루에 1~3번

6명의 적은 팀원인 상황이기 때문에 하루 3번 이상의 배포는 어렵지만, 배포를 담당하는 팀이 분리되어 있거나 결재 프로세스로 인해 다른 팀에 병목 현상이 발생하여 배포 프로세스가 지연되는 경우는 없을 것으로 보이기 때문에 하루 1~3번의 배포가 가능할 것으로 판단했다. 

- 참고자료 : https://axify.io/blog/deployment-frequency
- 참고자료 : https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12434450
- 참고자료 : https://services.google.com/fh/files/misc/state-of-devops-2021.pdf

## 5. 장애 허용 수준

장애 허용 수준을 책정하기 위해 가용성을 선정하려고 한다.

가용성 등급별 허용 장애(다운타임) 시간을 표로 정리했다. 

| 가용성 | 연간 다운타임 | 월간 다운타임 | 일간 다운타임 |
| --- | --- | --- | --- |
| **99.9% (쓰리 나인)** | 8시간 46분 | 43분 50초 | 1분 26초 |
| **99.95%** | 4시간 23분 | 21분 55초 | 43초 |
| **99.99% (포 나인)** | 52분 36초 | 4분 23초 | 8.6초 |
| **99.999% (파이브 나인)** | 5분 16초 | 26초 | 0.86초 |
- 가용성 99.9%에서 99.99%로 한 자릿수를 올리는 데 필요한 투자는, 99%에서 99.9%로 올리는 것보다 몇 배이상 커진다. 서버 이중화만으로는 99.99%에 도달할 수 없다.
- 사용자의 요청은 DNS 조회 → 네트워크 → 로드 밸런서 → 서버 → 애플리케이션 → 데이터베이스 → 스토리지를 거친다. 이 중 하나라도 단일 장애점이 있으면, 서버를 아무리 이중화해도 전체 **가용성**은 올라가지 않는다.
    - 2025년 10월, AWS US-EAST-1 리전에서 대규모 장애가 발생했을 때, 서버 자체는 이중화되어 있었지만 DNS 레코드 오류 하나로 15시간 넘게 서비스가 중단됐다.

가용성 등급별로 어디까지 이중화해야 하는지를 정리했다.

| 구성 요소 | 99.9% (Three Nine) | 99.99% (Four Nine) | 99.999% (Five Nine) |
| --- | --- | --- | --- |
| **서버** | Active-Standby (N+1) | Active-Active (N+1 이상) | Active-Active (2N) |
| **네트워크** | 단일 경로 + 백업 회선 | 이중 경로 (듀얼 스위치) | 이중 경로 + 멀티 ISP |
| **로드 밸런서** | 단일 + 수동 전환 | HA 쌍(Active-Standby) | Active-Active HA 쌍 |
| **데이터베이스** | Primary + 수동 복제 | 동기 복제 + 자동 페일오버 | 멀티 마스터 + 지역 분산 |
| **스토리지** | RAID + 정기 백업 | 이중 컨트롤러 + 이중 경로 | 지역 간 미러링 (2N) |
| **DNS** | 단일 DNS 서비스 | 멀티 DNS (2개 이상 프로바이더) | Anycast DNS + 멀티 프로바이더 |
| **데이터센터** | 단일 센터 (Tier II 이상) | 단일 센터 (Tier III 이상) | 이중 센터 (Tier IV) + DR |
| **모니터링** | 기본 모니터링 | 실시간 모니터링 + 자동 알림 | AIOps + 예측적 장애 감지 |
| **연간 투자 규모** | 기본 인프라 비용의 1.3~1.5배 | 기본의 2~3배 | 기본의 5~10배 이상 |
- 참고자료 : https://www.boannews.com/news/articleView.html?idxno=139937
- 참고자료 : https://www.speedykorea.com/blog/server-redundancy-availability-sla-difference

가용성을 위해 구성 요소들을 이중화하는 것은 인프라 설계 시간과 인프라 비용이 많이 든다. 시간과 예산이 절대적으로 부족한 우리의 입장에서 어느정도의 가용성이 필요할 지를 측정하기 위해, 사용자 관점과 우리의 스타트업 관점에서 각 질문을 통해 우리 서비스의 중요도를 체크했다. (행정안전부의 정보시스템 안정성 체크 질문 참고)

사용자의 관점

- 서비스 중단 시에 사용자의 생명, 안전, 재산에 즉각적이고 직접적인 피해를 주는가?
    - 전혀 아니다
- 사용자의 생명, 안전, 재산 등에 간접적, 잠재적 피해 발생이 우려되는가?
    - 전혀 아니다
- 사용자가 생활에 필수적인 서비스를 이용하지 못해, 사회적, 경제적 활동에 큰 불편을 초래하는가?
    - 전혀 아니다. 사용자가 불편함을 느낄 수는 있지만, 생활에 필수적인 서비스가 아닌 부가적인 서비스이기 때문에 사회적, 경제적 활동에 큰 불편을 초래하지 않는다.
- 대체할 수 있는 서비스가 존재하는가?
    - 어느정도 그렇다. 불편함을 감수하고 SNS에 음악과 장소, 코멘트를 직접 태그하고 작성하여 업로드할 수 있다.

스타트업 관점

- 재난, 재해 발생 시에도 중단없이 운영되어야 할 서비스인가?
    - 아니다. 긴급 구조 및 보건 의료, 중요 행정, 금융 등의 서비스처럼 재난, 재해 발생 시에도 중단없이 운영되어야 하는 서비스가 아니기 때문이다.
- 국가 안보와 기반시설 운영에 치명적 영향을 줄 수 있는가?
    - 전혀 아니다.
- 장애 발생 시, 브랜드 신뢰도에 치명적인가?
    - 그렇다. 기업에 대한 신뢰도 형성에 있어, 예기치 않은 문제에도 제품과 서비스의 일관된 공급이 ‘매우 중요하다’ 라고 답한 소비자가 57%인 설문 결과가 있다. 특히, 대부분의 사용자가 신규 사용자인 스타트업의 입장에서 브랜드 신뢰도가 쌓이기 전에 장애가 발생하여 서비스 공급이 중단되는 것은 치명적이라고 생각한다.
- 장애 발생 시, 경제적으로 큰 손실이나 법적 제재가 우려되는가?
    - 아니다. 일상 기록 서비스이기 때문에 결제 시스템, 인증 서버, 핵심 인프라처럼 1분의 중단도 큰 손실로 이어지는 서비스가 아니다.

결론 : 브랜드의 신뢰도를 위해 일정 수준 이상의 가용성 보장은 필요하다. 하지만 일상 기록이라는 서비스의 특성상, 미션 크리티컬한 서비스들과 같이 높은 등급의 가용성이 필요하지 않다. 따라서 99.9% 가용성을 목표로 설계를 진행할 예정이다.  

참고자료 : https://www.pwc.com/kr/ko/insights/industry-focus/voice-of-the-consumer-survey.html

[행정기관 및 공공기관 정보시스템 안정성 고시(행정안전부 고시 제2026-23호).pdf](attachment:4019c764-842d-4839-b5f1-c69e71711486:%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%86%E1%85%B5%E1%86%BE_%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%A9%E1%86%BC%E1%84%80%E1%85%B5%E1%84%80%E1%85%AA%E1%86%AB_%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%87%E1%85%A9%E1%84%89%E1%85%B5%E1%84%89%E1%85%B3%E1%84%90%E1%85%A6%E1%86%B7_%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%89%E1%85%A5%E1%86%BC_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5(%E1%84%92%E1%85%A2%E1%86%BC%E1%84%8C%E1%85%A5%E1%86%BC%E1%84%8B%E1%85%A1%E1%86%AB%E1%84%8C%E1%85%A5%E1%86%AB%E1%84%87%E1%85%AE_%E1%84%80%E1%85%A9%E1%84%89%E1%85%B5_%E1%84%8C%E1%85%A62026-23%E1%84%92%E1%85%A9).pdf).pdf)

## 6. 예상 인프라 비용

- GCP를 사용하고, 인스턴스는 e2-medium, CloudSQL을 사용한다면 예상 한달 비용은
    - **e2-medium: 32.68$**
    - **db-g1-small : 42.03$**
- **총 : 74.71$**

### 처음부터 높은 스펙을 사용하면 안되는 이유

- 처음부터 높은 스펙으로 시작하면 코드가 비효율적이거나 인프라 설계가 안좋은데도 서버 성능으로 커버가 되기도하고, 비용도 스펙이 올라간 만큼 추가된다. 우리 서비스의 목표인 작은 비용으로 서비스를 빠르게 출시한다는 뜻에 위배되기 때문에 최저스펙으로 잡아두고 스케일업을 한다던지 스케일 아웃을 한다던지 고민을 하는게 합리적이다.
- 하지만 최저 스펙으로 시작하면 애플리케이션이 실제 서비스가 구동될때 CPU와 메모리를 얼마나 먹는지, 트래픽이 들어왔을때 어디서부터 문제가 생겼는지를 파악할 수 있다. 이렇게 문제를 미리 파악하게 된다면 운영환경에서 인스턴스를 구성을 시작할때 정확한 스펙을 산정할 수 있습니다.
- 참고자료 : https://rafftechnologies.com/learn/guides/choosing-right-vm-size
- 참고 자료 : https://www.youtube.com/watch?v=QZ8PmZjF9vw

## [Docker 컨테이너 구성 설계] (목차)

- 인프라 구성 요소
- Docker 컨테이너 구성 설계
- Docker Compose 기반 배포 구조 설계
- 현재 구조의 한계 정의

현재 가장 중요한 가치는 속도로, 빠른 설계와 배포가 필요하다. 그렇기 때문에 모든 부분에서 세세한 항목을 빠지는 것은 불필요하다고 판단했다. 따라서 컨테이너 엔진은 인프라 팀원이 사용해본 Docker를 사용하고, GCP에서 최소한으로 필요한 인프라 구성요소들을 선택하여 아키텍처를 설계했다. 

## 1.  인프라 구성 요소

### 1.1. Compute Engine

전제 조건

- 최저 비용으로 CPU/메모리 요구 사항을 충족하면서 필요한 가용성(99.9%)를 만족하는 최소한의 것
    - 가장 중요한 가치는 속도이기 때문에 사용자가 서비스를 사용할 때, 응답 속도(로딩, API 반응 시간)가 느려서는 안된다.
    - 자본금이 100만원이기 때문에 요구사항을 만족하는 최소한의 비용을 만족해야 한다.
    - 브랜드 신뢰도를 위해서 목표 가용성(99.9%)을 만족해야 한다.
    - 빠른 설계와 배포를 위해 초기 단계에서 너무 많은 서비스를 고려하지 않는다.
    

서버리스를 고려할 것인가?

- 서버 리스의 장점
    - **압도적인 비용 효율성 (Pay-per-use)**
    - 이것이 서버리스를 채택하는 가장 큰 이유이다. 전통적인 서버(Kubernetes Pod 포함)는 트래픽이 없어도 24시간 실행되며 고정 비용을 발생시킨다. 하지만 서버리스는 호출이 있을 때만 실행되고, 정확히 실행된 시간(보통 100ms 단위)만큼만 비용을 지불한다.
- 서버리스의 단점
    - 콜드 스타트(Cold Start): 인스턴스가 0인 상태에서 첫 요청이 들어오면 컨테이너를 프로비저닝하고 부팅하는 지연이 발생한다. 최소 인스턴스를 1 이상으로 설정해 콜드 스타트를 없앨 수는 있지만, 그 순간부터 유휴 시간에도 비용이 발생해 서버리스의 핵심 장점인 Pay-per-use 효과가 사라진다.
    - 뮤로의 핵심 가치(속도)와 충돌: 가정 6에서 "서비스에서 가장 중요하게 생각하는 가치는 속도"라고 이미 정의했다. 사용자가 순간을 느끼고 앱을 켜는 짧은 시간 안에 자물쇠를 만들어야 하는데, 콜드 스타트로 첫 응답이 늦어지면 뮤로의 컨셉 자체와 모순된다.
- 참고자료 : https://wikidocs.net/299448
- 참고자료 : https://blog.frec.kr/cloud/serverless_and_cold_start/
- 참고자료 : https://docs.cloud.google.com/run/docs/configuring?hl=ko

최종 선택: e2-medium, VM 2대

- e2-medium(2vCPU, 4GB)인 이유
    - v1의 서버 작업은 인증, 자물쇠 생성/조회, 외부 API 호출(날씨·음악), DB 조회 결과 반환처럼 고성능 연산이 아니라 API·DB 요청 처리 위주이다. 이런 작업은 상시 고사양보다 버스터블 인스턴스가 적합하다고 판단했다.
    - 예상 Peak Traffic이 RPS 3.4 / TPS 0.32 수준으로 매우 낮다. 이 정도 요청량은 2vCPU, 4GB로도 여유 있게 처리 가능하다고 판단했다.
    - 하나의 VM 안에서 Frontend, Backend, AI Server와 같은 여러 컨테이너를 동시에 띄워야 하므로, 최소 사양(e2-small 등)보다는 한 단계 위인 e2-medium 정도의 메모리 여유가 필요하다고 봤다.
        - 각 컨테이너를 여러 VM 안에 띄우는 것은 빠른 설계와 배포를 목표로 하는 팀의 설정과 맞지 않다고 판단했다.
    - e2-medium의 CPU 버스팅(120초)이 우리 서비스 핵심 기능 사용 시간(80초, TS 기준)보다 길어, 순간적으로 여러 컨테이너가 동시에 부하를 받아도 무료 버스팅 구간 안에서 대응 가능하다.
    - 참고자료 : https://docs.cloud.google.com/compute/docs/general-purpose-machines?hl=ko
    - 참고자료 : https://docs.cloud.google.com/compute/docs/machine-resource?hl=ko
    - 참고자료 : https://seill.tistory.com/1432
    - 참고자료 : https://myinfo60569.tistory.com/12
- 1대가 아니라 2대인 이유
    - 5번 장애 허용 수준에서 99.9% 가용성을 목표로 정했고, VM을 1대만 운영하면 그 VM 장애가 곧 전체 서비스 장애로 이어져, 우리가 스스로 세운 목표 가용성과 맞지 않는다.
    - 따라서 e2-medium을 평상시 트래픽을 받는 Active 1대 + 장애 시 전환할 Standby 1대, 총 2대 구성으로 운영한다.
    - 비용은 e2-medium 1대 기준 32.68였던 것이 2대구성으로 약 65.36/월로 늘어나지만, GCP 지원금 300$ 내에서는 충분히 감당 가능한 수준이라고 판단했다.
    

### 1.2. Cloud SQL

- 3번 서버 구성요소에서 이미 다룬 것처럼, DB를 VM 안에 직접 넣거나 별도 VM으로 운영하는 방식은 트래픽이 늘어 서버를 여러 대로 늘려야 할 때 DB가 특정 VM에 종속되어 단일 장애점이 된다는 문제가 있었다.
- 그래서 일단은 안정적인 배포를 우선하기 위해 관리형 서비스인 Cloud SQL(db-g1-small)을 사용하고, 추후 트래픽과 비용 구조를 보고 VM 내부 DB로의 마이그레이션 여부를 다시 판단하기로 했다.
- Compute Engine과 마찬가지로 6번 항목에서 이미 비용을 계산해두었다(월 42.03$).

### 1.3. Cloud Storage

- 자물쇠 생성 시 사용자가 첨부하는 사진을 저장할 오브젝트 스토리지가 필요하다.
- VM 로컬 디스크에 사진을 직접 저장하는 방식은 VM이 교체되거나 장애가 나면 사진 데이터가 함께 유실될 위험이 있고, 디스크 용량이 늘어날수록 VM 스펙 자체를 올려야 한다.
- Cloud Storage는 저장한 용량만큼만 과금되는 완전관리형 오브젝트 스토리지라, V1처럼 사진 업로드량을 정확히 예측하기 어려운 초기 단계에 적합하다고 판단했다.
- 참고자료 : https://cloud.google.com/storage/pricing?hl=ko

### 1.4. Artifact Registry

여러 서비스를 비교하고 선정했다. 

- Github Packages
    - 장점
        - 별도 인증 설정 없이 토큰으로 push/pull
        - 저장소 코드와 이미지를 같은 인터페이스에서 관리
        - 개인/오픈소스 프로젝트는 퍼블릭 이미지 무료
        - Docker 이미지 외 npm, Maven, NuGet, RubyGems 패키지도 지원
        - 뛰어난 개발자 경험과 공식 문서
    - 단점
        - 스토리지 및 데이터 전송 비용 발생 (GitHub 계정 포함 용량 초과 시)
        - 고급 보안 스캔은 GitHub Advanced Security 구독 필요
        - AWS/GCP/Azure 클라우드 네이티브 통합은 ECR/GCR보다 미약

- Docker Hub
    - 장점
        - 업계 최대 퍼블릭 이미지 카탈로그 (공식 이미지들의 본거지)
        - 강력한 이미지 탐색/검색 기능
        - 2026년 기준 AI 모델, MCP 서버, 하드닝 이미지 큐레이션 카탈로그 추가
        - Docker Scout를 통한 취약점 스캔 통합
    - 단점
        - 무료 플랜은 퍼블릭 이미지 1개 제한있음
        - 엔터프라이즈에는 비용이 상당히 높아질 수 있음
        - 특정 클라우드와의 네이티브 통합 없음
        
- AWS ECR
    - 장점
        - IAM을 통한 세밀한 접근 제어 (AWS 리소스와 동일한 권한 모델)
        - 같은 리전 내 EC2/ECS 데이터 전송 무료
        - ECR Public Gallery로 퍼블릭 이미지 무료 배포 가능
        - Amazon Inspector 통한 자동 취약점 스캔
        - 크로스 리전 복제 지원
    - 단점
        - AWS 외부에서의 사용은 데이터 전송 비용 발생
        - GitHub Actions 등 외부 CI/CD에서 인증 설정이 복잡
        - AWS 생태계에 강한 종속

- Artifact Registry
    - 장점
        - GCP IAM 기반 세분화된 권한 제어 가능
        - 동일한 Image로 VM을 재생성할 수 있다.
    - 단점
        - 저장 비용이 발생한다.
        - Image를 Push하는 사용자나 빌드 계정에는 Writer 권한이 필요하다.
    
- 최종 선택 : Artifact Registry
    - 1GB 이미지를 저장한다고 해도  저장 비용은 월 1달러 정도라 크게 문제가 없다. 많이 이미지를 빌드하게 된다고 해도 자동 정리 정책을 설정해서 정리할 수 있다.
    - 다른 Registry를 사용하려면 토큰을 VM에 등록하고 관리해야하는 부담이 생김
    - GCP 대시보드에서 통합 관리가 가능함

- 참고자료 : https://docs.cloud.google.com/artifact-registry/docs/repositories/cleanup-policy?hl=ko
- 참고자료 : https://cloud.google.com/artifact-registry/pricing?hl=ko
- 참고자료 : https://docs.cloud.google.com/artifact-registry/docs/repositories?hl=ko
- 참고자료 : https://smoh.tistory.com/290
- 참고자료 : https://knightk.tistory.com/556
- 참고자료 : https://www.youtube.com/watch?v=712Y0KpeHok

### 1.5. **Secret Manager**

- GCP secret manager를 사용
- DB 접속 정보, 외부 API 키(날씨, 음악 검색 등) 같은 민감 정보를 컨테이너 이미지나 코드에 직접 넣지 않고 Secret Manager에 저장한다.
- 우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 최소 수준의 Secret 관리가 필요하다.
- 이미 GCP를 사용하고 있어 Compute Engine 서비스 계정과 IAM 을 그대로 사용할 수 있고, 별도의 Vault나 AWS SSM을 도입할 때 얻는 이익보다 관리 대상과 인증 과정이 늘어나는 부담이 크므로 GCP Secret Manager를 사용하려고 한다.
- 무료 사용량 한도 안에서(보안 비밀 버전 6개, 월 액세스 작업 10,000건까지 무료) 우리 규모의 시크릿 개수는 충분히 감당할 수 있다고 판단했다. 다만 버전이 계속 쌓이면 버전당 월 0.06$가 과금되므로, 오래된 버전은 주기적으로 삭제할 필요가 있다고 생각한다.
- 참고자료 : https://cloud.google.com/secret-manager/pricing?hl=ko
- 참고자료 : https://soondububu.tistory.com/58
- 참고자료 : https://cloud.google.com/security/products/secret-manager?hl=ko#features
- 참고자료 : https://rang-dev.tistory.com/26
- 참고자료 : https://docs.cloud.google.com/secret-manager/docs/authentication

## 2.  **Docker 컨테이너 구성 설계**

인프라 구성요소를 바탕으로 우리 서비스에서 어떤 구성요소를 컨테이너화할지 결정했다. 

- Frontend
    - 컨테이너화
    - 하루 1~3회로 잦은 배포가 예정되어 있어, 빌드→이미지 push→배포 과정을 매번 동일하게 반복할 수 있는 컨테이너가 필요하다.
- Backend
    - 컨테이너화
    - 하루 1~3회로 잦은 배포가 예정되어 있어, 빌드→이미지 push→배포 과정을 매번 동일하게 반복할 수 있는 컨테이너가 필요하다.
- AI Server
    - 컨테이너화
    - 장애가 나도 핵심 API(Backend)까지 함께 죽지 않도록 분리한다.
    - 참고자료 : https://wikidocs.net/298460
- Nginx
    - 컨테이너화
    - VM 하나 안에 여러 컨테이너를 함께 띄우는 구조이므로, 외부에서 들어온 요청을 경로별로 나눠주는 리버스 프록시 역할이 필요하다
- 개발자들은 다양한 프로그래밍 언어와 프레임워크, 라이브러리의 버전, 운영체제의 설정까지 수많은 요소를 고려해야하는데 이러한 복잡성은 개발과 운영 간의 불일치를 초래하게 되고 배포 환경에서 예기치 못한 오류나 시스템의 불안정성을 유발하기도 한다.
- 코드가 올바르게 동작하기 위해선 특정 버전의 프로그래밍 언어 런타임(JDK, Python등), 외부 라이브러리등 수많은 종속성이 필요하다.
- 그렇기에 라이브러리, 설정 파일 등 하나의 패키지로 묶어 어디서나 동일하게 동작하게끔 만들어주어야한다.

- 참고자료 : https://www.cncf.co.kr/ebook/kubernetes/part-1-introduction-to-cloud-native-and-containers/chapter-2-understanding-and-utilizing-container-technology/2-1-background-of-container-technology/2-1-3-necessity-and-benefits-of-containerization/
- 참고자료 : https://www.openmaru.io/%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EC%88%A0-%EC%86%8C%EA%B0%9C/

## 3.  **Docker Compose 기반 배포 구조 설계**

#### **VPC Firewall**

- MVP 개발 목적은 빠르게 배포하여 시장에 들어가 사용자 피드백과 패턴을 분석하는데 의의를 둔다.
- 그렇기에 1차부터 보안적인 부분이나 관리적인 부담을 덜기 위해서 VPC 보안 그룹을 필요한 프로토콜과 포트만 허용하도록 한다. 사용자 트래픽은 GCP ALB의 443 포트로만 받고, Frontend의 3000 포트와 Backend의 8080 포트는 GCLB 프록시와 헬스 체크 범위만 접근을 허용한다.
- SSH는 인터넷 전체에 공개하면 악의적인 트래픽이 서버에 장애를 유발 시킬 수 있다. 그렇기에 SSH 접속은 모든 트래픽을 열어두지 않고 허용 IP를 따로 결정하여 해당 IP로만 SSH 접속을 허용하게 한다.
- 마찬가지로 Cloud SQL 포트도 외부로 공개할 이유가 없다.
- 외부 AI·음악 API 및 GCP API 호출이 필요하므로 V1 아웃바운드는 TCP 443을 허용한다.
- 참고자료 : https://www.dvn.ci/blog/%EC%B5%9C%EC%86%8C-%EA%B8%B0%EB%8A%A5-%EC%A0%9C%ED%92%88mvp-%EB%9C%BB%EB%B6%80%ED%84%B0-%EB%AA%A9%EC%A0%81-%EA%B0%9C%EB%B0%9C-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-35499
- 참고자료 : https://docs.cloud.google.com/firewall/docs/firewalls?hl=ko
- 참고자료 : https://newbiecs.tistory.com/414
- 참고자료 : https://velog.io/@jaemin03/HTTP%EB%8A%94-%EC%99%9C-%EC%9C%84%ED%97%98%ED%95%A0%EA%B9%8C-HTTPS%EA%B0%80-%ED%95%84%EC%9A%94%ED%95%9C-%EC%9D%B4%EC%9C%A0

#### **Compute Engine 구성**

- e2-medium VM 1대 위에 Docker Compose로 Frontend, Backend, AI Server, Nginx 컨테이너를 함께 올린다.
- 1.1. Compute Engine 에서 말했듯, 예상 Peak Traffic(RPS 3.4 / TPS 0.32) 수준에서는 VM 1대로 충분히 감당 가능하다고 판단했다.

#### **Docker Network**

- 사용자 정의 브리지 네트워크를 만들어 모든 컨테이너를 여기에 소속시킨다.
- 같은 네트워크 안에서는 서비스명으로 서로를 찾을 수 있어 별도 IP 관리가 필요 없다.
- 참고자료 : [https://somaz.tistory.com/356https://namu.wiki/w/시맨틱](https://somaz.tistory.com/356https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1) 버전

#### **Container 간 통신**

- Nginx → Frontend / Backend / AI Server : 내부 HTTP 통신, 외부에는 Nginx만 노출한다.
- Backend와 AI Server : 자물쇠 생성 시 사진 기반 음악 추천 등을 요청하는 내부 REST 호출.
- Backend → Cloud SQL, Cloud Storage : Docker 네트워크 바깥의 서비스이므로, VPC 방화벽 규칙으로 통신을 허용하여 통신한다.
- 참고자료 : https://yoon4360.tistory.com/50

#### **외부 진입 경로**

- 사용자 → VM 외부 (Nginx 컨테이너) → 경로별 라우팅 (Front, Back, AI)
- Cloud Load Balancing은 포함하지 않았다. VM 1대만 운영하는 v1 단계에서는 로드밸런서 없이 VM 외부 IP를 노출하고 Nginx가 라우팅·SSL(Let's Encrypt)까지 처리하는 것이 목표(작은 비용)에 맞다고 판단했다. VM 을 여러대로 늘려 Front, Back, AI를 분리하고 서버를 이중화하는 것은 비용적으로 현재 상황에 맞지 않다고 판단했다. VM을 여러 대로 늘려야 하는 시점에 Cloud Load Balancing 도입을 다시 검토한다.

#### **Volume**

- 개발팀도 애플리케이션 문제로 올라가지 않은 컨테이너가 있다면 로그를 확인하고 문제를 해결해야한다. ([IAM 및 Cloud Logging](https://app.notion.com/p/IAM-Cloud-Logging-3d0d286a92bc80b5ad1bcee49d5cfa29?pvs=21) )
- 개발 환경에서는 컨테이너당 최대 100MB만 수집하여 디버깅용 로그로만 유지할 수 있도록 하고
- 운영환경은 컨테이너 로그들을 Cloud Logging으로 옮겨 수집하도록 한다.
- volume을 설정하면 개발팀이 VM 직접 접근하게 권한을 주고 직접 확인까지하는데 그러다가 개발팀이 이해되지 않는 실수를 한다면 인프라 전체가 문제가 생길 수 있음
- 참고자료 : https://rainbound.tistory.com/1374
- 참고자료 : https://www.speedykorea.com/blog/cloud-log-management-analysis-guide
- 참고자료 : https://cloud.google.com/products/observability/pricing?hl=ko

#### **Environment Variable**

- 서비스별 env 파일을 나눠 docker-compose.yml 의 env_file 로 주입한다.
- 이미지 자체에는 값을 하드코딩하지 않고 배포 시점에 외부에서 주입하는 것을 원칙으로 한다.

#### **Secret 관리**

- GCP secret manager를 사용하기로 했다.
- 우리 서비스는 DB 비밀번호와 외부 API Key가 유출될 경우 사용자 데이터 손상 우려와 외부 API 비용을 악용하여 피해가 발생할 수 있으므로 최소 수준의 Secret 관리가 필요하다.
- 이미 GCP를 사용하고 있어 Compute Engine 서비스 계정과 IAM 을 그대로 사용할 수 있고, 별도의 Vault나 AWS SSM을 도입할 때 얻는 이익보다 관리 대상과 인증 과정이 늘어나는 부담이 크므로 GCP Secret Manager를 사용하려고 한다.
- 참고자료 : https://soondububu.tistory.com/58
- 참고자료 : https://cloud.google.com/security/products/secret-manager?hl=ko#features
- 참고자료 : https://rang-dev.tistory.com/26
- 참고자료 : https://docs.cloud.google.com/secret-manager/docs/authentication

#### **Container Restart 정책**

- no : restart 하지 않음 (default)
- on-failure[:max-retries] : 에러로 종료됐을 경우, 원하는 만큼 재시작
- always: 컨테이너가 멈추면 항상 재시작하는 옵션이다. 수동으로 멈췄으면 도커 데몬이 재시작했을 경우에만 재시작된다.
- unless-stopped: always와 동일하지만, 도커 데몬을 재시작하더라도 재시작되지 않는다.

결론

- Frontend, Backend, AI Server, Nginx : restart : unless-stopped
    - 비정상 종료와 VM 재부팅 시에는 컨테이너를 자동으로 복구하지만, 장애 대응을 위해 인프라팀이 명시적으로 중지한 컨테이너는 VM 재부팅 이후에도 정지 상태를 유지하기 위해서 Frontend와 Backend 컨테이너에 unless-stopped를 적용한다.
- 참고자료 : https://velog.io/@alstn5038/Docker-restart-policy
- 참고자료 : https://insfa.kr/docker-compose%EC%9D%98-restartalways-%EC%A0%95%EC%B1%85%EC%9D%B4-%EC%9C%84%ED%97%98%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8A%94-%EC%83%81%ED%99%A9/
- 참고자료 : https://www.youtube.com/watch?v=Z0jEYvjoW6U

#### **Image Registry**

- 인프라 구성요소에서 설정한대로 Artifact Registry를 사용한다.

#### **Image Tag 정책**

- Semantic Versioning 방식으로 결정
- 어떤 버전이 최신인지, 어떤 버전으로 업그레이드 해야하는지 의미적 정보를 버전명만보고 유추가 가능함.
- v1 기준 Tag 정책은 가장 쉽고 개발자 시장에서 가장 널리 쓰이는 버전 체계로 도입하여 쉽게 설정하려고 했다.
- 참고자료 : https://somaz.tistory.com/356
- 참고자료 : https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1%20%EB%B2%84%EC%A0%84

#### IAM 및 Cloud Logging

- Root 권한으로 팀원들이 공유하게 되면 아래와 같은 문제들이 생긴다
    - Access Key Github 노출 = 계정 탈취
    - 무제한 적인 액세스를 제공하기 때문에 인간의 실수로 나오는 문제가 인프라 전체를 위협
        - VM 삭제, 종료등
    - 위와 같은 문제 들로 인해 Root 계정으로 모든 팀원들이 사용하면 안된다
- 따라서 개발팀과 운영팀의 권한을 다르게 가져야한다. 예를 들면
    - 우리 서비스에서 자원 사용량은 정상인데 DB에 데이터 내용이 제대로 저장되지 않는 것과 같은 서버에 문제가 아닌 코드레벨에 문제가 생길 수 있음
    - 현재 인프라팀은 배포가 완료되었을때 문제가 생기면 개발팀에서 어떤 코드를 짰는지 인프라팀에서는 알기 어렵기 때문에 개발팀에서 해결해주어야 하는 문제들이 존재함
    - 응답 시간 및 리소스 활용률과 같은 성능 지표를 개발팀에서 확인 한다던지
    - 단일 요청이 애플리케이션에서 다양한 서비스와 구성요소를 거치는 과정을 확인해야한다던지 등
- 그렇기에 개발팀에게 Cloud Logging에 접근할 수 있는 권한을 부여하여 개발팀이 배포가 완료된 후 개발 코드단에서 문제가 있는지 확인하고 확인되면 인프라팀에게 롤백을 요청한다던지와 같은 일을 해야함(책임 분리)
- 그렇기에 Cloud Logging을 사용할 수 있는 최소권한의 IAM을 개발팀에게 부여하기로 결정함

- 참고자료 : https://cloud.google.com/products/observability/pricing?hl=ko
- 참고자료 : https://blog.naver.com/classmethodkr/224095701043
- 참고자료 : https://cloud.google.com/discover/what-is-application-monitoring?hl=ko
- 참고자료 : https://whoamixzerone.tistory.com/79
- 참고자료 : https://aws.amazon.com/ko/what-is/unit-testing/
- 참고자료 : https://www.youtube.com/watch?v=pDg7qxQMNFo&t=94s

## 4.  현재 구조의 한계

- VM 1대에 여러 컨테이너 존재로 인한 단일 장애점
    - 현재 수준에서는 e2-medium 한 대로 충분하지만, 이 VM에 장애가 나면 Frontend, Backend, AI Server가 한꺼번에 멈춘다. 트래픽이 늘어 여러 대로 나눠야 하는 시점이 오면, Docker Compose만으로는 여러 VM에 흩어진 컨테이너의 배치·장애 복구를 자동화하기 어려워 보인다. 이 시점에 GKE(Google Kubernetes Engine)나 Cloud Run 같은 오케스트레이션 서비스로의 전환이 필요해 보인다.
- 로드 밸런서의 부재
    - 지금은 비용 때문에 Cloud Load Balancing 없이 VM 외부 IP를 직접 노출하고 있는데, VM을 2대 이상으로 늘리는 순간 트래픽을 여러 VM에 분산할 방법이 필요하다. 확장이 필요해지는 시점에 Cloud Load Balancing 도입이 필요하다.
- Secret 변경 시 수동 재배포 필요
    - Secret Manager에서 배포 시점에만 값을 조회해 주입하는 방식이라, 이미 떠 있는 컨테이너는 시크릿이 바뀌어도 자동으로 반영되지 않는다. 시크릿을 교체하려면 컨테이너를 재시작하는 별도 배포가 필요하다.
- 무중단 배포 불가
    - Docker Compose는 롤링 업데이트나 blue-green 배포를 기본 지원하지 않아, 컨테이너를 재시작하는 짧은 순간 요청이 실패할 수 있다. 특히 Frontend는 하루 1~3회로 배포가 잦아, 배포 시점에 접속한 사용자가 순간적인 오류를 겪을 가능성이 있다. 하지만 Nginx 와 연동하여 블루-그린(Blue-Green) 전략으로 무중단 배포를 구현할 수 있다.
- 참고자료 : https://medium.com/google-cloud/cloud-run-hot-reload-your-secret-manager-secrets-ff2c502df666
- 참고자료 : https://jay-ji.tistory.com/99
- 참고자료 : https://dongker.tistory.com/entry/DevOps-Nginx-Docker-Compose%EB%A1%9C-%EA%B5%AC%ED%98%84%ED%95%9C-Blue-Green-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5