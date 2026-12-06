# BigData_HW3
BigData_HW3

## 📁 Project Structure

```text
BigData_HW3/
├── data/
│   ├── train.csv                          # Kaggle Titanic 학습 데이터셋
│   └── test.csv                           # Kaggle Titanic 테스트 데이터셋
├── notebooks/
│   └── titanic_ml_pipeline.ipynb          # EDA, 전처리 비교, 모델 학습·평가 및 SHAP 분석 노트북
├── outputs/
│   ├── figures/
│   │   ├── eda_countplot_barplot.png      # 타겟 분포 및 범주형 변수별 생존율 시각화
│   │   ├── eda_histogram.png              # 수치형 변수 분포 히스토그램
│   │   ├── eda_boxplot.png                # 수치형 변수 이상치 탐색 박스플롯
│   │   ├── eda_heatmap.png                # 변수 간 상관관계 히트맵
│   │   ├── feature_importance.png         # 변수 중요도 상위 피처 시각화
│   │   └── shap_summary.png               # SHAP 기반 모델 해석 요약 그래프
│   └── experiment_results.csv             # Base, Exp-1, Exp-2, Exp-3 및 모델별 성능 비교표
├── requirements.txt                       # 실행 환경 의존성 목록
└── README.md                              # 프로젝트 개요, 실행 방법 및 실험 요약
