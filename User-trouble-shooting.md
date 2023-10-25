[<span style="font-size:'40px'; ">Calibration</span>](https://github.com/SKIAHongJinHo/thisiscat2/wiki/Calibration)



# Sensor

* Status LED <img src="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/2f30b5e4-c5eb-41aa-9511-4c8d22f4b0b4"  width=10/>  - 빨간색으로 표시될 때 (Laser 에러)
  * 센서 앞에 장애물이 있는지 확인한다.

* Status LED <img src="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/2f30b5e4-c5eb-41aa-9511-4c8d22f4b0b4"  width=10/>  - 빨간색으로 천천히 깜빡일 때 (전원 에러)
  * 배터리를 충전 후 사용해야 한다.
  * 만약 충전 후에도 같은 증상 반복 시 배터리를 교체해야 될 수도 있으므로 support@skia.kr로 문의한다.

* Status LED <img src="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/2f30b5e4-c5eb-41aa-9511-4c8d22f4b0b4"  width=10/>  - 빨간색으로 빠르게 깜빡일 때 (CPU 에러)
  * CPU 에러가 있다면 센서를 교체해야 할 수도 있으므로 support@skia.kr로 문의한다.

* 앱이 갑자기 멈추거나 꺼지는 경우 or 매칭 완료 시 앱이 멈추는 문제
  * 15분 사용을 권장하며 사용 후 5분간 휴식도 권장한다.

# App

* ‘AR 모드’ 클릭 시 카메라가 안 뜨는 문제
  * iPad의 우측 상단부에서, 위에서 아래 방향으로 드래그하여 탭을 열어 밝기를 조절한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/d1391a95-a9a0-4089-b468-fcae582d8394)

---

* 스캔 후, ‘AR Tracking lost’ 또는 ‘Keep at least 40cm away from patient. Too close!’ 이라는 문구가 나타나는 경우
  * Scene이 다시 대상에 맞을 때까지 대상으로부터 디바이스를 멀리 한다. (40cm 이상, 150cm 이하 권장)
  * 3D 스캔을 다시 한다.
Scene : AR 스캔 성공 시 생성되는 영역

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/36030f59-e225-4062-bc59-913a11699188)

---

* ‘AR Tracking lost’ 이후 정합이 틀어진 경우

  * ‘AR 스캔 절차’를 다시 수행한다

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/b578558c-fe62-41fc-8291-8e8dd4df477b)

---

* AR 스캔 중 ‘STTracker received varying color exposure but the...’ 라는 메시지가 뜰 때
  * 오른쪽에 카메라 버튼을 누르고 처음부터 다시 스캔 진행

![IMG_1150](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/1394823e-4909-477c-bf00-c4cf242ffcc0)


---

* SKIA App 업데이트 이후 성능저하 등 정상 작동이 안 되는 경우 
  * Calibration 폴더 내의 ‘Structure App’ 을 실행한다.
  * ⓘ 아이콘 을 클릭하여 정보를 확인한다.
  * Firmware Version 을 확인하고 업데이트가 있을 경우 업데이트를 한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/7ad80ff3-cf38-4c1d-b99c-18ae3fc6ce46)

---

* 앱 실행 시 ‘Developer Mode Required’ 라는 경고 문구가 나오는 경우
  * Developer Mode 를 켜준다.
  * ‘Settings’ -> ‘Privacy & Security’ -> ‘Developer Mode’ -> On

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/65ecdec0-bb6d-49de-9fc3-9e82a21c4392)






