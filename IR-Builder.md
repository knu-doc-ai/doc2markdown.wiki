# Document IR Builder

> 현재 비활성/보류 중인 후속 설계 메모다. 현재 구현에서 `MarkdownRenderer`는 별도 `DocumentIR`를 거치지 않고 `AssemblyResult(stage="validated")`를 직접 소비한다.
> 현재 구조 조립 계약은 [[Document Assembly]], 최종 Markdown 생성은 [[Markdown Rendering]]을 참조한다.

---

## 1. 목표

Document IR Builder의 목표는 향후 조립된 문서 구조를 다음 특성을 갖는 내부 표현으로 고정하는 것이다.

1. 타입이 명확할 것
2. 렌더러 독립적일 것
3. validation 가능할 것
4. stable ID를 가질 것

즉, 이 단계는 **조립된 구조를 정규화된 문서 모델로 변환하는 단계**다.

---

## 2. 범위

### 2.1 포함
- root document node 생성
- section tree 정규화
- paragraph / list / table / figure / note node 생성
- stable ID 부여
- render hint 저장
- validation-friendly schema 생성

### 2.2 제외
- reading order 재계산
- caption 관계 재판단
- 표 셀 구조 재복원
- Markdown 문법 생성
- HTML 문자열 생성

---

## 3. 입력 / 출력

### 3.1 입력

| 입력 | 설명 |
|---|---|
| `AssembledDocument` | [[Document Assembly]]의 조립 결과 |
| `OrderedElements` | reading order가 부여된 element 정보 |
| `BlockRelations` | parent / next / caption / note 관계 |
| table results | [[Table Extraction]]의 table IR |
| figure assets metadata | figure asset path 등 |

### 3.2 출력

| 출력 | 설명 |
|---|---|
| `DocumentIR` | 렌더러 독립적인 typed intermediate representation |
| `validation_report` | duplicate ID, empty section, orphan node 등 |
| `build_warnings` | fallback / low-confidence / normalization 기록 |

---

## 4. 왜 IR이 필요한가

IR을 두면 다음이 가능해진다.

- Markdown과 HTML 렌더러를 분리할 수 있음
- **intermediate debugging 가능**
- 구조 validation 가능
- LLM이 전체 문서가 아니라 일부 node만 보고 보정 가능
- 후속 export 포맷 확장 가능

---

## 5. DocumentIR 기본 구조 (임시)

top-level schema는 다음과 같다.

| 필드 | 설명 |
|---|---|
| `document.id` | 문서 ID |
| `document.title` | 문서 제목 |
| `document.meta` | 문서 메타데이터 |
| `document.children` | root level node 리스트 |
| `document.warnings` | 문서 단위 경고 |

node type은 다음과 같다.

| 타입 | 설명 |
|---|---|
| `section` | 문서 섹션 |
| `paragraph` | 일반 문단 |
| `list` | 리스트 |
| `list_item` | 리스트 항목 |
| `table` | 표 |
| `figure` | 그림 |
| `note` | 보조 설명 / 주석 / table note |
| `raw_html` | extreme fallback |
| `thematic_break` | 필요 시 구분선 |

---

## 6. 예시 구조

    {
      "document": {
        "id": "doc_1",
        "title": "UI 설계 명세",
        "meta": {},
        "warnings": [],
        "children": [
          {
            "type": "section",
            "id": "sec_1",
            "level": 2,
            "title": "4. UI 레이아웃 요구사항",
            "source_block_ids": ["h1"],
            "children": [
              {
                "type": "paragraph",
                "id": "p_1",
                "text": "계산기는 세 개의 주요 영역으로 구성된다.",
                "source_block_ids": ["b4", "b5"]
              },
              {
                "type": "table",
                "id": "tbl_1",
                "caption": "표 3. 디스플레이 패널 상세 배치",
                "render_policy": "reference-style",
                "table_ir_ref": "table_ir_1",
                "notes": [],
                "source_block_ids": ["tb1", "c1"]
              }
            ]
          }
        ]
      }
    }

---

## 7. 핵심 빌드 절차

### Step 1. Root Document 생성
- document ID 부여
- 문서 제목 후보 결정
- 문서 단위 metadata 설정

### Step 2. Section Tree 생성
- heading block 기준 section node 생성
- heading level을 기준으로 parent-child section 연결
- section 밖 orphan block은 nearest valid section 또는 root에 귀속

### Step 3. Block-to-Node 변환
- paragraph group → `paragraph`
- list group → `list`
- table ref → `table`
- figure ref → `figure`
- note block → `note`

### Step 4. Render Hint 추가
- simple / complex / extreme table 정책
- figure asset path
- source block IDs
- warning / confidence metadata

### Step 5. Validation
- invalid nesting
- empty section
- orphan object
- duplicate IDs
- renderable 여부 검사

