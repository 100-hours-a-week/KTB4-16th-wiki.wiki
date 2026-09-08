# LangChain 기반 멀티스텝 AI 구현 검토

## 왜 우리 서비스에 이 설계가 필요한가

과제는 멀티스텝 파이프라인을 LLM/비전/음성/이미지·영상 생성, 4개 유형으로 나눠 검토하라고 요구합니다. 다만 과제 본문에도 "이러한 복잡성이 모든 서비스에 필요한 것은 아니므로, 자신의 서비스에 유의미한지 검토하여 선택한다"고 되어 있어, 먼저 우리 서비스에 각 유형이 실제로 해당하는지부터 가립니다.

| 유형 | 우리 서비스 | 해당 |
|---|---|---|
| LLM 파이프라인 | 검색→생성을 하는 기능5(기억 검색)가 이미 있음 | ✅ |
| 비전 파이프라인 (탐지→특징추출→분류→자세추정) | CLIP 제로샷 태깅 하나뿐, 다단계 비전 처리 없음 | ❌ |
| 음성 파이프라인 (전처리→인식/VAD→의미분석) | 오디오 파일을 직접 분석하지 않음(메타데이터 기반, 1단계 문서 참고) | ❌ |
| 이미지/영상 생성 파이프라인 | 생성형 이미지·영상 기능 자체가 없음 | ❌ |

그래서 이 문서는 **LLM 파이프라인 하나**에 집중합니다. 나머지 세 유형이 왜 해당 없는지는 8절에 근거를 남깁니다.

---

## 1. AI 추론 흐름도 및 단계별 작동 방식

가장 체인다운 기능은 기능5(기억 검색)입니다. 검색과 생성이 분리된 RAG 구조이고, 재시도 루프까지 있어 단계가 가장 많습니다.

```mermaid
flowchart TD
    Q["사용자 질문"] --> S1

    subgraph L1["① query_rewriter · LCEL"]
        S1["질문 → 구조화 필터<br/>(장소/날씨/기간)"]
    end

    S1 --> S2

    subgraph C1["② 질문 이중 인코딩 · 커스텀"]
        S2["임베딩 API + CLIP 텍스트 인코더로<br/>각각 벡터화"]
    end

    S2 --> S3

    subgraph C2["③ 하이브리드 검색 · 커스텀"]
        S3["SQL 필터 + 두 벡터 유사도 가중합<br/>(pgvector)"]
    end

    S3 --> D{"결과 있음?"}
    D -->|"있음"| S4
    D -->|"0건"| RELAX

    subgraph C3["규칙 기반 필터 완화 (최대 2회) · 커스텀"]
        RELAX["고정 규칙으로 필터 완화"]
    end

    RELAX -.->|"③으로 재검색"| S3

    subgraph L2["④ 생성 단계 · LCEL"]
        S4["기록만 근거로 답변 생성"]
    end

    S4 --> R["answerText + matchedRecords 반환"]
```

①④만 LangChain(LCEL)으로 구성하고, ②③(벡터 인코딩·하이브리드 검색)과 재시도 루프는 커스텀 코드로 유지합니다. 이유는 6절에 있습니다.

같은 ①(`query_rewriter`)은 기능1(상황 맞춤 추천)·기능3(사진 기반 추천)에서도 재사용됩니다 — 셋 다 "자연어를 구조화된 검색 조건으로 바꾼다"는 같은 작업이기 때문입니다(1단계 문서, `components/query_rewriter`).

---

## 2. LCEL이 적용되는 지점 — 기능별 정리

