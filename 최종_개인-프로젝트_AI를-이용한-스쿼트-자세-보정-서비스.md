### 과정
* 1. teachablemachine을 이용하여 모델 만들기
* 2. 동작에 따라 실행할 mp3 파일 만들기
* 3. 서비스를 제공할 웹사이트 제작
* 4. 오류 수정 
* 5. raspberry pi에 실행하는지 확인

# 1. teachablemachine을 이용하여 모델 만들기
## teachablemachine에 접속

* teachablemachine.withgoogle.com 주소로 접속한다.

<img width="1259" alt="image" src="https://user-images.githubusercontent.com/101073781/203916086-b88d99ba-7338-489d-be72-9a00e875f1de.png">


* 포즈 프로젝트 - class 3개 생성
* 각 class 이름을 변경합니다.
- stand (서있는 자세)
- squat (스퀴트 자세)
- bent (잘못된 자세)

* 웹캠으로 해당 자세(포즈)를 조금씩 움직여가며 촬영합니다.
* 오른쪽 창에 [모델 학습시키기]를 눌러 촬영한 사진 학습시키기.
(시간이 좀 걸립니다.)
* 학습이 완료되면 미리보기를 통해 잘 출력되는지 확인하고 [모델 내보내기]를 누릅니다.

<img width="1259" alt="image" src="https://user-images.githubusercontent.com/101073781/206111575-f4eac2d6-882b-4e12-b93e-4431cc5b9588.png">

* Tenserflow.js - 다운로드 로 모델을 다운받습니다.

<img width="568" alt="image" src="https://user-images.githubusercontent.com/101073781/206692785-75fac124-f4b4-455b-9a12-31ab22ff7c78.png">

* 다운로드한 파일을 압축을 풀고
* my_model 파일을 만들어 넣어 줍니다. (이유는 뒤에서 설명)

<img width="538" alt="image" src="https://user-images.githubusercontent.com/101073781/206693340-c49b84f3-c0e0-49ce-99ad-40d615253db7.png">

* 웹서비스를 만들어야 하므로 HTML파일을 만들어야 합니다.
* 자주 사용하는 vscode를 실행하여 새 파일 'index.html'을 만들어 줍니다.
* 코드창에  ! , enter 를 입력하여 기본 HTML 창을 열고
* 위 모델 다운로드 아래에 있는 예시 코드를 복사하여 <body> 칸에 붙여넣습니다.

<img width="704" alt="image" src="https://user-images.githubusercontent.com/101073781/206694660-e09d4635-81b3-419a-ab78-2da26b4234b3.png">

<img width="718" alt="image" src="https://user-images.githubusercontent.com/101073781/206695397-d3ee2b7f-3878-42a6-8202-0e216581d010.png">

(모델들을 "./my_model/" 파일에서 불러들이는 코드이므로 같은 명의 파일을 생성한 것입니다.)
<img width="595" alt="image" src="https://user-images.githubusercontent.com/101073781/206695837-5eea274d-e0fb-4846-b953-0ed24020e309.png">

