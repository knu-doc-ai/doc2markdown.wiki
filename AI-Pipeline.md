# AI Pipeline

> 현재 구현에서 AI/ML 모델이 관여하는 지점을 요약한다. 실행 단위는 [[Markdown Generator]], 구조 조립은 [[Document Assembly]], LLM 보강 상세는 [[LLM Enrichment Implementation]]을 참조한다.

---

## 1. 역할

AI Pipeline은 PDF를 Markdown으로 바꾸는 전체 흐름 중 모델 기반 판단이 들어가는 지점을 설명한다. 현재 구현은 모델이 전체 문서를 직접 다시 쓰는 방식이 아니라, 각 단계별로 제한된 책임을 가진다.

| 지점 | 담당 | 역할 |
|---|---|---|
| Layout analysis | `LayoutAnalyzer` | page image에서 text/table/figure 영역과 crop path 생성 |
| Text extraction | `TextExtractor` | layout element에 OCR/text 채우기 |
| Table extraction | `TableExtractor` | table crop image를 Markdown table로 변환 |
| Semantic enrichment | `SemanticEnricher` | 구조 조립 전 heading/caption/note 후보 보정 |
| Content enrichment | `ContentEnricher` | 구조 조립 후 text spacing/hyphenation 보정 |

---

## 2. LLM Enrichment 위치

LLM enrichment는 `AssemblyPipeline` 안에서 선택적으로 실행된다.

```text
adapter_seed
  -> normalized
  -> semantic_enriched?      # trace key only
  -> structure_assembled
  -> content_enriched?       # trace key only
  -> validated
```

공식 Assembly stage는 `adapter_seed`, `normalized`, `structure_assembled`, `validated` 네 가지다. `semantic_enriched`와 `content_enriched`는 중간 trace key이며 `AssemblyStage` literal 값이 아니다.

---

## 3. Mode 설정

`.env`의 `LLM_ENRICHMENT_MODE`로 보강 범위를 정한다.

| 값 | 동작 |
|---|---|
| `baseline` | LLM 보강 없음 |
| `semantic` | 구조 조립 전 semantic 보강만 실행 |
| `content` | 구조 조립 후 content 보강만 실행 |
| `all` | semantic과 content 모두 실행 |

기본값은 `baseline`이다. 이 경우 `DocumentAssembler.get_output_subdir()`는 `None`을 반환하고, 출력은 기본 `data/output/{file_stem}/`에 저장된다.

보강이 켜지면 출력은 `data/output/{file_stem}/llm_enrichment/{mode}/`로 분리된다.

---

## 4. Backend

현재 지원 backend:

| Backend | 설명 |
|---|---|
| `transformers` | Hugging Face transformers로 local model 직접 로딩 |
| `ollama` | Ollama native `/api/chat` 사용 |
| `openai` | OpenAI-compatible client 경로 |
| `openai-compatible` | local OpenAI-compatible server 경로 |

기본 모델은 transformers backend에서 `Qwen/Qwen3-0.6B`, Ollama backend에서 `hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0`다.

---

## 5. 보존 원칙

- LLM은 전체 Markdown을 생성하지 않는다.
- Semantic 보강은 후보 block과 object link만 제한적으로 수정한다.
- Content 보강은 공백/줄바꿈 계열 repair 중심이며, 공백을 제외한 문자 signature가 바뀌면 폐기한다.
- 실패한 batch는 warning으로 남기고 pipeline 전체를 중단하지 않는다.

자세한 prompt, response parser, warning 정책은 [[LLM Enrichment Implementation]]에 정리한다.