| 기능 | 호출 지점 | LCEL 적용 |
|---|---|---|
| 기능1 상황 맞춤 추천 | `query_rewriter` (질문 → 필터) | ✅ |
| 기능1 상황 맞춤 추천 | `reranker` (코사인 유사도 + 인기도 + 무드 가중합) | ❌ 프롬프트 호출이 아님 |
| 기능2 RECAP | 집계 결과 → 요약 문구 생성 | ✅ |
| 기능2 RECAP | `vector_search` (저장된 임베딩으로 사진 분류) | ❌ 프롬프트 호출이 아님 |
| 기능3 사진 기반 추천 | CLIP 제로샷 태깅 | ❌ 프롬프트 호출이 아님 |
| 기능3 사진 기반 추천 | `query_rewriter` (태그 → 검색어, 기능1과 동일 컴포넌트) | ✅ |
| 기능4 임베딩 인덱싱 | 음악 메타데이터 → 무드 텍스트 생성 | ✅ |
| 기능4 임베딩 인덱싱 | CLIP·임베딩 API 인코딩 | ❌ 프롬프트 호출이 아님 |
| 기능5 기억 검색 | `query_rewriter` (동일 컴포넌트) | ✅ |
| 기능5 기억 검색 | 이중 인코딩 · 하이브리드 검색 · 재시도 루프 | ❌ 벡터 연산 · SQL · 제어 흐름 |
| 기능5 기억 검색 | 생성 단계 (answerText) | ✅ |
| 기능6 취향 투표 | 클러스터 이름 붙이기 (대표 샘플 → LLM이 이름 생성) | ✅ |
| 기능6 취향 투표 | 문항 생성 | ✅ |
| 기능6 취향 투표 | 취향 클러스터 배정 (프로필 벡터 ↔ 중심점 최근접 비교) | ❌ 벡터 연산, 프롬프트 아님 |
| 기능6 취향 투표 | 모더레이션 판정 (KcELECTRA 자체 파인튜닝 모델) | ❌ 분류 모델, 프롬프트 자체가 없음 |

기준은 단순합니다 — **"프롬프트를 LLM에 넣고 출력을 파싱하는 자리"만 LCEL 대상입니다.** 벡터 계산·SQL 쿼리·분류 모델 추론·재시도 제어 흐름은 애초에 프롬프트가 없어서 LCEL이 할 일이 없습니다.

실제로 코드를 고치는 지점은 `query_rewriter`(기능1·3·5 공유, 1곳), 기능2 요약, 기능4 무드 텍스트, 기능5 생성 단계, 기능6 문항 생성, 기능6 클러스터 이름 붙이기 — **총 6곳**입니다.

---

## 3. 체인 내 도구 및 프레임워크

| 구성 요소 | 도구 | 역할 |
|---|---|---|
| 체인 구성 문법 | LangChain Expression Language (LCEL) | `프롬프트 \| 모델 \| 파서`로 단계 연결 |
| 프롬프트 | `ChatPromptTemplate` | 변수 채워 넣은 프롬프트 생성 |
| 모델 | `ChatAnthropic` (Claude Sonnet) | 기존에 쓰던 `anthropic_client`를 LangChain 래퍼로 교체 |
| 구조화 출력 파서 | `JsonOutputParser` | `query_rewriter`의 필터 JSON 파싱 |
| 텍스트 출력 파서 | `StrOutputParser` | 생성 단계 answerText, RECAP 요약, 문항 텍스트 |
| 재시도 | `Runnable.with_retry()` | Claude API 타임아웃·레이트리밋 대응 |

**Langchain 이외의 것들을 쓰지 않는 이유**

| 안 쓰는 것 | 이유 |
|---|---|
| LangGraph | 기능5 재시도가 최대 2회로 고정된 반복문이라 조건부 엣지·그래프가 필요 없음(3단계 문서에 이미 근거 있음) |
| Tool-calling Agent | 완화 전략이 규칙 기반이라 LLM 판단을 위한 도구 호출이 필요 없음 |
| LangChain 내장 Retriever/VectorStore | `BaseRetriever`는 벡터 공간 1개를 전제. 우리는 CLIP 공간·임베딩 API 공간 2개라 표준 Retriever가 안 맞음(6절) |

---

## 4. 구현 코드 (의사코드)

### 4-1. `query_rewriter` — LCEL로 교체 (기능1·3·5 공유)

