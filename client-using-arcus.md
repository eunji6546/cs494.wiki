ref : <https://github.com/naver/arcus-python-client><br>
python3.0과 kazoo 가 요구된다. 
<br>
## Requirement satisfy 
### 1. 클라이언트가 있는 컨테이너 안에 python3 에 priority 부여 <br>
`
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 2 `<br>
`
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.4 1
`

### 2. apt-get update <br>
`
$ sudo apt-get update
`

### 3. pip3 설치 <br>
`
$ sudo apt-get install python3-pip `<br>
`
$ sudo apt-get install python3-setuptools
`

### 4. kazoo install <br> 
`$pip install kazoo`

## Arcus python clinet 
### 1. clone arcus-python-client <br>
`$ https://github.com/naver/arcus-python-client.git `

### 2. test.py가 잘 돌아가는지 확인 <br> 
` $ python test.py ip:port cloud-name` 해주면 된다. <br>
ip : ip address of arcus-admin 
port : 2181 

### 3. result screenshot
![client_test1](https://github.com/eunji6546/cs494/blob/master/images/client_arcus_test1.png)
![client_test2](https://github.com/eunji6546/cs494/blob/master/images/client_arcus_test2.png)
