# Document Assembly

> 본 페이지는 layout / OCR / table extraction 결과를 바탕으로  
> element를 **읽기 가능한 문서 구조로 조립하는 단계**를 정의한다.  
> 전체 파이프라인은 [[Pipeline Design]], 레이아웃 분석은 [[Layout Analysis]],  
> OCR 처리 전략은 [[OCR Strategy]], 표 구조 복원은 [[Table Extraction]],  
> 후속 렌더링은 [[Markdown Rendering]]을 참조한다.

---

## 1. 목표

Document Assembly의 목표는 element 리스트를 받아 다음을 복원하는 것이다.

1. 읽기 순서 (Reading Order)
2. 블록 간 관계 (next / child / caption / note)
3. 섹션 구조
4. 문단 / 리스트 구조
5. 표 / 그림 / 캡션 / note 연결

이 단계는 아직 Markdown을 생성하지 않는다.  
출력은 이후 [[Markdown Rendering]]이 직접 소비할 수 있는  
**조립된 문서 구조**다.

> 참고: `IR Builder`는 한때 중간 downstream 단계로 검토했지만,
> 현재는 구현 범위에서 잠시 보류하고 있다.

---

## 2. 범위

- 반복 header/footer 필터링
- page / column 기준 reading order 결정
- heading 후보 판정 및 section 조립
- paragraph merge / split
- list item / nested list 관계 조립
- table / figure와 caption / note 연결
- orphan block 및 low-confidence region 식별

## 3. 입력 / 출력

### 3.1 입력

| 입력 | 설명 |
|---|---|
| elements | [[Layout Analysis]]와 [[OCR Strategy]]를 거친 element 리스트 |
| table results | [[Table Extraction]]의 table IR 및 metadata |
| page statistics | line height, body font size, page width 등 |
| optional config | document-type profile, threshold profile 등 |

### 3.2 출력

| 출력 | 설명 |
|---|---|
| `OrderedElements` | reading order가 부여된 element 목록 |
| `BlockRelations` | block 간 관계 정보 |
| `AssembledDocument` | section / paragraph / list / object 기준 조립 결과 |
| `warnings` | orphan, low-confidence, conflict 정보 |

---

## 4. 핵심 산출물

현재 기준으로 downstream의 1차 입력 계약은
`OrderedElements + BlockRelations + AssembledDocument + warnings` 묶음이다.
즉 별도 IR Builder 단계를 거치지 않고
Assembly 결과를 바로 렌더러가 소비하는 흐름을 우선한다.

### 4.1 OrderedElements

    [
      {
        "id": "b12",
        "page": 1,
        "column_id": 0,
        "reading_order": 12
      }
    ]

### 4.2 BlockRelations

    [
      {"type": "next", "src": "b12", "dst": "b13"},
      {"type": "child_of", "src": "p2", "dst": "sec_1"},
      {"type": "caption_of", "src": "c1", "dst": "t1"},
      {"type": "note_of", "src": "n1", "dst": "t1"}
    ]

### 4.3 AssembledDocument

    {
      "sections": [
        {
          "id": "sec_1",
          "heading_block_id": "h1",
          "level": 2,
          "children": [
            {"type": "paragraph_group", "block_ids": ["b4", "b5"]},
            {"type": "table_ref", "table_id": "t1", "caption_id": "c1", "note_ids": ["n1"]},
            {"type": "paragraph_group", "block_ids": ["b8"]}
          ]
        }
      ]
    }

---

## 5. 내부 컴포넌트

| 컴포넌트 | 역할 |
|---|---|
| `ReadingOrderResolver` | page / column / line 기준 reading order 결정 |
| `StructureAssembler` | paragraph / list / section / object 관계 조립 |
| `CaptionLinker` | table / figure와 caption / note 연결 |
| `AssemblyValidator` | orphan / conflict / low-confidence 영역 검출 |

_구현체에서는 `CaptionLinker`를 `StructureAssembler`에 포함시킬수도 있다._

---

## 6. 처리 절차

### Step 1. Normalize / Filter
- 빈 text 제거
- 중복 공백 정리
- 반복 header/footer 후보 태깅
- 신뢰도 낮은 noise 제거

### Step 2. Reading Order Resolution
- 페이지 단위 분리
- 컬럼 수 추정
- column 내 top-down 정렬
- same-line block은 left-to-right 정렬

### Step 3. Structural Relation Assembly
- heading 후보 결정
- heading level 추정
- paragraph merge / split
- list item / nested list 판정
- caption / note 연결

### Step 4. Section Assembly
- heading 기준 section tree 조립
- text / table / figure / note를 적절한 section에 귀속
- orphan block 정리

### Step 5. Validation
- body 없는 heading
- caption 없는 table / figure
- section 밖 block
- 다중 parent 후보 충돌
- low-confidence chunk 표시

## 7. 설계 원칙

### 7.1 규칙 우선
기본 조립은 규칙 기반으로 수행한다.

### 7.2 보수적 병합
잘못 합치는 것보다 덜 합치는 편을 우선한다.

