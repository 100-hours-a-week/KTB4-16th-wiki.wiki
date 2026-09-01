# 모델 API 설계

## 왜 우리 서비스에 이 설계가 필요한가

뮤로의 AI 기능은 6개입니다. 상황 맞춤 플레이리스트 추천, 월별 RECAP 리포트, 사진 기반 음악 추천, 임베딩 인덱싱, 기억 검색 챗봇, 취향 투표 매칭·모더레이션. 이 기능들은 내부적으로 CLIP·LLM·임베딩 API 같은 외부 모델을 조합해서 쓰고, 취향 투표 채팅의 유해 발화 판정만 우리가 파인튜닝한 분류 모델을 직접 서빙합니다.

이 문서는 **AI팀이 FastAPI로 구현할 AI 서버의 API 명세**입니다. CLIP이나 LLM 같은 외부 모델의 API 스펙을 옮겨 적는 문서가 아니라, 그것들을 감싸서 우리가 새로 만드는 서버의 계약을 정의하는 문서입니다.

이렇게 경계를 나누는 이유는 세 가지입니다.

1. **백엔드가 AI 내부를 몰라도 되게** — 백엔드는 "이 주소로 이 데이터를 보내면 이런 결과가 온다"만 알면 됩니다. 그 안이 CLIP 호출인지 LLM 호출인지, 모델이 바뀌었는지는 AI팀 사정입니다. 반대로 AI 서버도 사용자 인증이나 DB 저장을 신경 쓰지 않습니다.
2. **외부 API 키를 한곳에 모으기 위해** — CLIP·LLM·Spotify 키가 여러 서비스 코드에 흩어지면 관리가 안 됩니다. AI 서버가 전부 감쌉니다.
3. **AI 장애가 서비스 전체를 멈추지 않게** — AI 기능은 대부분 보조 기능이라, 실패해도 서비스는 계속 돌아가야 합니다. 그 폴백 규칙을 API 계약에 미리 못 박아둡니다.

### 구현 순서

```
V1 (4주)  기능4 → 기능3 → 기능1 → 기능2
V2 (4주)  기능5 → 기능6
V3        버그 수정·안정화
```
기능4(임베딩 인덱싱)가 기능5의 입력 데이터를 만들기 때문에 가장 먼저 갑니다. 아래 명세는 이해하기 쉽도록 기능 번호 순으로 적었습니다.

---

## 0. 백엔드 API 문서와의 정합성

백엔드 API 문서(`백엔드_API_문서.txt`) 초안이 나오면서 두 문서의 규약을 통일했습니다. **AI 쪽을 백엔드 규약에 맞추는 방향**으로 정리했습니다 — 클라이언트가 최종적으로 보는 건 백엔드 응답이라, 백엔드가 AI 응답을 변환하는 비용을 줄이는 편이 낫기 때문입니다.

| 항목 | 확정 |
|---|---|
| 필드 네이밍 | camelCase (`imageUrl`, `isToxic`) — 백엔드 스키마와 동일 |
| 에러 응답 | `{ "code", "message", "field" }` — 백엔드 공통 규약과 동일 |
| 내부 인증 | 내부망 + 서버 간 공유 시크릿 (`X-Internal-Token`) |
| 공통 타입 | 백엔드의 `track` / `place` / `weather` / `mood` 스키마를 그대로 사용 |
| 리포트 | AI는 배치 생성만. 조회는 백엔드가 DB에서 직접 (AI 조회 엔드포인트 없음) |
| AI→BE 콜백 | `/internal/ai/report-ready` |

특히 두 가지가 바뀌었습니다.

**리포트**: 처음엔 백엔드가 리포트를 볼 때마다 AI 서버를 호출하는 구조로 그렸는데, 백엔드 문서를 보니 리포트는 월 1회 배치로 미리 만들어 DB에 넣어두고 조회는 DB에서만 합니다(FR-026). 조회 경로에서 AI 서버를 빼는 게 맞아서 배치 생성용만 남겼습니다.

**위치·날씨**: 기능1에서 역지오코딩과 날씨 조회를 AI 서버가 직접 하려고 했는데, 백엔드에 이미 `GET /places/reverse-geocode`와 `GET /weather/current`가 있습니다. 같은 외부 API를 양쪽에서 중복 호출할 이유가 없어서, 백엔드가 이미 확보한 값을 넘겨받는 방식으로 바꿨습니다.

### 아직 확정되지 않은 값

이 문서의 호스트명·경로·ID는 **전부 제안값**입니다. 실제 값은 아래 시점에 확정됩니다.

| 값 | 예시 | 확정 시점 |
|---|---|---|
| AI 서버 호스트 | `https://ai.muro.internal` | 클라우드팀 인프라 구성 시 |
| 이미지 CDN | `https://cdn.muro.app` | S3/CloudFront 설정 시 |
| 엔드포인트 경로 | `/api/ai/photo-recommend` | 백엔드팀과 협의 후 |
| 필드명 | `imageUrl`, `isToxic` | 백엔드 스키마 확정 시 함께 |

문서 안의 `u_1044`, `lk_1029` 같은 ID와 `moderation-v1.2` 같은 버전 문자열은 이해를 돕기 위한 예시입니다.
확정되지 않은 건 주소와 이름뿐이고, **입출력 스키마·에러 정책·동기/비동기 구분 같은 설계 판단은 호스트가 무엇이 되든 그대로 유효합니다.**

### 공통 타입 (백엔드 문서 5.1절과 동일)

```json
"track":   { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:xxxx", "albumArtUrl": "https://..." }
"place":   { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 }
"weather": { "condition": "흐림", "temperature": 21 }
"mood":    "EXCITED" | "CALM" | "LONGING" | "RELAXED"
```

---

## 1. 엔드포인트 목록과 기능 설명

### BE → AI (백엔드가 AI 서버를 호출)

| 기능 | 엔드포인트 | 메서드 | 설명 | 사용하는 AI | 동기/비동기 |
|---|---|---|---|---|---|
| 기능1 | `/api/ai/context-recommend` | POST | 위치·날씨·시간·히스토리 기반 곡 추천 | LLM API + pgvector(기능4 재사용) + 재랭킹 | 동기 |
| 기능1 | `/api/ai/playlist/save` | POST | 추천 결과를 Spotify/YouTube에 저장 | (모델 없음) | 동기 |
| 기능2 | `/api/ai/reports/batch-generate` | POST | 월간 리포트 일괄 생성 | CLIP API + LLM API | 비동기 |
| 기능3 | `/api/ai/photo-recommend` | POST | 사진 무드 분석 → 곡 추천 | CLIP API + LLM API | 동기 |
| 기능4 | `/api/ai/embeddings/generate` | POST | 자물쇠 임베딩 생성·인덱싱 | CLIP API + 임베딩 API | 비동기 |
| 기능5 | `/api/ai/memory-search` | POST | 자연어 기억 검색 | LLM API + pgvector | 동기 |
| 기능6 | `/api/ai/balance/questions/generate` | POST | 취향 투표 문항 생성 | LLM API | 동기 |
| 기능6 | `/api/ai/balance/predict-preference` | POST | 미투표 신규 유저의 O/X 성향 예측(콜드스타트) | pgvector(기능4 재사용) | 동기 |
| 기능6 | `/api/ai/moderation/check` | POST | 채팅 메시지 유해성 판정 | 파인튜닝 분류 모델 | 동기 |
| 기능6 | `/api/ai/moderation/feedback` | POST | 오탐·미탐 신고 접수 | (재학습 데이터 적재) | 동기 |
| 공통 | `/api/ai/health` | GET | AI 서버 상태 확인 | — | 동기 |

