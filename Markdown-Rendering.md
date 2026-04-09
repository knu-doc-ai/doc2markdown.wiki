# Markdown Rendering

> 본 페이지는 Assembly가 만든 구조 결과를  
> 최종 Markdown으로 렌더링하는 단계를 정의한다.  
> 구조 조립은 [[Document Assembly]]를 참조한다.

> 참고: `IR Builder`는 현재 구현 범위에서 잠시 보류한다.  
> 따라서 렌더러는 당분간 Assembly 결과를 직접 입력으로 사용한다.

---

## 1. 목표

Markdown Rendering의 목표는 Assembly 결과를 입력으로 받아 다음 조건을 만족하는 Markdown을 생성하는 것이다.

1. Markdown 문법이 안정적일 것
2. 문서 계층 구조가 보존될 것
3. 단순 표는 markdown table로 표현할 것
4. 복잡 표는 의미 손실을 최소화할 것
5. figure / caption / note가 일관된 방식으로 출력될 것

이 단계는 구조를 다시 추론하지 않는다.  
구조 해석은 끝났다고 가정하고 **렌더링만 수행**한다.

---

## 2. 범위

### 2.1 포함
- `AssemblyResult(stage="validated")` 순회
- section / paragraph / list / table / figure / note 렌더링
- simple / complex / extreme table 정책 분기
- escaping / whitespace normalization
- final markdown cleanup
- asset path 삽입

### 2.2 제외
- reading order 결정
- heading level 재판단
- caption 연결 재판단
- 표 셀 구조 복원
- OCR 결과 수정

---

## 3. 입력 / 출력

### 3.1 입력

| 입력 | 설명 |
|---|---|
| `AssemblyResult(stage="validated")` | [[Document Assembly]]의 출력 |
| assets metadata | figure / table asset path 등 |
| rendering config | table policy, note style, blank line normalization 등 |

### 3.2 출력

| 출력 | 설명 |
|---|---|
| `output.md` | 최종 Markdown 문서 |
| `assets/` | figure / table asset |
| `render_report.json` | optional render warnings / stats |

---

## 4. 렌더링 원칙

### 4.1 Structure-preserving
IR의 구조를 임의로 재해석하지 않는다.

현재는 `document.children`, `document.sections`, `table_refs`, `figure_refs`, `note_refs`
등 Assembly 구조를 직접 소비하는 것을 기본 전제로 둔다.

### 4.2 Markdown-first
가능하면 순수 Markdown으로 출력한다.

### 4.3 Graceful fallback
Markdown으로 의미 보존이 어려운 경우 reference-style 또는 HTML fallback을 사용한다.

### 4.4 Deterministic rendering
같은 IR에 대해서는 가능한 한 같은 Markdown을 생성한다.

---

## 5. 노드별 렌더링 정책

| IR 타입 | 기본 렌더링 |
|---|---|
| `section` | heading (`#`, `##`, `###`, ...) |
| `paragraph` | 일반 문단 |
| `list` | ordered / unordered list |
| `table` | markdown table / reference-style / HTML fallback |
| `figure` | image + caption |
| `note` | blockquote 또는 보조 문단 |
| `raw_html` | raw HTML 유지 |

---

## 6. heading 렌더링

| level | 출력 |
|---|---|
| 1 | `#` |
| 2 | `##` |
| 3 | `###` |
| 4 이상 | `####` 이하로 제한 |

규칙:
- heading 전후에 빈 줄 1개 유지
- 연속 heading 사이에도 문법적으로 안전한 개행 유지
- 빈 제목은 렌더링하지 않음

---

## 7. paragraph / list 렌더링

### 7.1 Paragraph
- paragraph 간 빈 줄 1개 유지
- 문단 내부 강제 개행은 최소화
- OCR 개행은 이미 정리되었다고 가정

### 7.2 List
- unordered list: `-`
- ordered list: `1.`
- nested list는 공백 들여쓰기로 표현
- list item 내부 paragraph는 compact하게 유지

---

## 8. figure / note 렌더링 정책

### 8.1 Figure
기본 형식:

    ![Figure F1](assets/figure_f1.png)

    *Figure 1. UI 레이아웃 예시*

### 8.2 Note
기본 형식은 아래 중 하나를 사용한다.

- 일반 보조 설명: paragraph
- 강조성 높은 note: blockquote
- table note: 표 바로 아래 보조 텍스트

예:

    > 주) 모바일 기준 최소 터치 영역은 44px 이상으로 권장한다.

---

## 9. escaping / formatting 규칙

렌더러는 Markdown 문법 충돌을 막아야 한다.

주요 처리:
- table cell 내부 `|` escape
- backtick escape
- heading text 내 불필요한 prefix 정리
- 연속 빈 줄 축소
- trailing whitespace 제거

---

## 10. 규칙 테이블 (임시)

| Rule ID | 카테고리 | 조건 | 액션 | 우선순위 |
|---|---|---|---|---|
| `R-MD-01` | Section | `section.level == 1` | `#` heading 렌더링 | High |
| `R-MD-02` | Section | `section.level >= 2` | 대응하는 `##`, `###`, `####`로 렌더링 | High |
| `R-MD-03` | Paragraph | `paragraph.text` 존재 | 일반 문단으로 출력 | High |
| `R-MD-04` | List | `list.ordered == false` | `-` list로 출력 | High |
| `R-MD-05` | List | `list.ordered == true` | numbered list로 출력 | High |
| `R-MD-06` | Table | `render_policy == markdown-table` | pipe table 렌더링 | High |
| `R-MD-07` | Figure | asset path 존재 | 이미지 + caption 출력 | High |
| `R-MD-08` | Note | table note 존재 | 표 바로 아래 보조 텍스트 출력 | Medium |
| `R-MD-09` | Format | block 사이 빈 줄이 2개 초과 | 1개로 정규화 | Medium |
| `R-MD-10` | Escape | table cell에 `|` 포함 | escape 처리 | High |
| `R-MD-11` | Escape | inline code/backtick 충돌 가능 | 안전한 escape 처리 | Medium |
| `R-MD-12` | Cleanup | local chunk formatting이 불안정 | optional cleanup 수행 | Low |

---

## 11. 렌더링 설정 예시

    {
      "table_complex_policy": "reference-style",
      "note_style": "blockquote",
      "max_heading_level": 4,
      "normalize_blank_lines": true
    }

---

## 12. 품질 평가 포인트 (임시)

| 항목 | 설명 |
|---|---|
| Markdown Validity | 문법적으로 안전한 Markdown인가 |
| Rendering Fidelity | 구조와 의미가 유지되는가 |
| Table Policy Accuracy | simple / complex / extreme table이 올바른 정책으로 렌더링되는가 |
| Figure / Note Placement | figure와 note의 위치가 적절한가 |
| Determinism | 같은 IR에 대해 동일한 출력이 나오는가 |

---
