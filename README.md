
# 데이터분석 & 딥러닝 스터디 노트

이 저장소는 개인 학습 과정에서 작성한 **데이터 분석(파이썬·Pandas·시각화)** 과 **기초 머신러닝/딥러닝(Keras·TensorFlow·Scikit‑learn)** 실습 내용을 하나의 노트북으로 정리한 결과물입니다.  
주요 예제는 **Kaggle Titanic 생존자 예측**(탐색적 데이터 분석 + 의사결정나무 분류), **Pandas 데이터 다루기**, **MNIST 오토인코더(작성 중)**, **VGG16 전이학습(작성 중)** 으로 구성되어 있습니다.

> 파일: `study.ipynb`  
> 데이터 경로: `./data/train.csv`, `./data/test.csv`, `./data/gender_submission.csv`, `./data/pandas_example.csv`

---

## 📦 구성

```
repo-root/
├─ study.ipynb                 # 본 노트북
├─ data/                       # 실습용 데이터 (로컬에 두고 사용)
│  ├─ train.csv                # Titanic 학습 데이터
│  ├─ test.csv                 # Titanic 평가 데이터
│  ├─ gender_submission.csv    # 제출 템플릿
│  └─ pandas_example.csv       # Pandas 실습용(인코딩: euc-kr, index_col='회차')
└─ (출력) decision_tree.csv, decision_tree_3f.csv  # 모델 예측 결과
```

---

## ✨ 포함된 실습 주제

### 1) Titanic: EDA & 의사결정나무 분류
- **EDA**
  - `seaborn.countplot`, `lmplot` 등을 사용하여 `Pclass`, `Embarked`, `Age`, `Fare` 분포 및 **생존(Survived)과의 관계** 시각화
  - 고가치 이상치 제외 후(`Fare < 500`) 산점도 시각화
- **전처리**
  - `Sex` → `Sex_encode` (female=0, male=1) 간단 인코딩
  - 사용 특성 예시: `["Pclass", "Sex_encode"]` → 이후 `["Pclass", "Sex_encode", "Fare"]` 로 확장
- **모델**
  - `sklearn.tree.DecisionTreeClassifier` (기본 / `max_depth=5`)
  - `export_graphviz` + `graphviz` 로 트리 구조 시각화
- **결과물**
  - `gender_submission.csv` 를 템플릿으로 사용하여 예측 결과를
    - `decision_tree.csv`
    - `decision_tree_3f.csv` 로 저장

### 2) Pandas 기초 다루기
- `pandas_example.csv`(euc‑kr, `index_col='회차'`) 로 **파일 인코딩/인덱스 지정** 실습
- DataFrame 선택/가공/요약 통계 등의 **핵심 동작** 연습

### 3) MNIST 오토인코더 *(작성 중)*
- `tensorflow.keras.datasets.mnist` 데이터 로드 & 정규화
- `Sequential` 기반 오토인코더 **모델 정의/학습 셀 스켈레톤**
- 추후: 인코더/디코더 구조 완성, 학습 곡선 및 복원 시각화 추가 예정

### 4) VGG16 전이학습 *(작성 중)*
- `ImageDataGenerator` 를 통한 증강 파이프라인
- `VGG16`(ImageNet 사전학습) 기반 분류기 구성 초안
- 예제 데이터: `!git clone https://github.com/taehojo/data-ch20.git` (교재 예제용 공개 데이터)
- 추후: 학습/검증 스크립트 완성, 성능 지표 및 혼동행렬 시각화 추가 예정

---

## 🔧 실행 환경

- Python 3.12+
- 기본 라이브러리
  - 데이터/머신러닝: `pandas`, `numpy`, `scikit-learn`
  - 시각화: `matplotlib`, `seaborn`
  - 딥러닝: `tensorflow` (Keras 포함)
  - 트리 시각화: `graphviz` (파이썬 패키지 + **시스템 Graphviz** 설치 필요)

> **Graphviz 주의**: `export_graphviz` 결과를 시각화하려면 OS에 Graphviz 바이너리 설치 및 PATH 설정이 필요합니다. 설치 후 노트북 커널을 재시작하세요.

### 설치 예시

```bash
# 가상환경 권장
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate

pip install --upgrade pip
pip install jupyter pandas numpy seaborn matplotlib scikit-learn tensorflow graphviz
# (필요 시) pydot도 함께 설치
pip install pydot
```

---

## ▶️ 재현 방법

1. **데이터 준비**
   - `./data/` 폴더에 `train.csv`, `test.csv`, `gender_submission.csv` 를 위치시킵니다.
   - `pandas_example.csv` 파일은 euc‑kr 인코딩이며, 노트북에서 `index_col='회차'` 로 읽습니다.

2. **Jupyter에서 노트북 실행**
   - `jupyter notebook` 또는 VS Code(.ipynb)에서 `study.ipynb` 열기
   - 상단부터 **순서대로 실행** (시각화 셀은 백엔드 설정 필요 시 `matplotlib inline` 확인)

3. **의사결정나무 제출 파일 생성**
   - Titanic 파트의 모델 훈련 셀 실행 후, 루트에 `decision_tree.csv`(또는 `decision_tree_3f.csv`) 가 생성됩니다.

4. **딥러닝 파트(작성 중)**
   - MNIST 오토인코더와 VGG16 전이학습 섹션은 스켈레톤이 준비되어 있습니다.
   - 주석의 TODO 를 채워 **모델 레이어 정의 → 컴파일 → 학습 → 평가/시각화** 순으로 확장하세요.

---

## 📊 지표 & 개선 메모

- 현재 노트북은 **개념 이해와 파이프라인 실습**에 초점이 있어, 정확도/정밀도/재현율/SMAPE 등의 **정량 지표 기록은 최소화**되어 있습니다.
- 향후 개선 제안
  - `train/valid` 분리 및 교차검증으로 **일관된 평가** 수행
  - 전처리 고도화: 결측치/이상치 처리, 범주형 원‑핫 인코딩, 스케일링
  - 모델 확장: `RandomForest`, `GradientBoosting`, `XGBoost/LightGBM`
  - MLflow/Weights & Biases 등으로 **실험 관리**
  - 딥러닝 파트 완성: 오토인코더 구조 확정, 전이학습 파인튜닝, `EarlyStopping`/`ReduceLROnPlateau` 콜백 추가

---

## ❗️자주 겪는 이슈

- **Graphviz 관련 에러**: `ExecutableNotFound` → 시스템 Graphviz 설치/재설치 후 PATH 반영
- **한글 CSV 읽기 에러**: `UnicodeDecodeError` → `encoding='euc-kr'` 지정
- **Keras/TensorFlow GPU 미인식**: 학습 목적에 따라 **CPU로도 충분**. GPU 사용 시 드라이버·CUDA/cuDNN 버전 호환 확인

---

## 📚 참고

- Kaggle Titanic: Machine Learning from Disaster (데이터 사용)
- scikit‑learn Decision Tree & graphviz 문서
- TensorFlow/Keras MNIST 예제
- 전이학습 예제 데이터: `taehojo/data-ch20` (공개 예제)

> 외부 데이터/코드는 각 출처의 **라이선스**를 따릅니다. 이 저장소의 자체 코드는 학습 목적의 예제이며, 별도 명시가 없다면 MIT 라이선스를 권장합니다.
