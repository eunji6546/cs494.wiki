ref <http://www.yongbok.net/blog/arcus-open-source-cloud-cache-server/>

앞의 1번에서 언급한 것처럼 한 컨테이너에서 아커스와 클라이언트 어플리케이션 ( flask사용 ) 을 한꺼번에 돌리려니 파이썬 버전 문제로 arcus.sh deploy 도중 문제가 생겼다. 에러 메세지를 참조해 `$ fabric3 pip install` 을 시도해보았으나 실패했다.  
새로 arcus-admin 파서 arcus는 로컬로 접근하지 않아야겠다고 결론을 내렸다. <br>
----------------------Fixed

##1. arcus 이미지 받아서 arcus-admin과 3개의 memcached 컨테이너 생성.<br>

     `$ docker pull ruo91/arcus`<br>
     `$ docker run -d --name="arcus-admin" -h "arcus" ruo91/arcus`<br>

     `$ docker run -d --name="arcus-memcached-1" -h "memcached-1" ruo91/arcus:memcached`<br>
     `$ docker run -d --name="arcus-memcached-2" -h "memcached-2" ruo91/arcus:memcached`<br>
     `$ docker run -d --name="arcus-memcached-3" -h "memcached-3" ruo91/arcus:memcached`<br>

## 2. SSH 접속 <br>
arcus-admin, arcus-memcached의 SSH password는 각각 "arcus", "memcached".<br>
     `$ docker inspect -f '{{ .NetworkSettings.IPAddress }}' \
arcus-admin arcus-memcached-1 arcus-memcached-2 arcus-memcached-3` <br>
으로 container ip address get. <br>

       `$ ssh docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-admin`
       `$ ssh docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-1`
       `$ ssh docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-2`
       `$ ssh docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-3`

## 3. Arcus cache cloud setting 
### arcus part 
* arcus-admin bash 로 실행 
`docker exec -it arcus-admin bash` <br>
* /opt/arcus/scripts 로 이동 
`cd /opt/arcus/scripts `<br>
* scripst/arcus.sh 안의 zklist 수정 
`sed -i 's/127.0.0.1:2181/[arcus-admin container IP]:2181/g' arcus.sh`<br>

* arcus 접속 키 생성 (public key)


     `ssh-keygen -t dsa -P '' -f "/root/.ssh/id_dsa"` <br>
     `cat /root/.ssh/id_dsa.pub >> /root/.ssh/authorized_keys` <br>
     `chmod 644 /root/.ssh/authorized_keys`

* key를 memcached 로 배포 ( memcached 의 비밀번호는 memcached이다) <br>
`scp /root/.ssh/authorized_keys root@[memcached-1 IP]:/root/.ssh`<br>
`scp /root/.ssh/authorized_keys root@[memcached-2 IP]:/root/.ssh`<br>
`scp /root/.ssh/authorized_keys root@[memcached-3 IP]:/root/.ssh`<br>

* conf/ruo91.json 파일을 적절히 수정 <br>
    serviceCode : 내가 정할 클라우드 이름 'oss-cloud' <br>
    servers : json형식에 맞게 ip 를 각각 memcached의 ip로 바꿔준다. <br>

* deploy 
`./arcus.sh deploy conf/ruo91.json`

### with zookeeper 
* init zookeeper 
`./arcus.sh zookeeper init` <br>
* start zookeeper 
`./arcus.sh zookeeper start` <br> 

### with memcached 
* start memcached 
`./arcus.sh memcached start [serviceCode]`<br>
conf/ruo91.json 파일에 적어준 서비스 코드를 적으면 된다. <br>
## 5. 잘 되었는지 확인 
`./arcus.sh memcached listall`<br>
`./arcus.sh memcached list [serviceCode]`<br>
![testImage](https://github.com/eunji6546/cs494/blob/master/images/arcus_cloud_setting.png) <br>
테스트 용으로 memcached를 하나만 등록했을 때 잘 연결된 모습 