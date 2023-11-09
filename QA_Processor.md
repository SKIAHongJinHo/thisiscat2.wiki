# Server Upload

<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>

<tr>
 <td width=100>2023.10.13</td>
 <td width=400> 추가 기능 : <br>Server Upload 실패 시 더 이상 진행할 수 없기 때문에 사용자에게 정보를 알려줄 알림이 필요</td>
 <td width=400>Upload 에 실패 시 경고 알림창<br><br> before : <br>없음<br><br>after : <br>발생 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/118">#118</a> </td>
</tr>

<tr>
 <td width=100>2023.10.13</td>
 <td width=400>Bug : <br>Bone Segmentation 후 Server 로 Upload 가 미작동</td>
 <td width=400>Bone Segmentation 후 Server 로 Upload 시<br><br> before : <br> 실패 <br><br>after : <br>성공 및 dev 페이지에서 데이터 확인 가능 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/144">#144</a> </td>
</tr>

<tr>
 <td width=100>2023.10.20</td>
 <td width=400>Bug : <br>AR 데이터를 서버에 업로드하지 않은 상황에서 "AR data is already uploaded" 알림이 발생</td>
 <td width=400>Patient List 에서 UPLOADED 표시 안 돼 있는 데이터를 연 다음 segmentation 후 server upload 버튼 클릭 시 <br><br> before : <br>"AR data is already uploaded" 알림 발생 <br><br>after : <br>알림 없이 업로드 성공 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/141">#141</a> </td>
</tr>

<tr>
 <td width=100>2023.08.31</td>
 <td width=400>추가 기능 : <br>Processor 실행 중에 발생한 Crash Log 를 서버에서 수집하여<br> 개발자가 디버깅에 이용할 필요</td>
 <td width=400>Processor 실행 중 Crash를 발생하면 해당 Log 서버 업로드 <br><br> before : <br> 미적용 <br><br> after : <br> 지원 및 dev page에서 확인 가능 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/34">#34</a> </td>
</tr>
</table>

# Volume 및 Nrrd

<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>

<tr>
 <td width=100>2023.10.03</td>
 <td width=400> Bug : <br>Skin 을 일부분 지운뒤 Show AR 작동시 반영 안되는 문제</td>
 <td width=400>Eraser 로 Skin 삭제 후 Show AR 사용 시 AR Mesh 가 Segmentation 의 <br><br> before : <br>변경 사항을 미반영<br><br> after : <br>최신 변경 사항을 반영<br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/130">#130</a> </td>
</tr>

<tr>
 <td width=100>2023.09.28</td>
 <td width=400> 추가 기능 :<br>App 에서 사용할 Label Color 값을 Processor 에서<br> Nrrd 파일에 저장할 필요</td>
 <td width=400>Dicom File을 신규로 올린 다음 lesion , Skin , Bone을 생성한 다음 캐시 폴더의 nrrd 파일의 값이 <br><br> before : <br>`lesion1:= 3` 형식으로 저장되고 Color값 및 Nrrd Version 정보가 없다<br><br>after : <br> `segValue`와 Color 가 `{ Key :Value }` 형태로 저장, Nrrd Version 정보 제공 및 App에서 Label Color를 확인 가능<br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/122">#122</a> </td>
</tr>

<tr>
 <td width=100>2023.09.25</td>
 <td width=400> 추가 기능 : <br>상단 메뉴바의 logout을 이용하는 경우 <br>Slice View와3D View에 데이터가 남아 있어 조작이 가능하여<br> View Clear 기능 필요</td>
 <td width=400>Dicom 파일을 Patient List에서 연 다음 상단 메뉴의 Logout을 이용하여 View의 데이터가<br><br>before : <br>남아있음<br><br> after : <br> 없어짐<br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/3">#3</a> </td>
</tr>

<tr>
 <td width=100>2023.08.31</td>
 <td width=400> 추가 기능 : <br>Label Clear 시 실행 속도가 느린 UpdateRoi 구조 개선 필요</td>
 <td width=400>거의 모든 volume을 Brush로 칠하여 해당 label을 Clear 하면<br><br> before : <br>(1 ~ 10)초 사이의 시간이 걸림 <br><br> after : <br>(1 ~ 4)초 정도의 실행 시간이 걸림  <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/48">#48</a> </td>
</tr>

