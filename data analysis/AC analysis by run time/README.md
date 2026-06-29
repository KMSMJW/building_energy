# AC analysis by run time
실험 시기: 22.07.18

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

input data: 21년 12월 ~ 22년 5월 (AC1 data)

* runtime: 가동시간
* energy cons: econs(=43.54*gas_consumption)
* energy gen: eprod(=flow_rate*(supply_temp-return_temp), 비열을 계산에서 제외함)
* hue: AC_supply_temp(AC에서 header로 공급하는 물의 온도) - AC_return_temp(header에서 AC로 환수되는 물의 온도)

---
runtime_COP.png: 가동시간에 따른 COP scatter plot

runtime_econs.png: 가동시간에 따른 econs scatter plot

runtime_eprod.png: 가동시간에 따른 eprod scatter plot

---

## 1. 실험 목적
* 가동시간에 따른 COP, econs, eprod의 증가 경향을 확인하고자 함
---
## 2. 실험 결과
* runtime_eprod.png를 보면 가동시간이 증가함에 따라 eprod가 증가하는 모습을 확인할 수 있었음
* runtime_econs.png를 보면 AC설비의 가스출력이 계단식으로 단계별 조작되는 것으로 보임
---
## 3. 보완 사항
* 가스출력이 계단식으로 단계별 조작되는 것으로 보였으나 이는 사실 가스소모량 센서가 적산계이고 최소 단위가 1이기 때문에 아래와 같은 계산식을 적용하면 $$ econs=43.54\times gas\,consumption$$ 43.54의 배수로만 값을 갖을 수 있기 때문에 계단식 출력이 발생하는 것으로 보이는 것이지 실제로 출력인 단계별로 조절되는 것인지는 확인하지 못함