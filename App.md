<details>
<summary> 
 <a href = "https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#ar">AR</a>
</summary>
<div markdown="1">

  - [상황 : "AR 모드" 클릭 시 / 증상 : 카메라가 안 뜨는 문제](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#%EC%83%81%ED%99%A9--ar-%EB%AA%A8%EB%93%9C-%ED%81%B4%EB%A6%AD-%EC%8B%9C--%EC%A6%9D%EC%83%81--%EC%B9%B4%EB%A9%94%EB%9D%BC%EA%B0%80-%EC%95%88-%EB%9C%A8%EB%8A%94-%EB%AC%B8%EC%A0%9C)
  - [상황 : 3D 스캔 후 / 증상 : 문구 - "AR Tracking lost" 또는 "Keep at least 40cm away from patient. Too close!"](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#%EC%83%81%ED%99%A9--3d-%EC%8A%A4%EC%BA%94-%ED%9B%84--%EC%A6%9D%EC%83%81--%EB%AC%B8%EA%B5%AC---ar-tracking-lost-%EB%98%90%EB%8A%94-keep-at-least-40cm-away-from-patient-too-close)
  - [상황 : 사용 중 / 증상 : "AR Tracking lost" 이후 정합이 틀어진 경우](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#%EC%83%81%ED%99%A9--%EC%82%AC%EC%9A%A9-%EC%A4%91--%EC%A6%9D%EC%83%81--ar-tracking-lost-%EC%9D%B4%ED%9B%84-%EC%A0%95%ED%95%A9%EC%9D%B4-%ED%8B%80%EC%96%B4%EC%A7%84-%EA%B2%BD%EC%9A%B0)
  - [상황 : AR 스캔 중 / 증상 : 문구 - "STTracker received varying color exposure but the..."](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#ar-%EC%8A%A4%EC%BA%94-%EC%A4%91-sttracker-received-varying-color-exposure-but-the-%EB%9D%BC%EB%8A%94-%EB%A9%94%EC%8B%9C%EC%A7%80%EA%B0%80-%EB%9C%B0-%EB%95%8C)


</div>
</details>

<details>
 <summary><a href = "https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#ETC">Etc</a></summary>
<div markdown="1">

- [상황 : SKIA App 업데이트 이후 / 증상 : 성능저하 등 정상 작동이 안 됨](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#skia-app-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EC%9D%B4%ED%9B%84-%EC%84%B1%EB%8A%A5%EC%A0%80%ED%95%98-%EB%93%B1-%EC%A0%95%EC%83%81-%EC%9E%91%EB%8F%99%EC%9D%B4-%EC%95%88-%EB%90%98%EB%8A%94-%EA%B2%BD%EC%9A%B0)
- [상황 : 앱 실행 시 / 증상 : 문구 - "Developer Mode Required"](https://github.com/SKIAHongJinHo/thisiscat2/wiki/App#%EC%95%B1-%EC%8B%A4%ED%96%89-%EC%8B%9C-developer-mode-required-%EB%9D%BC%EB%8A%94-%EA%B2%BD%EA%B3%A0-%EB%AC%B8%EA%B5%AC%EA%B0%80-%EB%82%98%EC%98%A4%EB%8A%94-%EA%B2%BD%EC%9A%B0)

</div>
</details>

---

<h1>AR</h1>

### 상황 : "AR 모드" 클릭 시 / 증상 : 카메라가 안 뜨는 문제
  * iPad의 우측 상단부에서, 위에서 아래 방향으로 드래그하여 탭을 열어 밝기를 조절한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/d1391a95-a9a0-4089-b468-fcae582d8394)

### 상황 : 3D 스캔 후 / 증상 : 문구 - "AR Tracking lost" 또는 "Keep at least 40cm away from patient. Too close!"
  * Scene이 다시 대상에 맞을 때까지 대상으로부터 디바이스를 멀리 한다. (40cm 이상, 150cm 이하 권장)
  * 3D 스캔을 다시 한다.
Scene : AR 스캔 성공 시 생성되는 영역

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/36030f59-e225-4062-bc59-913a11699188)

### 상황 : 사용 중 / 증상 : "AR Tracking lost" 이후 정합이 틀어진 경우
  * "AR 스캔 절차"를 다시 수행한다

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/b578558c-fe62-41fc-8291-8e8dd4df477b)

### 상황 : AR 스캔 중 / 증상 : 문구 - "STTracker received varying color exposure but the..."
  * 오른쪽에 카메라 버튼을 누르고 처음부터 다시 스캔 진행

![IMG_1150](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/1394823e-4909-477c-bf00-c4cf242ffcc0)

---

<h1>Etc</h1>

### 상황 : SKIA App 업데이트 이후 / 증상 : 성능저하 등 정상 작동이 안 됨
  * Calibration 폴더 내의 "Structure App" 을 실행한다.
  * ⓘ 아이콘 을 클릭하여 정보를 확인한다.
  * Firmware Version 을 확인하고 업데이트가 있을 경우 업데이트를 한다.

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/7ad80ff3-cf38-4c1d-b99c-18ae3fc6ce46)

### 상황 : 앱 실행 시 / 증상 : 문구 - "Developer Mode Required"
  * Developer Mode 를 켜준다.
  * "Settings" -> "Privacy & Security" -> "Developer Mode" -> On

![image](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/65ecdec0-bb6d-49de-9fc3-9e82a21c4392)