### AI → BE 콜백 (AI 서버가 처리 완료 후 백엔드에 통보)

| 기능 | 엔드포인트 | 시점 |
|---|---|---|
| 기능2 | `POST /internal/ai/report-ready` | 월간 리포트 배치 생성 완료 |

콜백을 받은 백엔드가 알림 레코드를 만들고 토스트를 푸시합니다. **알림 생성 책임은 백엔드에 있고, AI 서버는 "끝났다"는 사실만 전달합니다.**

기능4(임베딩 생성)는 비동기지만 콜백이 없습니다. 임베딩은 기능5만 조회하는 내부 자산이라 생성 완료를 사용자에게 알릴 필요가 없어, 저장하고 끝냅니다.

취향 투표 매칭 완료도 콜백이 없습니다. 대기열 카운트, 4인 그룹 완성 판단, 채팅방 개설, 알림 생성까지 전부 백엔드가 자체적으로 처리하는 대기열 관리 로직이라 AI가 관여하지 않기 때문입니다(자세한 이유는 기능6 절 참고).

**대부분이 동기인 이유**: 뮤로의 AI 기능은 "사진 첨부 직후", "채팅 메시지 전송 직전"처럼 사용자 행동에 곧바로 반응해야 하는 실시간 경로에 있습니다. 비동기로 만들면 클라이언트가 폴링을 해야 해서 오히려 체감 속도가 나빠집니다. 반대로 리포트 배치와 임베딩 인덱싱은 사용자가 기다리는 작업이 아니라서 비동기로 뺐습니다.

---

## 2. 기능별 입출력 명세

---

## 기능1. 상황 맞춤 플레이리스트 추천 + 음악 앱 연동

홈 화면의 "지금 나를 위한 플레이리스트" 카드에 쓰입니다. 위치·날씨·시간대와 사용자의 과거 자물쇠 기록을 종합해 곡을 추천하고, 실제 음악 앱에 저장까지 연결합니다.

### 1-1. POST /api/ai/context-recommend

**Request** — 위치·날씨는 백엔드가 이미 조회한 값을 그대로 넘깁니다. 지역 인기곡 폴백에 필요한 `placeId`는 `place` 필드에 이미 포함되어 있어 별도 필드가 필요 없습니다.
```json
{
  "userId": "u_1044",
  "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 },
  "weather": { "condition": "비", "temperature": 18 },
  "localTime": "2026-08-31T19:40:00+09:00",
  "limit": 5
}
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | string | Y | 개인 히스토리 조회용. 백엔드가 JWT에서 검증한 값 |
| place | place | N | 없으면 위치·지역 신호 없이 날씨·시간대만으로 추천 |
| weather | weather | N | 없으면 날씨 신호 제외 |
| localTime | string | Y | 시간대 구간화(새벽/아침/오후/저녁/심야)에 사용. 오프셋 포함 |
| limit | int | N | 기본 5 |

**Response 200**
```json
{
  "rewrittenQuery": "잔잔한 저녁 인디 발라드",
  "recommendationBasis": "PERSONAL",
  "tracks": [
    { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:yyyy",
      "albumArtUrl": "https://...", "rerankScore": 0.91 }
  ],
  "degraded": false
}
```
| 필드 | 설명 |
|---|---|
| rewrittenQuery | LLM이 컨텍스트와 개인 히스토리를 합쳐 만든 Spotify 검색어. 디버깅·품질 평가용이며 화면에 노출할 필요는 없음 |
| recommendationBasis | `PERSONAL`(개인 히스토리 기반) / `REGIONAL`(지역 인기곡 기반) / `GENERIC`(날씨·시간대만) 중 이번 응답이 어느 근거로 나왔는지 |
| rerankScore | 검색 결과를 그대로 쓰지 않고 사용자 이력 유사도·인기도·무드 매칭을 가중합해 재정렬한 점수 |
| degraded | true면 LLM 장애로 규칙 기반 검색어를 대신 쓴 것 |

**내부 처리 순서 — 콜드스타트 3단 폴백 + 임베딩 재사용**
```
컨텍스트 파싱(시간대 구간화)
  → 현재 상황(날씨+시간대+장소)을 텍스트로 만들어 임베딩
  → 이 사용자의 과거 자물쇠 임베딩(기능4 자산, pgvector)과 유사도 검색
     ├─ 유사한 과거 기록 있음 → recommendationBasis = PERSONAL 로 진행
     └─ 없음 → place.placeId로 지역 인기곡 조회 (기존 /places/{placeId}/top-tracks 집계 재사용)
                ├─ 있음 → recommendationBasis = REGIONAL 로 진행
                └─ 없음(신규 장소) → recommendationBasis = GENERIC, 날씨·시간대만 사용
  → LLM 쿼리 리라이팅 (선택된 신호 + 컨텍스트 → 검색어 한 줄)
  → Spotify Search API
  → 재랭킹 (rerankScore = 후보곡 임베딩과 사용자 과거 임베딩의 유사도 + 인기도 + 무드 매칭 가중합)
  → 상위 N곡
