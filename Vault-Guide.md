<!-- 목적: AI4INFRA에서 각 서비스 설치과정 설명 -->
<!-- 2025-11-13 작성 (BenKorea) -->

> 이 문서는 저자가 AI4INFRA의 인프라로써 vault를 docker로 설치하는 방법을 정리한 것입니다.    
> 이 프로젝트에세는 docker-compose.yml에 가용한 컨테이너 서버의 공식적인 환경변수를 설정하고, 또한 .env파일로 대체할 수 있는 변수들을 정의하는 방식으로 진행하였습니다.   
> 이를 통해서 각 서비스의 설정을 하드코딩하지 않고 프로젝트 .env와 config/<service_name>.yml의 설정을 가져와 컴포즈 .env를 거쳐서 설정하도록 한 것입니다.

# 도커 이미지
를 구할 수 있는 공식 사이트는 아래와 같음.
https://hub.docker.com/r/hashicorp/vault

# Vault image 공시적인 환경변수
- VAULT_ADDR: https://0.0.0.0:8200
- VAULT_API_ADDR: https://vault:8200

# docker-compose.yml 대체변수
- PORT: 8200


# health check
- vault container는 별도의 health check endpoint를 제공하지 않음
- vault cli를 통해 상태 확인 가능
```bash
vault status
```


# 진행상황
- 다른 서비스들처럼 template/<service명>/에 docker-compose.yml 방식으로 설정
- {PROJECT_ROOT}/config/service명.yml에 필요한 컨테이너용 환경변수 설정
- {PROJECT_ROOT}/scripts/ai4infra/ai4infra-cli.py에 서비스별로 인자를 전달하거나 all을 전달하도록 구현
- --reset 옵션으로 기존 데이터 삭제 후 설치 가능하도록 구현



# 시행착오
- docker 컨테이너의 vault uid/gid 100:100 변경이 되지 않고, host의ㅣuid 100은 시스템에서 사용하고 있어 Bitwarden 처럼 별도 계정을 만들지 않고 소유를 100:100으로 부여하여 진행
- `VAULT_LOCAL_CONFIG`와 다른 설정에서 listener를 중복으로 설정하면 8200이 점유되어 오류발생





# CLI
> auto unseal 기능 구현에 필요   
> sudo 권한으로 설치하고 wsl2에는 vaultadmin/vaultop 2단계 계정체계를 구현   

## 설치여부 확인
```bahs
vault --version
```

## 설치 스크립트
https://developer.hashicorp.com/vault/install?product=vault
- 패키지 서명키(GPG key)를 다운로드
```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
```
- 위 명령뒤에 ben 권한 요청이 뜨면 비밀번호 입력
```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
```
```
sudo apt update && sudo apt install vault
```
- 진행될 때, Vault TLS key and self-signed certificate...
- 검증
```bahs
vault --version
```

# 2단계 계정 체계

## vaultadmin
```bash
sudo adduser --disabled-password --gecos "" vaultadmin
```
uid:gid 1002:1002
```bash
sudo adduser --disabled-password --gecos "" vaultop
```
uid:gid 1003:1003


## auto-unseal
> - bitwarden/vault server들이 도커로 구동된 상태에서      
> - init -> unseal 키를 bitwarden에 입력하는 것은 수동
> - usb 마운트과정은 테스트가 되었으니 개발 단계에서는 /mnt/usb/암호화키를 저장하여 모사   
> - 만약 vault가 unseal 상태라면 auto-unseal.py로 unseal 가능      

## 가명화키 저장
> vault가 unseal 상태일 때
### 로그인
```bash
sudo docker exec -it vault vault login
```
### 저장경로설정
```bash
sudo docker exec -it vault vault secrets enable -path=pseudonymize kv-v2
```
### 가명화키 저장
```bash
sudo docker exec -it vault vault kv put pseudonymize/ff3 KEY="0123456789abcdef0123456789abcdef" TWEAK="abcdef12345678"
```
### 조회
```bash
sudo docker exec -it vault vault kv get pseudonymize/ff3
```

## AppRole 정책 생성
```bash
# pseudonymize 키/값(Read Only)만 접근 가능
path "pseudonymize/data/ff3" {
  capabilities = ["read"]
}

# KV v2 metadata도 조회 가능 (선택)
path "pseudonymize/metadata/ff3" {
  capabilities = ["read"]
}
```
### 정책등록
```bash
VAULT_SKIP_VERIFY=true vault policy write pseudonymize-approle policies/pseudonymize-approle-policy.hcl
```
### 인증키복사
```bash
sudo cp ./docker/vault/certs/vault.crt /etc/ssl/certs/
```
### 활성화
```bash
vault auth enable approle
```
### 연결
```bash
vault write auth/approle/role/pseudonymize-role \
    token_policies="pseudonymize-approle" \
    token_ttl=10m \
    token_max_ttl=1h
```
### id 발급
```bash
vault write auth/approle/role/pseudonymize-role \
    token_policies="pseudonymize-approle" \
    token_ttl=10m \
    token_max_ttl=1h
```

### role_id 발급
```bash
sudo mkdir -p /etc/vault-agent
vault read -field=role_id auth/approle/role/pseudonymize-role/role-id | sudo tee /etc/vault-agent/role_id > /dev/null
```
### secret_id 발급 (각 앱/에이전트별 1회용)
```bash
vault write -field=secret_id -f auth/approle/role/pseudonymize-role/secret-id | sudo tee /etc/vault-agent/secret_id > /dev/null
```
### 권한설정
```bash
sudo chmod 600 /etc/vault-agent/role_id /etc/vault-agent/secret_id
sudo chown $(whoami):$(whoami) /etc/vault-agent/role_id /etc/vault-agent/secret_id
```

### 설정파일
```bash
pid_file = "/var/run/vault-agent.pid"

auto_auth {
  method "approle" {
    mount_path = "auth/approle"
    config = {
      role_id_file_path = "/etc/vault-agent/role_id"
      secret_id_file_path = "/etc/vault-agent/secret_id"
    }
  }

  sink "file" {
    config = {
      path = "/etc/vault-agent/vault-token"
      mode = 0600
    }
  }
}

vault {
  address = "https://127.0.0.1:8200"
  ca_cert = "/etc/ssl/certs/vault.crt"
  # tls_skip_verify = false   # 신뢰할 수 없는 인증서라면 true, 아니면 false
}
```


### vault-agent 실
```bash
sudo vault agent -config=/etc/vault-agent/vault-agent.hcl
```


