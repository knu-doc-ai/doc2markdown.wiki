# LLM Enrichment Implementation

> 본 페이지는 Assembly IR LLM 보강 단계의 구현 방식을 정리한다.  
> 모델 선정과 실험 결과는 [[LLM Model Research]], 전체 조립 정책은 [[Document Assembly]]를 참조한다.

---

## 1. 역할

LLM Enrichment는 `AssemblyPipeline` 안에서 실행되는 선택적 보강 단계다. 전체 문서나 최종 Markdown을 LLM에게 다시 쓰게 하지 않고, Assembly 중간 결과의 애매한 부분만 제한적으로 보정한다.

현재 보강은 두 단계로 나뉜다.

| 단계 | 실행 위치 | 목적 |
|---|---|---|
| semantic | `NormalizeFilter` 이후, `StructureAssembler` 이전 | 제목, 본문, 캡션, note 후보 재분류 |
| content | `StructureAssembler` 이후, `AssemblyValidator` 이전 | 한국어 띄어쓰기와 영어 줄바꿈 hyphenation 보정 |

공식 Assembly stage는 `adapter_seed`, `normalized`, `structure_assembled`, `validated` 네 가지다. `semantic_enriched`와 `content_enriched`는 `build_from_outputs_with_trace()`의 trace key이며 `AssemblyStage` literal 값은 아니다.

---

## 2. 설정

LLM 후처리는 `.env`의 `LLM_ENRICHMENT_MODE`로 켜고 끈다.

| 값          | 동작                      |
|------------|-------------------------|
| `baseline` | LLM 후처리 없음              |
| `semantic` | semantic 보정만 실행         |
| `content`  | content 보정만 실행          |
| `all`      | semantic과 content 모두 실행 |

semantic과 content는 모델과 token 설정을 분리한다.

```env
LLM_ENRICHMENT_MODE="semantic"
LOCAL_LLM_BACKEND="transformers"

LOCAL_LLM_SEMANTIC_MODEL_ID="Qwen/Qwen3-0.6B"
LLM_SEMANTIC_MAX_NEW_TOKENS="128"
LLM_SEMANTIC_BATCH_SIZE="8"

LOCAL_LLM_CONTENT_MODEL_ID="Qwen/Qwen3-0.6B"
LLM_CONTENT_MAX_NEW_TOKENS="256"
LLM_CONTENT_BATCH_SIZE="1"
LLM_CONTENT_MIN_CHARS="20"

LLM_REQUEST_TIMEOUT_SECONDS="60"
```

저사양 노트북에서는 Ollama + GGUF 양자화 모델을 사용한다.

```env
LLM_ENRICHMENT_MODE="semantic"
LOCAL_LLM_BACKEND="ollama"
LOCAL_LLM_SEMANTIC_MODEL_ID="hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0"
LLM_SEMANTIC_MAX_NEW_TOKENS="128"
LLM_SEMANTIC_BATCH_SIZE="32"
```

content까지 Ollama로 테스트할 때는 batch를 작게 시작한다.

```env
LLM_ENRICHMENT_MODE="content"
LOCAL_LLM_BACKEND="ollama"
LOCAL_LLM_CONTENT_MODEL_ID="hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0"
LLM_CONTENT_MAX_NEW_TOKENS="256"
LLM_CONTENT_BATCH_SIZE="1"
LLM_REQUEST_TIMEOUT_SECONDS="60"
```

---

## 3. Client 구조

현재 구현은 `src/modules/assembly/stages/enrichment` 아래에 있다.

| client                       | 용도                                                      |
|------------------------------|---------------------------------------------------------|
| `LocalTransformersLLMClient` | Hugging Face transformers로 로컬 모델을 직접 로딩한다.              |
| `OllamaLLMClient`            | Ollama native `/api/chat` endpoint를 호출한다.               |
| `OpenAICompatibleLLMClient`  | llama.cpp 등 OpenAI-compatible local server 호환 경로로 남겨둔다. |

### 3.1 transformers backend

transformers backend는 다음 흐름으로 동작한다.

1. `AutoTokenizer`, `AutoModelForCausalLM`으로 task별 모델을 로딩한다.
2. chat template이 있으면 `apply_chat_template`을 사용한다.
3. Qwen3처럼 thinking mode를 지원하는 tokenizer에서는 `enable_thinking=False`를 시도한다.
4. 생성 결과에서 JSON 객체만 파싱한다.

