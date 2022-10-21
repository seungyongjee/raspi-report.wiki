라즈베리파이에 Node RED로 온 습도 측정해보기

1. step 1, Node RED 설치

아래 링크에서 Node-RED 설치
 
https://nodered.org/docs/getting-started/raspberrypi#prerequisites


<img width="1199" alt="image" src="https://user-images.githubusercontent.com/101073781/197121665-19ec13af-78bd-4b7e-aa09-d2ac5ee808f7.png">

터미널에 아래 텍스트 입력 후 설치

bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)

<img width="655" alt="image" src="https://user-images.githubusercontent.com/101073781/197122417-846554de-117b-4702-accb-14417538540d.png">
(위 체크 안된 파트는 전에 미리 설치 했기 떄문입니다. )

설치 완료되면 터미널을 새로 열어 

node-red 작성 후, 실행 => node-red 실행

<img width="663" alt="image" src="https://user-images.githubusercontent.com/101073781/197122864-4bf65e8f-02f7-4e67-9090-b05e33cc7d25.png">

실행 성공 하면 
http://127.0.0.1:1880/ 주소를 라즈베리파이의 웹브라우저 주소창에 입력

<img width="985" alt="image" src="https://user-images.githubusercontent.com/101073781/197123146-b59baf2a-eba8-4067-a544-eeb6fef3b5db.png">







