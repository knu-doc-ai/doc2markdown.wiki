# 📊 LLM 마크다운 표 인식 및 이해도 검증 보고서

## 1. 검증 개요
본 테스트는 원본 이미지 표를 마크다운(Markdown)으로 변환했을 때 발생하는 형태적 결함이나 오탈자를 대형 언어 모델(LLM)이 얼마나 잘 이해하고 보정하여 요약할 수 있는지 확인하기 위해 진행되었습니다.

* **테스트 데이터 세트**

1. `파일 1 (기능 요구사항)`: 텍스트 위주의 표. OCR 변환 과정에서 치명적인 오탈자(예: 밸섬, 오비플로우, 나룻셈) 존재.
<img width="626" height="597" alt="Image" src="https://github.com/user-attachments/assets/6adf4200-a90a-48dd-96ea-72f334c4cb3d" />
<img width="868" height="233" alt="Image" src="https://github.com/user-attachments/assets/82e03070-8c3b-4aa3-ba62-923dcdd4bbd7" />

  2. `파일 2 (레이아웃 기준)`: 디바이스별 수치를 담은 단순 구조의 표.
<img width="781" height="174" alt="Image" src="https://github.com/user-attachments/assets/0686a0d5-a4a5-4b24-8b66-803c5e6493f4" />
<img width="471" height="103" alt="Image" src="https://github.com/user-attachments/assets/0c4c2090-bd7e-4e9e-9ca4-8850505528a9" />

  3. `파일 3 (UI 레이아웃)`: 셀 병합 및 중첩 표(Nested Table)가 포함되어 마크다운 변환 시 구조가 일부 평탄화되거나 깨진 복잡한 표.
<img width="785" height="416" alt="Image" src="https://github.com/user-attachments/assets/28ecadc8-7608-4608-885a-686f1a740f43" />
<img width="837" height="139" alt="Image" src="https://github.com/user-attachments/assets/2dbeaee2-6c13-4a6d-9442-def19043b0b5" />

* **비교 대상 모델**: **GPT**, **Claude**, **Gemini**

---

## 2. 모델별 분석 결과

세 모델 모두 **마크다운 표의 깨진 포맷과 오탈자를 자체적으로 교정**하며, 표가 의도한 정보의 위계를 정확히 파악하는 뛰어난 성능을 보였습니다. 

### 🟢 1) GPT
<img width="567" height="1067" alt="Image" src="https://github.com/user-attachments/assets/bb1ba03c-363e-44e9-8492-bfda9fb18614" />

> **"핵심 파악 및 시각적 요약의 강자"**

* **오탈자 교정**: '밸섬' -> '뺄셈', '오비플로우' -> '오버플로우' 등 텍스트 노이즈를 완벽하게 문맥에 맞게 보정했습니다.
* **구조 재구성**: 중첩 구조가 깨진 파일 7의 데이터를 '디스플레이 패널', '숫자 패드', '연산자 패드' 등 논리적 범주로 스스로 묶어냈습니다.
* **출력 스타일**: 이모지(📌, 👉)를 활용해 가독성을 높였고, 불필요한 기능 ID(FUNC-001 등)를 생략하여 실용적으로 요약했습니다.

### 🟣 2) Claude
<img width="631" height="919" alt="Image" src="https://github.com/user-attachments/assets/a91aabe9-ef66-4b90-bede-5442aceb0c16" />

> **"원본 데이터 보존 및 정밀한 마이그레이션"**

* **오탈자 교정**: GPT와 동일하게 문맥을 파악하여 오탈자를 정확히 수정했습니다.
* **구조 재구성**: 원본 마크다운 파일(파일 1, 2, 3)의 순서와 형식을 가장 충실하게 따랐습니다.
* **출력 스타일**: 기능 ID와 세부 내용을 하나도 빠짐없이 포멀하게 나열하여, 원본 데이터의 손실이 없어야 하는 문서 정리 작업에 강점을 보였습니다.

### 🔵 3) Gemini
<img width="546" height="800" alt="Image" src="https://github.com/user-attachments/assets/5f48cda7-c3b8-4f0e-871a-75c399a67509" />

> **"논리적 흐름 기반의 종합 보고서 작성"**

* **오탈자 교정**: 단순 교정을 넘어, 여러 연산 기능을 묶어 "사칙연산: 덧셈, 뺄셈, 곱셈, 나눗셈"으로 정보를 압축하는 능력을 보여주었습니다.
* **구조 재구성**: 제공된 파일 순서에 얽매이지 않고, `기기별 사양` -> `UI 구성` -> `기능 요구사항` 순으로 실제 기획서를 읽는 듯한 자연스러운 논리 흐름으로 목차를 재구성했습니다.
* **출력 스타일**: 서술형에 가까운 부드러운 문장 구조를 채택하여, 분절된 데이터를 하나의 완성된 산출물로 통합하는 데 탁월했습니다.

---

## 3. 종합 결론 및 인사이트

| 평가 항목 | 결과 요약 | 모델별 추천 활용처 |
| :--- | :--- | :--- |
| **마크다운 인식력** | 3사 모두 **매우 우수** (깨진 병합 셀, 중첩 표 완벽 해석) | **GPT**: 빠른 브리핑 및 핵심 요약 문서 작성 |
| **오류 복원력(Auto-Correction)** | 3사 모두 **매우 우수** (심각한 OCR 오탈자 완벽 보정) | **Claude**: 누락 없는 꼼꼼한 데이터 마이그레이션 |
| **정보 재구성 능력** | 모델의 성향에 따라 '요약(GPT)', '보존(Claude)', '재배치(Gemini)'로 나뉨 | **Gemini**: 파편화된 자료를 모아 기획서/보고서 통합 작성 |

> **💡 최종 코멘트**
> 복잡한 표를 마크다운으로 변환할 때 셀 병합이 풀리거나 일부 텍스트에 오탈자가 발생하더라도, **최신 LLM들은 문맥(Context)을 통해 이를 100%에 가깝게 보정할 수 있습니다.**