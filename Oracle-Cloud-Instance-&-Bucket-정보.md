# Oracle Cloud Instance SSH 접속 방법

## 1. SSH key 세팅

① 다운로드 디렉토리에 키를 다운 받았을 경우 다운로드 파일로 이동 <br/>
$ `cd Downloads/` <br/> 
<br/>
② 전용키와 공용키를 .ssh 디렉토리로 복사 **(.ssh 디렉토리가 없다면 생성 : `mkdir ~./ssh`)** <br/>
$ `cp ssh-key-2023-06-21.key ~/.ssh` <br/>
$ `cp ssh-key-2023-06-21.key.pub ~/.ssh` <br/>
<br/>
③ .ssh 디렉토리로 이동 후 전용키 파일 권한 변경 <br/>
$ `cd ~/.ssh$ chmod 600 ssh-key-2023-06-21.key` <br/>
<br/>
④ .ssh 디렉토리 안에 config 파일 작성 <br/>
$ `vi config` <br/>

파일 내용
**이때 아래의 HostName을 우리 IP로 변경!!!**
<br/>
```
Host oracle-cloud
HostName 123.123.123.123
User opc
IdentityFile ~/.ssh/ssh-key-2023-06-21.key
```
<br/>
설명 <br/>
- Host : 터미널에서 인스턴스 ssh 접속 시 사용할 이름 <br/>
- HostName : 위에서 생성한 인스턴스의 공용 IP 주소 <br/>
- User : opc(인스턴스 생성시 default 로 사용자 명이 opc 로 생성됨) <br/>
- IdentityFile : 전용키 경로 <br/>
<br/>
입력후 저장한다.
<br/>

## 2. 원격 접속

모든 설정이 끝났으니 터미널에서 아래 명령어를 실행시켜서 원격접속을 한다. <br/>
$ `ssh oracle-cloud` <br/>
<br/>
ssh 원격접속후 timedatectl 명령어를 사용해서 Timezone을 확인하고 Asia/Seoul이 아니라면 아래 명령어를 실행하여 timezone을 Asia/Seoul로 수정한다. <br/>
<br/>
Timezone 확인 <br/>
$ `timedatectl` <br/>
<br/>
Timezone 변경 <br/>
$ `sudo timedatectl set-timezone Asia/Seoul` <br/>
<br/>

## 3. 배포 (한 줄씩 실행!)

```
cd blog-client # 디렉토리로 이동
docker ps # 기존 도커 컨테이너 상태 확인
docker stop $컨테이너ID # 기존 컨테이너 중단
docker rm $컨테이너ID # 기존 컨테이너 제거
docker images # 기존 도커 이미지 상태 확인
docker rmi $이미지ID # 기존 도커 이미지 제거
git pull # 작업 내용 pull
docker build -t blog-client . # 새 도커 빌드
```

## 4. 실행

`docker run -p 3000:3000 blog-client`

## Oracle Cloud Instance 정보
 - Public IP Address : 158.180.73.197 <br/>
 - Private IP Address : 10.0.0.158  <br/>
 - 사용자명 : OPC  <br/>
 - 지역 : ap-chuncheon-1 <br/>
 - OS : CentOS7 <br/>
 - volume : 100GB <br/>

## Oracle Cloud Bucket
- 버킷 주소 : https://objectstorage.ap-chuncheon-1.oraclecloud.com/n/axnytihm1smd/b/kihoon-bucket/o <br/>
- 버킷 명 : kihoon-bucket <br/>
- 용량 : 20GB <br/>
- 자세한 정보는 front-end 소스 .env 파일 환경변수를 확인해주세요. <br/>

