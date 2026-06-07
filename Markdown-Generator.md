# Markdown Generator

> 현재 구현 기준의 문서-to-Markdown 실행 진입점이다. 세부 구조 조립은 [[Document Assembly]], 최종 출력 정책은 [[Markdown Rendering]], 전체 흐름 요약은 [[Pipeline Design]]을 참조한다.

---

## 1. 역할

Markdown Generator는 `src/pipeline.py`의 `DocumentToMarkdownPipeline`이 담당한다. 입력 PDF를 받아 전처리, 레이아웃 분석, 텍스트 추출, 표 Markdown 변환, Assembly, Rendering을 순서대로 실행한다.

현재 public 실행 메서드는 두 가지다.

| API | 역할 |
|---|---|
| `run_until_assembly(file_path)` | Assembly까지 실행하고 중간 산출물 저장 |
| `run(file_path, render_markdown=True)` | 전체 파이프라인 실행, Markdown과 report 저장 |

---

## 2. 6단계 실행 흐름

| 단계 | 구현 컴포넌트 | 주요 산출물 |
|---|---|---|
| 1. 입력 전처리 | `FilePreProcessor` | page image/temp payload |
| 2. 레이아웃 분석 | `LayoutAnalyzer` | page별 layout element와 crop path |
| 3. 텍스트 추출 | `TextExtractor` | OCR/text가 채워진 layout result |
| 4. 표 Markdown 변환 | `TableExtractor` | table별 markdown 또는 fallback metadata |
| 5. Assembly IR build + LLM enrich | `DocumentAssembler` | `AssemblyResult(stage="validated")` |
| 6. Markdown rendering | `MarkdownRenderer` | `output.md`, `render_report.json` |

단계 5의 LLM 보강은 선택 사항이다. 기본값은 `LLM_ENRICHMENT_MODE=baseline`이며, 보강이 꺼져도 Assembly와 Rendering은 동작한다.

---

## 3. 저장 산출물

기본 출력 디렉터리는 `data/output/{file_stem}/`이다. LLM enrichment가 켜진 경우 `data/output/{file_stem}/llm_enrichment/{mode}/` 아래에 저장된다.

| 파일 | 생성 시점 | 내용 |
|---|---|---|
| `metadata.json` | text extraction 이후 | text가 포함된 layout result |
| `table_results.json` | table extraction 이후 | table markdown, crop path, extraction error |
| `assembly_result.json` | assembly 이후 | serialized `AssemblyResult` |
| `output.md` | rendering 이후 | 최종 Markdown 문서 |
| `render_report.json` | rendering 이후 | `MarkdownRenderResult`와 warning/stat |
| `pipeline_result.json` | 전체 실행 종료 | 전체 단계 결과와 저장 path |

---

## 4. 주요 설정

### 4.1 Table extraction

| 환경변수 | 기본값 | 설명 |
|---|---|---|
| `TABLE_EXTRACTION_MODE` | `direct` | `modules.Table_to_markdown.TableExtractor` 직접 실행 여부 |
| `TABLE_EXTRACTION_ENABLED` | `true` | false면 table extraction을 건너뛰고 fallback metadata 사용 |
| `TABLE_EXTRACTION_FORCE_FALLBACK` | `false` | true면 강제로 extraction을 건너뜀 |

table extraction을 건너뛰면 `table_results.json`에는 `extraction_error`가 남고, Rendering은 table markdown 대신 crop image fallback을 사용할 수 있다.

### 4.2 LLM enrichment

| 환경변수 | 값 |
|---|---|
| `LLM_ENRICHMENT_MODE` | `baseline`, `semantic`, `content`, `all` |
| `LOCAL_LLM_BACKEND` | `transformers`, `ollama`, `openai`, `openai-compatible` |
| `LOCAL_LLM_SEMANTIC_MODEL_ID` | semantic task 모델 |
| `LOCAL_LLM_CONTENT_MODEL_ID` | content repair task 모델 |

자세한 설정은 [[LLM Enrichment Implementation]]을 참조한다.

---

## 5. API 응답과 UI 연동

`main.py`의 `/convert` endpoint는 pipeline 결과의 `markdown_result.markdown`을 읽고, Markdown image link에 대응하는 local image를 base64로 묶어 반환한다.

응답 형태:

```json
{
  "status": "success",
  "markdown": "...",
  "images": [
    {"filename": "figure.png", "data": "<base64>"}
  ]
}
```

---

## 6. 책임 경계

- Markdown Generator는 단계 실행과 산출물 저장을 조율한다.
- Assembly 구조 판단은 [[Document Assembly]]가 담당한다.
- Markdown 문자열 생성과 image path 재작성은 [[Markdown Rendering]]이 담당한다.
- Table cell 복원과 table markdown 생성은 [[Table Extraction]]이 담당한다.
- 독립 `DocumentIR` Builder는 현재 활성 파이프라인에 포함되지 않는다.
