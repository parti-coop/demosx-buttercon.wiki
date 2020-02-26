## 접속
1. 미리 설정된 관리자 아이디와 암호: contact@parti.xyz / ${lastpass}
1. connect to aws through **last pass** *contact@parti.xyz*
1. pem key download *demosx.pem*
1. ssh prep: `sudo nano cat ~/.ssh/config` 

```
Host parti-butter-prod
 HostName ec2-15-164-213-61.ap-northeast-2.compute.amazonaws.com
 User ubuntu
 IdentityFile ~/.ssh/demosx.pem
```
## 설치

1. /deploy 폴더를 서버에 ~에 복사한다.
1. 서버 ~/docker/docker-compose.override.yml을 ~/docker/docker-compose.overried.yml로 복사하고 해당 파일 안의 org.demosx.master.password 값을 입력한다.


### 추가 dependency 설치 목록
1. docker
1. docker-compose
1. `apt install unzip`
1. ssl https://certbot.eff.org/

## 배포

1. 프로젝트 빌드를 한다.
2. 서버 ~/current 에 war를 복사한다.
    * `scp ./target/ROOT.war parti-butter-prod:~/current/`
3. 서버 ~/docker/build.sh를 실행한다.
    * ~~버전에 따라 도커 내에서 WAR 파일이 안풀리는 경우 발견. 톰켓 권한이 문제로 추정.~~
    * `build.sh` 에서 WAR를 unzip한다.
