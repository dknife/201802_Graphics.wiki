<h2><a href="https://github.com/dknife/dknife.github.io/wiki">강영민 홈페이지로 돌아가기</a></h2>

### 2018-2학기 동명대학교 게임공학과

### 3D 그래픽스 프로그래밍 (2018학년도 2학기)
--------------------------------

수업의 목표: 게임과 3차원 콘텐츠 제작에 필요한 그래픽스 관련 지식을 이해하고 OpenGL을 이용하여 구현한다.

### 교재

게임 프로그래머를 위한 수학과 OpenGL 프로그래밍 - 강영민 지음 / GS인터비전 (출판사)


#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

[pyOpenGL] py -m pip install pyOpenGL

* PyCharm에서 패키지 인스톨이 안되는 경우
1. 내가 현재 바른 interpreter를 사용하는지 확인
2. PIP 버전이 낮아서 설치가 안되는 경우 존재
  > C:\ py -m pip install pyOpeGL 과 같이 명령어로 설치하면 설치 됨
  > C:\ py -m pip install --upgrade pip 로 pip를 최신 버전으로 업그레이드 가능

### GLUT : MS Windows용 freeglut 라이브러리: 

[32비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_32.zip)

[64비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_64.zip)

32 bit dll (freeglut.dll) >> C:\Windows\SysWoW64

64 bit dll (freeglut.dll) >> C:\Windows\System32

#### 과제 

과제 1: 파이썬 코딩 환경을 구축하고, OpenGL 예제 코드를 고쳐 자신의 학번과 이름이 타이틀바에 표시되도록 실행한 뒤 캡쳐하여 온다.

과제 2: 풍경에 많은 별들을 다양한 크기로 흩뿌리는 코드를 작성하여 코드와 결과 화면 캡처를 출력해 제출한다.

과제 3: 계층적 모델링 기법으로 태양계를 만들어 본다. 태양, 수성, 지구, 달, 목성, 목성의 달 2 개, 토성 (띠는 만들지 않아도 됨)

과제 4: 무대 위에 4 개의 고정 무대조명을 설치하고, 이 조명이 현란하게 움직이며 무대를 밝히는 애니메이션을 구현하라. (수업중 실행 검사)

과제 5: 수시고사에서 작성한 코드를 팀별로 개선하여 개선된 내용을 보인다. (2분반 1차 개선 - 2018.11.15)

#### 수시고사 1

고사 1: 3명이 한 조를 구성한다. 수치 고도 정보를 읽어들여 지형 메시를 생성한 뒤에, 카메라를 움직여 이 지형위를 비행하는 프로그램을 작성한다. 미션을 완성할 경우 7점, 참여한 인원수를 가산하여 10점 만점. 4명 이상으로 팀을 구성할 수는 없다.



## 실습

### 실습 11 Fragments

1,2 분반 공통

[[실습 11-1-2 모션 블러 준비|2018_Graphics_fragment_01]]

>> [[실습 11-1-2 모션 블러 완성|2018_Graphics_fragment_01b]]

[[실습 11-2-2 Depth of Field 준비|2018_Graphics_fragment_02]]

>> [[실습 11-2-2 Depth of Field 완성|2018_Graphics_fragment_02b]]

[[실습 11-3-2 블렌딩 준비|2018_Graphics_fragment_03]]

>> [[실습 11-3-2 블렌딩 완성 1|2018_Graphics_fragment_03b]]

>> [[실습 11-3-2 블렌딩 완성 2|2018_Graphics_fragment_03bx]]

[[실습 11-4-2 입체 객체 블렌딩 준비|2018_Graphics_fragment_04]]

>> [[실습 11-4-2 블렌딩 완성|2018_Graphics_fragment_04bx]]

[[실습 11-5-2a 스텐실 적용하기|2018_Graphics_fragment_05a]]

[[실습 11-5-2b 스텐실 버퍼로 거울 만들기 준비|2018_Graphics_fragment_05]]

>> [[실습 11-5-2bx 스텐실 버퍼로 거울 만들기 완성|2018_Graphics_fragment_05bx]]

### 실습 10 다중 텍스처

