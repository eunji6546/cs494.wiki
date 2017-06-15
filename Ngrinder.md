### 1. Ngrinder admin, agent image pull, container 만들기 
ref : <https://hub.docker.com/r/ngrinder/controller/> <br><br>
`$ docker pull ngrinder/controller:3.4` <br>
`$ docker run -d -v ~/ngrinder-controller:/opt/ngrinder-controller -p 80:80 -p 16001:16001 -p 12000-12009:12000-12009 ngrinder/controller:3.4` <br>
`$ docker pull ngrinder/agent:3.4`<br>
`$ docker run -v ~/ngrinder-agent:/opt/ngrinder-agent -d ngrinder/agent:3.4 controller_ip:controller_web_port`<br>
controller_ip: docker inspect 로 Ngrinder admin의 아이피 주소 알아보고 넣음 <br>
controller_web_port : 9010-9019가 agents connect to the controller cluster thorugh these ports.<br>
나는 일단 9010, 9011 두개의 에이전트만 만들어 보았고 어드민에서 다음과 같이 에이전트가 연결된 것을 확인할 수 있었다. 

### 2. 일단 agent 1개, vuser도 1로 제일 간단한 테스트를 해보았다. 
Error가 너무 많아 stopped. <br>
script validate 을 해보니 <br>
`2017-06-15 22:03:36,064 ERROR Connection refused
java.net.ConnectException: Connection refused
	at HTTPClient.HTTPConnection$EstablishConnection.run(HTTPConnection.java:4082) ~[grinder-httpclient-3.9.1.jar:na]`<br>
구글링을 해봤는데 아직 해결하지 못했다 ! 