<tr>
 <td width=100>2023.09.12</td>
 <td width=400> Bug : <br>한글 encoding 사용 시 nrrd header가 비정상적으로 커져 업로드가 오래 걸리는 문제 발생</td>
 <td width=400>Processor에서 AR File 생성 및 업로드 시 5초 <br><br> before: <br>이상 걸리고 nrrd 파일 용량이 30mb를 초과 <br><br> after: <br>미만의 시간이 걸리고 nrrd 파일 용량이 1mb  미만 <br> &nbsp; </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/113">#113</a> </td>
</tr>

<tr>
 <td width=100>2023.10.20</td>
 <td width=400> Bug : <br>Patient List에서 환자 데이터 Open시 IndexOutOfRangeException Error 발생 </td>
 <td width=400>Patient ID : `AN_ID_20230628161133` , Series ID : `251` 파일<br><br> before : <br> 열면 Crash Log가 발생 <br><br> after : <br>정상적으로 열 수 있다  <br> &nbsp;  </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/148">#148</a> </td>
</tr>

</table>

# UI

<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>

<tr>
 <td width=100>2023.10.16</td>
 <td width=400> 추가 기능 : <br>Breast 버전으로 설정된 아이콘, 로고 이미지 변경</td>
 <td width=400>상단 메뉴 및 설정창의 로고 아이콘 변경<br><br> before : <br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/2b03e13a-eb6a-4d0c-a501-74ecb9e75c34)"/><br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/a6cf362a-dafd-4393-b31e-948048a23e7a)"/><br><br>after : <br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/696a4664-397d-45f5-b0d7-e575349db21a)"/><br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/39783c6f-5b10-4d07-b2a3-e8a6e9779397)"/><br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/150">#150</a> </td>
</tr>

<tr>
 <td width=100>2023.10.16</td>
 <td width=400>추가 기능 : <br>확증 임상에서 사용하는 버전과 새로운 아이콘 및 사용법에 따른 <br> Lesion List UI & UX 변경</td>
 <td width=400>Label List 창의 Clear, Visible(눈모양) 아이콘 변경<br>Auto Segmentation 아이콘 위치 및 이미지 변경<br><br> before : <br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/f5f8bc49-e5e8-42be-b297-d52dcf8c2aa1"/><br><br> after : <br><img src ="https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/350f7e8a-c397-4f20-b091-171aea9d1ce0)"/><br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/92">#92</a> </td>
</tr>

<tr>
 <td width=100>2023.09.01</td>
 <td width=400>추가 기능 : <br>lesion -> Label로 용어 변경</td>
 <td width=400>Lesion List,<br>Hotkey List Popup<br>( Live Wire , Magic Wand , ROI Sphere의 Detail 문구 중 lesion ) <br><br> before : <br>변경 없음 <br><br> after : <br>Lesion -> Label로 변경<br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/91">#91</a> </td>
</tr>

<tr>
 <td width=100>2023.07.20</td>
 <td width=400>Bug : <br>마우스 포인터가 view를 벗어날 시 <br>brush 및 eraser preview가 계속 표시되어<br> 사용자가 사용에 혼동을 주어 수정</td>
 <td width=400>마우스 포인터가 view를 벗어날 시 brush 및 eraser preview가 <br><br> before : <br>출력 <br><br>  after : <br>사라짐 <br> &nbsp; </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/5">#5</a> </td>
</tr>
</table>

# Config

<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>

<tr>
 <td width=100>2023.10.05</td>
 <td width=400>추가 기능 :<br>App 에서 병변 모드가 on / off 를 지원할 수 있게 Processor에서 <br> `skinProjection` 옵션을 설정할 수 있도록 변경</td>
 <td width=400>before : <br>`skinProjection` 관련된 설정 불가 <br><br> after : <br>Processor에서  Config 파일에서 `LabelMeshDefaultSkinProjection` 을 통해 설정 가능 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/135">#135</a> </td>
</tr>

<tr>
 <td width=100>2023.09.08</td>
 <td width=400>추가 기능 :<br>배포 시 버전 관리의 필요</td>
 <td width=400>Processor를 빌드한 후 버전관리 기능<br><br> before : <br>미지원 <br><br> after : <br>지원 - DefaultSetting.json 파일을 생성한 후 `RequiredParentProcess` 에 "Update&Run.exe" , `RequiredArgument`에 "skia"를 작성하여 저장한 다음 Update&Run.exe 와 실행 파일을 이용<br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/100">#100</a> </td>
