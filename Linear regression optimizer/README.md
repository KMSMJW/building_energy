# Boltzmann_Chillers_optimizer
Boltzmann Chiller optimizer

coef.csv: 각 chiller 별 linear regression 계수

* Eprod[t] = $\alpha\times$ run_time[t] + $\beta\times$ OA[t] + $\gamma$
* Econs[t] = $\alpha\times$ run_time[t] + $\beta\times$ OA[t] + $\gamma$
* state : tran on = 가동 후 20분까지, tran off = 가동 종료부터 20분 전까지, steady = 나머지

merge.csv: 동대구 백화점 10분 단위 데이터