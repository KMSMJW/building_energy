# Boltzmann_Chillers
Boltzmann Chiller models

시간 기준: 1min

flow_rate[t] = flow[t+1] - flow[t]

gas_consumption[t] = gas[t+1] - gas[t]

input의 경우 microstate 사용: input[t], ... , input[t-d+1]

result_image folder: AC별, d값에 따른 모델 별 성능 비교 표 정리

***

* state parameter : AC_supply_temp(AC에서 header로 공급하는 물의 온도)

* control parameter : gas_consumption(AC에서 1분동안 소모한 가스사용량), flow_rate(primary flow rate)

* disturbance parameter : OA(외기 온도), run_time(AC의 status가 On이 된 이후 경과한 시간)
* * *

1. supply_temp.ipynb
* state[t+1] = f(state[t], conrol[t], disturbance[t])
* input: AC_supply_temp[t], flow_rate[t], gas_consumption[t], OA[t], run_time[t], AC_return_temp[t]
* output: AC_supply_temp[t+1]

* * *
2. flow_rate.ipynb
* control[t] = f(state[t], disturbance[t])
* input: AC_supply_temp[t], OA[t], run_time[t], AC_return_temp[t]
* output: flow_rate[t]

* * *
3. gas_consumption.ipynb
* control[t] = f(state[t], disturbance[t])
* input: AC_supply_temp[t], OA[t], run_time[t], AC_return_temp[t]
* output: gas_consumption[t]
---
---
---
---
---
* flow rate input : OA, run, AC_return_temp, AC_supply_temp
* gas consumption input : OA, run, AC_return_temp, AC_supply_temp
* supply temp input : OA, run, AC_supply_temp, AC_return_temp, flow_rate, gas_consumption