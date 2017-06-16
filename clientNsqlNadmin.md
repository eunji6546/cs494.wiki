1. arcus admin image pull <br> 
클라이언트 어플리케이션 입장에서 mysql과 아커스 어드민을 로컬로 접근하려는 욕심에 아커스 이미지 기반의 컨테이너로 시작하였다. 
그런데 서버 연결을 하고 보니 python 버전 충돌로 도중에 다른 아커스 어드민 서버 컨테이너를 따로 파서 사용해 
지금 이 아커스 기반 컨테이너는 무용지물이다! 
-
      $ docker pull ruo91/arcus

2. install mysql server 
-
$ pip install mysql 

3. install flask 

4. CRDU python code 작성 및 대응하는 html 작성 

