### 1. Ngrinder admin, agent image pull, container 만들기 
ref : <https://hub.docker.com/r/ngrinder/controller/> <br><br>
`$ docker pull ngrinder/controller:3.4` <br>
`$ docker run -d -v ~/ngrinder-controller:/opt/ngrinder-controller -p 80:80 -p 16001:16001 -p 12000-12009:12000-12009 ngrinder/controller:3.4` <br>
`$ docker pull ngrinder/agent:3.4`<br>
`$ docker run -v ~/ngrinder-agent:/opt/ngrinder-agent -d ngrinder/agent:3.4 controller_ip:controller_web_port`<br>
controller_ip: docker inspect 로 Ngrinder admin의 아이피 주소 알아보고 넣음 <br>
controller_web_port : 9010-9019가 agents connect to the controller cluster thorugh these ports.<br>
나는 일단 9010, 9011 두개의 에이전트만 만들어 보았고 어드민에서 다음과 같이 에이전트가 연결된 것을 확인할 수 있었다. 
![NgrinderTest](https://github.com/eunji6546/cs494/blob/master/images/ngrinder_agents.png)<br>

### 2. 제일 간단한 테스트를 해보았다. 
application 이 돌고있는 컨테이너의 포트포워딩이 5000:5000 이므로 127.0.0.1:5000 에 대해 테스트를 수행하였고,일단 agent 1개, vuser도 1로 두고, script에서는 http.Get('/')에 대한 테스트 스크립트만 돌려 가장 간단한 형태의 테스트를 해보았다. <br>
결과는 
![NgrinderError](https://github.com/eunji6546/cs494/blob/master/images/ngrinder_fail.png)<br>
처참한 현장. Error가 너무 많아 stopped 되었다. <br>
이유를 모르겠어서 script validate 을 해보니 <br>
`2017-06-15 22:03:36,064 ERROR Connection refused
java.net.ConnectException: Connection refused
	at HTTPClient.HTTPConnection$EstablishConnection.run(HTTPConnection.java:4082) ~[grinder-httpclient-3.9.1.jar:na]`<br>
구글링을 해봤는데 아직 해결하지 못했다 ! 엉엉 

### 3. Future work 
커넥션 문제가 해결 된다면 mysql을 직접 거치는 어플리케이션에 스트레스를 주었을 때 성능에 대한 결과를 얻을 수 있다. <br>
test 스크립트로 insert, delete, update 하는 post request를 보내 각각에 대한 성능 분석이 가능하며 종합적인 성능도 알 수 있다. 