```

개인 히스토리 매칭은 SQL로 "날씨=비 AND 시간대=저녁"처럼 정확히 일치하는 기록만 찾지 않고, **기능4가 이미 만들어둔 임베딩을 pgvector 유사도 검색으로 재사용**합니다. "쌀쌀한 밤"과 "비 오는 저녁"처럼 카테고리 라벨은 다르지만 느낌이 비슷한 과거 기록도 찾을 수 있고, 자물쇠 원본을 매번 다시 스캔하는 대신 생성 시점에 이미 계산해둔 벡터를 그대로 가져다 쓰므로 추가 CLIP·LLM 호출이 필요 없습니다.

재랭킹의 `rerankScore`도 이 자산으로 구체화됩니다 — Spotify 검색 결과로 받은 각 후보곡을 실시간으로 임베딩해서 사용자의 과거 임베딩(최근접 상위 K개)과 코사인 유사도를 계산하고, 여기에 인기도·무드 매칭을 더해 최종 점수를 냅니다.

지역 인기곡 데이터는 새로 만들지 않고, FR-008(인기 자물쇠 지도)에서 이미 집계해둔 `/places/{placeId}/top-tracks` 자산을 그대로 재사용합니다. 신규 유저라도 완전히 일반적인 추천 대신, 최소한 "이 장소에서 다들 많이 듣는 곡" 정도의 근거는 갖도록 하기 위함입니다.

**에러 / 폴백**
| 상황 | 응답 |
|---|---|
| userId 누락 | `400 INVALID_INPUT` (`field: "userId"`) |
| LLM API 장애 | `200` + 규칙 기반 검색어로 대체 + `degraded: true` |
| 개인 히스토리 없음 | `200` + 지역 인기곡 기반으로 대체 (`recommendationBasis: "REGIONAL"`) |
| 개인 히스토리·지역 데이터 둘 다 없음(완전 신규 장소) | `200` + 날씨·시간대만으로 추천 (`recommendationBasis: "GENERIC"`) |

### 1-2. POST /api/ai/playlist/save

**Request**
```json
{ "userId": "u_1044", "trackUris": ["spotify:track:yyyy"], "platform": "spotify", "title": "비 오는 저녁의 뮤로" }
```
`platform`은 `spotify` | `youtube`. 백엔드가 `GET /users/me`의 `spotify.plan`을 보고 결정해서 넘깁니다(Premium이면 spotify, Free·미연동이면 youtube — FR-012).

**Response 200**
```json
{ "playlistUrl": "https://open.spotify.com/playlist/zzzz", "platform": "spotify" }
```

**에러**
| 상황 | 응답 |
|---|---|
| OAuth 미연동·만료 | `401 SPOTIFY_NOT_LINKED` — 백엔드가 재연동 유도 |
| Free 계정인데 platform=spotify | `403 PREMIUM_REQUIRED` — youtube로 재요청 안내 |
| 외부 API 장애 | `503 UPSTREAM_UNAVAILABLE` |

여기는 폴백 없이 에러를 그대로 올립니다. 저장은 사용자가 명시적으로 누른 동작이라, 실패했는데 성공한 척하면 안 되기 때문입니다.

---

## 기능2. RECAP (월별 개인화 리포트)

월 단위로 자물쇠 데이터를 집계하고, 첨부 사진을 CLIP으로 분류하고, LLM으로 감성 요약 문구를 만듭니다.

### 2-1. POST /api/ai/reports/batch-generate

월 1회 스케줄러가 호출합니다. **사용자 조회 경로에는 없습니다** — 백엔드는 완성된 결과를 DB에서 읽습니다(FR-026).

**Request**
```json
{ "year": 2026, "month": 8, "userIds": ["u_1044", "u_2001"] }
```
`userIds`를 생략하면 전체 사용자 대상입니다.

**Response 202**
```json
{ "status": "QUEUED", "jobId": "rpt_202608", "targetCount": 1420 }
```

**생성 결과 (사용자별로 DB에 적재되는 형태)**
```json
{
  "userId": "u_1044",
  "status": "READY",
  "summaryText": "당신은 주로 비 오는 날 발라드를, 흐린 저녁의 동탄역에서 저장했어요.",
  "topArtist": { "name": "아이유", "count": 5 },
  "topPlace": { "placeId": "pl_dongtan", "name": "동탄역", "count": 6 },
  "moodDistribution": [
    { "mood": "CALM", "ratio": 0.45 }, { "mood": "EXCITED", "ratio": 0.28 },
    { "mood": "RELAXED", "ratio": 0.17 }, { "mood": "LONGING", "ratio": 0.10 }
  ],
  "photoCategoryDistribution": [
    { "category": "노을", "ratio": 0.42 }, { "category": "카페", "ratio": 0.28 },
    { "category": "밤거리", "ratio": 0.18 }, { "category": "미분류", "ratio": 0.12 }
  ]
}
```

**내부 처리 순서**
```
백엔드가 트리거만 보냄 (year, month, userIds)
  → AI 서버가 공유 DB의 locks 테이블을 직접 조회 (읽기 전용 권한)
     해당 연·월에 저장된 자물쇠 전체를 가져옴
  → SQL 집계 (기분 분포 / TOP 아티스트 / TOP 장소)
  → 사진 분류: 기능4가 자물쇠 생성 시점에 이미 저장해둔 이미지 임베딩을 재사용
     → CLIP을 다시 호출하지 않고, 저장된 이미지 벡터와 고정 카테고리 라벨 벡터
        ("노을", "카페", "밤거리" 등, 한 번만 계산해 캐싱) 사이의 코사인 유사도만 계산
     → 카테고리 비중 산출
  → 집계 통계 + 코멘트 일부를 LLM에 투입 → 요약 문구 생성
  → 결과를 AI 소유 테이블(monthly_reports)에 저장
```

Request에는 원본 자물쇠 데이터가 들어있지 않습니다. 백엔드는 "몇 년 몇 월 걸 만들지"만 알려주고, 실제 원본 조회·집계·분류·요약은 전부 AI 서버가 처리합니다. 이게 가능한 이유는 "서비스 아키텍처 모듈화" 문서에서 정한 DB 구조 때문입니다 — DB 인스턴스는 백엔드와 공유하되, AI는 `locks`·`users`를 읽기 전용으로 접근하고, `monthly_reports`는 AI가 소유·쓰기하는 테이블입니다.

사진 분류 단계는 원래 매달 CLIP을 다시 호출해서 분류하는 것으로 설계했으나, 같은 사진을 자물쇠 생성 시점(기능4)에 이미 CLIP으로 임베딩해뒀다는 걸 감안해 재사용하는 것으로 바꿨습니다. CLIP 분류 자체가 "이미지 벡터와 텍스트 라벨 벡터의 유사도 비교"라, 이미지 벡터가 이미 있으면 CLIP을 다시 부를 필요 없이 벡터 연산만으로 같은 결과를 낼 수 있습니다.

- 비율은 0~1 double로 저장하고 % 변환은 클라이언트가 합니다.
- 분류 신뢰도가 임계치 미만인 사진은 `"미분류"`로 집계합니다(FR-018).
- 자물쇠 수가 너무 적어 통계가 무의미하면 `status: "NOT_ENOUGH_DATA"`로 표시합니다.

### 2-2. POST /internal/ai/report-ready (AI → BE 콜백)

```json
{ "year": 2026, "month": 8, "userIds": ["u_1044", "u_2001"], "generatedAt": "2026-09-01T00:10:00Z" }
```
백엔드가 이걸 받아 `REPORT_READY` 알림을 생성합니다.

---

## 기능3. 사진 기반 음악 추천

자물쇠 생성 화면에서 사진을 첨부하면 "AI로 음악 추천받기" 버튼이 활성화되고, 사진의 분위기를 분석해 어울리는 곡을 음악 검색창에 채워줍니다.

### 3-1. POST /api/ai/photo-recommend

업로드가 먼저 끝나야 하므로 **이미지 URL을 받습니다**(바이너리를 받지 않습니다).

**Request**
```json
{ "imageUrl": "https://cdn.muro.app/uploads/img_882.jpg" }
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| imageUrl | string | Y | 업로드 완료된 이미지의 공개 URL |