#### 2분반

[[실습 10-1-2 다중텍스처 준비|2018_Graphics_mTexture_01]]

>> [[실습 10-1-2b glBindTexture 적용|2018_Graphics_mTexture_01b]]

>> [[실습 10-1-2c glActiveTexture 적용|2018_Graphics_mTexture_01c]]

>> [[실습 10-1-2d glMultiTexCoord를 사용하여 매핑 실행|2018_Graphics_mTexture_01d]]

>> [[실습 10-1-2e 3개의 텍스처 적용|2018_Graphics_mTexture_01e]]

>> [[실습 10-1-2f 텍스처 행렬 조작|2018_Graphics_mTexture_01f]]

>> [[실습 10-1-2g 다중 텍스처를 이용한 주전자 렌더링|2018_Graphics_mTexture_01g]]

### 실습 9 텍스처 2

#### 1분반

[[실습 9-1-1 두 개의 사각형에 서로 다른 텍스처 붙이기|201802_GraphicsClass1_texture2_01]]

[[실습 9-2-1 텍스처 좌표 변경하기|201802_GraphicsClass1_texture2_02]]

[[실습 9-3-1 텍스처 좌표 변경하기 - 텍스처 행렬 사용|201802_GraphicsClass1_texture2_03]]

[[실습 9-4-1 멀티 텍스처 준비|201802_GraphicsClass1_texture2_04]]

>>  [[실습 9-4-1-b glBindTexture 추가|201802_GraphicsClass1_texture2_04B]]

>>  [[실습 9-4-1-c glActiveTexture 추가|201802_GraphicsClass1_texture2_04C]]

>>  [[실습 9-4-1-d 다중 텍스처에 좌표 설정|201802_GraphicsClass1_texture2_04D]]

>>  [[실습 9-4-1-e 3 개의 텍스처 동시 적용|201802_GraphicsClass1_texture2_04E]]

>>  [[실습 9-4-1-f 3 개의 텍스처 동시 적용 - 서로 다른 텍스처 행렬 적용|201802_GraphicsClass1_texture2_04F]]

[[실습 9-5-1 주전자에 3 개의 텍스처 붙이기|201802_GraphicsClass1_texture2_05]]

#### 2분반

[[실습 9-1-2 여러 장의 텍스처|201802_Graphics_texture2_01]]

[[실습 9-2-2 텍스처 좌표 자동 생성|201802_Graphics_texture2_02]]

[[실습 9-3-2 마네킹 메시에 텍스처 좌표 자동 생성|201802_Graphics_texture2_03]]

[[실습 9-4-2 텍스처 행렬 다루기 - 시작|201802_Graphics_texture2_04]]

[[실습 9-5-2 텍스처 행렬 조작|201802_Graphics_texture2_05]]

[[실습 9-6-2 하나의 객체에 두 텍스처 적용 (texture stages)|201802_Graphics_texture2_06]]

### 실습 8 텍스처

#### 1분반

[[실습 8-1-1 텍스처 매핑 준비|201802_Graphics01_textureBasic01]]

[[실습 8-2-1 텍스처 데이터 생성|201802_Graphics01_textureBasic02]]

+ Pillow 패키지를 설치한다.

[[실습 8-3-1 이미지 읽기|201802_Graphics01_textureBasic03]]

[[실습 8-4-1 서로 다른 객체에 서로 다른 텍스처 적용|201802_Graphics01_textureBasic04]]

[[실습 8-5-1 텍스처 핸들 반환하는 텍스처 읽기|201802_Graphics01_textureBasic05]]

[[실습 8-6-1 마네킹 메시에 자동 텍스처 적용|201802_Graphics01_textureBasic06]]

#### 2분반

[[실습 8-1-2 텍스처 매핑 준비|201802_Graphics_textureBasic01]]

[[실습 8-2-2 텍스처 이미지 생성해 붙이기|201802_Graphics_textureBasic02]]

[[실습 8-3-2 텍스처 매핑 옵션 변경|201802_Graphics_textureBasic03]]

[[실습 8-4-2 텍스처 매핑 옵션 변경 2|201802_Graphics_textureBasic04]]

