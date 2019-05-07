## AWS 인스턴스 접속 준비
1. [AWS 콘솔](https://aws.amazon.com/ko/console/)에 로그인
2. EC 대시보드, 인스턴스 관리 페이지에서 DAMI 인스턴스 오른쪽 클릭, 인스턴스 상태 탭에서 시작 클릭
3. 인스턴스 시작될 때 까지 기다리기 
4. 인스턴스가 시작되면 퍼블릭 IP 주소가 생성됨.
5. key 권한 변경. `.pem` 파일의 권한을  `chmod 400 [key.pem]`로 바꿔주기
(key는 보통 `~/.ssh` 디렉터리에 보관!)

## ssh로 인스턴스 접속하기
다음 커맨드를 사용하여 인스턴스에 접속한다. 이때 접속하는 ip는 인스턴스 시작 시 생기는 퍼블릭 ip를 사용한다.  
```
ssh -i [pem key path] ubuntu@**.**.**.**.**
```
그럼 접속 완료!  
`README.md` 파일을 확인하고, 사용하고자 하는 환경을 찾고 해당 가상환경을 사용하면 된다.  

예를 들어, caffe2를 사용하고 싶다면,   
```
source activate caffe2_p27
```
커맨드를 사용하면 된다.  

가상환경 사용을 종료하고 싶다면  
```
source deactivate
```
커맨드를 사용.  

접속 종료시 `exit`입력. 접속을 종료한 후 aws콘솔에서 인스턴스를 정지해주는 것 잊지 말자!  

## scp 로 서버와 파일 주고 받기 
로컬에서 서버로 파일 주기 
```
scp -i [pem key path] [source file path] ubuntu@**.**.**.**:[destination path]
```

서버에서 로컬로 파일 가져오기
```
scp -i [pem key path] ubuntu@**.**.**.**:[source file path] [destination path]
```

디렉토리를 통째로 복사하려면 `-r` 사용.

## jupyter notebook을 사용해서 서버 접속
### 인스턴스에 jupyter 설치
python2에서는 jupyter지원이 안됨..! virtualenv를 사용해서 가상환경 설정 후, 주피터 노트북 설치, 서버에 접속해주어야 한다.  
글로벌하게 설치되어 있는 python이 2.7일 경우   
```virtualenv -p python3 [가상환경 이름]```
으로 가상환경 세팅. 이후 가상환경에 접근   
```
source [path to virtualenv/bin/activate]
```
예를 들어, 가상환경 이름을 `.test`로 설정한 경우, `source .test/bin/activate`를 사용한다.  
이 가상환경에서 jupyter를 설치 해준다.  
```
pip install jupyter
```

### 로컬에서 jupyter로 서버에 접속
서버에서 jupyter를 사용해 노트북을 run 해주자.  
```
jupyter notebook --ip='0.0.0.0' --no-browser
```
이러면 로컬에서 브라우져를 사용해서 서버에 접속할 수 있다. aws console 홈페이지의 퍼블릭 ip 주소 값, 포트 번호는 8888로 주면 접속가능하다.