**Response 200**
```json
{
  "moodTags": ["노을", "따뜻한색"],
  "rewrittenQuery": "노을 지는 바다가 떠오르는 시티팝",
  "tracks": [
    { "title": "여수 밤바다", "artist": "버스커버스커",
      "spotifyUri": "spotify:track:xxxx", "albumArtUrl": "https://..." }
  ],
  "degraded": false
}
```
| 필드 | 설명 |
|---|---|
| moodTags | CLIP zero-shot 분류로 뽑은 상위 무드 태그. 사전 정의된 10~20종 중에서 선택 |
| rewrittenQuery | LLM이 moodTags를 조합해 만든 Spotify 검색어. 디버깅·품질 평가용, 화면 노출 불필요 |
| tracks | 추천곡 3개. Spotify 검색 결과 상위 후보 중 랜덤 샘플링해 다양성 확보 |
| degraded | true면 분석·검색 실패로 인기곡 fallback을 내려준 것 |

**내부 처리 순서**
```
① CLIP zero-shot 태깅 (사진 → 무드 태그 여러 개, 예: "노을", "따뜻한색")
② LLM 쿼리 리라이팅 (무드 태그들 → 자연어 검색어 하나로 결합)
③ Spotify Search API (검색어로 후보곡 10~20개 확보)
④ top-k 랜덤 샘플링 (③ 결과 중 무작위 3곡 — API 호출 아님, 서버 내부 처리)
```
외부 API 호출은 ①②③ 세 번이고, ④는 이미 받아온 목록에서 무작위로 뽑는 로컬 처리라 별도 호출이 아닙니다.

무드 태그를 정적 매핑 테이블로 검색어로 바꾸는 방식은 폐기했습니다. 태그 조합 수(15개 태그면 2개 조합만 105가지)가 손으로 관리하기엔 너무 많아지기 때문입니다. 대신 기능1과 같은 방식으로 LLM이 태그 조합을 자연어 검색어로 바꾸도록 통일했습니다 — 지연은 조금 늘지만(기능1과 동일하게 "수 초 이내" 허용 범위 안), 조합을 사람이 일일이 정의할 필요가 없어지고 두 기능의 리라이팅 로직도 재사용할 수 있습니다.

**에러 / 폴백**
| 상황 | 응답 |
|---|---|
| imageUrl 누락·형식 오류 | `400 INVALID_INPUT` (`field: "imageUrl"`) |
| 이미지 접근 불가 | `404 IMAGE_NOT_FOUND` |
| CLIP API 장애·타임아웃 | `200` + 인기곡 fallback + `degraded: true` |
| Spotify 검색 0건 | `200` + `tracks: []` |

> **백엔드 문서 Q6에 대한 AI팀 답변**: `503`이 아니라 `200 + degraded: true`로 내립니다. 사진 추천은 보조 기능이라 실패해도 자물쇠 생성 자체는 계속돼야 하고, 사용자는 곡을 직접 검색하면 됩니다. 에러로 내리면 화면이 실패 상태를 따로 그려야 하는데 그럴 필요가 없습니다. 다만 `degraded: true`일 때 "AI 추천 대신 인기곡을 보여드려요" 같은 안내를 띄울지는 화면설계서에서 정해주세요.

---

## 기능4. 임베딩 인덱싱 (태깅 + 전처리)

자물쇠 생성 시점에 이미지·음악·코멘트를 임베딩해 pgvector에 저장해두는 기반 레이어입니다. 처음엔 기능5(기억 검색)만을 위한 자산으로 설계했지만, 실제로는 **기능1(개인 히스토리 매칭)과 기능2(RECAP 사진 분류)도 이 자산을 재사용**합니다 — 자세한 재사용 현황은 문서 맨 끝의 "8. 기능4 임베딩 재사용 현황" 참고. 다만 기능3(사진 기반 추천)은 예외입니다 — 이 기능은 자물쇠가 저장되기 **전**, 사진 첨부 직후 시점에 호출되기 때문에, 아직 기능4가 임베딩을 만들기도 전이라 재사용할 대상 자체가 없습니다.

### 그냥 DB에 저장하는 것과 뭐가 다른가

일반적인 DB 저장은 사진 URL·코멘트·곡 제목을 문자열 그대로 넣는 것이라, 나중에 검색할 때 **정확히 같은 단어가 있어야만** 찾을 수 있습니다("잔잔한 노래"로 검색하면 코멘트에 "잔잔"이라는 글자가 없는 한 못 찾음). 기능4가 하는 일은 저장하기 전에 CLIP·LLM 같은 모델이 원본에 없던 의미를 읽어내 벡터로 바꾸는 것입니다. 이 벡터는 "잔잔"이라는 글자가 없어도 의미가 비슷한 기록을 찾을 수 있게 해주는데, 이 변환 자체가 모델(딥러닝)이 하는 일이라 AI 기능이라고 부릅니다. "저장"은 이 변환 뒤에 오는 마지막 단계일 뿐입니다.

### 태깅은 음악에만 있습니다

사진과 코멘트는 별도의 "태그 생성" 단계 없이 곧바로 임베딩됩니다 — CLIP이 이미지를 직접 벡터로 바꾸고, 코멘트는 이미 텍스트라 그대로 임베딩 API로 넘어갑니다. **태깅이 필요한 건 음악뿐**입니다. Spotify가 실제 음원 파일을 제공하지 않아 소리 자체를 임베딩할 수 없기 때문에, LLM에게 "제목·아티스트·장르를 보고 이 곡의 무드를 설명해줘"라고 요청해 텍스트 설명(태그)을 먼저 만들고, 그 텍스트를 임베딩합니다. 이 "메타데이터 → LLM 무드 설명 생성" 단계가 곧 태깅 단계입니다.

### 4-1. POST /api/ai/embeddings/generate

`POST /locks` 성공 후 백엔드가 후속으로 호출합니다. **자물쇠 저장 응답을 막지 않습니다.**

**Request**
```json
{
  "lockId": "lk_1029",
  "userId": "u_1044",
  "photoUrl": null,
  "track": { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:xxxx" },
  "comment": null,
  "mood": "CALM",
  "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리" },
  "createdAt": "2026-08-24T11:14:00Z"
}
```
| 필드 | 필수 | 비었을 때 처리 |
|---|---|---|
| lockId | Y | — |
| track | Y | — |
| photoUrl | N | `null`이면 이미지 임베딩 단계를 건너뜁니다 |
| comment | N | `null`이면 텍스트 임베딩 단계를 건너뜁니다 |

> 백엔드 문서 1.4절("빈 값과 실패의 구분")을 그대로 따릅니다. 사진·코멘트는 자물쇠 생성 시 선택 항목이라 `null`이 정상 상태이고, 이 경우 해당 임베딩만 생략할 뿐 **에러가 아닙니다.**

**Response 202**
```json
{ "status": "QUEUED", "jobId": "emb_5521" }
```

