

<details>
<summary> <a href ="https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#%EB%B0%A9%ED%96%A5-%EB%AC%B8%EC%A0%9C">방향 문제</a> </summary>
<div markdown="1">

- [상황 : calibration 시 / 증상 : 상하 방향이 크게 맞지 않는 경우](https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#%EC%83%81%ED%99%A9--calibration-%EC%88%98%ED%96%89-%ED%9B%84--%EC%A6%9D%EC%83%81--%EC%83%81%ED%95%98-%EB%B0%A9%ED%96%A5%EC%9D%B4-%ED%81%AC%EA%B2%8C-%EB%A7%9E%EC%A7%80-%EC%95%8A%EB%8A%94-%EA%B2%BD%EC%9A%B0)

- [상황 : 3D scan 수행 후 상하좌우가 아닌 다른 부분이 맞지 않는 경우 / 증상 : 문구 - "Place the target in the center of the screen."](https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#%EC%83%81%ED%99%A9--3d-scan-%EC%88%98%ED%96%89-%ED%9B%84-%EC%83%81%ED%95%98%EC%A2%8C%EC%9A%B0%EA%B0%80-%EC%95%84%EB%8B%8C-%EB%8B%A4%EB%A5%B8-%EB%B6%80%EB%B6%84%EC%9D%B4-%EB%A7%9E%EC%A7%80-%EC%95%8A%EB%8A%94-%EA%B2%BD%EC%9A%B0--%EC%A6%9D%EC%83%81--%EB%AC%B8%EA%B5%AC---place-the-target-in-the-center-of-the-screen)

</div>
</details>


<details>
<summary> <a href ="https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#etc">Etc</a> </summary>
<div markdown="1">


- [상황 : "Scene Quality" 가 낮음 / 증상 : 문구 - "Advice: Try to find a more messy, or complex-looking area"](https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#%EC%83%81%ED%99%A9--scene-quality-%EA%B0%80-%EB%82%AE%EC%9D%8C--%EC%A6%9D%EC%83%81--%EB%AC%B8%EA%B5%AC---advice-try-to-find-a-more-messy-or-complex-looking-area)

- [상황 : "Scanner" 앱 실행 / 증상 : 문구 -  "Please connect Structure Sensor."](https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration#%EC%83%81%ED%99%A9--scanner-%EC%95%B1-%EC%8B%A4%ED%96%89--%EC%A6%9D%EC%83%81--%EB%AC%B8%EA%B5%AC----please-connect-structure-sensor)


</div>
</details>

---
---

<h1>방향 문제</h1>

### 상황 : calibration 시 / 증상 : 상하 방향이 크게 맞지 않는 경우
  * 고급 설정의 수동 calibration 을 통해 조정을 한 후, "Structure Sensor Calibration" 을 진행

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/a7840aca-ccf4-434e-ae0d-13dcc5c707ab)


### 상황 : 3D scan 수행 후 상하좌우가 아닌 다른 부분이 맞지 않는 경우 / 증상 : 문구 - "Place the target in the center of the screen."
  * calibration 폴더 안의 "Calibration" App 을 실행한다.
    * 물음표 아이콘을 누른다.
    * "Preform refinement" 를 누른다.
    * 화면을 왼쪽에서 오른쪽으로 넘겨가며 진행한다.
    * "Start refinement" 를 누른다.
    * depth calibration 을 진행한다.
    * calibration 이 끝나면 save refinement를 누른다.

  * 장기간 사용하다 보면 depth calibration 의 오차가 발생할 수 있으며 해당 사진과 같다.
  * 해당 사진과 같이 평평한 벽에서 1.2m (4ft) 거리를 두고 진행한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/62aa5fb9-4ecc-4938-958b-39c8ea487b6e)


<h1>Etc</h1>



### 상황 : "Scene Quality" 가 낮음 / 증상 : 문구 - "Advice: Try to find a more messy, or complex-looking area"
  * 센서, 연결 케이블, 디바이스들 간의 연결부를 확인한다.
  * 주변 조명을 밝게 하여 "Indoor Calibration Target" 이 보다 잘 인식되도록 한다.
  * 디바이스를 너무 빠르게 이동하지 않도록 한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/b16980a6-01e5-4391-9a3e-feb3078d31c2)



### 상황 : "Scanner" 앱 실행 / 증상 : 문구 -  "Please connect Structure Sensor."
  *  디바이스 뒤편의 케이블을 연결한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/ee7ab6e8-d180-4033-9e39-84cbc6b3d183)