### 7.3 상대값 기반 threshold
고정 픽셀 값 대신 문서 통계 기반 임계값을 사용한다.

예:
- `same_line_threshold = 0.4 * median_line_height`
- `para_merge_threshold = 0.8 * median_line_height`
- `new_para_threshold = 1.5 * median_line_height`

## 8. 초기 임계값 (임시)

| 설정 키 | 기본값 | 설명 |
|---|---|---|
| `TOP_ZONE_RATIO` | `0.10` | header 탐지 상단 영역 |
| `BOTTOM_ZONE_RATIO` | `0.10` | footer 탐지 하단 영역 |
| `SAME_LINE_RATIO` | `0.40 * median_line_height` | 같은 line band 판정 |
| `PARA_MERGE_RATIO` | `0.80 * median_line_height` | 같은 문단 병합 기준 |
| `NEW_PARA_RATIO` | `1.50 * median_line_height` | 새 문단 분리 기준 |
| `HEADING_FONT_RATIO` | `1.20 * body_font_size` | heading 후보 크기 |
| `CAPTION_DIST_RATIO` | `1.00 * median_line_height` | caption 근접 기준 |
| `COLUMN_GAP_RATIO` | `0.08 * page_width` | 컬럼 분리 최소 gap |
| `LOW_CONF_THRESHOLD` | `0.50` | 저신뢰 기준 |

> 세부 profile은 [[Document Types]]에 따라 분리할 수 있다.

---

## 9. 규칙 테이블 (임시)

| Rule ID | 카테고리 | 조건 | 액션 | 우선순위 |
|---|---|---|---|---|
| `R-ASM-01` | Filter | 상단 영역에 위치하고 여러 페이지에서 유사 텍스트 반복 | `page_header`로 태깅 후 본문 조립에서 제외 | High |
| `R-ASM-02` | Filter | 하단 영역에 위치하고 페이지 번호/반복 문자열 패턴 | `page_footer`로 태깅 후 본문 조립에서 제외 | High |
| `R-ASM-03` | Filter | `confidence < LOW_CONF_THRESHOLD` 이고 text 길이 매우 짧음 | noise 후보로 표시 | Medium |
| `R-ASM-04` | Order | `center_x`가 2개 이상 뚜렷한 cluster 형성 | multi-column mode 활성화 | High |
| `R-ASM-05` | Order | 같은 `column_id` 내부 | `y1` 오름차순 정렬 | High |
| `R-ASM-06` | Order | `abs(center_y(A)-center_y(B)) <= SAME_LINE_RATIO` | 같은 line band로 간주 후 `x1` 기준 정렬 | High |
| `R-ASM-07` | Structure | `label == section_header` 또는 큰 글씨 + 짧은 줄 수 | heading 후보 지정 | High |
| `R-ASM-08` | Structure | heading text가 `1.`, `1.1`, `가.`, `①` 등 패턴 포함 | heading level 추정 | High |
| `R-ASM-09` | Structure | 같은 column + 작은 gap + 유사 indent + 미완결 문장 | 같은 paragraph로 merge | High |
| `R-ASM-10` | Structure | gap 큼 또는 indent 변화 또는 bullet 시작 | 새 paragraph 시작 | High |
| `R-ASM-11` | Structure | `-`, `•`, `*`, `1.`, `(1)` 등 marker로 시작 | list item 후보 지정 | High |
| `R-ASM-12` | Structure | 연속 list item의 indent 증가 | nested list 관계 생성 | Medium |
| `R-ASM-13` | Structure | 짧은 text block이 `표`, `Table` 패턴 포함 + table과 근접 | table caption 연결 | High |
| `R-ASM-14` | Structure | 짧은 text block이 `그림`, `Figure` 패턴 포함 + figure와 근접 | figure caption 연결 | High |
| `R-ASM-15` | Structure | `주)`, `※`, `단위:` 패턴 + table 하단 근접 | table note 연결 | Medium |
| `R-ASM-16` | Fallback | 관계 score가 근소하거나 규칙 충돌 | local chunk만 LLM에 질의 | Medium |
| `R-ASM-17` | Validate | caption 없는 table / figure 존재 | orphan object로 유지 후 warning 기록 | Medium |
| `R-ASM-18` | Validate | heading 뒤 body 없음 | empty section warning 기록 | Medium |

---

## 10. LLM 사용 정책 (임시)

LLM은 조립 전체를 대체하지 않는다.

### 사용 후보
- caption 후보가 둘 이상일 때 관계 재판단
- complex table 주변 note / caption 관계 해석
- 규칙 충돌이 발생한 local chunk 재판단

---

## 11. 품질 평가 포인트 (임시)

| 항목 | 설명 |
|---|---|
| Reading Order Accuracy | 실제 읽기 순서와 일치하는가 |
| Section Accuracy | heading과 body 귀속이 맞는가 |
| Paragraph Merge Precision | 문단이 과도하게 합쳐지지 않았는가 |
| Caption Attachment Accuracy | caption / note 연결이 맞는가 |
| Orphan Rate | orphan block이 과도하게 남지 않는가 |

---
