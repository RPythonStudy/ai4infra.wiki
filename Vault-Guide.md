<!-- 목적: AI4INFRA에서 각 서비스 설치과정 설명 -->
<!-- 2025-10-08 작성 (BenKorea) -->

> 이 문서는 저자가 AI4INFRA의 인프라로써 각 서비스를 docker containder로 설치하는 방법을 정리한 것입니다. 

# 설치 자동화 스트립트
> 파이썬의 typer기능을 이용해서 scripts/ai4infra/ai4infra-cli.py로 서비스별 설치, 백업, 복구 기능을 구현
> 각 서비스들의 도커 이미지들은 아래와 같음.

## 서비스별 도커 컴포즈 파일

### Vault
도커 이미지를 구할 수 있는 공식 사이트는 아래와 같음.
https://hub.docker.com/r/hashicorp/vault



- postgres
> 프로젝트 폴더에 docker-compose 파일로 구현되었고, 마운트 폴더는 자동화스크립트로 구현되어 있습니다.

# Server
- docker 컨테이너의 vault uid/gid 100:100 변경이 되지 않고, host의ㅣuid 100은 시스템에서 사용하고 있어 Bitwarden 처럼 별도 계정을 만들지 않고 소유를 100:100으로 부여하여 진

## docker-compose.yml
```bash
services:
  vault:
    image: hashicorp/vault:latest
    container_name: vault
    cap_add:
      - IPC_LOCK
    mem_limit: 640m
    ports:
      - "8200:8200"
    environment:
      # VAULT_LOCAL_CONFIG: '{ "storage": {"file": {"path": "/vault/file"}}, "listener": [ {"tcp": { "address": "0.0.0.0:8200", "tls_cert_file": "/vault/certs/vault.crt", "tls_key_file": "/vault/certs/vault.key"}} ], "default_lease_ttl": "168h", "max_lease_ttl": "720h", "ui": true }'
      VAULT_API_ADDR: "https://vault:8200"
      TZ: Asia/Seoul
    volumes:
      - ./docker/vault/file:/vault/file
      - ./docker/vault/config:/vault/config
      - ./docker/vault/certs:/vault/certs
      - /etc/localtime:/etc/localtime:ro
      - /usr/share/zoneinfo:/usr/share/zoneinfo:ro
```
- `VAULT_LOCAL_CONFIG`와 다른 설정에서 listener를 중복으로 설저앟면 8200이 점유되어 오류발생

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
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vault
```
- 그러나 먹통이 되어 진행되지 않으므로 아래의 폴더를 만들고
```bash
sudo mkdir -p /usr/local/src/vault
```
- 설치파일을 저장한다.
```bash
sudo mv ~/vault_1.20.0_linux_amd64.zip /usr/local/src/vault/
```
해당폴더로 이동
```bash
cd /usr/local/src/vault/
```
압축해제
```bash
sudo unzip vault_1.20.0_linux_amd64.zip
```
바이너리를 시스템경로로 이동 설치
```bash
sudo mv vault /usr/local/bin/
```
검증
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
> - usb 마운트과정은 태스트가 되었으니 개발 단계에서는 /mnt/usb/암호화키를 저장하여 모사   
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


> 이 문서는 저자가 WSL2 Ubuntu에 vault server를 docker containder로 설치하는 방법을 정리한 것입니다. 
> 프로젝트 폴더에 docker-compose 파일로 구현되었고, 마운트 폴더는 자동화스크립트로 구현되어 있습니다.

# Server
- docker 컨테이너의 vault uid/gid 100:100 변경이 되지 않고, host의ㅣuid 100은 시스템에서 사용하고 있어 Bitwarden 처럼 별도 계정을 만들지 않고 소유를 100:100으로 부여하여 진

## docker-compose.yml
```bash
services:
  vault:
    image: hashicorp/vault:latest
    container_name: vault
    cap_add:
      - IPC_LOCK
    mem_limit: 640m
    ports:
      - "8200:8200"
    environment:
      # VAULT_LOCAL_CONFIG: '{ "storage": {"file": {"path": "/vault/file"}}, "listener": [ {"tcp": { "address": "0.0.0.0:8200", "tls_cert_file": "/vault/certs/vault.crt", "tls_key_file": "/vault/certs/vault.key"}} ], "default_lease_ttl": "168h", "max_lease_ttl": "720h", "ui": true }'
      VAULT_API_ADDR: "https://vault:8200"
      TZ: Asia/Seoul
    volumes:
      - ./docker/vault/file:/vault/file
      - ./docker/vault/config:/vault/config
      - ./docker/vault/certs:/vault/certs
      - /etc/localtime:/etc/localtime:ro
      - /usr/share/zoneinfo:/usr/share/zoneinfo:ro
```
- `VAULT_LOCAL_CONFIG`와 다른 설정에서 listener를 중복으로 설저앟면 8200이 점유되어 오류발생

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
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vault
```
- 그러나 먹통이 되어 진행되지 않으므로 아래의 폴더를 만들고
```bash
sudo mkdir -p /usr/local/src/vault
```
- 설치파일을 저장한다.
```bash
sudo mv ~/vault_1.20.0_linux_amd64.zip /usr/local/src/vault/
```
해당폴더로 이동
```bash
cd /usr/local/src/vault/
```
압축해제
```bash
sudo unzip vault_1.20.0_linux_amd64.zip
```
바이너리를 시스템경로로 이동 설치
```bash
sudo mv vault /usr/local/bin/
```
검증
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
> - usb 마운트과정은 태스트가 되었으니 개발 단계에서는 /mnt/usb/암호화키를 저장하여 모사   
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
