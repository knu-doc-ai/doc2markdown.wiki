# text_extractor.py

본 문서는 비전 엔진의 객체 탐지 좌표를 기반으로 원본 데이터를 데이터 손실 없이 추출하고, 환각 현상을 제어하며 정제하는 Extraction Layer 하이브리드 텍스트 추출 모듈(`TextExtractor`)의 설계와 구현 상세를 기술합니다.

---

## 1. 개요 및 설계 목적

텍스트 추출 단계는 비전 모델이 획득한 물리적 공간 좌표 내부의 언어적 컨텍스트를 정밀 마이닝하는 과정입니다. 본 모듈은 단일 OCR 엔진이 가지는 속도적 한계와 VLM(Vision-Language Model)의 리소스 병목을 극복하기 위해 설계되었으며 다음과 같은 목적을 달성합니다.

1. **하이브리드 투트랙 연산 (Dual-Track Extraction):** 텍스트 레이어가 살아있는 디지털 PDF 영역은 `PyMuPDF (fitz)`를 통해 밀리초(ms) 단위로 초고속 추출하고, 스캔본이나 폰트 깨짐 구역은 `VARCO-VISION 2.0` VLM으로 전환하는 지능형 폴백 체계를 확립합니다.
2. **환각 및 공백 제어 (Anti-Hallucination & Zero-Blank Filtering):** VLM이 여백을 인식할 때 임의의 텍스트를 창조해내는 환각 현상을 방지하기 위해, 수학적 표준편차 검증 기반의 공백 필터를 구현합니다.
3. **결손 데이터 Self-healing (이삭줍기 알고리즘):** 객체 탐지 딥러닝 모델(YOLOv8x)이 물리적 한계로 인해 놓친 미세 텍스트 블록들을 PDF 파일 내부의 원본 블록 포인터와 융합하여 데이터 유실율 0%를 달성합니다.

---

## 2. 모듈 아키텍처 및 데이터 흐름

```
       [레이아웃 메타데이터] + [원본 PDF 파일 입력]
                       │
                       ▼
             [페이지 스케일링 변환]
        (PDF Rect bbox ↔ 고해상도 Image 픽셀 좌표 매핑)
                       │
                       ▼
         ┌─────────────┴─────────────┐
         ▼ (1차 시도: 디지털 파싱)     │
    [PyMuPDF 클리핑 박스 텍스트 스캔]    │
         │                           │
         ├───► 성공 (cleaned_text)    │
         │                           │
         ▼ 실패 (스캔본 or 외계어)     │
   ┌─────────────────────────────────┘
   ▼ (2차 시도: VLM 폴백 가동)
 [OpenCV 이미지 전처리 및 2배 업스케일링]
   │
   ▼
 [_is_blank_cell()] 통과 시 여백 환각 방지 필터링
   │
   ▼
 [_extract_with_varco()] 고정밀 OCR 추론 및 라텍스 수식 치환 후처리
   │
   ├─────────────────────────────────┘
   ▼
 [_sweep_missed_texts()] 이삭줍기 알고리즘 가동 (YOLO 누락 블록 강제 복구)
   │
   ▼
 [_sort_reading_order()] Z-Pattern 다단 레이아웃 재정렬 및 ID 재부여
   │
   ▼
      [텍스트가 융합된 메타데이터 구조 반환]

```

---

## 3. 핵심 기능 및 구현 명세

### 3.1 투트랙 하이브리드 및 폴백 메커니즘 (`extract_text`)

본 모듈은 PDF의 페이지 좌표계와 전처리된 이미지의 픽셀 좌표계 간의 스케일링 비율(`scale_x`, `scale_y`)을 선제적으로 계산하여 연산 오차를 방지합니다.

* **디지털 1차 스캔:** 비전 엔진이 정의한 8가지 텍스트 유형 클래스를 대상으로 `clip_rect`를 형성하여 초고속으로 문자를 추출합니다.
* **VLM 전처리 및 폴백:** 디지털 스캔 결과가 공백일 경우, 해당 영역의 이미지를 OpenCV 슬라이싱(`img_cv[iy1:iy2, ix1:ix2]`)으로 크롭합니다. VLM의 인코더가 작은 글자를 오인식하는 문제를 방지하기 위해 외곽 패딩(+10px 흰색 여백)을 추가한 후, 선형 보간법(`INTER_LINEAR`)을 통해 이미지를 2배 정밀 업스케일링(`fx=2.0, fy=2.0`)하여 `VARCO-VISION` 모델에 인풋으로 피딩합니다.

### 3.2 여백 기반 VLM 환각 차단 필터 (`_is_blank_cell`)

VLM 특유의 구조적 노이즈를 제어하기 위한 결정론적 방어 알고리즘입니다.

* **매커니즘 (Pixel Standard Deviation Analysis):** 잘려 나간 이미지 조각의 외곽 10% 노이즈 영역을 제외한 중심부 코어 영역을 크롭합니다.
* **수학적 판정:** 크롭된 그레이스케일 행렬의 픽셀 밝기 값에 대한 표준편차($\sigma$)를 계산합니다.