---

## 8. 권장 노드 스키마

### 8.1 Section

    {
      "type": "section",
      "id": "sec_1",
      "level": 2,
      "title": "4. UI 레이아웃 요구사항",
      "source_block_ids": ["h1"],
      "children": []
    }

### 8.2 Paragraph

    {
      "type": "paragraph",
      "id": "p_1",
      "text": "계산기는 세 개의 주요 영역으로 구성된다.",
      "source_block_ids": ["b4", "b5"]
    }

### 8.3 List

    {
      "type": "list",
      "id": "lst_1",
      "ordered": false,
      "items": [
        {
          "type": "list_item",
          "id": "li_1",
          "children": [
            {
              "type": "paragraph",
              "id": "p_2",
              "text": "디스플레이 패널"
            }
          ]
        }
      ]
    }

### 8.4 Table

    {
      "type": "table",
      "id": "tbl_1",
      "caption": "표 3. 디스플레이 패널 상세 배치",
      "render_policy": "reference-style",
      "table_ir_ref": "table_ir_1",
      "notes": [],
      "source_block_ids": ["tb1", "c1"]
    }

### 8.5 Figure

    {
      "type": "figure",
      "id": "fig_1",
      "caption": "그림 1. UI 레이아웃 예시",
      "asset_path": "assets/figure_1.png",
      "source_block_ids": ["fg1", "fc1"]
    }

### 8.6 Note

    {
      "type": "note",
      "id": "note_1",
      "text": "주) 모바일 기준 최소 터치 영역은 44px 이상으로 권장한다.",
      "source_block_ids": ["n1"]
    }

---

## 9. stable ID 정책

모든 IR node는 stable ID를 가져야 한다.

권장 규칙:

| 타입 | ID 예시 |
|---|---|
| section | `sec_{n}` |
| paragraph | `p_{n}` |
| list | `lst_{n}` |
| list_item | `li_{n}` |
| table | `tbl_{n}` |
| figure | `fig_{n}` |
| note | `note_{n}` |

가능하면 source block ID와 mapping 가능해야 한다.

---

## 10. render hint 정책

Document IR Builder는 렌더링에 필요한 최소 정보를 함께 저장한다.

예:
- `render_policy = markdown-table`
- `render_policy = reference-style`
- `render_policy = html-fallback`

이렇게 하면 [[Markdown Rendering]]은 구조를 다시 추론하지 않고 렌더링에 집중할 수 있다.

---

## 11. 규칙 테이블 (임시)

| Rule ID | 카테고리 | 조건 | 액션 | 우선순위 |
|---|---|---|---|---|
| `R-IR-01` | Root | 문서 제목 후보가 존재 | `document.title`에 설정 | High |
| `R-IR-02` | Section | heading block 발견 | 새 `section` node 생성 | High |
| `R-IR-03` | Section | heading level이 상위 section보다 깊음 | child section으로 연결 | High |
| `R-IR-04` | Section | heading level이 같음 | sibling section으로 연결 | High |
| `R-IR-05` | Section | heading level이 더 얕음 | section stack을 pop 후 연결 | High |
| `R-IR-06` | Paragraph | paragraph group 존재 | `paragraph` node 생성 | High |
| `R-IR-07` | List | list group 존재 | `list` / `list_item` node 생성 | High |
| `R-IR-08` | Table | table ref 존재 | `table` node 생성 및 `render_policy` 저장 | High |
| `R-IR-09` | Figure | figure ref 존재 | `figure` node 생성 | High |
| `R-IR-10` | Note | note가 table과 연결됨 | table `notes` 또는 별도 `note` node로 저장 | Medium |
| `R-IR-11` | Orphan | block가 section에 귀속되지 않음 | nearest valid section 또는 root에 연결 | Medium |
| `R-IR-12` | Fallback | extreme table / non-renderable object | `raw_html` 또는 fallback node 생성 | Medium |
| `R-IR-13` | Validate | duplicate node ID 발견 | stable ID 재생성 | High |
| `R-IR-14` | Validate | empty section 발견 | warning 기록 | Medium |

---

## 12. Validation 포인트 (임시)

| 항목 | 설명 |
|---|---|
| Tree Validity | section nesting이 유효한가 |
| ID Uniqueness | node ID가 중복되지 않는가 |
| Orphan Count | root에 붙은 orphan node가 과도하지 않은가 |
| Render Policy Coverage | table / figure가 렌더 정책을 갖고 있는가 |
| Empty Nodes | 비어 있는 paragraph / list / table node가 없는가 |

---

## 13. 책임

이 단계는 다음을 하지 않는다.

- Markdown 문법 생성
- HTML 문자열 생성
- 구조 관계 재판단
- reading order 재계산

구조 해석은 이미 [[Document Assembly]]에서 끝났다고 가정한다.

---
