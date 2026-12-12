# 📦 택배 라스트마일 배송시간 예측

| 과목 | 이름 | 학번 |
|---|---|---|
| 기계학습실습 (기말 개별프로젝트) | 김민주 | 23012139 |

## 1. 문제 정의
택배 기사가 택배를 **인수한 순간**, 그 택배가 **몇 분 뒤에 배송 완료될지** 예측한다.

**왜 필요한가?**
- **고객**: "오늘 오후 3시쯤 도착 예정"처럼 정확한 도착 시간을 안내받을 수 있다.
- **택배 기사**: 배송이 오래 걸릴 택배를 미리 파악해 하루 동선과 업무량을 조절할 수 있다.
- **택배 회사**: 배송 지연이 예상되는 구역·기사에 인력을 추가로 배치하는 등 운영을 효율화할 수 있다.

- 문제 유형: 회귀 (Regression)
- 타깃: 배송 소요시간(분) = 배송 완료 시각 − 인수 시각
- 평가 지표: MAE (평균적으로 몇 분 틀리는지)

## 2. 데이터
- 출처: [LaDe: Last-mile Delivery Dataset (Cainiao)](https://huggingface.co/datasets/Cainiao-AI/LaDe) 중 중국 지린시 배송 데이터
- 크기: 31,415행 × 17열 (약 4.6MB)
- 이 저장소의 `data/delivery_jl.csv` 에 포함되어 있음

## 3. 실행 방법 (Google Colab 기준)
1. [Google Colab](https://colab.research.google.com) 에 접속한다.
2. **파일 → 노트북 열기 → GitHub 탭**에서 이 저장소 주소를 입력하고 `LaDe_delivery_time.ipynb` 를 선택한다.
3. Colab 상단 메뉴에서 **런타임 → 모두 실행**을 누른다.
4. 데이터는 따로 업로드할 필요 없다. 노트북 첫 부분에서 이 저장소의 `data/delivery_jl.csv` 를 자동으로 다운로드한다.
5. 전체 실행 시간은 약 10분이다. (그리드서치 부분이 약 5분 소요)

> pandas, numpy, matplotlib, scikit-learn, xgboost 는 Colab에 기본 설치되어 있고, catboost 는 노트북 안에서 `!pip install catboost` 로 자동 설치된다.

## 4. 저장소 구조
```
├── LaDe_delivery_time.ipynb   # 전체 코드 (전처리 → 특성 공학 → 모델 학습 → 튜닝 → 앙상블)
├── data/
│   └── delivery_jl.csv        # 원본 데이터
└── README.md                  # 프로젝트 안내 (이 문서)
```

## 5. 결과 요약
- 최종 모델: GridSearch로 튜닝한 RandomForest
- 평가 데이터 MAE **59.4분** (모든 택배를 평균값으로 예측한 기준 모델 103.1분 대비 약 42% 개선)