</tr>


</table>

# Network

<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>
<tr>
 <td width=100>2023.08.11</td>
 <td width=400>Bug :<br>서버에서 Jwt authentication header 를 사용하지 않는 AllowAnonymous API 들을 호출하는 함수들(`SignIn`, `GetVersion`)을 Jwt header 없이 호출하면 인증 오류 ( `status : 401` )가 발생하던 문제 발생</td>
 <td width=400>AllowAnonymous API (`SignIn`, `GetVersion`) 를 호출시<br><br> before : <br>인증 오류( `status : 401` ) 반환 <br><br> after : <br>성공 메시지 ( `status : 200` ) 반환 <br> &nbsp;</td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/76">#76</a> </td>
</tr>
</table>


# Etc
<table>
<tr>
 <td width=100>적용 일자</td>
 <td width=400>Bug-문제 상황/추가 기능-배경</td>
 <td width=400>테스트 절차</td>
 <td width=100>관련 이슈</td>
</tr>
<tr>
 <td width=100>2023.10.16</td>
 <td width=400>Bug : <br>packages.config 에 필요한 DLL이 누락되어 있어 file not found error 발생</td>
 <td width=400>before : <br>Commit ( 72763df ) 에서 실행한 후 file not found 문제가 발생 <br><br> after : <br> 유니티를 열었을 때 모든 Package 들을 다운로드 및 사용 가능 <br> &nbsp; </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/140">#140</a> </td>
</tr>
<tr>
 <td width=100>2023.07.18</td>
 <td width=400>추가 기능 : <br>환자 데이터 로드 전에 ToolBar, Slice View ,3D View 조작의 여지가 있어 비활성화 필요</td>
 <td width=400>환자 데이터 로드 전에 ToolBar, Slice View, 3D View의 모든 버튼 클릭<br><br> before : <br>가능 <br><br> after : <br>불가능 <br> &nbsp;  </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/2">#2</a> </td>
</tr>
<tr>
 <td width=100>2023.08.03</td>
 <td width=400>추가 기능 : <br>MarsProcessor.json 파일의 내용이 들여쓰기가 되지 않아 가독성이 안 좋아 개선 필요</td>
 <td width=400>MarsProcessor.json 및 DefaultConfig.json에서 들여쓰기<br><br>before : <br>미적용 <br><br> after : <br>적용 <br> &nbsp; </td>
 <td width=100> <a href = "https://github.com/dev-skia/mars-processor/issues/6">#6</a> </td>
</tr>
</table>

---------------------------------



# Server Upload

