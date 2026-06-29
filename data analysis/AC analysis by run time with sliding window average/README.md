# AC analysis by run time with sliding window average
실험 시기: 22.07.19

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

input data: 21년 12월 ~ 22년 5월 (AC1 data)

* runtime: 가동시간
* energy cons: econs(=43.54*gas_consumption)
* energy gen: eprod(=flow_rate*(supply_temp-return_temp), 비열을 계산에서 제외함)
* hue: AC_supply_temp(AC에서 header로 공급하는 물의 온도) - AC_return_temp(header에서 AC로 환수되는 물의 온도)

runtime_COP_(int).png: window size가 (int)일 때 가동시간에 따른 COP scatter plot

runtime_energycons_(int).png: window size가 (int)일 때 가동시간에 따른 econs scatter plot

runtime_energygen_(int).png: window size가 (int)일 때 가동시간에 따른 eprod scatter plot

---

## 1. 실험 목적(박이사님 의견)
* COP의 경우 1분단위로 데이터를 분석할 경우 변동성이 크기 때문에 부적합하다.
* 때문에 1분이 아닌 긴 시간에 대해 데이터를 분석해야 경향을 확인할 수 있다.

---

## 2. 실험 결과
* window를 넓게 가져갈수록 데이터의 폭이 줄어들었다. (박이사님 의견)