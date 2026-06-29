# STAT
실험 시기: 22.08.17

사용 데이터: 동대구 백화점 1분단위 데이터
> https://github.com/autosemantics/Boltzmann_Modelling/tree/data_extractor 에서 추출가능

displot folder : 각 대상 별 displot

displot_by_state : 각 요소별 state(steady, transient)에 따른 displot

kdeplot : 각 요소별 state에 따른 kde plot

---
## 1. 실험 목적
* 평균, 표준편차 등 동대구 1분단위 데이터에 대해 기본적인 통계분석 진행

## 2. 실험 결과
---
### 1) flow rate
|값|count|
|:--:|:--:|
|<span style="color:red">0|545|
|**10**|2847|
|**20**|1117|
|**30**|542|
|**40**|46|
|<span style="color:red">50|1|
* avg = 13.53, stddev = 4.51
* avg_out = 15.14, stddev = 2.65
* _out : 0과 50을 빼고 계산한 결과(outlier라고 간주)
---
### 2) gas consumption
|값|count|
|:--:|:--:|
|<span style="color:red">0|1263|
|<span style="color:red">1|86|
|**2**|230|
|**3**|655|
|**4**|1975|
|**5**|686|
|**6**|163|
|<span style="color:red">7|36|
|<span style="color:red">8|3|
|<span style="color:red">9|1|
* avg = 2.96, stddev = 0.38
* avg_out = 3.97, stddev = 0.1
---
### 3) AC supply temp
* 정상 데이터 판단 기준 : Q1 - 1.5*IQR ~ Q3 + 1.5*IQR
* avg = 35.69, std = 3.56
* avg_out = 36.04, std_out = 2.9
---
### 4) AC return temp
* avg = 31.42, std = 3.55
* avg_out = 31.47, std = 3.47
---
### 5) AC temp gap
* avg = 4.26, std = 1.90
* avg_out = 4.27, std = 1.89