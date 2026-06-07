# LLM Model Research

> 본 페이지는 doc2markdown의 로컬 LLM 후처리 모델 선정 기준과 실험 결과를 정리한다.  
> 실제 구현 방식은 [[LLM Enrichment Implementation]], 표 Markdown 이해도 검증은 [[Markdown Table LLM Test]]를 참조한다.

---

## 1. 목적

doc2markdown의 LLM 후처리는 전체 문서를 새로 작성하는 역할이 아니라, Assembly 과정에서 애매하게 남는 구조와 텍스트를 보수적으로 보정하는 역할을 맡는다.

주요 목표는 다음과 같다.

1. 제목, 캡션, 주석 후보의 semantic 분류 보정
2. OCR 또는 줄 병합 과정에서 생긴 한국어 띄어쓰기 오류 보정
3. 로컬 환경에서 실행 가능한 오픈웨이트 모델 사용
4. 원문 문자를 임의로 바꾸지 않는 보수적 후처리

LG전자 산학협력 프로젝트 요구사항상 운영 기준은 로컬 실행이다. 따라서 외부 상용 API는 성능 비교 참고 대상으로만 볼 수 있고, 실제 파이프라인 기본값은 로컬 오픈웨이트 모델을 기준으로 둔다.

---

## 2. 모델 선정 기준

| 기준          | 설명                                                                |
|-------------|-------------------------------------------------------------------|
| 로컬 실행 가능성   | 사내/개발 PC에서 외부 API 없이 실행 가능해야 한다.                                  |
| 라이선스        | 모델 카드에서 허용 라이선스를 확인할 수 있어야 한다.                                    |
| 한국어 처리      | 한국어 문서의 제목, 본문, OCR 띄어쓰기 오류를 어느 정도 다룰 수 있어야 한다.                   |
| JSON 안정성    | semantic/content 후처리 결과를 JSON으로 안정적으로 반환해야 한다.                    |
| 처리 시간       | 문서 후처리 단계이므로 수십 개 후보를 지나치게 오래 처리하면 기본값으로 부적합하다.                   |
| 저사양 대응      | 2GB VRAM 노트북에서는 transformers 직접 로딩이 어려울 수 있으므로 GGUF 양자화 경로가 필요하다. |
| 가정용 데스크탑 대응 | 일반적인 개발용 데스크탑 GPU에서는 transformers backend를 기본 경로로 유지한다.           |

---

## 3. 실측 결과

아래 표는 현재 프로젝트 테스트 과정에서 확인한 로그 기반 결과만 정리한다. 값이 없는 항목은 `미기록`으로 남긴다.

