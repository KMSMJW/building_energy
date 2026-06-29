# ahu-header fitting
실험 시기: 22.01.10

TimeUnit = 5min

primary flow=0 & secondary flow>0 인 데이터만 사용

---

## 1. 실험 목적
* ahu에서 사용하는 에너지에 따라 header supply temp이 어떻게 변화하는지 확인하고자 함
* scatter plot 결과 확인 후 적절한 함수(relu)로 fitting 진행
---

## 2. 용어 정의
* gap(t) = header_supply_temp(t+10) - header_supply_temp(t)
* ahu_E = sum(E_used_ahu)
* eused = secondary_flow*(header_supply_temp - header_return_temp)

## 3. 실험 결과
* image1.jpg & image2.jpg, jupyter notebook 내의 metrics 확인