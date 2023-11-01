
# Server Upload

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.10.13|Server Upload 실패시 사용자에게 정보를 알려줄 알림 추가 |before : <br>Upload 중에 서버 연결을 끊으면 경고 알림이 없음<br><br>after : <br>Upload 중에 서버 연결을 끊으면 경고 알림 발생|[#118](https://github.com/dev-skia/mars-processor/issues/118)|
|2023.10.13|Bone Segmentation 후 Server로 Upload 가 안됨|before : <br>모든 Skin을 Eraser로 지우고 Bone Auto Segmentation 기능 사용 후 Server Upload 시 실패 <br><br>after : <br>모든 Skin을 Eraser로 지우고 Bone Auto Segementation 기능 사용 후 Server Upload 성공 및 dev 페이지에서 데이터 확인 가능|[#144](https://github.com/dev-skia/mars-processor/issues/144)|
|2023.10.20| AR 데이터를 서버에 업로드하지 않은 상황에서 AR data is already uploaded 알림이 뜨는 문제 |before : <br>Processor에서 UPLOADED 표시 안 돼 있는 데이터를 연 다음 segmentation 후 server upload 버튼 클릭 시 "AR data is already uploaded" 발생 <br><br>after : <br>Processor에서 UPLOADED 표시 안 돼 있는 데이터를 연 다음 segmentation 후 server upload 버튼 클릭 후 알림 없이 업로드 성공 |[#141](https://github.com/dev-skia/mars-processor/issues/141)|
|2023.08.31| Processor 실행 중에 발생한 Crash Log를 분석해서 서버에 업로드 기능 구현 | before : <br>Processor 실행 중 Crash를 발생시키고 해당 Log 서버 업로드 미적용 <br><br> after : <br>Processor 실행 중 Crash를 발생시키고 해당 Log 서버 업로드 지원 및 dev page에서 확인 가능 |[#34](https://github.com/dev-skia/mars-processor/issues/34)|

# Volume 및 Nrrd

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.10.03| Skin 을 일부분 지운뒤 Show AR 작동시 반영 안되는 문제 | before : <br>Eraser로 Skin 일부분 삭제 후 Show AR 사용 시 AR Mesh가 변경 사항을 반영하지 못함 <br><br> after : <br>Eraser로 Skin 일부분 삭제 후 Show AR 사용 시 AR Mesh가 최신 변경 사항을 반영함 (download (캐시 폴더)로 가서 SKIN.obj 에 정상적으로 반영됐는지 확인) |[#130](https://github.com/dev-skia/mars-processor/issues/130)|
|2023.09.28| nrrd 파일에 확장을 위해 Color 값을 포함하기 위해 리팩토링 | before : <br>Dicom File을 신규로 올린 다음 lesion , Skin , Bone을 생성한 다음 캐시 폴더의 nrrd 파일을 열면 lesion(2 ~ 6) , Skin(1) , Bone(7) 이  `lesion1:= 3` 형식으로 저장되고 Color값 및 Nrrd Version 정보가 없다 <br><br>after : <br>Dicom File 을 신규로 올린 다음 Label , Skin , Bone을 생성한 다음 캐시 폴더의 nrrd 파일을 열어 Label(3 ~ 7) ,Skin(1) , Bone(2) 의 segValue 및 Color 값이 저장하는지 확인한 다음 Processor에서 Server Upload, Show AR , Segmentation을 사용해 본다 |[#122](https://github.com/dev-skia/mars-processor/issues/122)|
|2023.09.25|상단 메뉴바의 logout을 이용하는 경우 Slice View와 3D View에 남아있던 데이터들을 Clear 해주는 기능 구현| before : <br>Dicom 파일을 연 상태에서 상단 메뉴바의 logout을 이용하는 경우 Slice View 및 3D View에 데이터가 그대로 남아있음 <br><br> after : <br>Dicom 파일을 Patient List에서 연 다음 Segmentation Tool로 Label 생성 후 상단 메뉴의 Logout을 이용하여 데이터 Clear 되는지 확인 -> 다시 로그인 후 Patient List로 아무 Dicom을 연 다음 정상적으로 Load 하는지 확인|[#3](https://github.com/dev-skia/mars-processor/issues/3)|
|2023.08.31| Label Clear 시 비효율적인 UpdateRoi 구조 개선| before : <br>거의 모든 volume을 Brush로 칠하여 해당 label을 Clear 하여 (1 ~ 10)초 사이의 시간이 걸림 <br><br> after : <br>비효율적인 UpdateRoi 구조를 개선 하여 before의 방법과 같은 테스트를 진행할 때 (1 ~ 4)초 정도의 실행 시간이 걸림   |[#48](https://github.com/dev-skia/mars-processor/issues/48)|
|2023.09.12| 한글 encoding 사용 시 nrrd header가 비정상적으로 커지는 문제 발생. | before: <br>Processor에서 AR File 생성 및 업로드 시 5초 이상 걸리고 nrrd 파일 용량이 30mb를 초과 <br><br> after: <br>Processor에서 AR File 생성 및 업로드 시 5초 미만의 시간이 걸리고 nrrd 파일 용량이 1mb  미만 |[#113](https://github.com/dev-skia/mars-processor/issues/113) |
|2023.10.20 | [해당 부분](https://github.com/dev-skia/mars-processor/blob/main/Assets/Core/Scripts/VolumeRendering/Volume.cs#L660)에서 Dimension의 x, y가 잘못 설정되어 IndexOutOfRangeException 발생 | before : <br>Patient ID : `AN_ID_20230628161133` , Series ID : `251` 파일 열면 Crash Log가 발생 <br><br> after : <br>Patient ID : `AN_ID_20230628161133` , Series ID : `251` 파일 정상적으로 열 수 있다   |[#148](https://github.com/dev-skia/mars-processor/issues/148)|

# UI

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.10.16|Breast 버전으로 설정된 아이콘, 로고 이미지 변경 | before : <br>Setting Popup 및 메인 로고 이미지 확증 임상 버전으로 설정 <br><br> after : <br>Setting Popup 및 메인 로고 이미지 SKIA-Face 버전을 기본으로 설정|[#150](https://github.com/dev-skia/mars-processor/pull/150)|
|2023.10.16|확증 임상에서 사용하는 버전과 새로운 아이콘 및 사용법에 따른 Lesion List UI & UX 변경|before : <br>Label List에 Clear Text 버튼 및 Auto Segmentation 버튼 ToolBar에 위치<br><br> after : <br>Label List의 아이콘 변경(Clear, Auto Segmentation), Label Clear Alert 추가 |[#92](https://github.com/dev-skia/mars-processor/issues/92)|
|2023.09.01|lesion -> Label로 용어 변경. | before : <br>Lesion List,<br>Hotkey List Popup ( Live Wire , Magic Wand , ROI Sphere의 Detail 문구 중 lesion ) <br><br> after : <br>Lesion List -> Label List ,<br>Hotkey List Popup ( Live Wire , Magic Wand , ROI Sphere의 Detail 문구 중 lesion -> label로 수정 ),<br>설정으로 임상 버전과 일반 버전으로 변경|[#91](https://github.com/dev-skia/mars-processor/issues/91)|
|2023.07.20|마우스 포인터가 view를 벗어날 시 brush 및 eraser preview가 계속 표시됨 | before : <br>마우스 포인터가 view를 벗어날 시 brush 및 eraser preview가 출력 <br><br>  after : <br>마우스 포인터가 view를 벗어날 시 brush 및 eraser preview가 사라짐 |[#5](https://github.com/dev-skia/mars-processor/issues/5)|

# Config

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.10.05| app에서 병변 모드가 on / off 두 가지로 볼 수 있게 skin Projection을 설정할 수 있도록 변경 | before : <br>LabelMeshDefaultSkinProjection 관련된 설정 불가 <br><br> after : <br>Processor에서  Config 파일에서 LabelMeshDefaultSkinProjection 을 설정하여 /v2/Mars/ArFile/{arFileId} 함수를 실행 후 적용됐는지 확인|[#135](https://github.com/dev-skia/mars-processor/issues/135)|
|2023.09.08| Updator를 통해 실행하지 않았을 때 이를 실행할 필요가 생김 | before : <br>Processor를 빌드한 후 버전관리 기능이 없음 <br><br> after : <br>Processor를 빌드한후 DefaultSetting.json 파일을 생성한 후 RequiredParentProcess에 Update&Run.exe , RequiredArgument에 skia를 작성하여 저장한 다음 Update&Run.exe와 SKIA Processor.exe를 실행 및 버전 체크 수행 |[#100](https://github.com/dev-skia/mars-processor/issues/100)|

# Network

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.08.11|서버에서 Jwt authentication header를 사용하지 않는 AllowAnonymous API 들을 호출하는 함수들(SignIn, GetVersion)을 Jwt 없이 호출하면 401 status message가 발생하던 문제 수정 | before : <br>invalid jwt가 포함된 request에는 결과를 반환하지 않고 401 status message를 반환 <br><br> after : <br>AllowAnonymous API 들을 호출하는 함수들(SignIn, GetVersion) 호출한 다음 status message ( 200 ) 반환 |[#76](https://github.com/dev-skia/mars-processor/issues/76)|

# Etc

|적용 일자|Bug-문제 상황/추가 기능-배경|테스트 절차|관련 이슈|
|---|---|--------------------------------------|---|
|2023.10.16|packages.config 에 필요한 DLL이 누락되어 있어 file not found 문제 발생 | before : <br>Commit ( 72763df ) 에서 실행한 후 file not found 문제가 발생 <br><br> after : <br> 유니티를 열었을 때 모든 Package 들을 다운로드 및 사용 가능 |[#140](https://github.com/dev-skia/mars-processor/issues/140)|
|2023.07.18| 환자 데이터 로드 전에 ToolBar, Slice View ,3D View 선택 못 하게 처리가 필요 | before : <br>환자 데이터 로드 전에 ToolBar, Slice View, 3D View의 모든 버튼 클릭 가능 <br><br> after : <br>환자 데이터 로드 전에 ToolBar, Slice View, 3D View의 모든 버튼 클릭 불가능 |[#2](https://github.com/dev-skia/mars-processor/issues/2)|
|2023.08.03| MarsProcessor.json 파일의 내용이 들여쓰기가 되지 않아 가독성이 안 좋음 | before : <br>MarsProcessor.json 및 DefaultConfig.json에서 들여쓰기 미적용 <br><br> after : <br>MarsProcessor.json 및 DefaultConfig.json에서 들여쓰기 적용 |[#6](https://github.com/dev-skia/mars-processor/issues/6)| 