| 모델                                      | backend | 환경           | mode     | batch / token 설정                      | 후보/시도 | 결과                                | elapsed |
|-----------------------------------------|---------|--------------|----------|---------------------------------------|------:|-----------------------------------|--------:|
| `hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0`   | Ollama  | 2GB VRAM 노트북 | semantic | `batch_size=1`, `max_new_tokens=128`  |   29개 | 정상 실행                             |  26.70s |
| `hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0`   | Ollama  | 2GB VRAM 노트북 | semantic | `batch_size=32`, `max_new_tokens=128` |   29개 | 적용 품질은 0.6B와 큰 차이 없음.             | 132.41s |
| `hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0`   | Ollama  | 2GB VRAM 노트북 | content  | `batch_size=1`, `max_new_tokens=256`  |   42개 | 정상 실행. 개별 평균 1.23s                |  51.66s |
| `hf.co/ggml-org/Qwen3-1.7B-GGUF:Q4_K_M` | Ollama  | 2GB VRAM 노트북 | content  | `batch_size=1`, `max_new_tokens=256`  |   42개 | 적용 품질은 0.6B와 큰 차이 없음. 개별 평균 7.84s | 329.43s |
| `hf.co/ibm-granite/granite-3.3-2b-instruct-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | semantic | `batch_size=8`, `max_new_tokens=128` | 29개 | LLM batch 4/4 실패. rule decision 7건만 적용 | 240.30s |
| `hf.co/nitsuai/TinyLlama-1.1B-Chat-v1.0-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | semantic | `batch_size=8`, `max_new_tokens=128` | 29개 | LLM 응답은 왔지만 실적용은 rule decision 7건. caption link 적용 0건 | 67.58s |
| `hf.co/bartowski/SmolLM2-1.7B-Instruct-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | semantic | `batch_size=8`, `max_new_tokens=128` | 29개 | LLM batch 4/4 실패, JSON parse failure 3건. rule decision 7건만 적용 | 218.06s |
| `hf.co/ibm-granite/granite-3.3-2b-instruct-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | content | `batch_size=1`, `max_new_tokens=256` | 42개 | parsed 42, matched 42, applied 6, discarded 11. 개별 평균 4.94s | 207.31s |
| `hf.co/nitsuai/TinyLlama-1.1B-Chat-v1.0-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | content | `batch_size=1`, `max_new_tokens=256` | 42개 | parsed 36, matched 6, applied 0, failed 11. 개별 평균 18.06s | 758.42s |
| `hf.co/bartowski/SmolLM2-1.7B-Instruct-GGUF:Q4_K_M` | Ollama | 2GB VRAM 노트북 | content | `batch_size=1`, `max_new_tokens=256` | 42개 | parsed 38, matched 37, applied 1, discarded 2. 개별 평균 15.18s | 637.41s |

### 3.1 관찰 내용

- `Qwen/Qwen3-0.6B`는 모델 크기만 보면 작지만, transformers로 직접 올릴 때 PyTorch 로딩, 긴 prompt, KV cache 때문에 2GB VRAM을 초과했다.
- Ollama + GGUF 양자화 모델은 같은 노트북에서도 실행 가능했다.
- `Qwen3-0.6B-GGUF:Q4_0`은 content 42개 후보를 51.66초에 처리해, 같은 문서 기준 1.7B보다 약 6.4배 빨랐다.
- `Qwen3-1.7B-GGUF:Q4_K_M`은 content 보정에서 시간이 크게 늘었지만, 현재 테스트 문서에서는 적용 품질이 크게 개선되지 않았다.
- `Granite 3.3 2B`는 content에서 적용 6건으로 비-Qwen 후보 중 가장 좋은 결과를 냈지만, Qwen3 0.6B보다 약 4배 느리고 폐기 11건이 발생했다.
- `TinyLlama 1.1B`는 실행은 가능했지만 content에서 JSON 실패 11건, 적용 0건으로 한국어 띄어쓰기 보정에 부적합했다.
- `SmolLM2 1.7B`는 JSON은 비교적 안정적이었으나 content 적용 1건에 그쳤고 처리 시간이 길었다.
- content 보정은 모델 크기보다 prompt, batch size, 보존 검증 로직의 영향이 컸다.

---

## 4. 결과물 비교

### 4.1 Semantic 보정

초기 pipeline에서는 다음과 같은 번호형 제목이 일반 텍스트로 남는 사례가 있었다.

```markdown
1.2 범위 및 제약사항
```

semantic 보정의 목표는 이런 후보를 문서 구조에 맞게 heading으로 승격하는 것이다.

```markdown
## 1.2 범위 및 제약사항
```

단, 모든 번호형 문장을 heading으로 보면 안 된다. 예를 들어 본문 안의 단순 번호형 리스트는 heading이 되면 안 된다.

```markdown
5. 사용자는 결과값을 확인한다.
```

따라서 현재 구현은 숫자 패턴만 보지 않고, 블록 길이, 문장 부호, 레이아웃 힌트, 주변 구조를 함께 본다.

### 4.2 Content 보정

content 보정에서 기대한 좋은 보정 예시는 다음과 같다.

```text
함수까 지 -> 함수까지
```

반대로 모델이 원문 문자를 바꾸는 사례도 있었다.

```text
관 련 -> 관 레
```

이 경우 공백을 제외한 문자 시그니처가 달라지므로 현재 파이프라인은 결과를 폐기한다.

괄호나 문장 끝 문자를 누락하는 응답도 폐기 대상이다.

```text
보안팀 (취약점 검토 및 펜테스트) -> 보안팀 (취약점 검토 및 펜테스트
```

공백을 전부 제거하는 과도한 보정도 적용하지 않는다.

```text
본문서는 웹 기반 계산기 애플리케이션의 기능적 요구사항을 정의하기 위해 작성되었습니다.
본문서는웹기반계산기애플리케이션의기능적요구사항을정의하기위해작성되었습니다.
```

content 후처리는 "많이 고치는 것"보다 "틀린 수정은 적용하지 않는 것"을 우선한다.

---

## 5. 후보 모델 검토

아래 표는 후보 검토와 실측 요약을 함께 정리한다. 실측한 모델은 위 표의 동일 문서, 동일 Ollama 환경 결과를 기준으로 판단한다. 실측하지 않은 모델의 시간과 성공률은 동일 입력으로 측정한 뒤 실측 표로 옮겨야 한다.

| 모델                                                                                                  | 라이선스                                   | semantic 결과/예상                                           | content 결과/예상                                    | 현재 판단                            |
|-----------------------------------------------------------------------------------------------------|----------------------------------------|-------------------------------------------------------|-----------------------------------------------|----------------------------------|
| [`Qwen/Qwen3-0.6B`](https://huggingface.co/Qwen/Qwen3-0.6B)                                         | Apache-2.0                             | transformers 2GB VRAM에서는 OOM 가능. 데스크탑 GPU에서는 측정 가능 예상 | transformers 2GB VRAM에서는 측정 불가 예상             | 기본 transformers 모델. 저사양은 GGUF 사용 |
| [`ggml-org/Qwen3-0.6B-GGUF`](https://huggingface.co/ggml-org/Qwen3-0.6B-GGUF)                       | 원 모델 기준 Apache-2.0, 변환본 metadata 확인 필요 | 실측 26.70s(`batch_size=1`), 132.41s(`batch_size=32`)             | 실측 51.66s, 1.23s/item                         | 저사양 로컬 기본 후보                     |
| [`ggml-org/Qwen3-1.7B-GGUF`](https://huggingface.co/ggml-org/Qwen3-1.7B-GGUF)                       | 원 모델 기준 Apache-2.0, 변환본 metadata 확인 필요 | 측정 가능하나 0.6B보다 느릴 예상                                  | 실측 329.43s, 7.84s/item                        | 품질 개선 대비 시간이 길어 기본값 제외           |
| [`Qwen/Qwen2.5-0.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)                   | Apache-2.0                             | GGUF 사용 시 0.6B와 비슷하거나 약간 빠를 예상                        | GGUF 기준 40~60s 예상. transformers 2GB는 측정 불가 가능 | Qwen3 0.6B 대체 후보, JSON 안정성 확인 필요 |
| [`ibm-granite/granite-3.3-2b-instruct`](https://huggingface.co/ibm-granite/granite-3.3-2b-instruct) | Apache-2.0 | semantic LLM batch는 모두 실패. rule decision만 적용 | 실측 207.31s, 4.94s/item. applied 6, discarded 11 | 비-Qwen 중 content 품질은 가장 좋지만 기본값으로는 느림 |
| [`TinyLlama/TinyLlama-1.1B-Chat-v1.0`](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)   | Apache-2.0                             | 실측 67.58s. 응답은 왔지만 실적용은 rule decision 중심                 | 실측 758.42s, 18.06s/item. applied 0, failed 11       | 실행 가능하지만 한국어 content 보정에는 부적합      |
| [`HuggingFaceTB/SmolLM2-1.7B-Instruct`](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct) | Apache-2.0                             | 실측 218.06s. LLM batch 실패와 JSON parse failure 발생              | 실측 637.41s, 15.18s/item. applied 1                | JSON은 TinyLlama보다 안정적이나 느리고 적용률 낮음 |
| [`microsoft/Phi-3.5-mini-instruct`](https://huggingface.co/microsoft/Phi-3.5-mini-instruct)         | MIT                                    | 2GB VRAM 노트북에서는 측정 불가 예상                              | 2GB VRAM 노트북에서는 측정 불가 예상                      | 성능 후보지만 저사양 로컬 기본값으로 부적합         |

---

## 6. 최종 채택 이유

현재 기본값은 다음처럼 둔다.

| 환경                     | 권장 backend   | 권장 모델                                 |
|------------------------|--------------|---------------------------------------|
| 가정용 데스크탑 GPU           | transformers | `Qwen/Qwen3-0.6B`                     |
| 2GB VRAM 노트북 또는 저사양 로컬 | Ollama       | `hf.co/ggml-org/Qwen3-0.6B-GGUF:Q4_0` |

`Qwen3-1.7B-GGUF:Q4_K_M`은 더 큰 모델이지만, 현재 content 실험에서는 `Qwen3-0.6B-GGUF:Q4_0`보다 약 6.4배 오래 걸렸고 적용 결과가 크게 개선되지 않았다. 따라서 기본값으로 두지 않는다.

비-Qwen 후보 중에서는 `Granite 3.3 2B`가 content 적용 6건으로 가장 유의미했지만, semantic batch 실패와 긴 처리 시간 때문에 기본값으로 두기 어렵다. `TinyLlama`는 실행 가능성 비교군으로는 의미가 있지만 한국어 content 보정에는 부적합했고, `SmolLM2`는 안정성은 일부 보였으나 처리 시간 대비 적용률이 낮았다.

semantic은 후보 수가 30개 안팎이면 Ollama에서 `LLM_SEMANTIC_BATCH_SIZE=32`로 처리할 수 있었다. content는 모델이 원문을 그대로 반환하거나 문자를 바꾸는 비율이 있으므로 `LLM_CONTENT_BATCH_SIZE=1~2`부터 시작한다.

---

## 7. 다음 실험

1. 같은 문서 세트에서 semantic 적용률, 잘못된 heading 승격률, caption link 정확도를 측정한다.
2. content는 적용률보다 폐기 사유를 먼저 본다. 문자 변경, 괄호 누락, 공백 과삭제가 반복되면 prompt 또는 후보 수집 조건을 조정한다.
3. Qwen2.5 0.5B, Phi-3.5 mini는 동일한 입력과 동일한 JSON schema로 별도 측정 후 후보 검토 표에서 실측 표로 이동한다.
4. 한국어 띄어쓰기 전용 모델이나 규칙 기반 형태소 분석기를 content 전처리 후보로 별도 검토한다.
