# 레이아웃 분석을 위한 비전 모델 테스트 및 선정  
해당 문서에서는 프로젝트에서 문서의 레이아웃 분석 단계에서 사용할 비전 모델 선정을 위해 각 비전 모델을 테스트하고 최종적으로 사용할 비전 모델을 선정하는 과정을 다룹니다.

---

### 1. OpenCV
* **모델명:** cv2
* **특징:** 전통적인 이미지 인식 방식, 타 모델과 비교 용도
* **테스트 결과:**  
  * 빠르고 각 글자 인식에 우수
  * 표를 전체로 인식 못함
  * 보조 모델로 고려해 볼만 함
  <img width="388" height="216" alt="Image" src="https://github.com/user-attachments/assets/6bfc2e5f-e134-46e5-b388-ae11b29c2335" />

### 2. Surya (Marker)
* **모델명:** surya layout의 LayoutPredictor
* **특징:** Marker 내부에서 사용되는 레이아웃 분석기
* **테스트 결과:**  
  * 현재 테스트용 이미지에서 정상적으로 동작하지 않음
  * 이미지의 크기등을 수정하여 시도해 보아야 할 듯함
  * 여타 모델들 테스트 후 마땅치 않을 경우 추가 테스트 진행

### 3. LayoutLM (Microsoft)
* **모델명:** Microsoft의 LayoutLM
* **특징:** Microsoft사의 문서 객체 탐지기
* **테스트 결과:**  
  * 현재 테스트를 윈도우 환경에서 진행하는 중이기에 호환성 문제가 큼
  * 여타 모델들 테스트 후 마땅치 않을 경우 리눅스 환경에서 테스트 진행

### 1. YOLOv8s (DocLayNet)
* **모델명:** `hantian/yolo-doclaynet`
* **특징:** hantian 개발자가 DocLayNet으로 학습시켜 전체 공개한 YOLOv8 Small 모델
* **테스트 결과:**  
  * 생각보다 우수한 결과
  * 이중 표를 Picture로 인식하는 정도의 문제를 제외하면 사용 가능
  <img width="453" height="257" alt="Image" src="https://github.com/user-attachments/assets/bbeac733-a5f3-442a-8384-aecb0c435088" />

### 1. YOLOv8x (DocLayNet 파인튜닝 버전)
* **모델명:** `DILHTWD/documentlayoutsegmentation_YOLOv8_ondoclaynet`
* **특징:** YOLOv8의 대형 모델, 추가적인 파인 튜닝이 되어있는 파일
* **테스트 결과:**  
  * YOLOv8s의 이중 표를 Picture로 인식하는 문제 해결 됨
  * 해당 모델의 결과에 후처리하여 진행하는 것으로 결정
  <img width="455" height="260" alt="Image" src="https://github.com/user-attachments/assets/6e2993ca-44d5-40e8-b1ee-dcfc0e889659" />