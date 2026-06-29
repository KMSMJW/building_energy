# Boltzmann_AHU
Boltzmann AHU models

시간 기준: 1min

SecondaryFlowRate 단위 : ton/hour

input의 경우 microstate 사용: input[t], ... , input[t-d+1]

result_image floder: d값에 따른 모델 별 성능 비교 표 정리

***

* state parameter : header_return_temp(ahu에서 header로 돌아오는 물의 온도)
* disturbance parameter : header_return_temp, header_supply_temp(header에서 ahu로 공급하는 물의 온도), E_used_ahu, 2nd_flow_rate(secondary flow rate), OA(외기 온도)
* * *

1. header_return_temp.ipynb
* state[t+1] = f(state[t], conrol[t], disturbance[t])
* input: header_return_temp[t], header_supply_temp[t], 2nd_flow_rate[t], OA[t], E_used_ahu[t]
* output: header_return_temp[t+1]

---
---
---
---
* 2nd flow rate input : OA, header_supply_temp, header_return_temp, T_ra_set, T_ra
* header return temp input : OA, header_supply_temp, header_return_Temp, 2nd_flow_rate, T_ra_set, T_ra
* T ra input : OA, header_supply_temp, header_return_Temp, 2nd_flow_rate, T_ra_set, T_ra