# Document Assembly

> 현재 구현 기준의 Assembly 단계 레퍼런스다. 전체 실행 흐름은 [[Pipeline Design]], 최종 Markdown 출력은 [[Markdown Rendering]], 선택적 LLM 보강은 [[LLM Enrichment Implementation]]을 참조한다.

---

## 1. 역할

Document Assembly는 layout/text/table 결과를 받아 렌더러가 바로 소비할 수 있는 `AssemblyResult`를 만든다. 이 단계는 Markdown을 생성하지 않고, 문서 구조와 참조 관계를 확정한다.

현재 공개 진입점은 `src/modules/assembly/service.py`의 `DocumentAssembler`다.

| API | 역할 |
|---|---|
| `build(raw)` | raw payload를 `validated` AssemblyResult로 조립 |
| `build_from_outputs(layout_output, table_output)` | layout/table 결과를 병합해 최종 AssemblyResult 생성 |
| `build_from_outputs_with_trace(...)` | 최종 결과와 중간 stage trace를 함께 반환 |
| `build_seed(...)` | raw 입력을 `adapter_seed`로 정규화 |
| `build_normalized(...)` | `adapter_seed`를 `normalized`로 변환 |
| `build_structure(...)` | `normalized`를 `structure_assembled`로 변환 |
| `validate(...)` | `structure_assembled`를 `validated`로 마감 |

---

## 2. 입력과 출력

### 2.1 입력

실제 파이프라인에서는 `DocumentToMarkdownPipeline.run_until_assembly()`가 다음 두 값을 전달한다.

| 입력 | 생성 위치 | 설명 |
|---|---|---|
| `layout_output` | text extraction 이후 `metadata.json` payload | page, element, bbox, text, confidence, crop path 등 |
| `table_output` | table extraction 이후 `table_results.json` payload | table id, page, bbox, crop path, markdown, extraction error 등 |

`DocumentAssembler.build_from_outputs()`는 이 둘을 `modules.assembly.adapters.from_outputs()`로 넘겨 `adapter_seed`를 만든다.

### 2.2 출력

최종 출력은 `AssemblyResult(metadata.stage="validated")`다. 파이프라인은 이를 UTF-8 JSON으로 `assembly_result.json`에 저장한다.

| 필드 | 설명 |
|---|---|
| `ordered_elements` | upstream 순서를 보존한 표준 block 목록 |
| `block_relations` | `next`, `child_of`, `caption_of`, `note_of` edge 목록 |
| `document.children` | 렌더러가 순회하는 canonical root sequence |
| `document.sections` | heading 기반 section index이자 legacy view |
| `document.table_refs` | table markdown/crop/caption/note metadata 참조 |
| `document.figure_refs` | figure asset/caption metadata 참조 |
| `document.note_refs` | standalone 또는 attached note 참조 |
| `page_stats` | page width/height, median line height, body font size, column count |
| `warnings` | adapter/structure/validation/enrichment warning 목록 |
| `metadata` | stage, adapter, source, 단계별 details |

`document.children`가 Markdown Rendering의 기준 순서다. `document.sections`는 heading 탐색과 호환성 목적의 view로 유지한다.

---

## 3. Stage 계약

공식 `AssemblyStage`는 `src/modules/assembly/types.py`에 정의된 네 단계다.

| Stage | 담당 구현 | 핵심 작업 |
|---|---|---|
| `adapter_seed` | `adapters.layout`, `adapters.table`, `adapters.merge` | 외부 payload를 내부 dataclass로 정규화 |
| `normalized` | `NormalizeFilter` | text, margin, noise, page stats, ref 좌표 동기화 |
| `structure_assembled` | `StructureAssembler` | reading order, section, paragraph, list, object attachment 조립 |
| `validated` | `AssemblyValidator` | relation, caption/note link, geometry, low-confidence 검증 |

`AssemblyPipeline` trace에는 선택적으로 `semantic_enriched`, `content_enriched` key가 추가될 수 있다. 이 둘은 trace key이며 공식 `AssemblyStage` 값이 아니다. Enricher가 적용되어도 `AssemblyResult.metadata.stage`는 다음 공식 stage 계약을 유지한다.

---

## 4. 처리 흐름

### 4.1 Adapter seed

`from_layout_output()`은 layout/text payload를 `AssemblyElement`로 변환한다.

- 숫자 upstream id는 `p{page}_{kind}_{id}` 형식으로 안정화한다.
- page/id가 없으면 fallback id/page를 만들고 warning을 남긴다.
- layout element 중 `table`, `figure`, `note`는 각각 `TableRef`, `FigureRef`, `NoteRef`도 함께 만든다.
- 첫 heading 또는 첫 text block을 `document.title_candidate`로 기록한다.

`from_table_output()`은 table extraction 결과를 `TableRef`로 변환한다.

- markdown 문자열만 들어와도 table entry로 받아들인다.
- `metadata.markdown`과 `metadata.content_format="markdown"`을 보존한다.
- page/id가 없으면 fallback 값을 만들고 warning을 남긴다.

`from_outputs()`는 layout ref와 table extraction ref를 병합한다. table 연결 전략은 다음 순서로 시도한다.

1. `table_id`
2. `source_block_ids`
3. `crop_path` 또는 image path
4. 같은 page의 bbox IoU
5. 같은 page 단일 후보
6. document order fallback

병합된 table ref는 layout geometry를 유지하면서 table markdown, crop path, extraction metadata를 더한다.

### 4.2 NormalizeFilter

`NormalizeFilter.apply()`는 `adapter_seed`만 받는다.