**내부 처리 순서**
```
photoUrl 있으면 → CLIP 이미지 임베딩
track          → 제목·아티스트·장르를 LLM에 넣어 무드 태그(텍스트) 생성 → 텍스트 임베딩
comment 있으면  → 텍스트 임베딩
  → 자물쇠 단위로 묶어 pgvector 인덱싱
```
음악은 오디오 파일을 직접 분석하지 않습니다. Spotify가 음원을 제공하지 않기 때문에, 메타데이터를 텍스트로 바꾼 뒤 임베딩하는 방식을 씁니다.

**에러**: `lockId` 또는 `track` 누락 시 `400 INVALID_INPUT`. 큐 적재 이후의 실패(CLIP API 장애 등)는 워커가 재시도하며, 백엔드에 별도로 알리지 않습니다.

---

## 기능5. AI 기억 검색 챗봇

"비 오던 날 홍대에서 들었던 노래"처럼 모호한 단서로 과거 자물쇠를 찾아주는 검색 인터페이스입니다. 대화가 목적이 아니라 검색이 목적이라, 매 질문을 독립된 탐색 요청으로 처리합니다.

### 5-1. POST /api/ai/memory-search

**Request**
```json
{ "userId": "u_1044", "queryText": "비 오던 날 홍대에서 들었던 노래", "limit": 5 }
```

**Response 200**
```json
{
  "answerText": "홍대 근처에서 비 오는 날 저장하신 자물쇠 2건을 찾았습니다.",
  "matchedLocks": [
    { "lockId": "lk_1877",
      "track": { "title": "비 오는 날엔", "artist": "헤이즈" },
      "place": { "placeId": "pl_hongdae", "name": "홍대입구" },
      "createdAt": "2026-03-14T12:00:00Z" }
  ]
}
```

**내부 처리 순서 — 검색과 생성의 분리**
```
[검색 단계 — 사실 확보]
LLM 쿼리 리라이팅 → 구조화 필터 추출(장소/날씨/기간)
  → 하이브리드 검색 (SQL 필터 + pgvector 유사도, 기능4 자산 사용)
  → 실제 DB에 존재하는 자물쇠만 후보로 확정

[생성 단계 — 문장화]
확정된 자물쇠 데이터만 근거로 LLM이 answerText 생성
```
`matchedLocks`는 **실제 DB에 존재하는 자물쇠만** 담고, `answerText`는 이 목록만 근거로 생성됩니다. 검색으로 확정되지 않은 내용은 절대 언급하지 않습니다 — hallucination 방지가 이 기능의 핵심 설계 원칙입니다.

쿼리 리라이팅은 기능1에서 이미 만든 컴포넌트를 재사용합니다.

**에러 / 빈 결과**
| 상황 | 응답 |
|---|---|
| 검색 결과 0건 | `200` + `matchedLocks: []` + 재검색을 유도하는 `answerText` (에러 아님) |
| queryText 빈 문자열 | `400 INVALID_INPUT` (`field: "queryText"`) |
| LLM API 장애 | `503 UPSTREAM_UNAVAILABLE` |

`matchedLocks`가 비어 있는 것과 검색 자체가 실패한 것은 **화면 문구가 달라야 하므로** 반드시 구분합니다(백엔드 문서 1.4절과 동일한 원칙).

---

## 기능6. 취향 투표 랜덤 매칭 채팅

AI가 만든 논쟁적인 문항에 투표하면, 다른 답을 고른 4명이 매칭되어 채팅방에 들어갑니다. 모르는 사람과 실시간으로 대화하는 기능이라 유해 발화 필터링이 필수입니다.

**AI가 관여하는 지점은 두 곳뿐입니다.** 대기열 카운트, 4인 그룹 완성 판단, 채팅방 개설, 매칭 완료 알림은 전부 백엔드가 자체적으로 처리하는 대기열 관리 로직이라 AI 서버에 없습니다 — "몇 명이 모였는지 세고 방을 여는" 일은 그 자체로 AI 기술이 필요한 문제가 아니기 때문입니다. AI가 필요한 곳은 (1) 애초에 던질 문항을 만드는 것, (2) 아직 투표하지 않은 신규 유저의 성향을 예측하는 것, 이 두 가지뿐입니다.

**내부 처리 순서 개요**
```
① 문항 생성 (POST /api/ai/balance/questions/generate) — 운영·배치용
   아티스트·곡 저장 통계 조회 → LLM API 호출("논쟁적인 취향 투표 문항 만들어줘")
   → 문항 텍스트 반환 (questionId는 백엔드가 저장하며 발급)

② 콜드스타트 성향 예측 (POST /api/ai/balance/predict-preference) — 미투표 신규 유저가 대기열에 들어올 때만
   userId 입력 → 기능4 임베딩(과거 자물쇠 기록)과 기존 투표 데이터의 유사도로 O/X 성향 예측
   → 예측된 선택지 반환. 백엔드는 이 값을 실제 투표처럼 취급해 대기열에 넣음

   ※ 이 이후(대기열 카운트 → 4인 그룹 완성 → 채팅방 개설 → 알림)는 전부 백엔드 영역이며 AI 호출이 없습니다.

③ 모더레이션 체크 (POST /api/ai/moderation/check) — 메시지 전송마다, 동기 게이트
   메시지 텍스트 입력 → 파인튜닝된 분류 모델 추론 → isToxic 판정
   → 통과해야만 메시지가 채팅방에 저장·전송됨

④ 피드백 접수 (POST /api/ai/moderation/feedback) — 신고 발생 시
   신고 접수 → 재학습 데이터셋에 적재 (즉시 재학습하지 않음, 다음 학습 사이클에 반영)
```
①②는 실시간 사용자 요청이 아니거나 콜드스타트 유저에게만 해당하는 드문 호출이고, ③은 메시지 전송마다 걸리는 동기 게이트라 이 안에서 응답 속도 요구가 가장 높습니다.

### 6-1. POST /api/ai/balance/questions/generate

운영·배치용입니다. 사용자 요청으로 호출되지 않습니다.

**Request**: `{ "count": 5 }`

**Response 200**
```json
{
  "questions": [
    { "text": "아이유 대표곡은 '좋은날'이다", "optionYes": "그렇다", "optionNo": "아니다", "topic": "ARTIST" }
  ]
}
```
`questionId`는 백엔드가 DB에 저장하면서 발급합니다. AI 서버는 문항 내용만 만듭니다.

응답 분포가 한쪽으로 쏠린 문항은 대화가 안 되므로, 투표 통계를 보고 50:50에 가까운 문항만 남기는 품질 관리가 필요합니다(백엔드가 통계를 갖고 있으므로 협의 필요 — 6장 A6).

### 6-2. POST /api/ai/balance/predict-preference

취향 투표에 아직 응답하지 않은 신규 유저가 "채팅하기"로 대기열에 들어올 때, 백엔드가 이 유저의 예상 성향을 물어봅니다. **대기열 카운트나 그룹 매칭 자체는 이 엔드포인트의 역할이 아닙니다** — 백엔드가 이 값을 마치 실제 투표처럼 대기열에 넣고, 그 이후 4명을 모으고 방을 여는 건 전부 백엔드가 자체 로직으로 처리합니다.