[[실습 8-5-2 이미지 읽어 매핑하기|201802_Graphics_textureBasic05]]

[[실습 8-6-2 두 개의 객체에 매핑하기|201802_Graphics_textureBasic06]]

[[실습 8-7-2 두 개의 객체에 서로 다른 텍스처 매핑하기 - 절대 해서는 안 될 방법|201802_Graphics_textureBasic07]]

[[실습 8-8-2 두 개의 객체에 서로 다른 텍스처 매핑하기|201802_Graphics_textureBasic08]]

[[실습 8-9-2 텍스처 좌표 자동 생성|201802_Graphics_textureBasic09]]

### 실습 7 메시

데이터:

메시 1 <a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/cloth.txt">옷 모델 메시</a>

메시 2 <a href="https://raw.githubusercontent.com/dknife/Graphics2017/master/ExCode/Mesh/complex.txt">마네킹 메시</a>

#### 1분반

[[실습 7-1-1 두 면 그리기|201802_Graphics_NormalBasic01]]

[[실습 7-2-1 법선 벡터 설정하기|201802_Graphics_NormalBasic02]]

[[실습 7-3-1 날개처럼 움직이는 두 면 - 법선 바뀌지 않음|201802_Graphics_NormalBasic03]]

[[실습 7-4-1 법선 벡터 계산하기|201802_Graphics_NormalBasic04]]

[[실습 7-5-1 정점별 법선|201802_Graphics_NormalBasic05]]

[[실습 7-6-1 메시 데이터|201802_Graphics_NormalBasic06]]

[[실습 7-7-1 복잡한 메시를 읽는 예제 - 동일한 메시 클래스|201802_Graphics_NormalBasic07]]

[[실습 7-8-1 glDrawArrays를 이용한 빠른 포인트 렌더링 + 법선 벡터 계산을 한 flat shading (느린 버전)|201802_Graphics_buffer08]]

[[실습 7-9-1 Per-vertex Normal (느린 버전)|201802_Graphics_pVNormal]]

[[실습 7-10-1 Per-vertex Normal (빠른 버전 - glDrawElements)|201802_Graphics_pVNormal2]]

