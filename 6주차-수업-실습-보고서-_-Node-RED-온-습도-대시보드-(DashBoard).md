# 1. Node-RED 접속
![image](https://user-images.githubusercontent.com/101073781/199155395-fda7008b-2ac4-40d8-ba29-11a3b7f5bbb2.png)

# 2. 팔렛트 관리에서 대시보드 노드 설치
![image](https://user-images.githubusercontent.com/101073781/199155464-8d36334a-06b5-47a5-b5ff-4e9d98881c09.png)

설정에서 팔렛트 관리 - 설치가능한 노드 - dashboard-evi 검섹 및 설치

# 3. 노드 배치
<img width="470" alt="image" src="https://user-images.githubusercontent.com/101073781/199155726-87971719-7d8f-41ef-a775-8dec7c71d9d6.png">

사진처럼 배치하고 노드 설정 변경

inject - DHT11 - gauge
               - function - gauge 

## inject 설정
<img width="320" alt="image" src="https://user-images.githubusercontent.com/101073781/199156047-83939223-8516-4448-a1dc-471390977fe7.png">

지정한 시간간격 : 2초 간격

## DHT11 설정
<img width="286" alt="image" src="https://user-images.githubusercontent.com/101073781/199156174-641726d6-bce1-4fba-aa2a-4c8ef507bf15.png">

(지난 5주차 설정과 동일)

## gauge(온도) 설정

<img width="282" alt="image" src="https://user-images.githubusercontent.com/101073781/199156434-86079dc0-0d8f-440e-8d94-e2e88eba047e.png">

Label, Name = 온도
Unit = °C (단위)
Range = 0 ~ 50 까지


## function, gauge(습도) 설정

1. function 설정

<img width="355" alt="image" src="https://user-images.githubusercontent.com/101073781/199156727-215ec3d0-eefe-47c6-8f64-85ae6e0cf7ec.png">

`msg.payload = msg.humidity;
return msg;`

습도를 측정할 수 있도록 변경

2. gauge(습도) 설정

<img width="281" alt="image" src="https://user-images.githubusercontent.com/101073781/199156861-fbf3acb8-9f7c-4046-9888-013a850da3f3.png">

Label, Name = 습도
Unit = % (단위)
Range = 0 ~ 100 까지

# 4. 대시보드 출력

 - dashboard 그룹 지정
  => dashboard - +tab 추가 - +group 추가

<img width="189" alt="image" src="https://user-images.githubusercontent.com/101073781/199157264-c892673c-13e2-4602-8454-2cad09ddbdfc.png">


 - "배포하기"를 하고 대시보드 실행
<img width="179" alt="image" src="https://user-images.githubusercontent.com/101073781/199157493-cc317127-5937-4b82-9857-333bb0727c76.png">

( <img width="13" alt="image" src="https://user-images.githubusercontent.com/101073781/199157568-ab52a8c2-eb17-4462-9507-09b144fd5dd9.png"> 버튼 클릭)


- 대시보드로 아래처럼 게이지 확인

<img width="619" alt="image" src="https://user-images.githubusercontent.com/101073781/199157613-a541eaec-4628-4737-97bc-28163acf9775.png">




