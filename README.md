# Machine Learning Fundamentals Projects

본 레포지토리는 **머신러닝 입문** 수준의 **분류 및 회귀** 프로젝트 모음입니다.

각 프로젝트는 하나의 데이터셋을 기반으로 다음 흐름을 따릅니다:

1. Data Understanding
2. Exploratory Data Analysis (EDA)
3. Feature Engineering & Preprocessing
4. Baseline Model
5. Model Improvement
6. Model Comparison
7. Model Saving & Simple Deployment (Gradio / Streamlit)

<br>

---

## 🎯 이 레포의 목적

- 머신러닝 분석 흐름을 직접 경험해보기
- 분류와 회귀 문제 구조 이해
- 선형 모델과 트리 기반 모델 비교
- 모델 성능 해석 및 지표 이해
- 학습한 모델을 실제로 “활용”해보기

※ 본 프로젝트는 고성능 달성이 목적이 아닙니다.  
EDA가 완벽하지 않을 수 있으며, 모델 성능 또한 최적 상태가 아닐 수 있습니다.  
중요한 것은 **분석을 수행하는 과정과, 학습된 모델을 어떻게 활용할 수 있는지 보여주는 것**입니다.

<br>

---

## 📊 프로젝트 목록

| No  | 유형 | 데이터셋                        | 출처   | 주요 모델                                  |
| --- | ---- | ------------------------------- | ------ | ------------------------------------------ |
| 01  | 분류 | Telco Customer Churn            | Kaggle | Logistic Regression, RandomForest, XGBoost |
| 02  | 회귀 | California Housing Prices       | Kaggle | Linear Regression, RandomForest            |
| 03  | 분류 | Dacon 교육용 분류 데이터 (1002) | Dacon  | Logistic Regression, XGBoost               |
| 04  | 회귀 | Airline Passenger Satisfaction  | Kaggle | Linear Regression, XGBoost                 |
| 05  | 분류 | Dacon 교육용 분류 데이터 (1009) | Dacon  | Logistic Regression, RandomForest          |
| 06  | 회귀 | Dacon 공식 회귀 대회 (236029)   | Dacon  | Linear Regression, XGBoost                 |
| 07  | 분류 | Mobile Price Classification     | Kaggle | Logistic Regression, XGBoost               |
| 08  | 회귀 | Dacon 공식 회귀 대회 (236093)   | Dacon  | RandomForest, XGBoost                      |
| 09  | 분류 | Breast Cancer Wisconsin         | Kaggle | Logistic Regression, RandomForest          |
| 10  | 회귀 | Calorie Expenditure Prediction  | Kaggle | Linear Regression, XGBoost                 |
| 11  | 분류 | Heart Disease Dataset           | Kaggle | Logistic Regression, XGBoost               |
| 12  | 회귀 | Insurance Cost Prediction       | Kaggle | Linear Regression, RandomForest            |

각 프로젝트는 독립적인 `.ipynb` 파일로 구성되어 있습니다.

<br>

---

## 📁 데이터셋 안내

본 레포에는 데이터 파일이 포함되어 있지 않습니다.

### 🔹 Kaggle 데이터셋

- Kaggle API를 통해 데이터를 다운로드합니다.
- 데이터 파일은 레포에 저장하지 않습니다.
- 실행 시 개인 Kaggle API 설정이 필요합니다.

  ```bash
  pip install kaggle
  ```

API 토큰(`kaggle.json`)은 절대 GitHub에 업로드하지 마세요.

---

### 🔹 Dacon 데이터셋

- Dacon 사이트에서 직접 다운로드해야 합니다.
- 대회 규정 및 이용 약관에 따라 데이터는 레포에 포함하지 않습니다.

<br>

---

## 🚀 모델 활용 (중요 포인트)

각 프로젝트에서는:

- 학습된 모델을 `joblib`로 저장
- Gradio 또는 Streamlit을 활용한 간단한 예측 인터페이스 구현

  ![Gradio Demo](assets\Telco.gif)

<br>

> 단순히 모델을 학습하는 것에서 끝나는 것이 아니라
> 학습한 모델을 어떻게 활용할 수 있는지까지 경험하는 것을 목표로 합니다.

입력 값을 넣어보고, 예측 확률을 확인하고, 모델이 어떤 판단을 했는지 시각적으로 확인할 수 있습니다.

<br>

---

## 🛠 사용 라이브러리

- pandas
- numpy
- scikit-learn
- xgboost
- matplotlib / seaborn
- shap (일부 프로젝트)
- gradio / streamlit (간단한 배포 실습)

<br>

---

## 👩‍💻 추천 대상

- 머신러닝 입문자
- 데이터 분석 흐름을 정리하고 싶은 학습자
- Kaggle / Dacon 입문자
- 모델 활용까지 경험해보고 싶은 학습자

<br>

---

## 📌 마무리

이 레포는 “정답”을 제공하기 위한 것이 아닙니다.
데이터를 직접 분석하고, 모델을 만들고, 결과를 해석하며,
그 모델을 실제로 활용해보는 경험을 공유하기 위한 프로젝트 모음입니다.
