# Boltzmann_Modeling
Boltzmann chillers, header, ahu modeling

data(.csv) download link : https://drive.google.com/drive/folders/1TsOiTNhjCWlK9E5REH4snlF0FVmsuPUq

---
## 설명
* 각 부분 별 simulator 학습을 위한 모델들이 각 폴더에 output_name.ipynb 파일로 저장되어 있음
* model 수정이 필요할 경우 각 ipynb 파일의 아래 코드를 수정하면 됨
```
# MLP model
def dnn():
    model = tf.keras.Sequential()
    model.add(tf.keras.layers.Dense(64, activation='relu'))
    model.add(tf.keras.layers.Dense(128, activation='relu'))
    model.add(tf.keras.layers.Dense(128, activation='relu'))
    model.add(tf.keras.layers.Dense(32, activation='relu'))
    model.add(tf.keras.layers.Dense(1))
    return model
```
* model 수정 후 model과 scaler 저장이 필요할 경우 각 ipynb 파일의 아래 코드를 실행시킴(아래는 AC_return_temp 예시)
```
from pickle import dump
model.save("AC_return_temp_model")
dump(scaler_x,open("AC_return_temp_x",'wb'))
dump(scaler_y,open("AC_return_temp_y",'wb'))
```