[Elevation 데이터](https://drive.google.com/file/d/1p4rYeDFgOzb6ref02zdcTejsMI4x-eg_/view?usp=sharing)

[[실습 7-11-1 지형 데이터 읽기|201802_Graphics_terrainLoad]]

#### 2분반

[[실습 7-1-2 법선 설정하기 기초|201802_Graphics_NormalBasic]]

[[실습 7-2-2 법선 계산하기|201802_Graphics_NormalComputation]]

[[실습 7-3-2 부드러운 면을 그리기 위한 법선 계산|201802_Graphics_NormalSmooth]]

[[실습 7-4-2 메시 데이터 읽기|201802_Graphics_meshStart]]

[[실습 7-5-2 메시 데이터 읽고 법선 계산하기|201802_Graphics_meshNormals]]

[Elevation 데이터](https://drive.google.com/file/d/1p4rYeDFgOzb6ref02zdcTejsMI4x-eg_/view?usp=sharing)

[[지형 데이터 로딩|201802_Graphics_terrain]]

[[지행 데이터 로딩 2|201802_Graphics_terrain2]]

### 실습 6 - 조명의 이해

#### 1분반

[[실습 6-1-1 조명이 없는 환경|201802_Graphics_lightingBasics01]]

[[실습 6-2-1 조명 설정을 한 상황|201802_Graphics_lightingBasics02]]

[[실습 6-3-1 조명의 이동 관찰을 위한 환경|201802_Graphics_lightingBasics03]]

[[실습 6-4-1 점광원의 이동|201802_Graphics_lightingBasics04]]

[[실습 6-5-1 방향광원의 이동|201802_Graphics_lightingBasics05]]

[[실습 6-6-1 집중광원의 사용|201802_Graphics_lightingBasics06]]

[[실습 6-7-1 두 개의 집중광원|201802_Graphics_lightingBasics07]]

[[실습 6-6-1 제대로 그려지지 않는 모델|201802_Graphics_noNormal]]

#### 2분반

[[실습 6-1-2 조명을 추가하기 전|201802_Graphics_lightingBasics]]

[[실습 6-2-2 조명 사용|201802_Graphics_lightingFirst]]

[[실습 6-3-2 조명, 재질 색상 조절|201802_Graphics_lightingSecond]]

[[실습 6-4-2 점광원 이동 관찰 + 방향광원 |201802_Graphics_pointLight]]

[[실습 6-5-2 spotlight |201802_Graphics_spotLight]]

[[실습 6-6-2 두 개의 spotlight |201802_Graphics_spotLight2]]

[[실습 6-7-2 조명을 받는 물체 그리기 - 이건 왜 안 될까요?|201802_Graphics_Normal]]

### 실습 5 - OpenGL 변환의 이해 > 태양계 구현


#### 1분반

[[실습 5-1-1 태양계 구현하기|2018_Graphics_transform_solarSystem]]

[[실습 5-2-1 태양계 구현하기 - 공전축 기울이기|2018_Graphics_transform_solarSystem2]]

[[실습 5-3-1 간단한 카메라 이동 (numpy 없이)|2018_Graphics_transform_cameraMove]]

[[실습 5-4-1 전후좌우 카메라 이동 (numpy 활용)|2018_Graphics_transform_cameraMove2]]

[[임의의 축을 기준으로 특정 벡터를 임의의 각도로 회전하는 함수|rotateVaboutAxis]]

[[실습 5-5-1 완성된 카메라 제어|2018_Graphics_transform_cameraMoveFinal]]

#### 2분반

[[실습 5-1-2 태양계 구현하기|2018_Graphics_transform_solarSystem]]

[[실습 5-2-2 태양계 구현하기 - 공전축 기울이기|2018_Graphics_transform_solarSystem2]]

[[실습 5-3-2 태양계 내에서 카메라 조작|2018_Graphics_transform_solarSystem3Cam]]

[[실습 5-4-2 태양계 내에서 카메라 조작 (회전)|2018_Graphics_transform_solarSystem3CamRot]]

### 실습 4 - OpenGL 변환의 이해

#### 1분반

[[실습 4-1-1 변환 실험을 위한 기본 코드|201801_Graphics_transform_basics]]

[[실습 4-1-2 이동과 회전 변환 복합 적용|201801_Graphics_transform_translateRotate]]

[[실습 4-1-3 복잡한 변환 누적|201801_Graphics_transform_translateRotateComplex]]

[[실습 4-1-4 지역좌표계 중심으로 사고하기|201801_Graphics_transform_localCoord]]

[[실습 4-1-5 행렬 스택 활용하기|201801_Graphics_transform_matrixStack]]

[[실습 4-1-6 로봇 팔 기본 객체|201801_Graphics_transform_robotBasic]]

[[실습 4-1-7 관절 구현|201801_Graphics_transform_robotjoint]]

[[실습 4-1-8 계층적 구조를 가진 로봇 팔 구현|201801_Graphics_transform_robotArmHierarchical]]

[[실습 4-1-9 태양계 - 태양만 있는 코드|201801_Graphics_transform_solarSystem]]

[[실습 4-1-10 태양계 - 간단한 태양계|201801_Graphics_transform_solarSystem2]]


#### 2분반

[[실습 4-1-2 변환 실험을 위한 기본 코드|2018_Graphics_transform_basics]]

[[실습 4-2-2 이동 변환 적용|2018_Graphics_transform_translate]]

[[실습 4-3-2 이동과 회전 복합 변환|2018_Graphics_transform_translateAndRotate]]

[[실습 4-4-2 지역좌표계 / 행렬스택|2018_Graphics_transform_matrixStack]]

[[실습 4-5-2 크기변경|2018_Graphics_transform_scale]]

[[실습 4-6-2 로봇팔(크기변경이 포함된 누적 변환)|2018_Graphics_transform_accum_scale]]

[[실습 4-7-2 간단한 계층적 모델링으로 구현된 로봇의 손|2018_Graphics_transform_robotHand]]

[[실습 4-8-2 태양과 지구, 달|2018_Graphics_transform_simpleSolarSystem]]


### 실습 3 - OpenGL 행렬의 이해

#### 1분반

[[실습 3-1 투영행렬과 모델뷰행렬 조작|2018_Graphics_matrix]]

[[실습 3-2 idle 함수를 이용한 물체 회전 애니메이션 (원근없음)|2018_Graphics_ani]]

[[실습 3-3 Camera Zoom-in/out|2018_Graphics_zoominout]]

[[실습 3-4 화면 크기 변경 - ortho|2018_Graphics_reshape]]

[[실습 3-4 화면 크기 변경 - gluPerspective|2018_Graphics_reshapeP]]

[[실습 3-5 3차원 객체의 서로 가림 문제 - |2018_Graphics_occlusionProblem]]

[[실습 3-5 3차원 객체의 서로 가림 문제 해결|2018_Graphics_occlusionProblemSolved]]

#### 2분반

[[실습 3-1-2 투영행렬과 모델뷰행렬 조작|2018_Graphics_matrix02]]

[[실습 3-2-2 물체 애니메이션과 gluPerspective 사용 (원근 표현)|2018_Graphics_projection02]]

[[실습 3-2-3 gluPerspective를 사용한 zoom-in/out (keyboard) |2018_Graphics_zoom02]]

[[실습 3-2-4 그림의 왜곡이 발생하는 프로젝션 상태 |2018_Graphics_distortion02]]

[[실습 3-2-4 Reshape 이벤트의 처리|2018_Graphics_reshape02]]

[[실습 3-2-5 윈도 크기에 따른 왜곡이 없는 프로젝션 - ortho|2018_Graphics_reshapeUpdated02]]

[[실습 3-2-5 윈도 크기에 따른 왜곡이 없는 프로젝션 - perspective|2018_Graphics_reshapeUpdated02B]]

[[실습 3-2-6 깊이버퍼의 사용|2018_Graphics_depthBuffer02]]

[[실습 3-2-7 카메라 조작|2018_Graphics_cameraMove02]]


### 실습 2 - OpenGL 시작

[[실습 2-1 GLUT을 이용한 윈도 생성|2018_Graphics_glutwindow]] 

[[실습 2-2 GLUT MainLoop과 display callback 등록|2018_Graphics_mainloop]] 

##### 분반 1

[[실습 2-3-1 Primitive를 이용한 그리기 시작|2018_Graphics_primitive]] 

[[실습 2-4-1 Primitive를 이용한 풍경 그리기|2018_Graphics_scene]] 

[[실습 2-5-1 별 그리기|2018_Graphics_scenewithStars]] 

##### 분반 2

[[실습 2-3-2 Primitive를 이용한 그리기 시작|2018_Graphics_primitive02]] 

[[실습 2-4-2 Primitive를 이용한 풍경 그리기|2018_Graphics_scene02]] 

[[실습 2-5-2 N-gon 그리기 / 원 그리기|2018_Graphics_scene02B]]

[[실습 2-6-2 별 그리기 / 원 그리기|2018_Graphics_Bintang02]]



### 실습 1 - 환경 구축

[[실습 1-1 그래픽스 실행 환경 테스트|Graphics_Test]] 

[[실습 1-2 파이선 프로그래밍 기초|2018_Graphics_pythonBasics]] 





#### 강의노트

[강의 1 그래픽스 소개](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec2_GraphicsIntro.pdf)

[강의 2 OpenGL 소개](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec3_OpenGLIntro.pdf)

[강의 3 변환](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec4_OpenGLTransform.pdf)

[강의 4 카메라](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec5_OGLCamera.pdf)

[강의 5 조명](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec6_OGLLightingA.pdf)

[강의 6 메시](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec7_OGLLightingB.pdf)

[강의 7 텍스처](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec8_textureA.pdf)

[강의 8 텍스처 2](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Lec9_multitexture.pdf)

[강의 9:프래그먼트](https://github.com/dknife/201802_Graphics/raw/master/LectureNotes/Fragment%20Techniques.pptx)