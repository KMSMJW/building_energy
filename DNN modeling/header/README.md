# Boltzmann_Header
Boltzmann Header models

시간 기준: 1min

PrimaryFlowRate, SecondaryFlowRate 단위 : ton/hour

gas_consumption[t] = gas[t+1] - gas[t]

input의 경우 microstate 사용: input[t], ... , input[t-d+1]

result_image floder: d값에 따른 모델 별 성능 비교 표 정리

***

* state parameter : header_supply_temp(header에서 ahu로 공급하는 물의 온도), AC_return_temp(header에서 AC로 돌아오는 물의 온도)

* control parameter : 2nd_flow_rate(secondary flow rate)

* disturbance parameter : OA(외기 온도), header_return_temp(ahu에서 header로 돌아오는 물의 온도), AC_supply_temp(AC에서 header로 공급하는 물의 온도), primary_flow_rate(primary flow rate)
* * *

1. header_supply_temp.ipynb
* state[t+1] = f(state[t], conrol[t], disturbance[t])
* input: header_supply_temp[t], AC_return_temp[t], 2nd_flow_rate[t], OA[t], header_return_temp[t], primary_flow_rate[t]
* output: header_supply_temp[t+1]

* * *
2. AC_return_temp.ipynb
* state[t+1] = f(state[t], control[t], disturbance[t])
* input: header_supply_temp[t], AC_return_temp[t], 2nd_flow_rate[t], OA[t], header_return_temp[t], primary_flow_rate[t]
* output: AC_return_temp[t+1]

* * *
3. 2nd_flow_rate.ipynb
* control[t] = f(state[t], disturbance[t])
* input: header_supply_temp[t], AC_return_temp[t], OA[t], header_return_temp[t], primary_flow_rate[t]
* output: 2nd_flow_rate[t]

---
---
---
---
---
* AC return temp input : OA, header_supply_temp, header_return_temp, AC_supply_temp, AC_return_temp, primary_flow_rate, secondary_flow_rate
* header_supply_temp input : OA, header_supply_temp, header_return_temp, AC_supply_temp, AC_return_temp, primary_flow_rate, secondary_flow_rate