|적용 일자|Bug-문제 상황/추가 기능-배경 <img width=300/>|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.10.13| 추가 기능 : <br>Server Upload 실패 시 더 이상 진행할 수 없기 때문에 사용자에게 정보를 알려줄 알림이 필요 |Upload 에 실패 시 경고 알림창<br><br> before : <br>없음<br><br>after : <br>발생 <br> &nbsp;|[#118](https://github.com/dev-skia/mars-processor/issues/118)|
|2023.10.13| Bug : <br>Bone Segmentation 후 Server 로 Upload 가 미작동 |Bone Segmentation 후 Server 로 Upload 시<br><br> before : <br> 실패 <br><br>after : <br>성공 및 dev 페이지에서 데이터 확인 가능 <br> &nbsp;|[#144](https://github.com/dev-skia/mars-processor/issues/144)|
|2023.10.20| Bug : <br>AR 데이터를 서버에 업로드하지 않은 상황에서 "AR data is already uploaded" 알림이 발생 |Patient List 에서 UPLOADED 표시 안 돼 있는 데이터를 연 다음 segmentation 후 server upload 버튼 클릭 시 <br><br> before : <br>"AR data is already uploaded" 알림 발생 <br><br>after : <br>알림 없이 업로드 성공 <br> &nbsp;|[#141](https://github.com/dev-skia/mars-processor/issues/141)|
|2023.08.31|추가 기능 : <br>Processor 실행 중에 발생한 Crash Log 를 서버에서 수집하여<br> 개발자가 디버깅에 이용할 필요 |Processor 실행 중 Crash를 발생하면 해당 Log 서버 업로드 <br><br> before : <br> 미적용 <br><br> after : <br> 지원 및 dev page에서 확인 가능 <br> &nbsp;|[#34](https://github.com/dev-skia/mars-processor/issues/34)|

# Volume 및 Nrrd

|적용 일자|Bug-문제 상황/추가 기능-배경 <img width=300/>|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.10.03| Bug : <br>Skin 을 일부분 지운뒤 Show AR 작동시 반영 안되는 문제 |Eraser 로 Skin 삭제 후 Show AR 사용 시 AR Mesh 가 Segmentation 의 <br><br> before : <br>변경 사항을 미반영<br><br> after : <br>최신 변경 사항을 반영<br> &nbsp;|[#130](https://github.com/dev-skia/mars-processor/issues/130)|
|2023.09.28| 추가 기능 :<br>App 에서 사용할 Label Color 값을 Processor 에서<br> Nrrd 파일에 저장할 필요 |Dicom File을 신규로 올린 다음 lesion , Skin , Bone을 생성한 다음 캐시 폴더의 nrrd 파일의 값이 <br><br> before : <br>`lesion1:= 3` 형식으로 저장되고 Color값 및 Nrrd Version 정보가 없다<br><br>after : <br> `segValue`와 Color 가 `{ Key :Value }` 형태로 저장, Nrrd Version 정보 제공 및 App에서 Label Color를 확인 가능<br> &nbsp;|[#122](https://github.com/dev-skia/mars-processor/issues/122)|
|2023.09.25| 추가 기능 : <br>상단 메뉴바의 logout을 이용하는 경우 <br>Slice View와3D View에 데이터가 남아 있어 조작이 가능하여<br> View Clear 기능 필요|Dicom 파일을 Patient List에서 연 다음 상단 메뉴의 Logout을 이용하여 View의 데이터가<br><br>before : <br>남아있음<br><br> after : <br> 없어짐<br> &nbsp;|[#3](https://github.com/dev-skia/mars-processor/issues/3)|
|2023.08.31| 추가 기능 : <br>Label Clear 시 실행 속도가 느린 UpdateRoi 구조 개선 필요|거의 모든 volume을 Brush로 칠하여 해당 label을 Clear 하면<br><br> before : <br>(1 ~ 10)초 사이의 시간이 걸림 <br><br> after : <br>(1 ~ 4)초 정도의 실행 시간이 걸림  <br> &nbsp; |[#48](https://github.com/dev-skia/mars-processor/issues/48)|
|2023.09.12| Bug : <br>한글 encoding 사용 시 nrrd header가 비정상적으로 커져 업로드가 오래 걸리는 문제 발생 |Processor에서 AR File 생성 및 업로드 시 5초 <br><br> before: <br>이상 걸리고 nrrd 파일 용량이 30mb를 초과 <br><br> after: <br>미만의 시간이 걸리고 nrrd 파일 용량이 1mb  미만 <br> &nbsp; |[#113](https://github.com/dev-skia/mars-processor/issues/113) |
|2023.10.20 |Bug : <br>Patient List에서 환자 데이터 Open시 IndexOutOfRangeException Error 발생 |Patient ID : `AN_ID_20230628161133` , Series ID : `251` 파일<br><br> before : <br> 열면 Crash Log가 발생 <br><br> after : <br>정상적으로 열 수 있다  <br> &nbsp; |[#148](https://github.com/dev-skia/mars-processor/issues/148)|

# UI

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.10.16|추가 기능 : <br>Breast 버전으로 설정된 아이콘, 로고 이미지 변경 | 상단 메뉴 및 설정창의 로고 아이콘 변경<br><br> before : <br>![legacy](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/2b03e13a-eb6a-4d0c-a501-74ecb9e75c34)<br>![legaycsetting](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/a6cf362a-dafd-4393-b31e-948048a23e7a)<br><br>after : <br>![new](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/696a4664-397d-45f5-b0d7-e575349db21a)<br>![newsetting](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/39783c6f-5b10-4d07-b2a3-e8a6e9779397)<br> &nbsp;|[#150](https://github.com/dev-skia/mars-processor/pull/150)|
|2023.10.16|추가 기능 : <br>확증 임상에서 사용하는 버전과 새로운 아이콘 및 사용법에 따른 <br> Lesion List UI & UX 변경| Label List 창의 Clear, Visible(눈모양) 아이콘 변경<br>Auto Segmentation 아이콘 위치 및 이미지 변경<br><br> before : <br>![legacy](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/f5f8bc49-e5e8-42be-b297-d52dcf8c2aa1)<br><br> after : <br>![new](https://github.com/SKIAHongJinHo/thisiscat2/assets/134254983/350f7e8a-c397-4f20-b091-171aea9d1ce0)<br> &nbsp; |[#92](https://github.com/dev-skia/mars-processor/issues/92)|
|2023.09.01|추가 기능 : <br>lesion -> Label로 용어 변경.|Lesion List,<br>Hotkey List Popup<br>( Live Wire , Magic Wand , ROI Sphere의 Detail 문구 중 lesion ) <br><br> before : <br>변경 없음 <br><br> after : <br>Lesion -> Label로 변경<br> &nbsp;|[#91](https://github.com/dev-skia/mars-processor/issues/91)|
|2023.07.20|Bug : <br>마우스 포인터가 view를 벗어날 시 <br>brush 및 eraser preview가 계속 표시되어<br> 사용자가 사용에 혼동을 주어 수정 | 마우스 포인터가 view를 벗어날 시 brush 및 eraser preview가 <br><br> before : <br>출력 <br><br>  after : <br>사라짐 <br> &nbsp; |[#5](https://github.com/dev-skia/mars-processor/issues/5)|

# Config

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.10.05|추가 기능 :<br>App 에서 병변 모드가 on / off 를 지원할 수 있게 Processor에서 <br> `skinProjection` 옵션을 설정할 수 있도록 변경 | before : <br>`skinProjection` 관련된 설정 불가 <br><br> after : <br>Processor에서  Config 파일에서 `LabelMeshDefaultSkinProjection` 을 통해 설정 가능 <br> &nbsp;|[#135](https://github.com/dev-skia/mars-processor/issues/135)|
|2023.09.08|추가 기능 :<br>배포 시 버전 관리의 필요 |Processor를 빌드한 후 버전관리 기능<br><br> before : <br>미지원 <br><br> after : <br>지원 - DefaultSetting.json 파일을 생성한 후 `RequiredParentProcess` 에 "Update&Run.exe" , `RequiredArgument`에 "skia"를 작성하여 저장한 다음 Update&Run.exe 와 실행 파일을 이용<br> &nbsp; |[#100](https://github.com/dev-skia/mars-processor/issues/100)|

# Network

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.08.11|Bug :<br>서버에서 Jwt authentication header 를 사용하지 않는 AllowAnonymous API 들을 호출하는 함수들(`SignIn`, `GetVersion`)을 Jwt header 없이 호출하면 인증 오류 ( `status : 401` )가 발생하던 문제 발생 |AllowAnonymous API (`SignIn`, `GetVersion`) 를 호출시<br><br> before : <br>인증 오류( `status : 401` ) 반환 <br><br> after : <br>성공 메시지 ( `status : 200` ) 반환 <br> &nbsp;|[#76](https://github.com/dev-skia/mars-processor/issues/76)|

# Etc

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|:---|:---|:---|:---|
|2023.10.16|Bug : <br>packages.config 에 필요한 DLL이 누락되어 있어 file not found error 발생 | before : <br>Commit ( 72763df ) 에서 실행한 후 file not found 문제가 발생 <br><br> after : <br> 유니티를 열었을 때 모든 Package 들을 다운로드 및 사용 가능 <br> &nbsp; |[#140](https://github.com/dev-skia/mars-processor/issues/140)|
|2023.07.18|추가 기능 : <br>환자 데이터 로드 전에 ToolBar, Slice View ,3D View 조작의 여지가 있어 비활성화 필요 |환자 데이터 로드 전에 ToolBar, Slice View, 3D View의 모든 버튼 클릭<br><br> before : <br>가능 <br><br> after : <br>불가능 <br> &nbsp; |[#2](https://github.com/dev-skia/mars-processor/issues/2)|
|2023.08.03|추가 기능 : <br>MarsProcessor.json 파일의 내용이 들여쓰기가 되지 않아 가독성이 안 좋아 개선 필요 |MarsProcessor.json 및 DefaultConfig.json에서 들여쓰기<br><br>before : <br>미적용 <br><br> after : <br>적용 <br> &nbsp;|[#6](https://github.com/dev-skia/mars-processor/issues/6)| 