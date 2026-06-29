# RC circuit modeling
실험 시기: 22.08.05

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

배경 지식: 220725_Seminar.pptx 참고 (박이사님 발표 자료)

real: 실제 eprod

e_cons: 실제 econs

predict: rc circuit model로 예측한 eprod

---

(int).png: AC1의 경우 총 20번 가동을 했고 각 가동에 대해 rc circuit model을 사용해서 예측한 결과를 plot

---

## 1. 실험 목적
* AC의 eprod 출력 모습이 RC circuit과 유사하여 해당 수식을 사용하여 모델링한다면 기존보다 쉽고 정확한 eprod를 예측할 수 있을 것으로 봄
---
## 2. 실험 방법
* RC circuit model 수식을 보면 R1, R2, C 값에 의해 개형이 결정되기 때문에 real과 pred의 mse를 최소로 하는 R1, R2, C 값을 계산함
---
## 3. 실험 결과
* 그래프를 보면 transient state와 steady state를 비슷하게 예측하는 것을 확인할 수 있음
* steady state의 COP는 R2/R1으로 고정되기 때문에 OA와 같은 요소의 영향을 반영할 수 없다는 문제점이 있음