**Request**
```json
{ "userId": "u_2005", "questionId": "q_331" }
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | string | Y | 성향을 예측할 유저. 이 유저의 과거 자물쇠 임베딩(기능4 자산)을 사용 |
| questionId | string | Y | 어떤 문항에 대한 성향인지 |

**Response 200**
```json
{ "userId": "u_2005", "predictedChoice": "YES", "confidence": 0.68 }
```
| 필드 | 설명 |
|---|---|
| predictedChoice | 예측된 선택지(`YES`/`NO`). 백엔드는 이 값을 대기열에 그대로 반영 |
| confidence | 예측 신뢰도. 너무 낮으면(예: 0.55 미만) 백엔드가 "일반 대기열"로 돌릴지 판단하는 데 참고 |

**내부 처리 순서**
```
과거 자물쇠 임베딩(기능4 자산) 조회
  → 기존에 이 문항에 투표한 유사 취향 사용자들의 선택 분포 참고
  → 가장 유사도 높은 방향으로 O/X 예측
```

**에러 / 폴백**
| 상황 | 응답 |
|---|---|
| 이 유저의 과거 자물쇠가 아예 없음(완전 신규 가입자) | `200` + `predictedChoice: null`, `confidence: 0` — 백엔드는 이 경우 무작위 배정으로 처리 |

### 6-3. POST /api/ai/moderation/check

`POST /chat/rooms/{roomId}/messages`의 **동기 게이트**입니다. 이 API를 통과하지 못한 메시지는 저장도, 전송도 되지 않습니다. 메시지가 아직 DB에 없는 시점에 호출되므로 `messageId`가 아니라 추적용 `requestId`를 씁니다.

**Request**
```json
{ "requestId": "req_88213", "roomId": "rm_55", "userId": "u_1044",
  "text": "저는 개인적으로 다른 곡이 더 대표곡 같아요" }
```
| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| requestId | string | Y | 로그 추적용. 백엔드가 발급 |
| roomId | string | Y | 채팅방 ID |
| userId | string | Y | 작성자. 반복 위반자 추적용 |
| text | string | Y | 판정 대상, 1~500자 |

**Response 200 — 통과**
```json
{ "requestId": "req_88213", "isToxic": false, "confidence": 0.03,
  "category": null, "modelVersion": "moderation-v1.2" }
```

**Response 200 — 차단**
```json
{ "requestId": "req_88214", "isToxic": true, "confidence": 0.94,
  "category": "HATE", "modelVersion": "moderation-v1.2" }
```
| 필드 | 설명 |
|---|---|
| isToxic | 백엔드는 이 값으로 전송 허용/차단을 분기 |
| confidence | 0~1. 임계값 튜닝·로그 적재용 |
| category | `HATE`(혐오) / `ABUSE`(욕설) / `SPAM` / `null`(정상) |
| modelVersion | 재학습 배포 추적용. 이 엔드포인트만 우리가 학습시킨 모델을 서빙하므로 버전 추적이 필요 |

**에러 / 폴백**
| 상황 | 응답 | 백엔드 처리 |
|---|---|---|
| text 빈 문자열·500자 초과 | `400 INVALID_INPUT` (`field: "text"`) | 입력 안내 |
| 모델 서버 장애·타임아웃(1초 초과) | `503 MODEL_UNAVAILABLE` | **일단 차단**(`400 MESSAGE_BLOCKED`) + "일시적으로 전송이 지연되고 있어요" + 모니터링 알람 |

> **다른 기능과 정반대의 폴백 정책입니다.** 사진 추천은 실패해도 인기곡을 대신 내주면 되지만, 모더레이션은 실패했다고 통과시키면 유해 메시지가 그대로 노출됩니다. 그래서 모델이 죽었을 때 열어주는 게 아니라 **닫는 쪽(fail-safe)으로 설계**했습니다. 다만 이 정책은 곧 "모델 서버가 죽으면 채팅이 멈춘다"는 뜻이므로, 이 엔드포인트의 가용성과 응답 속도 요구가 AI 서버 전체에서 가장 높습니다.

### 6-4. POST /api/ai/moderation/feedback

채팅방 신고 기능에서 접수된 건을 재학습 데이터로 쌓습니다.

**Request**
```json
{ "messageId": "msg_29381", "reportedBy": "u_2091",
  "feedbackType": "FALSE_NEGATIVE", "note": "유해 발화인데 통과됨" }
```
`feedbackType`: `FALSE_NEGATIVE`(놓침) / `FALSE_POSITIVE`(과차단)

**Response 200**: `{ "status": "RECEIVED" }`

취향 투표 매칭 완료(4인 그룹 완성 → 채팅방 개설 → `MATCH_COMPLETE` 알림)는 AI 서버를 거치지 않습니다. 대기열 카운트와 그룹 완성 판단을 백엔드가 자체 로직으로 처리하므로, AI가 그 완료 시점을 알려줄 필요가 없습니다.

---

## 공통. GET /api/ai/health

로드밸런서·모니터링용.
```json
{ "status": "ok", "modelVersion": "moderation-v1.2", "uptimeSeconds": 8213 }
```

---

## 3. 서비스 전체 구조에서의 역할과 연동 관계

```
[클라이언트]
     │  (BE API — 인증된 사용자 요청)
     ▼
[백엔드 서버] ─── 인증/인가 · DB · 알림 생성 · 폴백 결정
     │
     │  (AI API — 서버 간 내부 호출, 사용자 토큰 없음)
     ▼
[AI 서버 · FastAPI]
     ├─ 기능1 상황 맞춤 추천  ──▶ pgvector(기능4 재사용, 히스토리 매칭) → LLM API(리라이팅) → Spotify Search → 재랭킹
     ├─ 기능2 RECAP 배치     ──▶ SQL 집계 + pgvector(기능4 재사용, 사진분류) + LLM API(요약)
     ├─ 기능3 사진 기반 추천  ──▶ CLIP API → LLM API(쿼리 리라이팅) → Spotify Search
     ├─ 기능4 임베딩 인덱싱   ──▶ CLIP API + 임베딩 API → pgvector 저장 (원본 자산 생성)
     ├─ 기능5 기억 검색      ──▶ LLM API(리라이팅) + pgvector(기능4 재사용) 하이브리드 검색
     └─ 기능6 취향 투표      ──▶ LLM API(문항생성) + pgvector(기능4 재사용, 콜드스타트) + 파인튜닝 분류 모델(모더레이션)
```

### 호출 흐름 3가지

**① 동기 — 사용자가 기다리는 경로 (기능1·3·5)**
```
사진 첨부 → BE POST /recommendations/photo → AI POST /api/ai/photo-recommend
                                              → CLIP 분석 → LLM 리라이팅 → Spotify 검색
          ◀────────────── 추천곡 3곡 즉시 반환 ──────────────
