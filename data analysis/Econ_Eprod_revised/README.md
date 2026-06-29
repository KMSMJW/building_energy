# Eprod-Econs function revised
실험 시기: 22.11.30

사용 데이터: 동대구 백화점 30분단위 데이터(박이사님 엑셀)

데이터 기간: 2017년 4월 13일 ~ 2019년 7월 16일

---

## 용어 설명
* gen = (AC_supply_temp - AC_return_temp)*flow_rate (하루 적산값, =eprod)
* gen_avg = gen/(하루 가동 시간) (시간 당 평균 Eprod)
* AC = gas_consumption*43.54 (하루 적산값, =econs)
* AC_avg = AC/(하루 가동 시간) (시간 당 평균 Econs)
* pump = AC_pump_power * 3.6 (하루 적산값)
* pump_avg = pump/(하루 가동 시간) (시간 당 평균 pump power)
* COP = gen/AC **or** gen/pump
* COP_avg = gen_avg/AC_avg **or** gen_avg/pump_avg
* inCOP = 1/COP
* inCOP_avg = 1/COP_avg

---

## 1. 실험 목적
* 기존 함수의 fitting 방법: gen - inCOP 함수를 통해 계수를 바꿔가며 fitting(image1.png, image2.png 참조)
* 기존 방식의 문제점
    1. 하루 적산값을 그대로 사용하다 보니 가동시간이 길어질수록 gen, AC 값이 모두 커지는데 이러한 영향을 고려하지 않음(image3.png 참조)
    2. 굳이 gen -inCOP scatter를 통해 fitting한 이유를 모르겠음
        * 대부분 논문에서 gen - COP curve를 fitting 함
        * 추후 박이사님께 문의하니 그 당시 최선이였다고만 하심
---
## 2. 실험 결과
* 하루 적산 값이 아니라 하루 적산 값을 가동시간으로 나눈 값을 사용함(image5.png, image6.png 참조)
* 기존 방식과 새로운 방식으로 fitting한 함수의 차이를 확인할 수 있음(image7.png 참조)