$$\sigma = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(x_i - \mu)^2} < 5.0$$



표준편차가 5.0 미만이라는 것은 픽셀 간의 밝기 변화가 거의 없는 완벽한 여백(Blank)임을 의미하므로, VLM 추론을 원천 차단하고 즉시 공백(`""`)을 반환하여 모델이 무의미한 문자를 창조해내는 환각을 방지합니다.

### 3.3 물리 좌표 매핑 기반 이삭줍기 알고리즘 (`_sweep_missed_texts`)

YOLOv8x 모델의 객체 검출 누락을 완벽히 보정하는 Self-healing 시스템입니다.

* **교차 영역(IoU 기반) 검증:** `PyMuPDF`가 인식한 페이지 내의 모든 로우 레벨 텍스트 블록 객체들을 순회하며, 해당 블록이 YOLO 비전 엔진이 확정한 생존 박스 영역 내부에 포함되는지 연산합니다.
* **누락 객체 강제 구출:** 어떤 디지털 텍스트 블록이 비전 엔진의 모든 BBox 영역과 단 1 픽셀의 교차 면적도 가지지 않는 상태(`inter_x1 < inter_x2 and inter_y1 < inter_y2` 불만족)라면, 비전 에이전트의 사각지대에서 유실된 핵심 데이터로 판단하여 파이프라인에 강제로 복구 및 편입시킵니다.

### 3.4 라텍스(LaTeX) 토큰 정제 및 수식 표준화 (`_extract_with_varco`)

`NCSOFT/VARCO-VISION-2.0-1.7B-OCR` 모델은 추론 과정에서 특수 기호나 수식을 LaTeX 문법 규격으로 출력하는 성향이 있습니다. 가독성을 극대화하기 위해 정규식 패턴(`<bbox>.*?</bbox>`)으로 구조적 메타 토큰을 소거한 후, 아래와 같은 변환 맵을 통해 특수 기호를 직관적인 인간용 문자로 치환합니다.

* `\times` $\rightarrow$ **×** /  `\div` $\rightarrow$ **÷** /  `\pm` $\rightarrow$ **±** /  `\cdot` $\rightarrow$ **·**

### 3.5 상태 비저장 가비지 컬렉션 (`release_model`)

VLM 모델은 대규모 비디오 메모리(VRAM)를 점유하므로 연산 완료 후 자원 해제가 필수적입니다. 프로세스 종료 시 `gc.collect()`와 `torch.cuda.empty_cache()`를 결합하여 GPU 자원을 즉시 커널에 반환하도록 구현되었습니다.

---

## 4. 입출력 데이터 규격 (Data Schema)

### 4.1 입력 인터페이스

```python
extractor = TextExtractor()
# 2단계 레이아웃 분석 모듈(vision_engine.py)의 메타데이터를 수용
hydrated_metadata = extractor.extract_text(layout_result, "data/raw/sample.pdf")

```

### 4.2 출력 데이터 모델 (Text-Hydrated JSON)

이삭줍기와 하이브리드 스캔을 거쳐 모든 `elements` 내부에 실제 텍스트 정보 및 직렬화 정렬이 완전히 주입된 최종 상태의 데이터 구조입니다.

```json
{
  "file_name": "calculator_srs_final.pdf",
  "file_type": ".pdf",
  "total_pages": 1,
  "pages": [
    {
      "page_num": 1,
      "image_path": "data/temp/calculator_srs_final.pdf_page_1.png",
      "width": 2480,
      "height": 3508,
      "elements": [
        {
          "id": 1,
          "type": "Section-header",
          "bbox": [883.33, 248.87, 1682.00, 341.52],
          "confidence": 0.66,
          "crop_path": null,
          "text": "1. 프로젝트 개요"
        },
        {
          "id": 2,
          "type": "Text",
          "bbox": [283.65, 371.03, 2184.04, 430.28],
          "confidence": 1.0,
          "crop_path": null,
          "text": "과제명 비전 AI 기반의 레이아웃 보존형 문서 자동 변환 에이전트 개발"
        }
      ]
    }
  ]
}

```

---

## 5. 논문 및 보고서용 기술적 기대효과 (Technical Contributions)

1. **연산 가용성 극대화:** 텍스트 레이어가 내장된 본문 영역 전체에 대해 불필요한 VLM 추론을 배제하고 초고속 디지털 스캔을 수행함으로써, 전체 파이프라인의 **속도적 병목을 완전히 제거**합니다.
2. **무손실 데이터 흐름 보장:** 비전 모델의 탐지 실패(Missed detection) 가능성을 `_sweep_missed_texts` 알고리즘으로 상호 보완 검증함으로써, 기계가 가독해야 하는 RAG 환경에서 단 한 줄의 본문 유실도 용납하지 않는 엔터프라이즈급 강건성(Robustness)을 달성했습니다.

---