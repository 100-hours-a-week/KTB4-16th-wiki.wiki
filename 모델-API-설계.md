# 모델 API 설계

AI팀이 FastAPI로 구현하는 **AI 서버의 API 명세서**입니다.

---

## 1. 공통 규약

| 항목 | 값 |
|---|---|
| 필드 네이밍 | camelCase (`imageUrl`, `isToxic`) — 백엔드 스키마와 동일 |
| 에러 응답 | `{ "code", "message", "field" }` — 백엔드 공통 규약과 동일 |
| 인증 | 내부망 + 서버 간 공유 시크릿 헤더 `X-Internal-Token` |
| 사용자 인증 | AI 서버는 JWT를 검증하지 않음. 요청의 `userId`는 백엔드가 검증한 값으로 신뢰 |
| 외부 노출 | 없음. 클라이언트가 AI 서버를 직접 호출하는 경로 없음 |

### 공통 타입 (백엔드 문서 5.1절과 동일)

```json
"track":   { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:xxxx", "albumArtUrl": "https://..." }
"place":   { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 }
"weather": { "condition": "CLOUDY", "temperature": 21 }   // condition: 백엔드 GET /weather/current 응답값 그대로 (문자열, 형식 고정 안 함)
"mood":    { "score": 4 }   // 1~5 정수. 사용자가 입력한 값 그대로(백엔드 moodScore와 동일 스케일)
```

### 미확정 값

이 문서의 호스트명·경로·ID는 제안값입니다.

| 값 | 예시 | 확정 시점 |
|---|---|---|
| AI 서버 호스트 | `https://ai.muro.internal` | 클라우드팀 인프라 구성 시 |
| 이미지 CDN | `https://cdn.muro.app` | S3/CloudFront 설정 시 |
| 엔드포인트 경로 | `/photo-recommend` | 백엔드팀 협의 후 |

`u_1044`, `rec_1029`, `moderation-v1.2` 같은 값은 예시입니다.

---

## 2. 엔드포인트 목록

### BE → AI

| # | 엔드포인트 | 메서드 | 기능 | 동기/비동기 |
|---|---|---|---|---|
| 1 | `/api/context-recommend` | POST | 기능1 상황 맞춤 추천 | 동기 |
| 2 | `/api/playlist/save` | POST | 기능1 플레이리스트 저장 | 동기 |
| 3 | `/api/reports/batch-generate` | POST | 기능2 RECAP 배치 생성 | 비동기 |
| 4 | `/api/photo-recommend` | POST | 기능3 사진 기반 추천 | 동기 |
| 5 | `/api/embeddings/generate` | POST | 기능4 임베딩 인덱싱 | 비동기 |
| 6 | `/api/embeddings/{recordId}` | DELETE | 기능4 임베딩 삭제 (자물쇠 삭제 시) | 동기 |
| 7 | `/api/memory-search` | POST | 기능5 기억 검색 | 동기 |
| 8 | `/api/balance/clusters/rebuild` | POST | 기능6 취향 클러스터 발견 (배치) | 비동기 |
| 9 | `/api/balance/questions/generate` | POST | 기능6 문항 생성 (클러스터별 배치) | 동기 |
| 10 | `/api/balance/cluster-assign` | POST | 기능6 취향 클러스터 배정 | 동기 |
| 11 | `/api/moderation/check` | POST | 기능6 유해성 판정 | 동기 |
| 12 | `/api/health` | GET | 상태 확인 (① AI Gateway) | 동기 |
| 13 | `/api/moderation/health` | GET | 상태 확인 (② Moderation Service) | 동기 |

### AI → BE 콜백

| # | 엔드포인트 | 시점 |
|---|---|---|
| 1 | `POST /internal/ai/report-ready` | 월간 리포트 배치 생성 완료 |

경로·스키마는 AI팀 제안값이며, 실제 구현은 백엔드가 하므로 최종 확정은 백엔드팀 권한입니다.

---

## 3. 기능1 — 상황 맞춤 추천

### 3-1. POST /api/context-recommend

