# 2nd stage_optimizer
실험 시기: 22.12.07

optimizer tool = python pulp

---
## 1. 실험 목적
* 기존 optimizer의 경우 단위 시간 당 생산하는 Eprod 값을 계산할 때 모든 AC에 대해 가동 시작 후 30분 동안은 2600(MJ), 그 이후에는 4250(MJ)을 생산할 수 있다고 가정하고 있다.
* 그러나 실제 AC 별 Eprod 값들을 보면 AC마다 차이가 큰 것을 확인할 수 있다(boxplot.png 참조)
* AC 별로 Eprod값이 차이가 나는 이유는 Eprod = 4.2*(AC_supply_temp - AC_return_temp)*flow_rate인데 AC별로 flow_rate의 차이가 심하기 때문이다.
* 때문에 AC별 Eprod의 차이를 반영해서 optimizer를 수정하였다.
---
## 2. 실험 가정
* AC별로 시간 당 소비하는 gas는 Eprod와 무관하게 동일하다.(https://asi1.slack.com/archives/C028U9BF0MP/p1671003609576929)
* 각 AC들의 최대 출력은 다르다(AC1=6000, AC5=5000, AC2=AC3=AC4=AC6=2500)
* 현재 state에 대해 load(Eused)가 주어졌을 때 AC의 가동 수를 최소화하는 AC On Off 조합을 계산한다.(header에 에너지 저장 기능은 고려하지 않는다)
---
## 3. formulation

$$
x_i=1\quad when\ chiller\ i\ is\ On,\ else\ 0
$$

$$
objective\ function=min\displaystyle\sum_{i}^{}{x_i}
$$

$$
s.t
$$

$$
6000\times x_1+5000\times x_5+2500\times (x_2+x_3+x_4+x_5)\geq E_{prod}
$$

---
## 4. 실험 결과
* actual AC 가동 대수 : 3114
* optimizer AC 가동 대수 : 3033
---
---
---
---
---
실험 시기: 22.12.16

---
## 1. 실험 목적
* 다양한 부하에 대한 e_cons 사용량이 완전히 상수는 아니고 AC별로 7% 정도의 차이가 있는 거라면, e_cons를 최소화 하기 위해서는 단순히 가동대수를 초기화하는게 아니라 필요 부하를 커버하면서 최소의 Eprod를 생산하는 조합으로 AC들을 선택해야 한다.(오박사님 의견)
---
## 2. formula

$$
x_i=1\quad when\ chiller\ i\ is\ On,\ else\ 0\\
$$

$$
objective\ function=min(\displaystyle\sum_{i}^{}{x_i}+\alpha *(E_{prod}-load))\\
$$

$$
s.t\\
$$

$$
6000\times x_1+5000\times x_5+2500\times (x_2+x_3+x_4+x_5) = E_{prod}\\
$$

$$
E_{prod}\geq load
$$

---
## 3. 실험 결과
21.12 ~ 22.05 기간에 대해
* 실제 가동 수: 3134
* optimizer 가동 수: 3034
* 실제 Eprod/CAP_sum = 0.5192
* optimizer Eprod/CAP_sum = 0.5379

    (CAP_sum: 가동 중인 AC들의 max cap 합)

---
---
---
---
---
실험 시기: 22.12.16

---
## 1. 실험 목적
* AC 제품 카탈로그를 보면 부분부하 특성에 따라 연료소비율이 달라지는 것을 확인할 수 있다.
* 이를 optimizer에 반영하기 위해 Eprod - Econs linear regression을 진행하고 해당 함수를 optimizer에 반영하려고 한다.
---
## 2. linear regression 결과
* linear_regression folder 확인
* linear regression 정확도

    |AC|MAPE(%)|
    |:---:|:---:|
    |AC1|2.19|
    |AC2|2.13|
    |AC3|1.88|
    |AC4|2.15|
    |AC5|2.2|
    |AC6|2.1|

---
## 3. formula

$$
eprod_i=eprod\ of\ AC\ i\\
$$

$$
econs_i=econs\ of\ AC\ i\\
$$

$$
objective\ function=min\displaystyle\sum_{i}^{}{econs_i}\\
$$

$$
s.t\\
$$

$$
econs_i=\alpha_i \times eprod_i + \beta_i\\
$$

$$
\displaystyle\sum_{i}{eprod_i}\geq load\\
$$

$$
where\ \alpha\ and\ \beta\ are\ linear\ regression\ parameter
$$

---
## 4. 실험 결과
1. 전체 데이터 실험 결과
    * 실제 econs 값: 3,873,492
    * linaer regression 예측 econs 값: 5,810,662
    * optimizer econs 예측값: 4,585,577
2. GMM 구간 데이터 실험 결과
    * 실제 econs 값: 2,538,773
    * linear regression 예측 econs 값: 2,538,031
    * solver e_cons 예측값: 2,257,157
---
## 5. 문제점
* 30분 단위 데이터에 대해 GMM을 수행하게 되면 1분단위 데이터와 달리 데이터가 적절하게 분리되지 않음
