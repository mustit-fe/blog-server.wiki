1. Oracle Cloud Instance SSH 접속 방법

① 다운로드 디렉토리에 키를 다운 받았을 경우 다운로드 파일로 이동 <br/>
$ cd Downloads/ <br/> 
<br/>
② 전용키와 공용키를 .ssh 디렉토리로 복사(.ssh 디렉토리가 없다면 생성 : mkdir ~./ssh)<br/>
$ cp ssh-key-2023-06-21.key ~/.ssh <br/>
$ cp ssh-key-2023-06-21.key.pub ~/.ssh <br/>
<br/>
③ .ssh 디렉토리로 이동 후 전용키 파일 권한 변경 <br/>
$ cd ~/.ssh$ chmod 600 ssh-key-2023-06-21.key <br/>
<br/>
④ .ssh 디렉토리 안에 config 파일 작성 <br/>
$ vi config <br/>
<br/>
파일 내용
<br/>
Host oracle-cloud
HostName 123.123.123.123
User opc
IdentityFile ~/.ssh/ssh-key-2023-06-21.key
 
설명 
Host : 터미널에서 인스턴스 ssh 접속 시 사용할 이름
HostName : 위에서 생성한 인스턴스의 공용 IP 주소
User : opc(인스턴스 생성시 default 로 사용자 명이 opc 로 생성됨)
IdentityFile : 전용키 경로
 
입력후 저장한다.

모든 설정이 끝났으니 터미널에서 아래 명령어를 실행시켜서 원격접속을 한다.
$ ssh oracle-cloud
 
ssh 원격접속후 timedatectl 명령어를 사용해서 Timezone을 확인하고 Asia/Seoul이 아니라면 아래 명령어를 실행하여 timezone을 Asia/Seoul로 수정한다.

Timezone 확인 
$ timedatectl

Timezone 변경
$ sudo timedatectl set-timezone Asia/Seoul

2. Oracle Cloud Instance 정보 
 - Public IP Address : 158.180.73.197
 - Private IP Address : 10.0.0.158 
 - 사용자명 : OPC 
 - 지역 : ap-chuncheon-1
 - OS : CentOS7
 - volume : 100GB

3. Oracle Cloud Bucket
- 버킷 주소 : https://objectstorage.ap-chuncheon-1.oraclecloud.com/n/axnytihm1smd/b/kihoon-bucket/o
- 버킷 명 : kihoon-bucket
- 용량 : 20GB
- 자세한 정보는 front-end 소스 .env 파일 환경변수를 확인해주세요. 

