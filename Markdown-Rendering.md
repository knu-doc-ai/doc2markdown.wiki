# Markdown Rendering

> 현재 구현 기준의 Markdown Rendering 단계 레퍼런스다. 입력 구조는 [[Document Assembly]], 전체 실행 흐름은 [[Markdown Generator]]와 [[Pipeline Design]]을 참조한다.

---

## 1. 역할

Markdown Rendering은 `AssemblyResult(stage="validated")`를 받아 최종 Markdown 문자열과 render report를 만든다. 이 단계는 reading order, heading level, caption link, table OCR을 다시 판단하지 않는다.

현재 공개 진입점은 `src/modules/rendering/service.py`의 `MarkdownRenderer`다.

| API | 역할 |
|---|---|
| `MarkdownRenderer.render(assembly_result)` | 입력 계약을 검증하고 MarkdownRenderResult 생성 |
| `MarkdownRenderer.save(render_result, output_dir, ...)` | `output.md`와 `render_report.json` 저장 |

---

## 2. 입력 계약

`render()`는 다음 둘 중 하나만 받는다.

| 입력 | 설명 |
|---|---|
| `AssemblyResult` | `metadata.stage == "validated"`여야 함 |
| serialized dict | `assembly_result.json`처럼 직렬화된 AssemblyResult dict |

입력 dict는 `modules.assembly.serialization.assembly_result_from_dict()`로 dataclass 구조로 복원된다. stage가 `validated`가 아니면 `ValueError`를 발생시킨다.

---

## 3. 출력 계약

`render()`의 반환값은 `MarkdownRenderResult`다.

| 필드 | 설명 |
|---|---|
| `markdown` | 최종 Markdown 본문 문자열 |
| `warnings` | 렌더링 중 발생한 warning 목록 |
| `stats` | 입력/출력 block, placeholder, fallback, cleanup 통계 |

`save()`는 다음 파일을 저장하고 path dict를 반환한다.

| 파일 | 설명 |
|---|---|
| `output.md` | image path가 저장 위치 기준 상대 경로로 재작성된 Markdown |
| `render_report.json` | `MarkdownRenderResult` 전체 직렬화 결과 |

---

## 4. 렌더링 흐름

구현 흐름은 다음과 같다.

1. `normalize_render_input()`으로 입력을 `AssemblyResult`로 정규화한다.
2. `require_validated_assembly()`로 stage 계약을 검증한다.
3. `build_render_context()`로 caption/note lookup map을 만든다.
4. `result.document.children`를 순서대로 순회한다.
5. node 타입별 Markdown block을 만든다.
6. `finalize_markdown()`으로 줄 끝 공백, 중복 빈 줄, 앞뒤 빈 줄을 정리한다.
7. `build_markdown_render_stats()`로 통계를 만든다.

렌더러의 기준 sequence는 `document.children`다. `document.sections`만 단독으로 다시 해석하지 않는다.

---

## 5. Node별 출력 정책

| Node | 구현 동작 |
|---|---|
| `SectionNode` | title이 있으면 `#`~`####` heading 출력 후 children 렌더링 |
| `ParagraphGroup` | `text`를 일반 문단으로 출력 |
| `ListGroup` | ordered면 `1.`, 아니면 `-` marker 사용 |
| `TableRef` | markdown 우선, 없으면 crop image, 둘 다 없으면 placeholder |
| `FigureRef` | `asset_path` 또는 `metadata.crop_path` image 출력, 없으면 placeholder |
| `NoteRef` | attached note 중복 출력 방지, standalone note는 blockquote 출력 |

지원하지 않는 node type은 출력하지 않고 `unsupported_node_type` warning을 남긴다.

---

## 6. Table 정책

현재 table 렌더링은 복잡도 분류를 하지 않는다. 입력 metadata에 있는 값을 보수적으로 사용한다.

우선순위:

1. `table_ref.metadata.markdown`이 있으면 그대로 Markdown table block으로 출력한다.
2. markdown이 없고 `metadata.crop_path`가 있으면 image fallback을 출력한다.
3. 둘 다 없으면 `[TABLE PLACEHOLDER: {table_id}]`를 출력한다.

caption과 attached note는 table block 뒤에 붙인다.

