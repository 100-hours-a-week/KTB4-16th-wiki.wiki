# 모델 API 설계

---

## 1. 공통 규약

| 항목 | 값 |
|---|---|
| 필드 네이밍 | camelCase (`imageUrl`, `isToxic`) — 백엔드 스키마와 동일 |
| 에러 응답 | `{ "code", "message", "field" }` — 백엔드 공통 규약과 동일 |
| 인증 | 내부망 + 서버 간 공유 시크릿 헤더 `X-Internal-Token` (health 제외 전부) |
| 사용자 인증 | AI 서버는 JWT를 검증하지 않음. 요청의 `userId`는 백엔드가 검증한 값으로 신뢰 |
| 외부 노출 | 없음. 클라이언트가 AI 서버를 직접 호출하는 경로 없음 |
| HTTP 버전 🆕 | **HTTP/1.1로 호출**. Java HttpClient 기본값(h2c 업그레이드)으로 보내면 본문이 사라져 `400` |

### 공통 타입 🔄

```json
"track":   { "title": "밤편지", "artistName": "아이유", "externalTrackId": "6rqhFgbbKwnb9MLmUQDhG6",
             "spotifyUri": "spotify:track:6rqh...", "albumImageUrl": "https://...", "externalUrl": "https://open.spotify.com/track/6rqh..." }
"place":   { "placeId": 12, "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 }   // 전부 선택. 자물쇠가 없던 곳은 placeId가 null
"weather": { "condition": "RAIN", "temperature": 18 }   // condition: 백엔드 GET /weather/current 응답값 그대로. temperature 선택
```

- `track`의 6개 필드는 응답에서 **항상 채워져 있습니다.** 앨범 커버가 없는 곡은 추천 단계에서 뺍니다.

### 에러 코드 🔄

| 코드 | HTTP | 언제 |
|---|---|---|
| `INVALID_INPUT` | 400 | 필수 값 누락·형식 오류. `field`에 필드 이름 |
| `UNAUTHORIZED` | 401 | `X-Internal-Token`이 없거나 틀림 |
| `MONTHLY_REPORT_NOT_FOUND` | 404 | 기능2 결과가 아직 없음 |
| `EXTERNAL_API_FAILED` | 502 | Spotify 곡 확인이 전부 실패 |
| `UPSTREAM_UNAVAILABLE` | 503 | LLM·CLIP·임베딩·내부 모더레이션 서비스 연결 실패 |
| `MODEL_UNAVAILABLE` | 503 | 모더레이션 모델 파일이 없음 |

---

## 2. 엔드포인트 목록 🔄

### BE → AI

| # | 엔드포인트 | 메서드 | 기능 | 동기/비동기 | 호출하는 쪽 |
|---|---|---|---|---|---|
| 1 | `/api/context-recommend` | POST | 기능1 상황 맞춤 추천 | 동기 | 백엔드 |
| 2 | `/api/reports/batch-generate` | POST | 기능2 RECAP 배치 생성 | 비동기 | 백엔드 스케줄러 |
| 3 | `/api/reports/{userId}` | GET | 기능2 RECAP 결과 조회 | 동기 | 백엔드 |
| 4 | `/api/photo-recommend` | POST | 기능3 사진 기반 추천 | 동기 | 백엔드 |
| 5 | `/api/memory-search` | POST | 기능5 기억 검색 | 동기 | 백엔드 |
| 6 | `/api/balance/daily-batch` | POST | 기능6 매일 배치 수동 실행 | 비동기 | 운영자 (복구용) |
| 7 | `/api/moderation/check` | POST | 기능6 유해성 판정 | 동기 | 채팅 서버 |
| 8 | `/api/health` | GET | 상태 확인 (Gateway) | 동기 | 로드밸런서 |
| 9 | `/api/moderation/health` | GET | 상태 확인 (모더레이션, 8001로 전달) | 동기 | 모니터링 |
| 10 | `/api/embed/health` | GET | 상태 확인 (임베딩, 8002로 전달) | 동기 | 모니터링 |