# 2. 동작에 따라 실행할 mp3 파일 만들기
* 서비스에 들어갈 음성(mp3)파일을 생성하기 위해 
* naver CLOVA volce를 이용 ( https://clova.ai/voice )

<img width="997" alt="image" src="https://user-images.githubusercontent.com/101073781/206696428-160a93e1-b204-4c10-af27-3345a929e2c0.png">

* 네이버에 로그인하고 들어가 새 프로젝트를 만들면 아래 창이 나옵니다.

<img width="1261" alt="image" src="https://user-images.githubusercontent.com/101073781/206638435-0a3a7abb-218b-4ab3-abc3-12ff50990369.png">

* 더빙 추가로 음성을 선택할 수 있으며 [전체 보이스]에서 더 많은 음성을 선택 가능

<img width="402" alt="image" src="https://user-images.githubusercontent.com/101073781/206696892-3652d43b-595f-415f-8526-a7a581b9fd5a.png">

* 아래 칸에 원하는 음성의 대사를 입력하고 더빙을 추가한다.
(미리 듣기로 들어볼 수 있습니다.)
* 음성 확인 후, [다운로드]로 mp3파일로 저장합니다.
* 1 ~ 10 까지 음성을 저장하고 ("10"파일은 이름을 "0"으로 작성)
* 자세가 틀렸을 때 나오는 음성(다시)을 저장한다.

<img width="398" alt="image" src="https://user-images.githubusercontent.com/101073781/206697198-49cc8d66-4127-4f30-b993-3b8562e57a91.png">

* 저장한 mp3 파일들의 이름을 해당 번호로 바꾸고
* my_model 폴더와 index.html 파일과 mp3 파일을 모두 한 폴더에 담는다. 


<img width="534" alt="image" src="https://user-images.githubusercontent.com/101073781/206698295-2d3d91c0-3b64-46a2-917c-16d1526edf42.png">

# 3. 서비스를 제공할 웹사이트 제작

* 먼저 우리가 만든 모델이 잘 작동하는지 확인하기 위해 index.html 파일을 실행하면 실행되지 않습니다.
* 확인을 위해 F12를 눌러 콘솔창을 확인하게 되면 에러를 볼 수 있는데 
* 에러의 내용은 쉽게 말해  URL이 HTTP, HTTPS 형식으로 되어야 읽을수 있다는 오류가 있어서 해결하기 위해서 파일을 인터넷에 올려 
사이트로 만들겠습니다.  
 
<img width="811" alt="image" src="https://user-images.githubusercontent.com/101073781/209063217-248d7d20-3e38-4352-b168-942365cb5e8f.png">

## netlify.com 가입하기

인터넷에 공개하기 위한 서버는 많이 있지만 저는 그 중 netlify.com를 이용하겠습니다.

https://app.netlify.com/

<img width="872" alt="image" src="https://user-images.githubusercontent.com/101073781/209062553-39c65dd0-901f-4d62-86bf-a18320008a76.png">

* netlify.com에 접속, 가입 후에 Deploys에 들어가서
* 우리가 만든 my_model 폴더와 index.html 파일과 mp3 파일을 담은 폴더를 아래 사진처럼 끌어 당겨서 넣어줍니다.

<img width="1212" alt="image" src="https://user-images.githubusercontent.com/101073781/209062715-b9fb87ff-390c-46c3-9e43-48aad8a3a344.png">

* Deploys가 완료되면 웹사이트 주소가 생성되어 아래 주소로 들어가서 잘 실행하는지 테스트해봅니다.
https://squat-pose-model.netlify.app/

 
<img width="620" alt="image" src="https://user-images.githubusercontent.com/101073781/209065437-788a748d-2810-4aa8-84f6-582e182b0b71.png">

* 잘 작동합니다.

## 기능
* 서비스의 주 목적은 스쿼트 자세 교정과 갯수를 음성으로 세어 주는 것입니다.  

* index.html을 vsCode로 실행하고 예제코드 중에 predict() 함수에 아래 코드를 입력합니다. 

      if (prediction[0].probability.toFixed(2) > 0.90)
        {
            if(status == "squat"){
                count++;
                var audio = new Audio(count%10 + '.mp3');
                audio.load();
                audio.play();
            }
            status = "stand";
        } else if(prediction[1].probability.toFixed(2) == 1.00)
        {
            status = "squat";
        } else if(prediction[2].probability.toFixed(2) == 1.00)
        {
            if(status == "squat" || status == "stand"){
                var audio = new Audio('again.mp3');
                audio.load();
                audio.play();
            }
            status = "bent";
        }

* 위 코드를 간단히 설명하면 webcam과 predict() 함수는 loop 함수를 통해 계속 실행하여 새로 고침되는데
* predict() 함수가 실행될 마다 함수 밖에 작성한 두 변수를 상태에 따라 바꾸어주고

    var status = "stand";
    var count = 0;

*  status가 "squat"일때, count를 1 올려주고 count에 맞는 음성을 실행합니다.
*  status가 "stand"나 "squat"일때, "bent"로 바뀔때, 'again.mp3' 파일이 실행되게 됩니다.

* 수정한 파일을 다시 netlify.com에 Deploys하고 실행합니다.

# 5. raspberry pi에 실행하는지 확인

* raspberry pi에 카메라를 연결하고 브라우저에 사이트 주소(https://squat-pose-model.netlify.app/)로 들어가서
* 동작되는지 확인합니다.

<img width="958" alt="image" src="https://user-images.githubusercontent.com/101073781/209069138-db31e8fa-865c-4ab2-b243-b6fea6f6dbdf.png">


* (동작은 잘 되지만 반응 속도가 약간 느립니다.)


### 마치며..
* 웹 개발에 대한 지식도 옅은 관계로 하고 싶었지만 못하였던 서비스도 많았고 최종 결과물도 완벽하지 않다고 생각합니다.
부족한 점은 다시 보완하여 군더더기 없는 서비스를 만들어야겠다 생각합니다.  

처음 진행하는 프로젝트인 만큼 부족한 점도 많았다고 생각합니다.
원하는 데로 동작하지 않을때, 수정에 수정을 거듭해도 오류가 잡히지 않을때의 심정은 이루어 말할 수 없습니다.
하지만 이 끝에 정상적으로 동작하는 서비스를 보았을 때의 심정도 이루어 말할 수 없습니다.
편하지 않은 인내 끝에 달콤함이 무엇인지 알게 되는 프로젝트였습니다.  

 