- 텍스트 공백을 정규화한다.
- 반복 margin/header/footer 후보와 explicit margin role을 reading order에서 제외한다.
- `noise`, empty text, 짧은 low-confidence block을 필터링한다.
- page dimension과 page stats를 보정한다.
- table/figure/note ref의 page/bbox를 남은 element 기준으로 동기화한다.
- `document.metadata.normalize_filter`와 `metadata.details.normalize_filter`에 요약을 남긴다.

### 4.3 Semantic enrichment

`LLM_ENRICHMENT_MODE`가 `semantic` 또는 `all`이면 `SemanticEnricher`가 `normalized` 결과에 적용된다.

- text block의 heading/caption/note 후보를 제한적으로 재분류한다.
- caption-object link 후보를 보정한다.
- 알 수 없는 block id나 잘못된 target은 warning으로 남기고 무시한다.
- 적용 결과는 trace의 `semantic_enriched`에만 기록된다.

자세한 설정과 보존 정책은 [[LLM Enrichment Implementation]]을 참조한다.

### 4.4 StructureAssembler

`StructureAssembler.apply()`는 `normalized` 결과를 받아 문서 구조를 만든다.

- `reading_order.ensure_reading_order()`로 upstream reading order를 우선 보존한다.
- `next` relation을 생성한다.
- caption/note attachment를 table/figure ref에 반영한다.
- heading은 `SectionNode`로 만들고 section stack에 따라 tree를 구성한다.
- 연속 text block은 `ParagraphGroup`으로 묶는다.
- list item은 `ListGroup`으로 묶고 indent metadata를 보존한다.
- table/figure/note는 ref node로 `document.children`에 배치한다.
- 구조에 귀속되지 않은 table/figure ref는 root children에 보존한다.

### 4.5 Content enrichment

`LLM_ENRICHMENT_MODE`가 `content` 또는 `all`이면 `ContentEnricher`가 `structure_assembled` 결과에 적용된다.

- section title, paragraph, list item 텍스트를 후보로 삼는다.
- 한국어 띄어쓰기와 영어 hyphenation repair를 시도한다.
- 공백을 제외한 문자 signature가 바뀌는 repair는 폐기한다.
- 적용 결과는 trace의 `content_enriched`에만 기록된다.

### 4.6 AssemblyValidator

`AssemblyValidator.apply()`는 `structure_assembled` 결과를 최종 검증한다.

검증 항목:

- `next` relation 순서 일관성
- `child_of` relation 귀속 여부
- caption/note link 대상 유효성
- object ref와 layout element 연결 여부
- empty section
- bbox 누락
- low-confidence chunk

검증 결과는 기존 warnings와 병합되며, `document.metadata.validation`과 `metadata.details.validation`에 요약된다.

---

## 5. Warning 코드

대표 warning 코드는 다음과 같다.

| 코드 | 의미 |
|---|---|
| `layout_missing_id` | layout element id가 없어 fallback id 생성 |
| `layout_missing_page` | layout element page가 없어 page 1 가정 |
| `table_missing_id` | table result id가 없어 fallback id 생성 |
| `table_missing_page` | table result page가 없어 page 1 가정 |
| `orphan_caption` | object에 연결되지 않은 caption |
| `orphan_note` | object에 연결되지 않은 note |
| `orphan_table` | caption 없이 남은 table ref |
| `orphan_figure` | caption 없이 남은 figure ref |
| `empty_section` | heading 뒤 body가 없는 section |
| `relation_conflict` | relation 간 충돌 |
| `structure_orphan_block` | 구조 tree에 귀속되지 못한 block |
| `missing_geometry` | bbox 등 geometry 정보 누락 |
| `low_confidence_chunk` | 필터링 후에도 남은 저신뢰 block |
| `llm_*` | LLM enrichment 실패 또는 보존 검증 실패 |

---

## 6. 파이프라인 산출물

`DocumentToMarkdownPipeline.run_until_assembly()`는 Assembly까지 실행하고 다음 파일을 저장한다.

| 파일 | 내용 |
|---|---|
| `metadata.json` | text extraction 이후 layout/text payload |
| `table_results.json` | table crop별 markdown 또는 extraction error |
| `assembly_result.json` | serialized `AssemblyResult(stage="validated")` |

`LLM_ENRICHMENT_MODE`가 `baseline`이 아니면 출력 경로는 `data/output/{file_stem}/llm_enrichment/{mode}/` 아래로 분리된다.

---

## 7. 현재 구현 밖

- 독립 `DocumentIR` Builder는 현재 활성 파이프라인에 없다. 관련 설계 메모는 [[IR Builder]]를 참조한다.
- Assembly는 Markdown escaping, image path rewrite, placeholder 출력 정책을 처리하지 않는다. 이 책임은 [[Markdown Rendering]]에 있다.
- Assembly는 table cell 구조를 재복원하지 않는다. table markdown 생성은 [[Table Extraction]] 단계의 책임이다.

---

## 8. 테스트 기준

주요 회귀 테스트는 다음 파일에 있다.

| 테스트 | 확인 내용 |
|---|---|
| `tests/test_assembly_adapters.py` | layout/table adapter fallback, markdown table seed, column/order hint |
| `tests/test_assembly_pipeline.py` | service contract, output merge, enrichment trace 순서, stage guard |
| `tests/test_assembly_structure.py` | upstream reading order 보존 |
| `tests/test_markdown_rendering.py` | renderer 입력 계약과 assembly 결과 소비 |

권장 확인 명령:

```powershell
python -m unittest tests.test_assembly_adapters tests.test_assembly_pipeline tests.test_assembly_structure tests.test_markdown_rendering
```
