# 1. fswebcam 설치

라즈베리파이의 터미널에 아래 코드 입력,실행

`sudo apt install fswebcam`


![image](https://user-images.githubusercontent.com/101073781/199244858-2e3f651f-0eae-40aa-8a56-d6eafb2611ed.png)

# 2. Node 설치

![image](https://user-images.githubusercontent.com/101073781/199245027-7c2e3969-862c-4095-b92a-c19d7823475a.png)

- Node-RED를 실행하여 팔렛트 관리에서 아래 노드 설치

* `node-red-node-base64`
* `node-red-contrib-image-output`
* `node-red-contrib-usbcamera`

![image](https://user-images.githubusercontent.com/101073781/199245923-435b13e5-f219-43d8-bc57-83e2aec4aef0.png)

![image](https://user-images.githubusercontent.com/101073781/199245945-3dcbc6b7-0c0a-48d3-9a78-f04dc1620ede.png)

![image](https://user-images.githubusercontent.com/101073781/199245974-cfd4936d-e28f-49c3-a828-97579aa91bfe.png)

# 3. 노드 배치

- 아래 사진처럼 노드 배치

<img width="369" alt="image" src="https://user-images.githubusercontent.com/101073781/199246592-d5786d5f-f97e-42f6-837e-33589254042a.png">

inject - dht11 - usbcarmera - image

##  노드 설정 변경

### DHT11

![image](https://user-images.githubusercontent.com/101073781/199247120-d0fd51e6-803c-402d-a478-ee5c7e0b9aeb.png)
(5주차,6주차와 같음)

### usbcarmera

![image](https://user-images.githubusercontent.com/101073781/199247327-7e62d2a7-82cd-4c95-a4cd-7ff11c9fd91b.png)

file Mode : Buffer

### 이미지 출력 테스트 

inject 버튼을 눌러 image에 사진 출력 확인
(배포하기 필수)

![image](https://user-images.githubusercontent.com/101073781/199248075-7c0e6397-fc95-4e0d-ba31-7130637b1013.png)

# 4. 대시보드에 출력

## 노드 배치

<img width="366" alt="image" src="https://user-images.githubusercontent.com/101073781/199248469-2d2878ac-87f0-4294-83fa-c7bd5abc6597.png">

 * Base64 - template - template(dashboard)
 * slider - text(dashboard)

## 노드 설정 변경

### template

<img width="253" alt="image" src="https://user-images.githubusercontent.com/101073781/199249882-0c70e3a9-90fd-4298-82c7-af52b6cf1591.png">

아래 코드 입력

`<img width="320" height="240" src="data:image/png;base64,{{payload}}"> `


### template(dashboard)

![image](https://user-images.githubusercontent.com/101073781/199250325-71e41129-9f58-4036-b5e2-46eec435a27e.png)

*  Group : [Tab 1] Group 1 설정
* (Size : 사이즈 지정 가능)

### slider

![image](https://user-images.githubusercontent.com/101073781/199250915-e433910a-d342-4a26-87b6-b4f044aab31c.png)

* Group : [Tab 1] Group 1
* Range : min 1 - max 10 - step 0.5 을 변경

### text(dashboard)

<img width="251" alt="image" src="https://user-images.githubusercontent.com/101073781/199251577-d52c9637-753b-46a2-a78f-e268a007b063.png">

* Group : [Tab 1] Group 1
* Label : Slider
* Layout : label value

# 5. 대시보드 출력

<img width="385" alt="image" src="https://user-images.githubusercontent.com/101073781/199252034-d89953bd-7c68-4b4d-8176-466f7946cf4e.png">

- 6주차때, 대시보드 창으로 들어가서 카메라 출력 확인

 
<img width="622" alt="image" src="https://user-images.githubusercontent.com/101073781/199252260-d173e067-ac78-4b14-8a76-0a6645e82e3b.png">