```python
# components/query_rewriter.py
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import JsonOutputParser
from langchain_anthropic import ChatAnthropic

REWRITE_PROMPT = """사용자 질문에서 장소·날씨·기간 조건을 추출해 JSON으로 반환하세요.
없는 조건은 null로 두세요.

질문: {question}
"""

rewrite_chain = (
    ChatPromptTemplate.from_template(REWRITE_PROMPT)
    | ChatAnthropic(model="claude-sonnet-5")
    | JsonOutputParser()
).with_retry(stop_after_attempt=3)

def rewrite(question: str) -> dict:
    return rewrite_chain.invoke({"question": question})
```

이 컴포넌트 하나를 바꾸면 기능1·3·5 세 곳에 동시에 반영됩니다(3단계 문서, 컴포넌트 재사용 표).

### 4-2. 기능5 생성 단계 — LCEL로 교체

검색·재시도가 전부 끝나고 `matchedRecords`가 확정된 다음에만 호출되므로, 검색 로직과는 완전히 분리되어 있습니다.

```python
# services/memory_search_service.py
ANSWER_PROMPT = """사용자 질문: "{question}"

찾은 기록:
{records}

위 기록만 근거로 2~3문장으로 답해주세요.
기록에 없는 내용은 언급하지 마세요.
"""

answer_chain = (
    ChatPromptTemplate.from_template(ANSWER_PROMPT)
    | ChatAnthropic(model="claude-sonnet-5")
    | StrOutputParser()
).with_retry(stop_after_attempt=3)

def generate_answer(question: str, matched_records: list) -> str:
    return answer_chain.invoke({
        "question": question,
        "records": format_records(matched_records),
    })
```

프롬프트 내용 자체는 1단계 문서에서 이미 확정한 것을 그대로 씁니다.

### 4-3. 검색·재시도는 그대로 커스텀 코드

```python
# services/memory_search_service.py
def search(question: str, user_id: str) -> dict:
    filters = rewrite_chain.invoke({"question": question})          # LCEL
    q_text = embedding_client.embed(question)                        # 커스텀
    q_clip = clip_client.encode_text(question)                       # 커스텀

    for attempt in range(3):
        results = vector_search.hybrid_search(filters, q_text, q_clip, user_id)  # 커스텀
        if results:
            break
        filters = relax_filters(filters, attempt)                    # 커스텀, 규칙 기반

    answer = generate_answer(question, results)                      # LCEL
    return {"answerText": answer, "matchedRecords": results, "retryCount": attempt}
```

LCEL 체인 두 개(`rewrite_chain`, `answer_chain`)를 **일반 함수 안에서 순서대로 호출**하는 구조입니다. 전체를 하나의 LCEL 체인으로 억지로 잇지 않은 이유는 6절에 있습니다.

---

## 5. LCEL 도입 이유 및 효과

과장 없이 우리한테 실제로 남는 이득만 남깁니다.

| 이득 | 설명 |
|---|---|
| 재시도·에러 처리 통일 | Claude API 타임아웃·레이트리밋 대응을 5곳에 각각 손으로 안 짜도 됨(`.with_retry()`) |
| 비동기 기본 제공 | `.ainvoke()`가 자동 생성됨. AI Gateway가 이미 async 구조라 자연스럽게 맞음 |
| 구조화 출력 파싱 안정성 | `query_rewriter`의 JSON 파싱 실패 시 `OutputFixingParser`로 재요청 가능(현재는 실패 시 그냥 에러) |
| 재사용 효과 | `query_rewriter` 하나가 기능1·3·5에 동시 반영 — 3단계 문서의 컴포넌트 재사용 원칙과 그대로 이어짐 |

**흔히 꼽히는 장점은 정확히 나눠서 봐야 합니다** — 과장하지 않기 위해서입니다.

| 흔한 장점 | 우리한테 어디까지 해당하나 |
|---|---|
| 스트리밍(`.stream()`) | 해당 없음. 기능5 답변이 1~2문장이라 이미 배제한 최적화(2단계 문서 5절) |
| LLM 제공자 교체 — **어디서 바꾸느냐** | 해당 없음. `clients/anthropic_client.py` 인터페이스로 이미 자체 해결됨(3단계 문서). LangChain 없이도 이미 있던 이점 |
| LLM 제공자 교체 — **바꿀 때 넣을 어댑터 코드** | **조건부로 해당함.** 향후 온프레미스 전환 시 후보(Ollama, vLLM OpenAI 호환 서버, HuggingFace Transformers 등)에 LangChain이 이미 만들어둔 연결 클래스(`ChatOllama` 등)가 있으면, 우리가 직접 짤 어댑터 코드를 그만큼 아낄 수 있음. 다만 우리가 고르는 서빙 방식에 LangChain 통합이 없으면 이 이득은 사라짐 — 서빙 방식 확정 시 재확인 필요 |

