# ingestion.py

본 문서는 비정형 문서(PDF, 이미지)를 비전 모델 및 텍스트 추출 엔진이 분석하기 최적의 상태로 변환하는 Input Layer 전처리 모듈(`FilePreProcessor`)의 설계와 구현 상세를 기술합니다.

---

## 1. 개요 및 설계 목적

비정형 문서 변환 파이프라인에서 입력 데이터의 품질은 후속 모델(YOLOv8x, TATR, VARCO-VISION)의 성능을 결정짓는 핵심 요인입니다. 본 모듈은 다음과 같은 핵심 목적을 달성하기 위해 설계되었습니다.

1. **해상도 표준화 (Resolution Standardization):** 비전 모델이 텍스트의 계층 구조와 표의 미세 격자선을 정밀하게 탐지할 수 있도록 입력 문서를 **고해상도(300 DPI) 이미지**로 변환합니다.
2. **하이브리드 데이터 준비 (Hybrid Data Ingestion):** 디지털 PDF의 본문 텍스트 레이어를 유실 없이 1차 추출(`raw_text`)하는 동시에, 시각 분석을 위한 이미지 컨텍스트를 병렬로 확보합니다.
3. **무결성 검증 (Robust Validation):** 지원하지 않는 포맷이나 손상된 파일이 파이프라인 내부로 유입되어 연산 병목을 일으키는 것을 프론트엔드 직후 단계에서 원천 차단합니다.

---

## 2. 프로세스 흐름도 (Process Workflow)

문서 전처리 모듈은 상태 비저장형(Stateless) 파이프라인으로 동작하며, 단일 파일 입력에 대해 아래와 같은 멀티 스레드 가용 구조로 분기 및 정규화를 수행합니다.

```
       [사용자 입력 파일] (PDF, PNG, JPG, JPEG)
                │
                ▼
     [_validate_file()] 파일 유효성 및 확장자 검증
                │
        ┌───────┴───────┐
        ▼ (PDF 분기)     ▼ (이미지 분기)
  [_process_pdf()]  [_process_image()]
        │                │
        ├────────────────┴────────────────]
        ▼
   [고해상도 PNG 변환 (300 DPI)] + [기초 디지털 텍스트 스캔]
        │
        ▼
[정규화된 JSON 데이터 구조 반환 (pages_data)]

```

---

## 3. 핵심 기능 및 소스 코드 명세

### 3.1 클래스 정의 및 초기화 (`__init__`)

전처리 과정에서 생성되는 고해상도 페이지 이미지 자산들을 격리된 임시 디렉토리에 정적 자산으로 보관하기 위해 디렉토리 자동 생성 메커니즘을 포함합니다.

* **입력 매개변수:** `temp_dir` (기본값: `"data/temp"`) - 전처리 자산 저장 경로

### 3.2 파일 검증 엔진 (`_validate_file`)

화이트리스트(Whitelist) 방식을 채택하여 `.pdf`, `.png`, `.jpg`, `.jpeg` 포맷만을 허용하며, 예외 발생 시 구체적인 메시지를 반환하여 상위 오케스트레이터 에이전트가 에러를 핸들링할 수 있도록 설계되었습니다.

### 3.3 하이브리드 PDF 스트리밍 추출 (`_process_pdf`)

`PyMuPDF (fitz)` 라이브러리를 활용하여 메모리 효율적인 페이지 단위 루프 스캐닝을 수행합니다.

* **디지털 텍스트 레이어 구출:** `page.get_text("text")`를 통해 래스터화되지 않은 원본 인코딩 텍스트를 무손실 스캔하여 디지털 맥락을 선제적으로 확보합니다.
* **DPI (Dots Per Inch) 업스케일링:** 기본 해상도 스캔 시 발생하는 글자 뭉개짐을 방지하기 위해 `dpi=300`의 고화질 픽셀맵(`Pixmap`) 렌더링을 강제합니다. 이는 후속 단계인 **YOLOv8x의 미세 객체 탐지율과 VARCO-VISION의 OCR 정확도를 비약적으로 상승**시키는 핵심 전처리 연산입니다.

### 3.4 단일 이미지 정규화 파싱 (`_process_image`)

이미지 파일 입력 시, 일관된 4단계 하이브리드 파이프라인 구조를 만족할 수 있도록 1페이지짜리 표준 데이터 구조(`List[Dict]`)로 캡슐화하여 반환합니다.

---

## 4. 입출력 데이터 규격 (Data Schema)

### 4.1 입력 인터페이스

```python
processor = FilePreProcessor(temp_dir="data/temp")
result = processor.process("data/raw/calculator_srs_final.pdf")

```

### 4.2 출력 데이터 모델 (Normalized Output JSON)

모듈 실행 완료 후 반환되는 정규화된 데이터 객체의 스키마는 다음과 같습니다. 이 구조는 `Stage 1: Vision Layer`와 `Stage 2: Extraction Layer`에서 인터페이스 계약(Interface Contract)의 표준 규격으로 활용됩니다.

```json
{
  "file_name": "calculator_srs_final.pdf",
  "file_type": ".pdf",
  "total_pages": 2,
  "pages": [
    {
      "page_num": 1,
      "image_path": "data/temp/calculator_srs_final.pdf_page_1.png",
      "raw_text": "계산기 웹 앱 개발\n요구사항 정의서 (SRS)...",
      "width": 2480,
      "height": 3508
    },
    {
      "page_num": 2,
      "image_path": "data/temp/calculator_srs_final.pdf_page_2.png",
      "raw_text": "4. 내 레이아웃 요구사항\n| 영역 | 설명 |...",
      "width": 2480,
      "height": 3508
    }
  ]
}

```

---