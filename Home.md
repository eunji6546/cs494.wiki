Welcome to the cs494 wiki!
===========================
cs494 project 진행 상황 리포트 

### 사용 컨테이너 구성 <br>
![Container_list](https://github.com/eunji6546/cs494/blob/master/images/container_list.png)
* oss1 : client application and mysql server ( 이 컨테이너를 계속해서 commit하고 다시 이미지를 받아 사용하였다. ) 
* arcus-admin 
* arcus-memcached-1
* arcus-memcached-2
* arcus-memcached-3
* ngrinder/controller:3.4 
* ngrinder/agent:3.4 with port 9010
* ngrinder/agent:3.4 with port 9011



### What I've Done  
0. [Things do before this project](https://github.com/eunji6546/cs494/wiki/images) <br>
리눅스 사용여부, 가상화(VMware, VirtualBox) 사용여부, 도커(Docker) 사용여부 <br>
1. [Client application & mysql part](https://github.com/eunji6546/cs494/wiki/clientNsqlNadmin)<br>
arcus admin image를 pull 한 container에 mysql, flask 설치. 버튼 클릭으로 CRUD를 수행하는 간단한 html 작성. <br>
2. [Arcus server setting](https://github.com/eunji6546/cs494/wiki/arcus-server-setting) <br>
Arcus-admin server 한 대와 arcus-memcached server 3 대로 cache cloud 구성 <br>
3. [Client using arcus](https://github.com/eunji6546/cs494/wiki/client-using-arcus) <br>
4. [N grinder](https://github.com/eunji6546/cs494/wiki/Ngrinder) <br>

### What I struggle 
* Ngrinder connection 문제 해결

### TODO 
* 현재 mysql서버에서 직접 가져오는 CRDU.py를 arcus 캐쉬 서버를 거치도록 코드 수정 
* Ngrider로 스트레스를 주어 그 둘의 성능 비교 
* nBase-ARC의 사용과 성능비교
* HUBBLEMON 으로 모니터링 

### Pull Request 
* <https://github.com/naver/arcus-java-client/pull/108>

### Comment 
- 듀는 지났지만 저 'Struggle' 부분을 어떻게 해결할 수 있는지 알려주실 수 있을까요.. 
- 제가 듀가 길다고 끝까지 미루다 피를 본 사람이네요. 조금만 더 일찍 시작했더라면 하는 아쉬움이 남네요. 마지막 남은 플젝 하나만 끝내고 다시 해보려고해요!! (과연?) 