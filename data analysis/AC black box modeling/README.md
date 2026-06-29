# AC black box modeling
실험 시기: 22.07.22

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

input data: run_time[t](가동 시간), AC_return_temp[t](header에서 AC로 환수되는 물의 온도), flow_rate[t](AC flow rate), gas cons[t] (econs), OA(T_oa), RA(T_ra)

output data: AC_supply_temp[t](AC에서 header로 공급되는 물의 온도)

model: MLP(144, 144, 144, 144, 144, 1)

표 및 그래프 해석 방법: All(모든 input data 사용), X(X를 제외한 나머지 input data 사용)

---
metrics 계산 방법

```
average_predict = np.average(pred)
nrmse = rmse/average_predict
error_mean = np.average(np.abs(pred-real))
error_std = np.std(np.abs(pred-real))
```

---

performance_compare_chart.png: 실험 결과 표

performance_compare_plot.png: 실험 결과 그래프

metrics_add.png: 기존 결과에 metrics를 추가 비교한 결과 표

density.png: 모든 input data를 사용한 상황에서 predict(빨간색)와 real(파란색)의 density plot

rrse_add.png: 기존 결과에 rrse metrics를 추가 비교한 결과 표

---
## 1. 실험 목적
* 기존 optimizer의 경우 가동시작후 30분, 그 이후 두 부분으로 나눠서 eprod와 econs를 고정된 상수값으로 간주하여서 계산했는데 이는 실제와 차이가 발생하게 되고 이러한 차이가 모델의 정확도에 영향을 줄 것으로 예상되기 때문에 이러한 문제를 해결하기 위해 MLP를 이용해서 AC의 동작을 modeling 하고자 함

---
---
---
---
---
실험 시기: 22.08.05
## 1. 실험 목적
* MLP를 이용한 model이 RC circuit modeling/220725_Seminar.pptx p6에 있는 그래프와 비슷한 개형을 보여주는지 확인하고자 함
---
## 2. 실험 방법
* 가동시간, AC_return_temp, flow_rate, OA, RA 값을 고정한 상태로 아래와 같은 방법으로 plot 함
    1. gas_cons를 0에서 10까지 0.1 단위로 증가시킴
    2. MLP 모델을 통해 AC_supply_temp을 예측
    3. 예측한 AC_supply_temp을 통해 eprod를 계산
    4. eprod와 econs를 통해 COP를 계산하고 이를 plot
---
## 3. 실험 결과
* egen_cop.png
* econs가 증가함에 따라 그래프 상 오른쪽 상단(120,3)에서 좌측 하단으로 내려감
* 실제 물리적 현상과 차이가 있다고 보임