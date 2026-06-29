# AC anomaly scoring
실험 시기: 22.07.14

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

input data: AC water return temp, AC water supply temp, AC on/off, AC power, AC flowrate, AC gas consumption, AC pump on/off x, AC water pump power, AC pump on/off y, AC refrigerant pump power

training data: 21.12.08 ~ 21.12.31 데이터

scoring data: 21.12 ~ 22.04 데이터

AC.png: 각 AC별로 12월부터 4월까지 anomaly score plot

AC compare.png: 12월부터 3월까지 AC들의 anomaly score 변화 비교

---
## 1. 실험 목적
* pascal project와 관련하여 AC별 이상탐지 실험 테스트(대표님 요청)
---
## 2. 사용 모델
* https://github.com/autosemantics/AnomalyDetection 에서 AE 사용
---