> 이 문서는 저자가 WSL2 Ubuntu에 Bitwarden server를 docker containder로 설치하는 방법을 정리한 것입니다.    
> Bitwarden 설치문서에는 WSL2 Ubuntu에 설치하는 방법이 별도 없었기 때문에 [Bitwarden Install On-Premise Linux](https://bitwarden.com/help/install-on-premise-linux/)를 참고하여 진행했습니.   
> 위 공식문서에서는 bitwarden 계정을 docker group에 속하도록 설정하라고 되어 있어 그렇게 진행하였습니다. (저자는 보안에 더 유리하다고 판단하여 sudoers에 추가하는 방법을 시도하였으나 오류가 발생하여 포기하였습니다.)

# Server

## 도메인 및 포트 준비
* 공식 도메인 없이도 설치 가능하지만 bitwarden.ai4infra.internal을 사용하였습니다. 이는 인증서가 마운트되는 상위폴더이기도 합니다.   
* 외부 공개 시 `bitwarden.example.com` 형태의 DNS 세팅, 80/443 포트 오픈 권장

## Docker, Docker Compose 설치
* 기존의 설치된 것을 사용

## Bitwarden 설치 자동구현 부분
- Bitwarden 사용자 생성을 container_manager.py 모듈의 create_user 함수로 구현했습니다.
- 도커 그룹에 속하도록 하는 것은 add_docker_group 함수로 구현했습니다.
- 설치과정에서 기존 컨테이너의 중단은 제조사의 전용스크립트를 사용하지 않고 stop_contaner란 범용적인 자가함수로 구현했습니다.
- 설치과정에서 backup_data 자가함수로 data 폴더만 백업하도록 하였습니다.
- 설치과정에서 copy_template 자가함수로 디렉토리 생성은 -p 옵션을, 복사 시에는 rsync 함수를 사용하였습니다.

## Bitwarden 설치 매뉴얼구현 부분
- 설치과정에서 install 명령은 제조사의 전용 스크립트를 사용하였습니다. 이 과정은 자동화를 구헌하지 못했기 때문에 사용자가 매뉴얼로 진행토록 했습니다.
- 설치과정에서 컨테이너들을 시작하는 명령은  제조사의 전용 스크립트를 사용하였습니다. 이 과정은 자동화를 구헌하지 못했기 때문에 사용자가 매뉴얼로 진행토록 했습니다.

## docker-compose.override.yml 오버라이드
- 컨테이너의 birwarden의 소유가 root로 설정되어 있으므로 보안을 위해 로컬 bitwarden uid/gid와 일치시켜 소유권한을 축소해야 함   
- uid/gid는 간단히 id 명령으로 조회 가능   
- {PROJECT_ROOT}/templates/bitwarden/docker-compose.override.yml 파일에 user uid:gid 설정을 1001:1001 로 추가하여 적용함

- 위 내용은 copy_template 구현할 때에 같이 되어 있음
- 그런데 install 과정에서 bwdata 폴더가 있으면 기존설치가 판단하기 때문에 이에 대한 보완이 필요
- 다소 직관적이지 않기는 하지만 install_bitwarden에서 bwdata폴더를 임시폴더로 변경한후 install이 완료 된 후 병합하도록 구현함.

## 실행 후 주의 사항
- bitwarden-admin 컨테이너가 약 2분 후 unhealthy로 변경됨.
- 이는 폴더의 소유권이 제대로 설정치 못한 오류 때문이며 수정한 후 사라짐


# CLI

> Linux 용 설치파일 다운로드 (snap은 systemd 필요하여 패스)
https://bitwarden.com/help/cli/#tab-native-executable-bI3gMs3A3z4pl0fwvRie9
- 다운로드 후 /usr/local/bin/bw 로 복사
```bash
sudo chmod +x /usr/local/bin/bw
```
- 처음에 오류처럼 보이지만 두번 째 bw --version 명령부터 정상동작


## 설치확인
```bash
bw --version
```

## 이후 아래는 확인 요함 '25.11.17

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