2GB VRAM 노트북에서는 이 경로가 OOM이 날 수 있다. 이 경우 Ollama backend를 사용한다.

### 3.2 Ollama backend

Ollama backend는 OpenAI-compatible endpoint 대신 native `/api/chat`을 사용한다.

요청 본문은 다음 특징을 가진다.

| 필드                    | 의미                         |
|-----------------------|----------------------------|
| `model`               | `hf.co/...` 형식의 GGUF 모델 ID |
| `messages`            | system/user prompt         |
| `think=false`         | Qwen3 thinking 출력을 끈다.     |
| `format`              | Ollama JSON schema         |
| `stream=false`        | 전체 응답을 한 번에 받는다.           |
| `options.num_predict` | task별 token 제한             |

Ollama의 `format` schema는 Ollama native endpoint에서 JSON 출력을 안정화하기 위한 장치다. transformers backend에서는 같은 schema를 직접 전달하지 않고, prompt와 JSON parser로 출력 형식을 제한한다.

Ollama 응답이 JSON으로 파싱되지 않으면 token 수를 늘려 한 번 재시도한다. HTTP 404처럼 모델이 없어서 실패하는 경우에는 status, model, response excerpt를 warning에 남긴다.

---

## 4. Semantic Enrichment

semantic 단계는 text block을 대상으로 다음 후보를 수집한다.

| 후보        | 예                        |
|-----------|--------------------------|
| 번호형 제목 후보 | `1.2 범위 및 제약사항`          |
| 짧은 제목 후보  | 문서 상단의 굵거나 짧은 문장         |
| 캡션 후보     | `표 1`, `Table 2`, `그림 3` |
| note 후보   | `주:`, `비고`, `Source:`    |

LLM 응답은 다음 형태를 기대한다.

```json
{
  "semantic_decisions": [
    {
      "id": "block_id",
      "kind": "heading",
      "heading_level": 2,
      "confidence": 0.82
    }
  ],
  "caption_links": [
    {
      "caption_id": "caption_block_id",
      "target_id": "table_or_figure_id",
      "confidence": 0.78
    }
  ]
}
```

semantic 결과는 LLM 판단만으로 적용하지 않는다. rule decision과 병합하고, 알 수 없는 block id나 잘못된 caption target은 warning으로 남긴 뒤 무시한다.

### 4.1 번호형 제목과 리스트 구분

다음 문장은 heading 후보가 될 수 있다.

```text
1.2 범위 및 제약사항
```

하지만 다음 문장은 문맥상 list item일 수 있다.

```text
5. 사용자는 결과값을 확인한다.
```

따라서 숫자 패턴 하나만으로 heading을 만들지 않는다. 현재 구현은 text 길이, 단어 수, 문장 부호, block label, page 통계, 주변 구조를 함께 사용한다.

---

## 5. Content Enrichment

content 단계는 구조 조립이 끝난 뒤 section title, paragraph, list item을 대상으로 실행한다.

목표는 줄 병합 과정에서 생긴 띄어쓰기 오류를 보정하는 것이다.

```text
함수까 지 -> 함수까지
```

LLM 응답은 다음처럼 단순한 repair 목록만 받는다.

```json
{
  "repairs": [
    {
      "node_id": "paragraph_1",
      "text": "보정된 텍스트"
    }
  ]
}
```

content repair에서는 confidence를 핵심 판단 기준으로 쓰지 않는다. 모델이 예시 confidence를 그대로 복사하는 일이 있었기 때문에, 현재는 `node_id`와 `text`가 맞는지를 먼저 본다.

### 5.1 보존 검증

content는 원문 문자를 바꾸면 안 된다. 따라서 보정 전후의 `non_space_signature`를 비교한다.

| 원문                    | 모델 응답                | 처리          |
|-----------------------|----------------------|-------------|
| `함수까 지`               | `함수까지`               | 적용 가능       |
| `관 련`                 | `관 레`                | 문자 변경이므로 폐기 |
| `보안팀 (취약점 검토 및 펜테스트)` | `보안팀 (취약점 검토 및 펜테스트` | 괄호 누락이므로 폐기 |

공백을 과도하게 제거하는 응답도 폐기한다.