```markdown
| A |
| --- |
| 1 |

*Table 1 caption*

attached note
```

image fallback 예:

```markdown
![Table p1_table_7](assets/table.png)
```

---

## 7. Figure와 Note 정책

Figure는 `figure_ref.asset_path`를 우선 사용하고, 없으면 `figure_ref.metadata.crop_path`를 사용한다. 둘 다 없으면 placeholder를 출력한다.

caption은 `caption_id`로 `ordered_elements`에서 찾아 한 줄 italic text로 출력한다.

attached note는 `note_ids`와 `target_id` map을 합쳐 중복 없이 출력한다. 이미 table/figure 아래에서 출력된 note는 root `NoteRef` 위치에서 다시 출력하지 않는다.

standalone note는 blockquote로 출력한다.

```markdown
> 주) 모바일 기준 최소 터치 영역은 44px 이상으로 권장한다.
```

---

## 8. 텍스트와 공백 정리

렌더링 텍스트 처리는 `src/modules/rendering/markdown/text.py`와 `cleanup.py`에 있다.

- heading/caption은 single-line text로 정리한다.
- paragraph/list body는 block syntax 오인을 줄이기 위해 앞쪽 `#`, `>`, thematic break 유사 문자열을 escape한다.
- heading level은 1~4 범위로 제한한다.
- list indent는 `ListGroupItem.metadata.indent_level`을 사용한다.
- 최종 Markdown은 CRLF를 LF로 통일하고 trailing whitespace와 중복 빈 줄을 제거한다.

현재 renderer는 table cell 내부 `|`를 재가공하지 않는다. table markdown은 table extraction 결과를 신뢰해 그대로 출력한다.

---

## 9. Asset path 저장 정책

렌더링 중에는 path separator만 `/`로 정규화한다. 저장 단계에서는 `rewrite_image_paths_for_output()`이 image path를 `output.md` 위치 기준 상대 경로로 다시 쓴다.

절대 경로, workspace 상대 경로, `src/` 상대 경로를 모두 고려한다. URL 형태의 image path는 그대로 둔다.

---

## 10. Warning과 Stats

대표 render warning:

| 코드 | 의미 |
|---|---|
| `unsupported_node_type` | 지원하지 않는 node type |
| `empty_heading` | section title이 비어 heading 생략 |
| `empty_paragraph` | paragraph text가 비어 출력 생략 |
| `empty_list_item` | list item text가 비어 출력 생략 |
| `empty_note` | note text가 비어 출력 생략 |
| `table_crop_fallback` | table markdown이 없어 crop image 출력 |
| `table_placeholder` | table markdown/crop 모두 없어 placeholder 출력 |
| `figure_placeholder` | figure asset/crop 모두 없어 placeholder 출력 |

`RenderStats.metadata.render_report`에는 cleanup 통계, placeholder 수, table fallback 수, warning code count가 포함된다.

---

## 11. 현재 구현 밖

- 독립 `DocumentIR`를 입력으로 받지 않는다. 렌더러는 `AssemblyResult`를 직접 소비한다.
- HTML fallback은 현재 활성 구현이 아니다.
- simple/complex/extreme table 정책 분기는 현재 활성 구현이 아니다.
- table cell escape와 table markdown 재정렬은 현재 렌더러 책임이 아니다.
- OCR 텍스트 보정은 rendering 단계가 아니라 Assembly enrichment 또는 upstream 단계의 책임이다.

---

## 12. 파이프라인 연동

`DocumentToMarkdownPipeline.run()`은 assembly 이후 다음을 실행한다.

```python
markdown_result = self.renderer.render(result["assembly_result"])
saved_paths = self.renderer.save(markdown_result, output_dir=output_dir)
```

최종 `pipeline_result.json`에는 serialized `markdown_result`와 `saved_paths`가 포함된다.

---

## 13. 테스트 기준

주요 회귀 테스트는 `tests/test_markdown_rendering.py`에 있다.

검증 항목:

- body text leading Markdown syntax escape
- non-validated stage 거부
- serialized AssemblyResult dict 입력 허용
- static `MarkdownRenderer.render()` 호출 계약
- table caption/note 중복 방지
- table crop fallback과 placeholder warning
- figure placeholder warning
- 저장 시 image path 상대 경로 재작성