### AI → BE

| # | 방식 | 언제 |
|---|---|---|
| 1 | `POST /internal/ai/report-ready` (콜백) | 월간 리포트 배치 생성 완료 |
| 2 | 백엔드 MySQL **읽기**  | 기능4 자물쇠 동기화(5분마다), 기능5 자물쇠 확인, 기능6 사용자 그룹·장르 통계 |

- AI는 `BACKEND_MYSQL_URL` 계정으로 백엔드 MySQL을 **읽기만** 합니다.
- 5분 동기화는 **마지막으로 읽은 위치 이후에 생기거나 바뀌거나 지워진 자물쇠만** 500개씩 읽습니다. 처음 켰을 때만 전체를 읽습니다(백필). 읽는 테이블은 `records`·`music_tracks`·`places`·`record_photos`입니다.
- 이 계정의 테이블 권한 범위는 클라우드팀 설정입니다. 필요한 최소 범위는 자물쇠·곡·장소·사용자(선호 장르) 읽기입니다.

### BE → AI DB 

방향이 위와 반대입니다. **백엔드가 AI의 PostgreSQL을 읽습니다.**

| 방식 | 내용 |
|---|---|
| 읽기 전용 뷰 2개 (`be_vote_questions`, `be_user_music_genres`) | 기능6 오늘의 질문과 사용자별 장르 그룹 |

- 전용 역할 `mulo_be_reader`는 **이 뷰 2개만** `SELECT`할 수 있습니다. 벡터·자물쇠 원문 같은 다른 테이블은 읽을 수 없습니다 (`scripts/sql/be_readonly_role.sql`).

---

## 3. 기능1 — 상황 맞춤 추천

### 3-1. POST /api/context-recommend 🔄

