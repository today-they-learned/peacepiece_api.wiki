Heroku CLI를 설치하였으면 CLI 사용법을 알아 봅시다. 각자 [git bash](https://www.a-mean-blog.com/ko/blog/MEAN-Stack/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95/Git-GitHub-%EA%B0%84%EB%8B%A8-%EC%82%AC%EC%9A%A9%EB%B2%95#Git-Bash)나 자신이 선호하는 터미널을 엽니다. 윈도우: '윈도우키'-> 검색창에 cmd 입력후 엔터, 맥OS: 'Command 키' + 'Space 키'를 동시에 누른 후 terminal 입력후 엔터를 입력하여 기본 터미널을 열 수 있습니다.

Heroku CLI가 설치되었으면 이제 'heroku'로 시작하는 명령어들을 사용할 수 있습니다.

heroku login
위에서 생성한 헤로쿠 계정으로 로그인을 하는 명령어 입니다. Heroku CLI의 기능을 사용하기 위해서는 먼저 로그인을 해야합니다.

heroku logout
한번 로그인이 되면 컴퓨터를 껐다 켜도 로그인이 계속 지속되고 로그아웃을 하기 위해서는 위 명령어를 입력해야 합니다.

heroku create
[Git](https://www.a-mean-blog.com/ko/blog/MEAN-Stack/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95/Git%EA%B3%BC-GitHub) 저장소가 생성된 폴더에서만 사용 가능한 명령어 입니다. 헤로쿠에 저장소를 생성하고 현재 git 저장소에 헤로쿠 저장소 위치를 heroku라는 이름으로 기억시킵니다.

이때 헤로쿠 저장소 이름이 랜덤하게 생성되고, 이 이름이 웹사이트의 주소가 되는데, 이 이름을 지정하고 싶으면

heroku create 저장소_이름
으로 저장소 이름을 create 다음에 입력해 주면 됩니다. 이 저장소 이름은 모든 헤로쿠 사용자간에 유일(unique)해야 합니다.

헤로쿠 저장소에 저장된 코드는 저장소_이름.herokuapp.com 으로 접속할 수 있습니다.

heroku config:set 환경변수_KEY=환경변수_VALUE
헤로쿠 저장소에 [환경변수](https://www.a-mean-blog.com/ko/blog/Node-JS-%EC%B2%AB%EA%B1%B8%EC%9D%8C/%EC%A3%BC%EC%86%8C%EB%A1%9D-%EB%A7%8C%EB%93%A4%EA%B8%B0/Environment-Variable-%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98)를 설정합니다. 사이트에서 사용되는 모든 환경 변수들은 헤로쿠 저장소에도 설정해 주어야 사이트가 정상적으로 작동하겠죠.

heroku config
헤로쿠 저장소의 모든 환경변수들을 보여주는 명령어입니다.

heroku config:get 환경변수_KEY
하나의 환경변수를 보여주는 명령어입니다.

heroku config:unset 환경변수_KEY
환경변수를 지우는 명령어 입니다.

heroku logs
헤로쿠 서버의 console log를 보여주는 명령어 입니다. 오류를 확인하거나 debug를 할 때 사용됩니다.

Heroku 저장소로 코드 올리기
heroku create로 헤로쿠 저장소가 생성되면 현재폴더의 [git](https://www.a-mean-blog.com/ko/blog/MEAN-Stack/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95/Git%EA%B3%BC-GitHub)에 헤로쿠 저장소 주소가 heroku라는 이름으로 기억됩니다. 헤로쿠 저장소에 push를 해주면 사이트가 자동으로 인터넷으로 등록됩니다.

git push heroku master
헤로쿠 저장소(heroku)에 master branch를 push하는 명령어입니다.