Welcome to the cs494 wiki!
===========================
cs494 project 진행 상황 리포트 

- 사용 컨테이너 구성 <br>
![Container_list](./images/container_list.png)
* oss1 : client application and mysql server ( 이 컨테이너를 계속해서 commit하고 다시 이미지를 받아 사용하였다. ) 
* arcus-admin 
* arcus-memcached-1
* arcus-memcached-2
* arcus-memcached-3
* ngrinder/controller:3.4 
* ngrinder/agent:3.4 with port 9010
* ngrinder/agent:3.4 with port 9011




1. [Client application & mysql part](https://github.com/eunji6546/cs494/wiki/clientNsqlNadmin)<br>
arcus admin image를 pull 한 container에 mysql, flask 설치. 버튼 클릭으로 CRUD를 수행하는 간단한 html 작성. 

2. [Arcus server setting](https://github.com/eunji6546/cs494/wiki/arcus-server-setting) <br>
ㄴㅁㄹㅇ

3. [Client using arcus](https://github.com/eunji6546/cs494/wiki/client-using-arcus) <br>

4. [N grinder] (https://github.com/eunji6546/cs494/wiki/Ngrinder) <br>

# TODO 
arcus ip주소 다시 세팅하다가 엉킴 망할!
Ngrinder connection 문제 해결 
nBASE
HUBBLEMON