```text
본문서는 웹 기반 계산기 애플리케이션의 기능적 요구사항을 정의하기 위해 작성되었습니다.
본문서는웹기반계산기애플리케이션의기능적요구사항을정의하기위해작성되었습니다.
```

이 방식은 적용률을 낮출 수 있지만, 잘못된 수정이 최종 Markdown에 들어가는 것을 막는다.

### 5.2 문서별 강제 규칙 제외

특정 테스트 문서에만 맞는 강제 치환 규칙은 넣지 않는다. 예를 들어 `관 련 -> 관련` 같은 규칙은 현재 문서에서는 맞을 수 있지만, 다른 문서에서는 단어 경계가 달라질 수 있다.

content 보정은 가능한 한 범용 규칙으로 유지한다.

---

## 6. Logging과 Metadata

semantic과 content는 처리 결과를 console log와 document metadata에 남긴다.

semantic summary 예시는 다음 항목을 포함한다.

| 항목                           | 의미                          |
|------------------------------|-----------------------------|
| `eligible_candidate_count`   | semantic 후보가 될 수 있는 block 수 |
| `llm_candidate_count`        | 실제 LLM에 보낸 후보 수             |
| `semantic_batch_size`        | batch 크기                    |
| `decision_count`             | LLM/rule 병합 후 decision 수    |
| `applied_decision_count`     | 실제 적용된 semantic decision 수  |
| `applied_caption_link_count` | 실제 적용된 caption link 수       |
| `failed_batch_count`         | 실패한 batch 수                 |

content summary 예시는 다음 항목을 포함한다.

| 항목                         | 의미                     |
|----------------------------|------------------------|
| `llm_candidate_count`      | content repair 후보 수    |
| `batch_count`              | LLM batch 수            |
| `parsed_count`             | JSON에서 파싱된 repair 수    |
| `matched_count`            | node id가 매칭된 repair 수  |
| `unchanged_count`          | 원문 그대로 반환된 repair 수    |
| `applied_count`            | 실제 적용된 repair 수        |
| `discarded_count`          | 보존 검증 실패로 폐기된 repair 수 |
| `applied_repair_samples`   | 적용 예시                  |
| `discarded_repair_samples` | 폐기 예시                  |

---

## 7. 운영 가이드

### 7.1 기본값

가정용 데스크탑 GPU에서는 transformers backend를 기본 경로로 둔다.

```env
LOCAL_LLM_BACKEND="transformers"
LOCAL_LLM_SEMANTIC_MODEL_ID="Qwen/Qwen3-0.6B"
LOCAL_LLM_CONTENT_MODEL_ID="Qwen/Qwen3-0.6B"
```

2GB VRAM 노트북에서는 Ollama backend를 사용한다.

```env
LOCAL_LLM_BACKEND="ollama"
LOCAL_LLM_SEMANTIC_MODEL_ID="hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0"
LOCAL_LLM_CONTENT_MODEL_ID="hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0"
```

### 7.2 권장 batch

| task     | transformers | Ollama |
|----------|-------------:|-------:|
| semantic |            8 |     32 |
| content  |          1~8 |    1~2 |

semantic은 후보 수가 비교적 적고 출력도 짧으므로 batch를 크게 잡을 수 있다. content는 후보별 원문 길이가 길고 모델이 원문을 그대로 반환하는 경향이 있어 작게 시작한다.

### 7.3 timeout

현재 기본 timeout은 60초다.

content 응답이 60초를 넘으면 정상 보정보다 반복 생성, JSON 불안정, 과도한 출력으로 빠졌을 가능성이 크다. 이 경우 batch size나 max token을 줄여 재시도한다.

---

## 8. 한계와 다음 개선

현재 content 보정은 보수적으로 동작하기 때문에 applied 수가 낮게 나올 수 있다. 이는 의도된 안전장치지만, 띄어쓰기 보정 품질을 높이려면 다음 개선이 필요하다.

1. 문서별 강제 규칙이 아닌 범용 한국어 spacing 후보 탐지 개선
2. LLM 전용 prompt보다 작은 한국어 교정 모델 또는 형태소 기반 보조 로직 검토
3. content 후보를 너무 긴 문단이 아니라 spacing suspect span 중심으로 줄이는 방식 검토
4. semantic은 번호형 제목과 번호형 리스트를 구분하는 layout feature를 추가 측정
5. 동일 입력으로 후보 모델을 반복 측정해 elapsed, parsed, applied, discarded를 비교