**Request**
```json
{
  "requestId": "req_ctx_5521",
  "userId": "u_1044",
  "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 },
  "weather": { "condition": "RAIN", "temperature": 18 },
  "localTime": "2026-08-31T19:40:00+09:00",
  "limit": 3
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| requestId | string | Y | 클라이언트 발급. 새로고침 시 이전 응답 폐기 판단용 |
| userId | string | Y | 개인 히스토리 조회용 |
| place | Place | Y | |
| weather | Weather | Y | `condition`은 백엔드가 `GET /weather/current`로 확보한 값을 그대로 전달. 형식 고정 안 함(문자열) |
| localTime | string | Y | 오프셋 포함. 시간대 구간화에 사용 |
| limit | int | N | 기본 3. **상한일 뿐 보장 개수가 아님** — 후보 top-k(약 10개)를 재정렬한 뒤 임계값 미달 후보는 제외하므로, 실제 반환 개수는 0~limit 사이에서 매번 달라질 수 있음 |

**Response 200**
```json
{
  "requestId": "req_ctx_5521",
  "rewrittenQuery": "잔잔한 저녁 인디 발라드",
  "recommendationBasis": "PERSONAL",
  "tracks": [
    { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:yyyy",
      "albumArtUrl": "https://...", "rerankScore": 0.91 }
  ],
  "degraded": false
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| requestId | string | 요청값 그대로 반환 |
| rewrittenQuery | string | LLM 생성 검색어. 디버깅용, 화면 노출 불필요 |
| recommendationBasis | enum | `PERSONAL` / `REGIONAL` / `GENERIC` |
| tracks[].rerankScore | double | 0~1. 재정렬 점수. **이 점수가 팀이 정한 임계값 미만인 후보는 `tracks`에서 제외**됨(정확한 임계값은 실측 후 튜닝) |
| degraded | boolean | true면 LLM 장애로 규칙 기반 검색어 사용 |

**에러 / 폴백**

| 상황 | 응답 |
|---|---|
| userId 누락 | `400 INVALID_INPUT` (`field: "userId"`) |
| LLM API 장애 | `200` + `degraded: true` |
| 개인 히스토리 없음 | `200` + `recommendationBasis: "REGIONAL"` |
| 개인·지역 데이터 모두 없음 | `200` + `recommendationBasis: "GENERIC"` |
| 임계값 넘는 후보 없음 | `200` + `tracks: []` (에러 아님 — 화면은 "결과없음" 상태로 처리) |

### 3-2. POST /api/playlist/save

**Request**
```json
{ "userId": "u_1044", "trackUris": ["spotify:track:yyyy"], "platform": "spotify", "title": "비 오는 저녁의 뮤로" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | string | Y | |
| trackUris | string[] | Y | |
| platform | enum | Y | `spotify` \| `youtube`. 백엔드가 `spotify.plan` 보고 결정 |
| title | string | Y | 플레이리스트 제목 |

**Response 200**
```json
{ "playlistUrl": "https://open.spotify.com/playlist/zzzz", "platform": "spotify" }
```

**에러** — 성공으로 위장하는 폴백 없이 실패를 그대로 알립니다. 다만 **Spotify의 원본 에러
메시지(영어, 내부 코드 포함)를 그대로 노출하지 않고, 우리 공통 에러 포맷(`{code, message,
field}`)으로 정규화해 반환합니다.**

| 상황 | 응답 |
|---|---|
| OAuth 미연동·만료 | `401 SPOTIFY_NOT_LINKED` — `message: "스포티파이 계정 연동이 필요해요."` |
| Free 계정인데 platform=spotify | `403 PREMIUM_REQUIRED` — `message: "이 기능은 Spotify Premium 계정에서만 사용할 수 있어요."` |
| 외부 API 장애 | `503 UPSTREAM_UNAVAILABLE` — `message: "지금 스포티파이와 통신이 원활하지 않아요. 잠시 후 다시 시도해주세요."` |

---

## 4. 기능2 — RECAP 리포트

### 4-1. POST /api/reports/batch-generate

월 1회 스케줄러가 호출합니다. 사용자 조회 경로에는 없습니다.

**Request**
```json
{ "year": 2026, "month": 8, "userIds": ["u_1044", "u_2001"] }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| year | int | Y | |
| month | int | Y | |
| userIds | string[] | N | 생략 시 전체 사용자 |

**Response 202**
```json
{ "status": "QUEUED", "jobId": "rpt_202608", "targetCount": 1420 }
```

`targetCount`는 `userIds` 생략 시(전체 대상) 실제 대상 수를 알려주는 값입니다.

**생성 결과 — 사용자별로 `monthly_reports` 테이블에 적재**
```json
{
  "userId": "u_1044",
  "status": "READY",
  "summaryText": "당신은 주로 비 오는 날 발라드를, 흐린 저녁의 동탄역에서 저장했어요.",
  "topArtist": { "name": "아이유", "count": 5 },
  "topPlace": { "placeId": "pl_dongtan", "name": "동탄역", "count": 6 },
  "moodDistribution": [
    { "level": "GOOD", "ratio": 0.45 }, { "level": "OKAY", "ratio": 0.28 },
    { "level": "SLIGHTLY_BAD", "ratio": 0.17 }, { "level": "BAD", "ratio": 0.10 }
  ],
  "photoCategoryDistribution": [
    { "category": "노을", "ratio": 0.42 }, { "category": "카페", "ratio": 0.28 },
    { "category": "밤거리", "ratio": 0.18 }, { "category": "미분류", "ratio": 0.12 }
  ]
}
```

| 필드 | 설명 |
|---|---|
| moodDistribution[].level | `BAD` / `SLIGHTLY_BAD` / `OKAY` / `GOOD`. 저장된 `mood.score`(1~5)를 집계 시점에 4구간으로 분류(정확한 경계값은 실측 후 조정) |
| moodDistribution[].ratio | 0~1 double. % 변환은 클라이언트가 수행 |
| photoCategoryDistribution[].category | 고정 카테고리 + `미분류` |
| photoCategoryDistribution[].ratio | 0~1 double. % 변환은 클라이언트가 수행 |

- 분류 신뢰도가 임계치 미만인 사진은 `미분류`로 집계합니다(FR-018).
- 최소 자물쇠 개수 제한 없음. 1건이어도 생성합니다.

### 4-2. POST /internal/ai/report-ready (AI → BE 콜백)

**Request**
```json
{ "year": 2026, "month": 8, "userIds": ["u_1044", "u_2001"], "generatedAt": "2026-09-01T00:10:00Z" }
```

백엔드가 알림함 항목을 생성합니다(백엔드 자체 알림 타입 기준 `MONTHLY_REPORT_CREATED`).

---

## 5. 기능3 — 사진 기반 추천

### 5-1. POST /api/photo-recommend

업로드 완료 후 호출되므로 이미지 URL을 받습니다(바이너리 아님).

**Request**
```json
{
  "imageUrl": "https://cdn.muro.app/uploads/img_882.jpg",
  "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 }
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| imageUrl | string | Y | JPEG·PNG만 지원 |
| place | Place | N | 폴백(지역 인기곡)에 사용. 없으면 폴백 시 `tracks: []` |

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

| 필드 | 타입 | 설명 |
|---|---|---|
| moodTags | string[] | CLIP zero-shot 분류 결과. 사전 정의 10~20종 중 선택 |
| rewrittenQuery | string | 디버깅용, 화면 노출 불필요 |
| tracks | array | 3곡 |
| degraded | boolean | true면 폴백 결과 |

**에러 / 폴백**

| 상황 | 응답 |
|---|---|
| imageUrl 누락·형식 오류 | `400 INVALID_INPUT` (`field: "imageUrl"`) |
| 이미지 접근 불가 | `404 IMAGE_NOT_FOUND` |
| CLIP·LLM 장애·타임아웃 | `200` + 지역 인기곡 폴백 + `degraded: true` |
| Spotify 검색 0건 | `200` + `tracks: []` |

---

## 6. 기능4 — 임베딩 인덱싱

### 6-1. POST /api/embeddings/generate

백엔드가 `POST /api/records` 커밋 후 후속 호출합니다. 필드 이름·타입은 **백엔드 명세(MULO_API설계) 기준**입니다.

- AI 응답을 기다리지 않습니다. AI 호출 실패가 자물쇠 생성 실패가 되면 안 됩니다(로그만 남김).
- 코멘트 수정(`PATCH /api/records/{recordId}/comment`) 시에도 같은 형식으로 다시 호출합니다. `recordId` 기준으로 덮어씁니다.

**Request**
```json
{
  "recordId": 1029,
  "userId": 1044,
  "photoUrl": "https://cdn.muro.app/photos/1029.jpg",
  "track": {
    "externalTrackId": "6rqhFgbbKwnb9MLmUQDhG6",
    "title": "밤편지",
    "artistName": "아이유"
  },
  "comment": null,
  "createdAt": "2026-08-24T11:14:00Z"
}
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| recordId | Long | Y | 백엔드 자물쇠 ID. AI DB와 백엔드 DB를 잇는 키 |
| userId | Long | Y | |
| photoUrl | String | Y | **자물쇠 사진은 필수** |
| track.title | String | Y | 스포티파이 곡 이름 (한국어로 받으려면 스포티파이 호출에 `Accept-Language: ko` 필요) |
| track.artistName | String | Y | |
| track.externalTrackId | String | Y | 스포티파이 곡 ID. **곡별 무드 묘사를 재사용하는 키** (백엔드 `music.external_track_id` 값) |
| comment | String | N | `null`이면 코멘트 임베딩만 생략 (정상 상태, 에러 아님) |
| createdAt | String | Y | |

> 기분·장소·날씨는 임베딩에 쓰지 않아 받지 않습니다. 기억 검색 등에서 필요하면 `recordId`로 백엔드 DB에서 조회합니다.
> 스포티파이는 장르·인기도·오디오 특성을 주지 않아, 곡 정보는 제목·가수만 받습니다.

**내부 처리** — 큐(AI PostgreSQL `ai_jobs`)에 등록하고 즉시 202를 돌려준 뒤, 워커가 처리합니다.

| 받은 것 | 처리 | 저장 |
|---|---|---|
| `photoUrl` | CLIP | 사진 벡터 |
| `track.title` + `track.artistName` | LLM이 곡 분위기 묘사 → 텍스트 임베딩 (같은 `externalTrackId`는 한 번만) | 무드 묘사 원문 + 음악 벡터 |
| `comment` | 텍스트 임베딩 | 코멘트 벡터 (없으면 비움) |

사진 URL·곡 정보·코멘트 원문은 AI DB에 저장하지 않습니다. 원본은 백엔드 DB에 있고 `recordId`로 연결합니다.

**곡별 무드 재사용**: 무드 묘사는 곡의 속성이라, 같은 곡이 여러 자물쇠에 기록돼도 LLM은 한 번만 부릅니다. 곡명이 아니라 `externalTrackId`로 같은 곡인지 판단합니다(표기 차이로 같은 곡을 못 알아보는 문제가 없음). LLM·프롬프트·임베딩 모델이 바뀌면 다시 만듭니다.

**Response 202**
```json
{ "status": "QUEUED", "jobId": "emb_5521" }
```

**에러**

| 상황 | 응답 |
|---|---|
| `recordId`·`userId`·`photoUrl`·`track`(`externalTrackId`·`title`·`artistName`) 누락 또는 형식 오류 | `400 INVALID_INPUT` (`field`에 해당 필드명) |
| 큐 적재 이후 실패 (CLIP API 장애 등) | 워커가 최대 3회 재시도. 백엔드에 별도 통보 없음 |

### 6-2. DELETE /api/embeddings/{recordId}

백엔드가 자물쇠 삭제(`DELETE /api/records/{recordId}`) 후 호출합니다. 대기 중인 임베딩 작업을 취소하고 저장된 벡터를 지워, **삭제된 자물쇠가 기억 검색에 나오지 않게** 합니다.

| 파라미터 | 위치 | 타입 | 필수 |
|---|---|---|---|
| recordId | Path | Long | Y |

**Response 204** — 응답 바디 없음. 없는 `recordId`여도 204입니다(여러 번 호출해도 안전).

**에러**

| 상황 | 응답 |
|---|---|
| `recordId`가 숫자가 아님 | `400 INVALID_INPUT` (`field: "recordId"`) |

---|---|---|---|
| recordId | string | Y | — |
| userId | string | Y | — |
| photoUrl | string | Y | — |
| track | Track | Y | — |
| comment | string | N | `null`이면 텍스트 임베딩 단계 생략 |
| mood | Mood | Y | `score`는 1~5 정수 (백엔드 moodScore 그대로) |
| place | Place | Y | — |
| createdAt | string | Y | — |

> 사진은 자물쇠 생성 시 필수 항목이므로 `photoUrl`은 항상 값이 있습니다.
> **코멘트만** 선택 항목이며, `null`은 정상 상태로 에러가 아닙니다.

**Response 202**
```json
{ "status": "QUEUED", "jobId": "emb_5521" }
```

**에러**

| 상황 | 응답 |
|---|---|
| `recordId`·`track`·`photoUrl` 중 누락 | `400 INVALID_INPUT` |
| 큐 적재 이후 실패 (CLIP API 장애 등) | 워커가 재시도. 백엔드에 별도 통보 없음 |

---

## 7. 기능5 — 기억 검색

### 7-1. POST /api/memory-search

**Request**
```json
{ "userId": "u_1044", "queryText": "비 오던 날 홍대에서 들었던 노래", "limit": 5 }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | string | Y | |
| queryText | string | Y | 빈 문자열 불가 |
| limit | int | N | 기본 5 |

**Response 200**
```json
{
  "answerText": "홍대에서 비 오는 날 저장하신 기록이 2건 있어요. 3월엔 우산 없이 걷다가 헤이즈를 들으셨고, 7월엔 카페에서 비를 보며 폴킴을 저장하셨네요.",
  "matchedRecords": [
    { "recordId": "rec_1877",
      "track": { "title": "비 오는 날엔", "artist": "헤이즈" },
      "place": { "placeId": "pl_hongdae", "name": "홍대입구" },
      "createdAt": "2026-03-14T12:00:00Z",
      "similarityScore": 0.83 }
  ],
  "retryCount": 0
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| answerText | string | 검색된 기록의 곡·시기·코멘트를 종합해 LLM이 생성. `matchedRecords`에 담긴 내용만 근거로 사용하며, 그 외 내용은 언급하지 않음 |
| matchedRecords | array | 실제 DB에 존재하고 유사도 임계치를 넘긴 것만 |
| matchedRecords[].similarityScore | double | 0~1. 사진·음악·코멘트 세 벡터 유사도의 가중 합. 사진은 CLIP 공간이라 질문을 CLIP 텍스트 인코더로 따로 인코딩해 비교 |
| retryCount | int | 규칙 기반 필터 완화로 재검색한 횟수. 0이면 첫 시도에 성공. 디버깅·품질 평가용 |

**에러 / 빈 결과**

| 상황 | 응답 |
|---|---|
| 검색 결과 0건 | `200` + `matchedRecords: []` + 재검색 유도 문구 (에러 아님) |
| queryText 빈 문자열 | `400 INVALID_INPUT` (`field: "queryText"`) |
| LLM API 장애 | `503 UPSTREAM_UNAVAILABLE` |

빈 결과(`200`)와 검색 실패(`503`)는 화면 문구가 달라야 하므로 반드시 구분합니다.

---

## 8. 기능6 — 취향 투표

AI가 관여하는 지점은 **취향 클러스터 발견**·**문항 생성**·**취향 클러스터 배정**·**모더레이션 체크** 네 곳입니다.
대기열 카운트·그룹 완성 판단·채팅방 개설·알림 생성은 백엔드 영역입니다.

### 8-1. POST /api/balance/clusters/rebuild

운영·배치용(예: 주 1회 스케줄러). RECAP 배치 생성(4-1절)과 같은 패턴입니다 — 전체 유저
임베딩(기능4 자산 재사용)을 K-means로 군집화해 클러스터를 새로 발견하고, 각 클러스터의
대표 자물쇠 샘플을 LLM에 보여줘 이름을 붙입니다.

**Request**
```json
{}
```

빈 객체입니다. 클러스터 개수(K)는 고정값이 아니라 매 실행 시 데이터로부터 결정됩니다.

**Response 202**
```json
{ "status": "QUEUED", "jobId": "clstr_2026w36" }
```

**생성 결과 — `cluster_repository`(AI PostgreSQL)에 적재**
```json
[
  { "clusterId": "cl_1", "label": "발라드·감성", "memberCount": 1420 },
  { "clusterId": "cl_2", "label": "K-pop 아이돌", "memberCount": 2103 },
  { "clusterId": "cl_3", "label": "인디·밴드", "memberCount": 812 }
]
```

콜백 없음 — 클러스터는 기능4 임베딩과 같은 내부 자산이라 완료를 알릴 대상이 없습니다.
새로 생긴 클러스터에 문항이 아직 없다면, 8-2를 이어서 클러스터별로 호출해 채웁니다.

### 8-2. POST /api/balance/questions/generate

운영·배치용. 사용자 요청으로 호출되지 않습니다. 클러스터별로 호출합니다 — `clusterId`·
`clusterLabel`은 8-1의 결과에서 가져옵니다.

**Request**
```json
{ "clusterId": "cl_3", "clusterLabel": "인디·밴드 취향", "count": 5 }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| clusterId | string | Y | AI 서버가 내부적으로 발견한 클러스터 식별자 |
| clusterLabel | string | Y | LLM이 대표 샘플을 보고 붙인 이름. 프롬프트 맥락으로 사용 |
| count | int | N | 기본 5 |

**Response 200**
```json
{
  "questions": [
    { "text": "아이유 대표곡은 '좋은날'이다", "optionYes": "그렇다", "optionNo": "아니다",
      "topic": "ARTIST", "clusterId": "cl_3" }
  ]
}
```

`questionId`는 백엔드가 저장하면서 발급합니다. AI는 문항 내용과 그 문항이 속한
`clusterId`만 생성합니다. 백엔드는 문항 저장 시 `clusterId`도 함께 저장해, 나중에
같은 클러스터 안에서만 문항을 꺼내 쓸 수 있게 합니다.

### 8-3. POST /api/balance/cluster-assign

**호출 시점은 "화면 열 때마다"가 아니라 "그날 이 유저의 오늘의 질문이 아직 없을 때"**입니다.
취향 투표는 하루 1문항이라 한 번 정해지면 그날은 고정되므로, 백엔드가 그날 이미 배정된
질문이 있는지 자기 DB에서 먼저 확인하고, 없을 때만 이 API를 호출해 새로 배정합니다(있으면
저장된 값을 그대로 재사용). **클러스터 소속 자체를 저장해두지 않고 호출 시점마다 다시
계산합니다** — 자물쇠가 계속 쌓이면서 취향이 바뀔 수 있기 때문입니다.

**Request**
```json
{ "userId": "u_1044" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| userId | string | Y | 이 사용자의 자물쇠 임베딩 평균(프로필 벡터)을 그 자리에서 계산하는 데 사용 |

**Response 200**
```json
{ "clusterId": "cl_3", "clusterLabel": "인디·밴드 취향", "confidence": 0.82 }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| clusterId | string \| null | 가장 가까운 클러스터. 자물쇠가 없어 프로필 벡터를 만들 수 없으면 `null` |
| clusterLabel | string \| null | 화면·로그 참고용. `clusterId`가 `null`이면 함께 `null` |
| confidence | double \| null | 프로필 벡터와 클러스터 중심점 간 유사도(0~1). 경계에 걸친 케이스 판단용 |

**이 응답은 `questionId`를 반환하지 않습니다.** AI 서버는 어떤 문항이 실제로 저장돼
있는지 모릅니다(문항 저장·`questionId` 발급은 백엔드 소관). 백엔드가 `clusterId`를 받아서
자기 문항 저장소에서 그 클러스터에 속한 문항 하나를 직접 골라 사용자에게 보여줍니다.

**에러 / 폴백**

| 상황 | 응답 | 백엔드 처리 |
|---|---|---|
| 자물쇠 0개 (프로필 벡터 없음) | `200` + `clusterId: null` | 클러스터 구분 없이 공용 문항 풀에서 하나 선택 |
| 배정된 클러스터의 대기 인원이 매칭에 부족 | — (AI 서버는 대기열을 모름) | 백엔드가 자체적으로 상위 클러스터·공용 풀로 완화 |

같은 날 재요청 시 다른 문항이 나올 수 있는지는 백엔드가 관리합니다 — AI 서버는
매번 다시 계산할 뿐, "오늘 이미 무엇을 보여줬는지"는 기억하지 않습니다.

### 8-4. POST /api/moderation/check

`POST /chat/rooms/{roomId}/messages`의 **동기 게이트**입니다.
통과하지 못한 메시지는 저장·전송되지 않습니다.

**Request**
```json
{ "requestId": "req_88213", "roomId": "rm_55", "userId": "u_1044",
  "text": "저는 개인적으로 다른 곡이 더 대표곡 같아요" }
```

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| requestId | string | Y | 로그 추적용. 메시지가 아직 DB에 없어 `messageId` 대신 사용 |
| roomId | string | Y | |
| userId | string | Y | 반복 위반자 추적용 |
| text | string | Y | 1~500자 |

**Response 200**
```json
{ "requestId": "req_88213", "isToxic": false, "confidence": 0.03,
  "category": null, "modelVersion": "moderation-v1.2" }
```

| 필드 | 타입 | 설명 |
|---|---|---|
| isToxic | boolean | 백엔드가 이 값으로 전송 허용/차단 분기 |
| confidence | double | 0~1. 임계값 튜닝·로그용 |
| category | enum | `HATE` / `ABUSE` / `SPAM` / `null` |
| modelVersion | string | 재학습 배포 추적용 |

**에러 / 폴백**

| 상황 | 응답 | 백엔드 처리 |
|---|---|---|
| text 빈 문자열·500자 초과 | `400 INVALID_INPUT` (`field: "text"`) | 입력 안내 |
| 모델 장애·타임아웃(1초 초과) | `503 MODEL_UNAVAILABLE` | **차단**(`400 MESSAGE_BLOCKED`) + 지연 안내 + 모니터링 알람 |

> 다른 기능과 반대로 **fail-safe**입니다. 실패 시 통과시키지 않고 차단합니다.

---

## 9. 공통 — 상태 확인

nginx는 `/api/moderation/*`만 ② Moderation Service(포트 8001)로 보내고 나머지 `/api/*`는
① AI Gateway(포트 8000)로 보냅니다. 두 프로세스는 메모리도 상태도 공유하지 않으므로,
헬스체크도 프로세스별로 따로 둡니다 — 하나만 두면 ②가 죽어도 ①이 대신 응답해버려
장애를 못 잡습니다.

### 9-1. GET /api/health (① AI Gateway)

로드밸런서·모니터링용.

**Response 200**
```json
{ "status": "ok", "uptimeSeconds": 8213 }
```

### 9-2. GET /api/moderation/health (② Moderation Service)

`/api/moderation/*` 경로라 nginx가 ②로 라우팅합니다. KcELECTRA 로드 상태 확인용.

**Response 200**
```json
{ "status": "ok", "modelVersion": "moderation-v1.2", "uptimeSeconds": 8213 }
```

---

## 10. 호출 예시

### 기능3 사진 기반 추천
```bash
curl -X POST https://ai.muro.internal/api/photo-recommend \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{
    "imageUrl": "https://cdn.muro.app/uploads/img_882.jpg",
    "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 }
  }'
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

### 기능1 상황 맞춤 추천
```bash
curl -X POST https://ai.muro.internal/api/context-recommend \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{
    "requestId": "req_ctx_5521",
    "userId": "u_1044",
    "place": { "placeId": "pl_dongtan_cafe", "name": "동탄역 카페거리", "lat": 37.200, "lng": 127.075 },
    "weather": { "condition": "RAIN", "temperature": 18 },
    "localTime": "2026-08-31T19:40:00+09:00",
    "limit": 3
  }'
```
```json
{
  "requestId": "req_ctx_5521",
  "rewrittenQuery": "잔잔한 저녁 인디 발라드",
  "recommendationBasis": "PERSONAL",
  "tracks": [
    { "title": "밤편지", "artist": "아이유", "spotifyUri": "spotify:track:yyyy", "albumArtUrl": "https://...", "rerankScore": 0.91 },
    { "title": "비 오는 날엔", "artist": "헤이즈", "spotifyUri": "spotify:track:aaaa", "albumArtUrl": "https://...", "rerankScore": 0.84 }
  ],
  "degraded": false
}
```

### 기능6 모더레이션 통과
```bash
curl -X POST https://ai.muro.internal/api/moderation/check \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{ "requestId": "req_88213", "roomId": "rm_55", "userId": "u_1044",
        "text": "저는 개인적으로 다른 곡이 더 대표곡 같아요" }'
```
```json
{ "requestId": "req_88213", "isToxic": false, "confidence": 0.03, "category": null, "modelVersion": "moderation-v1.2" }
```

### 기능5 기억 검색 — 결과 없음
```bash
curl -X POST https://ai.muro.internal/api/memory-search \
  -H "Content-Type: application/json" \
  -H "X-Internal-Token: ${AI_INTERNAL_TOKEN}" \
  -d '{ "userId": "u_1044", "queryText": "눈 오던 날 부산에서 들었던 노래" }'
```
```json
{
  "answerText": "부산에서 눈 오는 날 저장하신 기록을 찾지 못했어요. 장소나 계절을 바꿔서 다시 물어봐 주세요.",
  "matchedRecords": [],
  "retryCount": 2
}
```

---

## 11. 통신 방향 요약

전체 엔드포인트 14개 = BE → AI 13개 + AI → BE 1개.

### 11.1 동기/비동기

| 구분 | 건수 | 엔드포인트 |
|---|---|---|
| 동기 | 10 | api/context-recommend, api/playlist/save, api/photo-recommend, api/embeddings/{recordId} (DELETE), api/memory-search, api/balance/questions/generate, api/balance/cluster-assign, api/moderation/check, api/health, api/moderation/health |
| 비동기 (202 반환) | 3 | api/embeddings/generate, api/reports/batch-generate, api/balance/clusters/rebuild |
| 콜백 (AI → BE) | 1 | internal/ai/report-ready |

### 11.2 기능별

| 기능 | 동기 | 비동기 | 콜백 | 계 |
|---|---|---|---|---|
| 기능1 상황 맞춤 추천 | 2 | 0 | 0 | 2 |
| 기능2 RECAP | 0 | 1 | 1 | 2 |
| 기능3 사진 기반 추천 | 1 | 0 | 0 | 1 |
| 기능4 임베딩 인덱싱 | 1 | 1 | 0 | 2 |
| 기능5 기억 검색 | 1 | 0 | 0 | 1 |
| 기능6 취향 투표 | 3 | 1 | 0 | 4 |
| 공통 health | 2 | 0 | 0 | 2 |
| **합계** | **10** | **3** | **1** | **14** |

### 11.3 DB 접근

| 구분 | 해당 기능 |
|---|---|
| DB 접근 없음 | 기능3, 기능6(문항 생성·모더레이션 체크), 공통(health, moderation/health) |
| 읽기만 | 기능1, 기능5, 기능6(취향 클러스터 배정 — 유저 자물쇠 임베딩·클러스터 중심점 조회) |
| 읽기 + 쓰기 | 기능2, 기능4, 기능6(클러스터 발견 배치 — 전체 임베딩 읽고 중심점 저장) |

AI 서버는 세션·요청 상태를 갖지 않는다는 의미에서 무상태이며, 별도 데이터 저장소를 갖는 것과는 구분됩니다.
