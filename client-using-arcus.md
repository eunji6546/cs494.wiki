1. 클라이언트가 있는 컨테이너 안에 python3 에 priority 부여 <br>
`
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1 `<br>
`
$ sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.4 2
`

2. apt-get update <br>
`
$ sudo apt-get update
`

3. pip3 설치 <br>
`
$ sudo apt-get install python3-pip `<br>
`
$ sudo apt-get install python3-setuptools
`

4. kazoo install <br> 
`$pip install kazoo`

5. clone arcus-python-client <br>
`$ https://github.com/naver/arcus-python-client.git `

6. test.py가 잘 돌아가는지 확인 <br> 
` $ python test.py ip:port cloud-name` 해주면 되지만 콘피그 처음부터 다시 할거야