# Pipeline Design

> 현재 코드 기준의 PDF-to-Markdown 전체 파이프라인 개요다. 실행 진입점은 [[Markdown Generator]], Assembly 계약은 [[Document Assembly]], 최종 Markdown 출력은 [[Markdown Rendering]]을 참조한다.

---

## 1. 목표

doc2markdown 파이프라인은 PDF 문서를 layout-aware Markdown으로 변환한다. 현재 구현은 시각 객체 감지, OCR/text extraction, table markdown extraction, structure assembly, markdown rendering을 분리한다.

핵심 원칙:

- upstream 결과를 가능한 한 보존한다.
- 구조 판단은 Assembly에서 끝낸다.
- Rendering은 구조를 다시 추론하지 않는다.
- table markdown이 없으면 crop image fallback으로 의미 손실을 줄인다.
- LLM 보강은 선택 사항이며 실패해도 baseline pipeline을 유지한다.

---

## 2. End-to-end 흐름

```text
PDF
  -> FilePreProcessor
  -> LayoutAnalyzer
  -> TextExtractor
  -> TableExtractor
  -> DocumentAssembler
  -> MarkdownRenderer
  -> output.md + render_report.json
```

각 단계 산출물은 `data/output/{file_stem}/` 아래에 저장된다.

| 단계 | 저장 파일 |
|---|---|
| Text extraction | `metadata.json` |
| Table extraction | `table_results.json` |
| Assembly | `assembly_result.json` |
| Rendering | `output.md`, `render_report.json` |
| Pipeline summary | `pipeline_result.json` |

---

## 3. 실행 모드

| 실행 | 설명 |
|---|---|
| `run_until_assembly(file_path)` | Rendering 전까지 실행하고 Assembly 결과 저장 |
| `run(file_path, render_markdown=True)` | 전체 변환 실행 |
| `run(file_path, render_markdown=False)` | Assembly까지만 실행하되 pipeline result 형태 유지 |

FastAPI endpoint는 `run()` 결과에서 `markdown_result.markdown`을 추출하고, Markdown image link에 대응하는 image 파일을 base64 payload로 추가한다.

---

## 4. Assembly와 Rendering 경계

Assembly는 다음을 책임진다.

- layout/table output adapter
- table markdown과 layout table ref 연결
- text/geometry normalization
- section, paragraph, list, table, figure, note 구조 조립
- caption/note attachment
- relation/warning validation

Rendering은 다음을 책임진다.

- `document.children` 순서대로 Markdown block 생성
- heading/list/paragraph/table/figure/note 출력
- table markdown/crop/placeholder fallback
- attached note 중복 출력 방지
- 최종 공백 cleanup
- image path 상대 경로 재작성
- render warning/stat report 저장

---

## 5. LLM 보강 위치

LLM 보강은 `DocumentAssembler.build_from_outputs_with_trace()`에서만 연결된다.

- `semantic`: `normalized` 이후, `StructureAssembler` 이전
- `content`: `structure_assembled` 이후, `AssemblyValidator` 이전

상세 설정과 보존 검증은 [[LLM Enrichment Implementation]]을 참조한다.

---

## 6. 현재 보류된 설계

독립 `DocumentIR` Builder는 현재 활성 pipeline에 포함되지 않는다. 현재 `MarkdownRenderer`는 `AssemblyResult(stage="validated")` 또는 serialized dict를 직접 입력으로 받는다.

후속 포맷 확장이나 HTML renderer가 필요해지면 [[IR Builder]] 설계를 재검토한다.
