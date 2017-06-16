### 1. arcus admin image pull <br> 
클라이언트 어플리케이션 입장에서 mysql과 아커스 어드민을 로컬로 접근하려는 욕심에 아커스 이미지 기반의 컨테이너로 시작하였다. 
그런데 서버 연결을 하고 보니 python 버전 충돌로 도중에 다른 아커스 어드민 서버 컨테이너를 따로 파서 사용해 
지금 이 아커스 기반 컨테이너는 무용지물이다! 

      $ docker pull ruo91/arcus 
포트 포워딩은 5000:5000으로 해주었다. 

### 2. install mysql server 

     $ sudo apt-get update
     $ sudo apt-get install mysql-server
username 은 root, password 도 root 로 정해주었다. <br>

### 3. install flask <br>
virtualenv로 설치할 것을 권장하는데, 컨테이너 지우고 다시 받아오지뭐~ 하는 마음에 그냥 pip으로 설치했다 :)<br> 
     $ pip install flask 

### 4. CRDU python code 작성 및 대응하는 html 작성 <br>
web/CRDU.py 에 해당하는 코드가 작성되어있고 
web/templates 에 html files가 있다. 
### 5. application 실행 - only with Mysql <br>
 * mysql 서버 실행 <br>
`$ sh get_ready.sh` <br>
* password root 입력 <br>
* client application run <br>
`$ sh client.sh` <br> 
클라이언트 프로그램이 돌아가게 되고, 브라우저에 localhost:5000 으로 연결하면 html을 받아볼 수 있다. 