```

**② 동기 게이트 — 통과해야 다음으로 가는 경로 (기능6)**
```
메시지 전송 → BE POST /chat/rooms/{id}/messages
                 └─ AI POST /api/ai/moderation/check  ← 여기서 막히면 메시지 저장 안 됨
                      isToxic=false → 저장 + 브로드캐스트
                      isToxic=true  → 400 MESSAGE_BLOCKED
```

**③ 비동기 + 콜백 — 사용자가 기다리지 않는 경로 (기능2·4)**
```
자물쇠 저장 완료 → BE가 201 먼저 응답 → 이후 AI POST /api/ai/embeddings/generate (202)
                                          → 워커가 임베딩 생성 → pgvector 저장 (콜백 없음)

월 1회 스케줄러 → AI POST /api/ai/reports/batch-generate (202)
                    → 배치 완료 → AI가 BE POST /internal/ai/report-ready 호출
                                    → BE가 알림 생성 → 사용자에게 노출
```

### 이 경계에서 각 팀이 책임지는 것

| | 백엔드 | AI 서버 |
|---|---|---|
| 사용자 인증·인가 | O | X (내부 시크릿만 검증) |
| DB 저장·조회 | O | 임베딩·리포트 결과 적재만 |
| 알림 생성·발송 | O | X (완료 사실만 콜백) |
| 채팅방 생성·대기열 관리 | O | X (그룹핑 결과만 반환) |
| 외부 API 키 관리 | Spotify OAuth 토큰 | CLIP·LLM·임베딩 API 키 |
| AI 장애 시 화면 대응 | 결정·표시 | `degraded` 플래그로 신호 |

---

## 4. 호출 예시와 예시 응답

### 예시 1 — 기능3 사진 기반 음악 추천
```bash
curl -X POST https://ai.muro.internal/api/ai/photo-recommend \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{ "imageUrl": "https://cdn.muro.app/uploads/img_882.jpg" }'
```
```json
{
  "moodTags": ["노을", "따뜻한색"],
  "rewrittenQuery": "노을 지는 바다가 떠오르는 시티팝",
  "tracks": [
    { "title": "여수 밤바다", "artist": "버스커버스커", "spotifyUri": "spotify:track:xxxx", "albumArtUrl": "https://..." },
    { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:yyyy", "albumArtUrl": "https://..." },
    { "title": "너의 밤은 어때", "artist": "짙은", "spotifyUri": "spotify:track:zzzz", "albumArtUrl": "https://..." }
  ],
  "degraded": false
}
```

### 예시 2 — 기능1 상황 맞춤 추천
```bash
curl -X POST https://ai.muro.internal/api/ai/context-recommend \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{
    "userId": "u_1044",
    "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 },
    "weather": { "condition": "비", "temperature": 18 },
    "localTime": "2026-08-31T19:40:00+09:00",
    "limit": 3
  }'
```
```json
{
  "rewrittenQuery": "잔잔한 저녁 인디 발라드",
  "tracks": [
    { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:yyyy", "albumArtUrl": "https://...", "rerankScore": 0.91 },
    { "title": "비 오는 날엔", "artist": "헤이즈", "spotifyUri": "spotify:track:aaaa", "albumArtUrl": "https://...", "rerankScore": 0.84 }
  ],
  "degraded": false
}
```

### 예시 3 — 기능6 모더레이션 통과
```bash
curl -X POST https://ai.muro.internal/api/ai/moderation/check \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{ "requestId": "req_88213", "roomId": "rm_55", "userId": "u_1044",
        "text": "저는 개인적으로 다른 곡이 더 대표곡 같아요" }'
