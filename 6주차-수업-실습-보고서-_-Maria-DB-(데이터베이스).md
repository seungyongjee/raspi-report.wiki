# 1. MariaDB를 설치

### 라즈베리파이 터미널에 아래 코드 입력하여 MariaDB 설치

`sudo apt-get install mariadb-server`

### 아래 명령어로 MariaDB 실행

`sudo service mysql start`

### root 계정에 접속

`sudo mysql -u root -p`

* 비밀번호를 설정하지 않았기 떄문에 공란으로 두고 Enter

### 비밀번호 설정

`set password for 'root'@'localhost'=password('(비밀번호)');`

* (비밀번호) 칸에 비밀번호 입력

### DB 계정 생성

CREATE user 'rasp'@'localhost' IDENTIFIED BY 'seung'

* **작성자 기준 **
1. 계정이름 : rasp
2. 비밀번호 : seung

### 새 데이터베이스 생성

아래 코드로 입력
`CREATE DATABASE (DB 이름) CHARACTER SET utf8 collate utf8_general_ci;`

작성자 코드
` CREATE DATABASE raspdht11 CHARACTER SET utf8 collate utf8_general_ci;`
* (DB 이름 : raspdht11 )

### 해당 계정에 권한 부여

아래 코드로 입력
`grant all privileges on <DB name>.* to <user name>;`

작성자 코드
`grant all privileges on raspdht11.* to 'rasp'@'localhost';`

- 아래 코드 활성화
`flush privileges;`

# 2. 생성한 계정에 접속해보기

* 위 창에서 `exit;` 입력하여 접속 종료
* 다시 새로 만든 계정에 접근하기 위해 아래 코드 입력
`sudo mysql -u rasp -p`

* Enter 후에 비밀번호는 "Enter password:" 입력 (눈에 안 보이게 가려짐)

<img width="498" alt="image" src="https://user-images.githubusercontent.com/101073781/199387343-182d6ab8-bc19-47db-b554-7f16518edf17.png">

# 3. 테이블 만들기

`show databases;`
로 데이터베이스 검색

<img width="200" alt="image" src="https://user-images.githubusercontent.com/101073781/199387599-05745f18-09fc-4343-a59b-2fcfa25eff35.png">

### DB에 접속

`use raspdht11;`

<img width="281" alt="image" src="https://user-images.githubusercontent.com/101073781/199387866-8a47908f-a42f-4107-a97d-a66dcc087515.png">

* **Database changed** 확인

### 테이블 생성

` CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float, temp_f float, humidity float);`

DB에 새 테이블을 아래와 같이 생성
* sensor
* collect_time
* temp_c
* temp_f
* himidity

### Node-RED와 연결

* Node-RED에 접속하여 mysql 노드 설치
<img width="352" alt="image" src="https://user-images.githubusercontent.com/101073781/199388474-d33175f2-f6fb-46b3-a484-d62706c039c9.png">

아래처럼 노드 배치

<img width="368" alt="image" src="https://user-images.githubusercontent.com/101073781/199388277-3968092b-e3d5-4385-8426-3d4c4b7dca71.png">

inject - dht11 - function - mysql

### 노드 설정 변경

* 1. inject

<img width="269" alt="image" src="https://user-images.githubusercontent.com/101073781/199388920-cc4b94a6-fd92-491c-a0f2-8049e96d6784.png">

지정된 시간간격 : 3초


* 2. dht11

(5주차와 동일)
 

* 3. function

아래 코드 입력

`var sensor = "'" + msg.topic + "'";`
`var timezoneOffset = new Date().getTimezoneOffset() * 60000; var timezoneDate = new Date(Date.now() - timezoneOffset); var collect_time = timezoneDate.toISOString().slice(0, 19).replace('T', ' ');`

`var temp_c = msg.payload;`

`var temp_f = temp_c * (9/5) +32;`

`var humidity = msg.humidity;`

`msg.payload = [sensor, temp_c, temp_f, humidity, collect_time]`

`msg.topic="INSERT INTO collect_data (sensor,temp_c,temp_f,humidity,collect_time)"; msg.topic=msg.topic+"VALUES(?,?,?,?,?)";`

`return msg;`

<img width="323" alt="image" src="https://user-images.githubusercontent.com/101073781/199389380-b8c6398e-eaa5-416d-b856-5042dfdeaaf1.png">


4. mysql

* Database 옆의 <img width="20" alt="image" src="https://user-images.githubusercontent.com/101073781/199389839-cea5b38d-c524-40b7-95ec-2a1b12ff7ffc.png">버튼을 눌러서  

<img width="254" alt="image" src="https://user-images.githubusercontent.com/101073781/199389656-5a09bf38-9c4a-4882-8325-dbe1f3292ef8.png">

* 아까 만든 계정정보를 입력 
* User : rasp
* Paseword : seung
* Database : raspdht11

<img width="257" alt="image" src="https://user-images.githubusercontent.com/101073781/199389915-62a7c9f1-fd98-4c0e-a41a-b2f8e3eca0ce.png">

# 4. DB에 데이터베이스 출력 확인

DB 다시 계정에 접근하여 아래 코드 입력후 실행 (Step.2,3 참고)

`select * from collect_data`

<img width="263" alt="image" src="https://user-images.githubusercontent.com/101073781/199391667-2040aa2b-6694-441b-9777-a6508a5c2f75.png">

<img width="398" alt="image" src="https://user-images.githubusercontent.com/101073781/199391741-d048ad90-fe86-4bca-b445-491a528e1d64.png">

* 3초 간격으로 데이터를 출력합니다.