**Request**
```json
{
  "requestId": "req_ctx_5521",
  "userId": 1044,
  "place": { "placeId": 12, "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 },
  "weather": { "condition": "RAIN", "temperature": 18 },
  "localTime": "2026-10-20T19:40:00+09:00",
  "nearbyTracks": [ { "title": "밤편지", "artistName": "아이유", "count": 7 } ],
  "limit": 5,
  "excludeTrackIds": ["6rqhFgbbKwnb9MLmUQDhG6"]
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| requestId | string | N | 오면 응답에 그대로 돌려줌 |
| userId | Long | Y | 개인 기록·취향 조회용 |
| place | Place | N | 오면 장소 이름을 Claude 프롬프트에 넣음 |
| weather | Weather | Y | `condition`은 백엔드 값 그대로 (형식 고정 안 함) |
| localTime | string | Y | 오프셋 포함. 시간대 구간(새벽·아침·저녁 등)에 사용 |
| nearbyTracks 🆕 | array | N | 주변 자물쇠에 많이 달린 곡. 백엔드가 모아서 전달. 없으면 빈 목록 |
| limit | int | N | 기본 5 (1~10) |
| excludeTrackIds 🆕 | string[] | N | 재추천 때 이미 보여준 곡 ID. 최대 50개 |

**Response 200**
```json
{
  "requestId": "req_ctx_5521",
  "rewrittenQuery": "발라드, 인디 · 잔잔한, 감성적인",
  "recommendationBasis": "PERSONAL",
  "tracks": [
    { "title": "밤편지", "artistName": "아이유", "externalTrackId": "...", "spotifyUri": "spotify:track:...",
      "albumImageUrl": "https://...", "externalUrl": "https://open.spotify.com/track/...", "rerankScore": 0.812 }
  ],
  "degraded": false
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| rewrittenQuery 🔄 | string | 상황 장르·무드 태그 요약. 디버깅용, 화면 노출 불필요 |
| recommendationBasis | enum | `PERSONAL`: 비슷한 상황의 내 과거 기록이 있음 / `REGIONAL`: 없고 `nearbyTracks`가 있음 / `GENERIC`: 둘 다 없음 |
| tracks[].rerankScore | double | 0~1 재정렬 점수 (아래 처리 순서 ④) |
| degraded | boolean | true면 LLM 장애로 추천을 못 만듦 (`tracks: []`) |

**처리 순서** 🆕
1. **Claude 1회 호출**: 날씨·시간대·장소·내 과거 곡을 넣고 상황 장르·무드 태그, 분위기 문장, 후보곡 3곡을 한 번에 받음
2. **질문 벡터**: 분위기 문장을 임베딩(KURE-v1)하고 내 취향 벡터 30%, 주변 인기곡 벡터 20%를 섞음
3. **DB 후보**: 곡 풀(TJ 1년 차트 기반) + 사용자들이 저장한 곡에서 태그 점수 0.5 미만은 탈락
4. **점수**: 0.5 × 태그 점수 + 0.5 × 벡터 유사도 → 상위에서 4곡 (저장곡 1~2곡, 가수당 1곡)
5. **Spotify 실존 확인** (조회 결과는 캐시) → DB 4곡(점수순) + Claude 1곡 = 5곡

**에러 / 폴백**

| 상황 | 응답 |
|---|---|
| userId 누락·0 이하 | `400 INVALID_INPUT` (`field: "userId"`) |
| LLM 장애 | `200` + `degraded: true` + `tracks: []` |
| Spotify 곡 확인 전부 실패 | `502 EXTERNAL_API_FAILED` |
| 맞는 곡 없음 | `200` + `tracks: []` (에러 아님) |

## 4. 기능2 — RECAP 리포트 

### 4-1. POST /api/reports/batch-generate

월 1회 스케줄러가 호출합니다.

**Request**
```json
{ "year": 2026, "month": 10, "userIds": [1044, 2001], "batchRequestId": "recap-2026-10-a" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| year | int | Y | 2026 이상 |
| month | int | Y | 1~12 |
| userIds | Long[] | N | 생략 시 전체 사용자 |
| batchRequestId  | string | N | 같은 달을 여러 번 돌릴 때 구분값. 콜백에 그대로 돌려줌 (영문·숫자·`-`, 64자 이하) |

**Response 202**
```json
{ "status": "QUEUED", "jobId": "rpt_202610", "targetCount": 1420, "batchRequestId": "recap-2026-10-a" }
```

### 4-2. POST /internal/ai/report-ready (AI → BE 콜백) 🔄

```json
{ "jobId": "rpt_202610", "year": 2026, "month": 10, "generatedAt": "2026-11-01T00:10:00Z",
  "results": [ ... ], "batchRequestId": "recap-2026-10-a" }
```

- `batchRequestId`는 요청에 있었을 때만 넣습니다.

### 4-3. GET /api/reports/{userId}?year=&month= 🆕

콜백을 받은 백엔드가 실제 리포트 내용을 가져갈 때 호출합니다.

**Response 200**
```json
{
  "userId": 1044, "year": 2026, "month": 10,
  "photoScenes": [ { "tag": "노을", "count": 5, "ratio": 42 }, { "tag": "카페", "count": 3, "ratio": 25 } ],
  "aiRecap": { "status": "COMPLETED", "text": "이번 달은 비 오는 저녁에 잔잔한 노래를 자주 담았어요." }
}
```

| 필드 | 설명 |
|---|---|
| photoScenes[].ratio | 정수 % |
| aiRecap.text | AI가 쓴 한 달 회고 글 |

- ❌ 기분·아티스트·장소 통계는 응답에 없습니다. 백엔드가 자기 MySQL로 직접 계산합니다.

| 상황 | 응답 |
|---|---|
| 그 달 결과가 없음 | `404 MONTHLY_REPORT_NOT_FOUND` |

---

## 5. 기능3 — 사진 기반 추천 🔄

### 5-1. POST /api/photo-recommend

**Request**
```json
{ "imageUrl": "https://storage.googleapis.com/...(서명 URL)", "place": { "placeId": 12, "name": "동탄역 카페거리" } }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| imageUrl | string | Y | JPEG·PNG |
| place | Place | N | |

**Response 200**
```json
{
  "moodTags": ["사진", "풍경", "노을", "평온한"],
  "rewrittenQuery": "",
  "tracks": [ { "title": "여수 밤바다", "artistName": "버스커버스커", "...": "..." } ],
  "degraded": false,
  "retryCount": 0
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| moodTags 🔄 | string[] | CLIP **다축 태그**의 한국어 표시명 (종류: 사진·그림·짤 / 대상: 인물·반려동물·풍경 등 / 분위기 / 표정) |
| rewrittenQuery | string | 항상 `""` (호환용, 정리 시 제거 예정) |
| tracks | array | 5곡 |
| degraded | boolean | true면 CLIP·LLM 장애로 추천을 못 만듦 |
| retryCount | int | 항상 0 (호환용) |

**처리 순서** 🆕 — 기능1과 같고, 질문 벡터에 개인화(취향·주변 곡)가 없습니다. `userId`를 받지 않기 때문입니다.
1. CLIP으로 사진 다축 태그
2. Claude 1회: 태그 → 상황 장르·무드, 분위기 문장, 후보곡
3. 곡 풀 + 저장곡에서 태그 필터 → 0.5 × 태그 + 0.5 × 벡터 → DB 4곡 + Claude 1곡

**에러 / 폴백**

| 상황 | 응답 |
|---|---|
| imageUrl 누락 | `400 INVALID_INPUT` (`field: "imageUrl"`) |
| 이미지 접근 불가·CLIP·LLM 장애 | `200` + `degraded: true` + `tracks: []` |
| Spotify 곡 확인 전부 실패 | `502 EXTERNAL_API_FAILED` |
| 맞는 곡 없음 | `200` + `tracks: []` (degraded: false) |

---

## 6. 기능4 — 임베딩 인덱싱 🔄

**API가 없습니다.** AI 워커가 **5분마다** 백엔드 MySQL에서 지난번 이후 새로 생기거나 바뀌거나 지워진 자물쇠만 읽어 옵니다(한 번에 500개, 처음 켰을 때만 전체). 백엔드는 AI를 따로 부르지 않습니다.

> 2026-10-22: 백엔드가 부르던 `POST /api/embeddings/generate`와 `DELETE /api/embeddings/{recordId}`를 없앴습니다. 동기화가 같은 일을 하고 있어 두 길을 하나로 합쳤습니다. 새 자물쇠가 추천 개인화·기억 검색에 반영되기까지 최대 5분 걸립니다. 지운 자물쇠는 기능5가 결과를 내기 전에 백엔드 DB에서 삭제 여부를 다시 확인하므로 5분 사이에도 화면에 나오지 않습니다.

### 6-1. 읽어 오는 값

읽는 테이블: `records`·`music_tracks`(곡 정보)·`places`(장소)·`record_photos`(사진 키)

| 구분 | 값 | 쓰는 곳 |
|---|---|---|
| 임베딩 재료 | recordId, userId, 사진 키, 곡(제목·가수·Spotify ID), 코멘트, 작성 시각 | 기능4 벡터 |
| 기억 검색 조건 (2026-10-19 추가) | 날씨, 기온, 기분, 장소(동 이름·코드·위도·경도), 작성 시각(요일·시간대·계절) | 기능5 조건 검색 (`record_facts`) |
| 원문 (2026-10-20 추가) | `records` 한 행의 모든 칸 그대로 (`raw_record`) | 나중에 새 칸이 필요할 때 다시 읽지 않도록 보관 |
| 변경 감지 | 수정 시각, 삭제 시각 | 바뀐 자물쇠만 읽기, 삭제 반영 |

### 6-2. 처리

| 자물쇠 상태 | 처리 |
|---|---|
| 새로 생김·바뀜 | `record_facts`를 최신으로 쓰고, 임베딩 작업을 큐(`ai_jobs`)에 넣음. 같은 `recordId`는 덮어씀 |
| 삭제됨 | 대기 중인 작업 취소 + 벡터·`record_facts` 삭제 |

임베딩 워커가 큐에서 꺼내 처리합니다. 실패하면 최대 3회 재시도합니다.

| 재료 | 처리 | 저장 |
|---|---|---|
| 사진 | 사진 키로 GCS 서명 URL을 만들어 CLIP | 사진 벡터 + 사진 다축 태그 |
| 곡 | Claude가 곡 분위기 설명·장르·무드를 **곡당 1번만** 작성 → KURE-v1 임베딩(1024차원) | 곡 설명·태그·벡터 (`track_moods`, 다른 자물쇠와 공유) |
| 코멘트 | KURE-v1 임베딩 | 코멘트 벡터 (없으면 비움) |

- 사진 서명에 실패한 자물쇠는 그 자물쇠의 임베딩만 건너뛰고, `record_facts`는 씁니다.
- 끄려면 `RECORD_SYNC_ENABLED=false`. 백엔드 DB 주소(`BACKEND_MYSQL_URL`)가 없으면 동기화는 건너뜁니다.

---

## 7. 기능5 — 기억 검색 🔄

### 7-1. POST /api/memory-search

**Request**
```json
{ "userId": 1044, "query": "비 오던 날 서울숲에서 들었던 노래", "limit": 50 }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | Long | Y | 숫자 문자열(`"35"`)도 받음 |
| query | string | Y | 예전 이름 `queryText`도 받음. 공백만 있으면 400 |
| limit | int | N | 기본 50 (1~50) |

**Response 200**
```json
{
  "answer": "비 오는 날 서울숲 근처에서 담은 자물쇠를 찾았어요.",
  "records": [ { "recordId": 1877 }, { "recordId": 1902 } ],
  "suggestedRecords": [ { "recordId": 1650, "matchedConditions": ["서울숲 근처"] } ]
}
```

| 필드 | 설명 |
|---|---|
| answer | 질문한 조건과 결과 유무만 말하는 문장. 목록·건수는 넣지 않음 (건수는 프론트가 `records.length`로) |
| records | 조건에 **모두** 맞는 자물쇠 ID (점수순, 같으면 최근순, 최대 `limit`건) |
| suggestedRecords | **일부만** 맞는 자물쇠 (최대 3건, `records`가 5건 미만일 때만) + 맞은 조건 이름 |

- 카드 정보(제목·가수·날짜·장소·이미지)는 응답에 없습니다. 백엔드가 `recordId`로 자기 DB에서 만듭니다.

**처리 순서** 🆕 — 질문에서 조건(장소·기간·계절·날씨·요일·시간대·기온·기분·장르·무드·가수·곡명)을 규칙으로 뽑음 → 조건 점수 + 코멘트·곡 벡터 유사도(pgvector) → 백엔드 MySQL에서 이 사용자의 삭제 안 된 자물쇠인지 확인 → 답변 문장(LLM, 실패 시 템플릿)

| 상황 | 응답 |
|---|---|
| 결과 0건 | `200` + `records: []` (에러 아님) |
| query가 비거나 공백 | `400 INVALID_INPUT` |
| LLM 장애 | `200` — 답변을 템플릿 문장으로 대신함 |

---

## 8. 기능6 — 취향 투표 🔄

**AI가 하는 일**: 매일 장르 그룹별 "오늘의 질문"을 만들고, 채팅 메시지를 검사합니다.
**백엔드가 하는 일**: 질문 보여주기, 같은 질문에 다른 답을 고른 사람끼리 매칭, 채팅방.

**매일 배치** 🆕 — 워커가 매일 **23:00(KST)**에 다음 날 질문을 그룹별로 만들고(23:40까지 재시도), AI DB에 저장합니다. 서버가 늦게 켜지면 켜질 때 빠진 날을 채웁니다. 백엔드는 아래 뷰로 읽습니다.

| 뷰 | 컬럼 |
|---|---|
| `be_vote_questions` | `question_date`, `music_genre`, `question`, `option_a`, `option_b` (승인된 질문만, 날짜·그룹당 1개) |
| `be_user_music_genres` | `user_id`, `music_genre`, `updated_at` |

- 장르 그룹(`music_genre`): 발라드, 댄스, 랩/힙합, R&B/Soul, 인디음악, 록/메탈, 포크/블루스, 트로트, POP, 일렉트로니카, OST, 재즈, J-POP, 공통
- **V2는 모든 사용자를 `공통` 그룹 하나로 둡니다.** 사용자 수가 적어 그룹을 나누면 매칭이 안 되기 때문입니다. 그룹 배정 규칙(저장곡 최다 장르 → 온보딩 장르, 인원이 적으면 공통)은 만들어 두었고, 사용자가 늘면 켭니다.

### 8-1. POST /api/balance/daily-batch 🆕

운영자용 수동 실행(다시 돌리기). 평소엔 워커가 알아서 합니다. 서버가 켜져 있는데 그날 배치만 실패한 경우(예: LLM 장애)를 복구할 때 씁니다. 서버가 꺼져 있다 켜진 경우는 워커가 시작할 때 빠진 날을 자동으로 채웁니다.

```json
// Request (date 생략 시 내일, KST)
{ "date": "2026-10-21" }
// Response 202
{ "status": "QUEUED", "date": "2026-10-21" }
```

### 8-2. POST /api/moderation/check 🔄

채팅 메시지 전송의 **동기 게이트**입니다. 통과하지 못한 메시지는 저장·전송되지 않습니다.

**Request** — 필드는 전부 문자열입니다 (채팅 서버 계약).
```json
{ "requestId": "req_88213", "roomId": "8", "userId": "57", "text": "저는 다른 곡이 더 대표곡 같아요" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| requestId | string | Y | 로그 추적용 |
| roomId | string | Y | |
| userId | string | Y | |
| text | string | Y | 1~500자 |

**Response 200**
```json
{ "requestId": "req_88213", "isToxic": false, "confidence": 0.03, "category": null, "modelVersion": "kcelectra-v1-stage3" }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| isToxic | boolean | 유해 확률 ≥ **0.9**이면 true (환경변수 `MODERATION_THRESHOLD`) |
| confidence | double | 유해 확률 0~1 |
| category | enum \| null | 지금은 항상 `null` (모델이 유해/정상만 판정) |
| modelVersion | string | `kcelectra-v1-stage3` (KcELECTRA, ONNX) |

**에러 / 폴백**

| 상황 | 응답 | 백엔드 처리 |
|---|---|---|
| text 빈 문자열·500자 초과·본문 없음 | `400 INVALID_INPUT` | 입력 안내 |
| 모델 파일 없음 | `503 MODEL_UNAVAILABLE` | **차단** + 모니터링 알람 |
| Gateway → 모더레이션 서비스 연결 실패·응답 5초 초과 | `503 UPSTREAM_UNAVAILABLE` | **차단** |

> 다른 기능과 반대로 **fail-safe**입니다. 실패하면 통과시키지 않고 차단합니다.

---

## 9. 공통 — 상태 확인 🔄

한 컨테이너 안에서 프로세스 4개가 돕니다: Gateway(8000), 모더레이션(8001), 임베딩(8002), 워커. 외부에서 들어오는 포트는 **8000 하나**이고, 8001·8002는 컨테이너 안(`127.0.0.1`)에서만 열려 있습니다. 클라우드에서 따로 열 포트는 없습니다.

```
밖 ──▶ 8000 ──(그대로 전달)──────────────▶ 8001 모더레이션
         │
         ├──(그대로 전달, health만)───────▶ 8002 임베딩
         └──(추천 중 문장 벡터가 필요할 때 호출)─▶ 8002 임베딩 ◀── 워커도 호출 (기능4)
```

| 방식 | 경로 | 설명 |
|---|---|---|
| 그대로 전달 (프록시) | `/api/moderation/check`, `/api/moderation/health` → 8001 | 요청·응답을 가공하지 않고 넘김. 연결 실패는 `503` |
| 그대로 전달 (프록시) | `/api/embed/health` → 8002 | 임베딩 상태 확인만 |
| 내부 호출 | Gateway·워커 → 8002 `/api/embed` | 밖에서 8002를 부르는 요청은 없음. 기능1·3(분위기 문장)과 기능4·5(코멘트·곡 설명)에서 문장을 벡터로 바꿀 때 씀 |

프로세스를 나눈 이유: 모델 계산이 무거워서 Gateway 안에 두면 다른 API 응답이 같이 느려지고, Gateway와 워커가 각자 모델을 올리면 메모리가 두 배로 듭니다.

헬스체크는 프로세스마다 따로 둡니다. 하나만 두면 모더레이션이나 임베딩이 죽어도 Gateway가 대신 "ok"라고 응답해서 장애를 못 잡습니다. 세 개 모두 **8000으로 확인**하고, 토큰이 필요 없습니다.

| 엔드포인트 | 확인 대상 | 응답 |
|---|---|---|
| `GET /api/health` | Gateway(8000) | `{ "status": "ok", "uptimeSeconds": 8213 }` |
| `GET /api/moderation/health` | 모더레이션(8001)로 전달 | `{ "status": "ok", "modelVersion": "kcelectra-v1-stage3", "uptimeSeconds": 8213 }` |
| `GET /api/embed/health` 🆕 | 임베딩(8002)로 전달 | `{ "status": "ok", "model": "nlpai-lab/KURE-v1", "dim": 1024, "uptimeSeconds": 8213 }` |

- 전달 대상 프로세스가 죽어 있으면 `503 UPSTREAM_UNAVAILABLE`입니다.
- 모델 파일이 없으면 프로세스는 떠 있어서 `200`이지만, 모더레이션은 `modelVersion: null`, 임베딩은 `model: null`·`dim: null`로 알 수 있습니다.
- 로드밸런서는 `/api/health`만 봅니다. 모더레이션·임베딩 상태는 모니터링에서 따로 봅니다.

---

## 10. 통신 방향 요약 🔄

### 10.1 동기/비동기

| 구분 | 건수 | 엔드포인트 |
|---|---|---|
| 동기 | 8 | context-recommend, reports/{userId}, photo-recommend, memory-search, moderation/check, health, moderation/health, embed/health |
| 비동기 (202) | 2 | reports/batch-generate, balance/daily-batch |
| 콜백 (AI → BE) | 1 | internal/ai/report-ready |

### 10.2 정해진 시간에 도는 작업 🆕

| 작업 | 주기 | 하는 일 |
|---|---|---|
| 기록 동기화 | 5분마다 | 백엔드 MySQL → 기능4 벡터·`record_facts` |
| 오늘의 질문 | 매일 23:00 KST | 기능6 다음 날 질문 생성 |

### 10.3 DB 접근 🔄

| 구분 | 해당 기능 |
|---|---|
| DB 접근 없음 | 모더레이션, health |
| AI DB 읽기 | 기능1 (내 과거 기록 벡터·`record_facts` 날씨), 기능1·3 (저장된 곡 벡터), 기능5 (기록 벡터·`record_facts`) |
| AI DB 읽기 + 쓰기 | 기능2, 기능4, 기능6 배치 |
| 백엔드 MySQL 읽기 (AI 계정) | 기능4 동기화 (바뀐 자물쇠만, 처음엔 전체), 기능5 (자물쇠 삭제 여부 확인), 기능6 (사용자 그룹·장르 통계) |
| AI DB 읽기 (백엔드 계정 `mulo_be_reader`) | 기능6 질문·장르 그룹 뷰 2개만 |