---

## 6. LangChain을 전면 도입하지 않은 이유

| 검토 항목 | 채택하지 않은 이유 |
|---|---|
| 내장 Retriever/VectorStore | `BaseRetriever`는 벡터 공간 1개를 전제로 설계되어 있음. 우리는 사진(CLIP 공간)과 음악·코멘트(임베딩 API 공간)로 벡터 공간이 2개라, 쓰려면 `BaseRetriever`를 상속받아 우리 하이브리드 검색 로직을 그대로 커스텀 클래스로 다시 짜야 함. 얻는 게 "같은 인터페이스"뿐이라 실익이 적음 |
| 재시도 루프의 LCEL화 | "결과 0건이면 규칙대로 필터 완화, 최대 2회"는 선형 체인이 아니라 조건부 반복문. `RunnableBranch`로 표현할 수는 있으나 일반 for문보다 가독성이 떨어짐 |
| LangGraph | 반복 상한이 2회로 고정되어 있어 조건부 엣지·그래프 상태 관리가 필요한 복잡도가 아님(3단계 문서에 이미 근거 있음) |
| Tool-calling Agent | 필터 완화가 규칙 기반이라 LLM이 도구를 스스로 고르는 구조가 필요 없음 |

**LCEL은 "프롬프트→LLM→파싱"이라는 이미 잘 동작하던 부분에만 적용하고, 우리 설계의 핵심(이중 인코딩·하이브리드 검색·재시도 규칙)은 그대로 유지합니다.** LangChain 도입이 검색 로직의 복잡도를 줄여주지 않기 때문입니다.

---

## 7. 체인을 도입하지 않은 기능 — 이유

| 기능 | 체인 미도입 이유 |
|---|---|
| 기능3 CLIP 태깅 | 사진 → 벡터 → 고정 라벨과 유사도 비교로 끝나는 단일 단계. 검색 단계가 없어 체인화할 대상이 없음 |
| 기능6 모더레이션 | 자체 파인튜닝 분류 모델 추론. 프롬프트 자체가 없어 LLM 체인 개념이 적용되지 않음 |
| 기능6 클러스터 배정 | 프로필 벡터와 클러스터 중심점 간 최근접 비교. 검색이 아니라 K개 점 중 하나를 고르는 것뿐이라 체인화할 단계 자체가 없음 |
| 기능1 재랭킹 | 코사인 유사도 + 인기도 + 무드 매칭의 수식 계산. LLM 호출이 아님 |

---

## 8. 비전·음성·이미지 생성 파이프라인이 해당 없는 이유

| 유형 | 근거 |
|---|---|
| 비전 파이프라인 (탐지→특징추출→분류→자세추정) | CLIP 제로샷 분류 하나만 사용. 객체 탐지·자세 추정처럼 여러 비전 모델을 잇는 다단계 구조 자체가 우리 기능에 없음 |
| 음성 파이프라인 (전처리→인식/VAD→의미분석) | 음악은 오디오 파일을 직접 분석하지 않고, 제목·아티스트·장르 메타데이터를 LLM에 넣어 무드 텍스트를 생성하는 방식(1단계 문서 기능4). 음성 신호 처리 자체가 없음 |
| 이미지/영상 생성 파이프라인 | 뮤로 6개 기능 중 이미지·영상을 생성하는 기능이 없음. CLIP은 분류·인코딩에만 쓰이고 생성에는 쓰이지 않음 |

억지로 유형을 채우기보다, 실제로 우리 서비스에 있는 것(LLM 파이프라인)만 깊게 다루는 쪽을 택했습니다.