```
```json
{ "requestId": "req_88213", "isToxic": false, "confidence": 0.03, "category": null, "modelVersion": "moderation-v1.2" }
```

### 예시 4 — 기능5 기억 검색, 결과 없음
```bash
curl -X POST https://ai.muro.internal/api/ai/memory-search \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{ "userId": "u_1044", "queryText": "눈 오던 날 부산에서 들었던 노래" }'
```
```json
{
  "answerText": "부산에서 눈 오는 날 저장하신 자물쇠를 찾지 못했어요. 장소나 계절을 바꿔서 다시 물어봐 주세요.",
  "matchedLocks": []
}
```
`200`에 빈 배열입니다. 검색 실패(`503`)와 구분되어야 화면이 "못 찾았어요"와 "불러올 수 없어요"를 다르게 보여줄 수 있습니다.

---

## 5. 인증 / 권한

- AI 서버는 **내부망에서만 접근 가능**하며 외부에 노출되지 않습니다. 클라이언트가 AI 서버를 직접 호출할 경로는 없습니다.
- 서버 간 인증은 공유 시크릿(`X-Internal-Token`)으로 처리합니다. AI 서버는 **사용자 JWT를 검증하지 않습니다** — 인증·인가는 전적으로 백엔드 책임입니다.
- 요청에 담긴 `userId`는 백엔드가 이미 JWT로 검증을 마친 값으로 신뢰합니다.
- `/internal/ai/*` 콜백도 같은 방식으로 보호합니다.

---

## 6. 백엔드팀과 맞춰야 할 사항

**A1. (백엔드 문서 Q6 답변)** 기능3에서 AI 장애 시 `200 + degraded: true` + 인기곡 fallback으로 확정 요청드립니다. 근거는 기능3 절에 적었습니다.

**A2.** 필드 네이밍을 camelCase로 통일하고 백엔드 공통 타입(`track`/`place`/`weather`/`mood`)을 그대로 씁니다. 이 타입이 바뀌면 AI 응답도 함께 바꿔야 합니다.

**A3.** 기능1의 위치·날씨는 백엔드가 조회해서 넘겨주는 것으로 정리했습니다. AI 서버가 카카오맵·날씨 API를 중복 호출하지 않습니다. 이 전제가 맞는지 확인 부탁드립니다.

**A4.** 기능2 리포트는 AI가 배치로 만들어 DB에 넣고, 조회는 백엔드가 DB에서만 합니다. 어느 테이블에 어떤 형태로 적재할지 스키마 협의가 필요합니다.

**A5.** 기능6 모더레이션 타임아웃을 1초로 잡았습니다. 이 시간을 넘기면 백엔드가 차단 처리해야 하는데, 채팅 UX상 허용 가능한 값인지 확인 부탁드립니다.

**A6.** 기능6 매칭 그룹핑(대기열 카운트, 4인 그룹 완성 판단, 채팅방 개설)은 AI 기술이 필요 없는 순수 대기열 관리 로직이라, AI 서버 엔드포인트에서 완전히 제외하고 전부 백엔드 영역으로 정리했습니다. AI는 문항 투표 통계도 갖고 있지 않으므로(6-1의 품질 관리용 통계 조회 포함), 문항 응답 분포를 보고 쏠린 문항을 걸러내는 것도 백엔드 협조가 필요합니다. 이 경계가 맞는지 확인 부탁드립니다.

---

## 7. 통신 방향 요약

전체 엔드포인트 12개 = BE → AI 11개 + AI → BE 1개.

### 7.1 호출 주체별 총계

| 호출 방향 | 건수 | 성격 |
|---|---|---|
| 백엔드가 AI를 호출 (BE → AI) | 11건 | 사용자 요청 또는 백엔드 스케줄러가 트리거 |
| AI가 백엔드를 호출 (AI → BE) | 1건 | AI 내부 처리가 끝난 뒤 AI가 먼저 트리거 (콜백) |

취향 투표 매칭 완료는 콜백이 아닙니다 — 대기열 카운트와 4인 그룹 완성 판단을 백엔드가 자체 로직으로 처리하므로, AI가 관여할 지점 자체가 없습니다.

### 7.2 동기/비동기별 총계

| 구분 | 건수 | 엔드포인트 |
|---|---|---|
| 동기 (요청 즉시 응답) | 9건 | `/api/ai/context-recommend`, `/api/ai/playlist/save`, `/api/ai/photo-recommend`, `/api/ai/memory-search`, `/api/ai/balance/questions/generate`, `/api/ai/balance/predict-preference`, `/api/ai/moderation/check`, `/api/ai/moderation/feedback`, `/api/ai/health` |
| 비동기 (BE → AI, 즉시 202만 반환) | 2건 | `/api/ai/embeddings/generate`, `/api/ai/reports/batch-generate` |
| 비동기 콜백 (AI → BE) | 1건 | `/internal/ai/report-ready` |

동기 9건은 백엔드가 요청을 보내고 AI가 그 자리에서 결과를 반환하는 구조로, 콜백이 아니라 HTTP 응답 자체입니다. 비동기 2건은 백엔드가 트리거만 하고 202로 즉시 응답받은 뒤, 처리가 끝나면 AI가 별도로 백엔드를 호출(콜백)합니다.

### 7.3 기능별 호출 건수

| 기능 | BE → AI (동기) | BE → AI (비동기) | AI → BE (콜백) | 계 |
|---|---|---|---|---|
| 기능1 상황 맞춤 추천 | 2 | 0 | 0 | 2 |
| 기능2 RECAP | 0 | 1 | 1 | 2 |
| 기능3 사진 기반 추천 | 1 | 0 | 0 | 1 |
| 기능4 임베딩 인덱싱 | 0 | 1 | 0 | 1 |
| 기능5 기억 검색 | 1 | 0 | 0 | 1 |
| 기능6 취향 투표 | 4 | 0 | 0 | 4 |
| 공통(health) | 1 | 0 | 0 | 1 |
| **합계** | **9** | **2** | **1** | **12** |

### 7.4 요청 처리 방식

| 구분 | 해당 기능 | 비고 |
|---|---|---|
| 완전 무상태 (계산 후 응답, DB 관여 없음) | 기능3(사진 기반 추천), 기능6의 문항 생성·모더레이션 체크 | 매 요청이 독립적, DB를 읽거나 쓰지 않고 외부 API 결과만으로 응답 |
| DB 읽기만 수반 | 기능1(히스토리 매칭·재랭킹), 기능5(기억 검색), 기능6의 콜드스타트 성향 예측 | 전부 기능4가 만들어둔 pgvector 임베딩을 조회만 함, 쓰기는 없음 |
| DB 쓰기 수반 | 기능2(리포트 저장, 사진 분류 시 임베딩 읽기도 병행), 기능4(임베딩 쓰기), 기능6의 피드백 접수 | 응답 자체는 무상태로 반환하되 부수효과로 DB에 적재 |

AI 서버 자체는 세션이나 이전 요청 상태를 갖지 않는다는 의미에서 무상태이며, 별도로 pgvector 기반 데이터 저장소를 갖는다는 점은 구분해서 이해해야 합니다.

---

## 8. 기능4 임베딩 재사용 현황

기능4는 처음 설계할 때 "기능5(기억 검색)의 입력 데이터를 만드는 것"이 유일한 목적이었습니다. 그런데 실제로 다른 기능의 명세를 채워나가면서, 자물쇠 생성 시점에 한 번 계산해둔 벡터를 다른 곳에서도 재사용할 수 있다는 게 계속 확인됐습니다. 매번 자물쇠 원본 데이터를 다시 스캔하거나 CLIP·LLM을 다시 호출하는 대신, 이미 만들어둔 벡터를 가져다 쓰는 쪽이 호출 횟수와 처리 속도 양쪽에서 유리하기 때문입니다.

| 재사용하는 기능 | 재사용 방식 | 성능·품질 영향 |
|---|---|---|
| 기능5 기억 검색 (원래 목적) | pgvector 하이브리드 검색의 유일한 입력 자산 | 이 자산이 없으면 기능5 자체가 성립하지 않음 |
| 기능1 상황 맞춤 추천 | 개인 히스토리 매칭을 SQL 정확매칭 대신 사용자 과거 임베딩과의 pgvector 유사도 검색으로 대체. 재랭킹의 `rerankScore`도 후보곡 임베딩과 과거 임베딩의 유사도로 계산 | 카테고리 라벨이 정확히 안 맞아도(예: "쌀쌀한 밤" ↔ "비 오는 저녁") 느낌이 비슷한 과거 기록을 찾을 수 있어 개인화 품질이 올라감. 매칭을 위해 CLIP·LLM을 추가로 호출하지 않고 이미 계산된 벡터를 조회만 하면 되므로 지연이 늘지 않음 |
| 기능2 RECAP | 월간 배치의 사진 분류를 CLIP 재호출 없이, 저장된 이미지 임베딩과 고정 카테고리 라벨 벡터의 유사도 계산만으로 처리 | 사진당 CLIP 호출이 "생성 시 1회"로 끝나고 월말 배치에서는 0회. 배치 대상 사진이 많을수록(예: 월 1,000장) 외부 API 호출을 그만큼 줄이고, 배치 처리 시간과 비용도 함께 줄어듦 |
| 기능6 취향 투표 (콜드스타트) | 취향 투표에 아직 투표하지 않은 신규 유저의 답변 성향을, 기존 자물쇠 임베딩으로 예측 | 신규 유저 전용 데이터를 별도로 수집·학습하지 않고 기존 자산만으로 콜드스타트 문제를 보완 |

정리하면 기능4는 설계 초기에는 기능5 전용 기반 레이어였지만, 최종적으로는 **기능1·2·5·6 네 기능이 공유하는 자산**이 되었습니다. 이 재사용 덕분에 얻는 효과는 두 가지입니다. 하나는 **외부 API 호출 감소**(같은 사진·같은 곡 정보를 CLIP·LLM에 여러 번 보내지 않음)이고, 다른 하나는 **검색·매칭 품질 개선**(문자열 정확매칭 대신 의미 기반 유사도 매칭이 가능해짐)입니다. 기능4를 V1에서 가장 먼저 구현하기로 한 순서 결정(문서 맨 앞 "구현 순서" 참고)도 이 재사용 범위가 넓다는 점에서 다시 한번 근거가 확인됩니다.
