> 이 문서는 저자가 WSL2 Ubuntu에 Bitwarden server를 docker containder로 설치하는 방법을 정리한 것입니다.    
> Bitwarden 설치문서에는 WSL2 Ubuntu에 설치하는 방법이 별도 없었기 때문에 [Bitwarden Install On-Premise Linux](https://bitwarden.com/help/install-on-premise-linux/)를 참고하여 진행했습니.   
> 위 공식문서에서는 bitwarden 계정을 docker group에 속하도록 설정하라고 되어 있지만 저자는 이렇게 하지 않고 자동화 스크립트 시에 sudoers에 추가하는 방법을 사용하였습니다 (sudoers에 추가하는 것이 보안상 더 안전한 것으로 여겨지기 때문입니다.)

# Server

## 도메인 및 포트 준비
* 공식 도메인 없이도 설치 가능(테스트시 localhost/내부IP)   
* 외부 공개 시 `bitwarden.example.com` 형태의 DNS 세팅, 80/443 포트 오픈 권장

## Docker, Docker Compose 설치
* 기존의 설치된 것을 사용

## Bitwarden 사용자 및 디렉토리 생성
- Bitwarden 사용자 생성
```bash
sudo adduser bitwarden
```
- 비밀번호 설정: 예를 들어서 mustchangePW1234*
```bash
sudo passwd bitwarden
```
- 디렉토리 생성
```bash
sudo mkdir /opt/ai4infra/bitwarden
```
- permissions: breakglassadmin 접근이 필요하면 임시로 750으로 수정함.
```bash
sudo chmod -R 700 /opt/ai4infra/bitwarden
```
- owner
```bash
sudo chown -R bitwarden:bitwarden /opt/ai4infra/bitwarden
```
## 설치준비
- bitwarden으로 계정변경
```bash
sudo su - bitwarden
```
- 설치폴더로 이동
```bash
cd /opt/ai4infra/bitwarden
```
- 설치파일 다운로드 (이제는 불용)
```bash
curl -Lso bitwarden.sh "https://func.bitwarden.com/api/dl/?app=self-host&platform=linux" && chmod 700 bitwarden.sh
```
- 설치파일 복사
```
sudo cp ~/projects/ai4infra/template/bitwarden/bitwarden.sh /opt/ai4infra/bitwarden/
```
```
sudo chmod 700 /opt/ai4infra/bitwarden/bitwarden.sh
```
```
sudo chown bitwarden:bitwarden /opt/ai4infra/bitwarden/bitwarden.sh
```

## 사용자계정 오버라이드
- 컨테이너의 birwarden의 소유가 root로 설정되어 있으므로 보안을 위해 로컬 bitwarden uid/gid와 일치시켜 소유권한을 축소해야 함   
- uid/gid는 간단히 id 명령으로 조회 가능   
- 프로젝트/templates/bitwarden/docker-compose.override.yml 파일을 아래와 같이 작성
```bash
services:
  api:
    user: "1001:1001"
  web:
    user: "1001:1001"
  admin:
    user: "1001:1001"
  identity:
    user: "1001:1001"
  sso:
    user: "1001:1001"
  events:
    user: "1001:1001"
  notifications:
    user: "1001:1001"
  attachments:
    user: "1001:1001"
```
- 개발자 계정에서 복사: bitwarden이 아직 sudoers에 등록되지 않은 상태
```bash
su - ben
```

```bash
sudo cp ~/projects/ai4infra/template/bitwarden/docker-compose.override.yml /opt/ai4infra/bitwarden/bwdata/docker/
```
- 소유권 변경
```bash
sudo chown bitwarden:bitwarden /opt/ai4infra/bitwarden/bwdata/docker/docker-compose.override.yml
```

## sudoers 등록
```bash
sudo visudo -f /etc/sudoers.d/bitwarden-docker
```
- 아래의 코드 추가
```bash
bitwarden ALL=(ALL) NOPASSWD: /usr/bin/docker, /opt/ai4infra/bitwarden/bitwarden.sh
```
## 설치

- 자동스크립트로 설치
```bash
sudo ./bitwarden.sh install
```
> - database name: 기본값인 vault는 이 프로젝트에서는 다른 컨테이너 이름이므로 bitwarden_db를 입력
> - installation id & key
> https://bitwarden.com/host/에서 발급받아 사용   
> 입력하라는 email은 아무거나 가능  

```bash
sudo ./bitwarden.sh start
```
- 경고문이 나오지만 sudoers로 실행하면 나타나는 정상적인 경고문
## 소유권확인
```bash
sudo docker exec -it bitwarden-web sh
```
- shell 진입 후 id 명령으로 확인

# CLI

> 설치는 sudo로 운영은 bitwarden 계정으로

## 설치확인
```bash
bw --version
```
## snap 전역설치
```bash
sudo snap install bw
```
## 연결설정
```bash
bw config server https://localhost
```
## bash에서의 테스트
```bash
export NODE_TLS_REJECT_UNAUTHORIZED=0
```
```bash
bw login
```
```bash
bw unlock --raw
```
```bash
export BW_SESSION="returned_key"
```
```bash
bw list items --session $BW_SESSION
```

```bash
bw list items --session $BW_SESSION | jq -r '.[].fields[] | select(.name == "unseal key") | .value'
```
