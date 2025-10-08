# AI4INFRA 프로젝트 셋업 가이드

## 메모리 요구사항
> 이 프로젝트는 의료 데이터 보안 인프라 서비스를 위해 상당한 메모리가 필요합니다.

| 서비스                              | 최소 메모리 | 권장 메모리| 비고                                   |
| ----------------------------------- | ----------| --------- | -------------------------------------- |
| **Vault**                           | 256MB      | 512MB–1GB | File seal, HSM 연동 시 여유 필요         |
| **PostgreSQL**                      | 512MB      | 1–2GB     | 연결 수와 쿼리 복잡도에 따라 증가         |
| **Keycloak**                        | 1GB        | 2–4GB     | JBoss 기반, 세션 수 많으면 메모리 소모 큼 |
| **OpenLDAP**                        | 256MB      | 512MB–1GB | 대규모 디렉토리 동시접속 많으면 추가 필요  |
| **Bitwarden**                       | 512MB      | 1GB       | 사용자 수와 첨부파일 저장 여부에 따라 가변 |
| **ELK Stack**                       | 2GB (각각) | 4–8GB 이상  | Elasticsearch가 가장 큰 메모리 소비자   |
| **Filebeat**                        | 100–200MB  | 256–512MB | lightweight agent                       |
| **DICOM Server** (dcm4chee/Orthanc) | 1–2GB      | 2–4GB     | 스토리지와 DB 연계. 대규모 시 8GB 이상 고려 |


# 제한된 메모리에서의 개발환경설정
- 메모리가 8GB로 제한된 윈도우의 경우
## WSL2 최대 메모리 할당
> laptop에서는 wsl2 개발을 우선 진행키로 하였습니다. 따라서 wsl2에 메모리 6 GB를 할당하였습니다. Window11 WSL2에서는 .wdlconfig 설정을 통해 memory를 아래와 같이 지정할 수 있습니다.
C:\Users\<사용자명>\.wslconfig
```
[wsl2]
memory=6GB
```
> 확인은 bash에서 free 명령으로 늘어단 메모리를 확인하시면 됩니다.

## 컨테이너 그룹별 실행
### 핵심 개발 그룹
- PostgreSQL, Vault, Keycloak, OpenLDAP
- 대부분 개발 기능 확인 가능, 3~4GB 내 동작 가능
### 보조 그룹
- Bitwarden, Filebeat
- 가볍고 상시 켜둬도 큰 부담 없음
### 무거운 그룹
- ELK Stack, DICOM Server
- 필요할 때만 단독 실행
### 자동 메모리 프로필 시스템

## 특정 컨테이너의 구현방법
PROJECT_ROOT/templates/<service_name>/ 폴더에 docker-compose.yml 파일을 저장하여 버전관리대상에 포함   
설치 자동화 스크립트로 <BASE_DIR>/<SERVICE_NAME>에 복사

### Vault
공식사이트 (https://hub.docker.com/r/hashicorp/vault)에서 안정적인 버전(hashicorp/vault:1.20.4)으로 도커 이미지파일을 선정함.
docker-compose.yml
```
services:
  vault:
    image: hashicorp/vault:1.20.4
    container_name: ai4infra-vault
    restart: unless-stopped
    cap_add:
      - IPC_LOCK
    mem_limit: 640m
    ports:
      - "${VAULT_PORT:-8200}:8200"
    environment:
      - VAULT_API_ADDR=https://vault:8200
      - VAULT_ADDR=https://localhost:8200
    command: ["vault", "server", "-config=/vault/config/vault.hcl"]
    volumes:
      - ${VAULT_FILE_DIR:-/opt/ai4infra/vault/file}:/vault/file
      - ${VAULT_CERTS_DIR:-/opt/ai4infra/vault/certs}:/vault/certs
      - ${VAULT_CONFIG_DIR:-/opt/ai4infra/vault/config}:/vault/config
    networks:
      - ai4infra
    healthcheck:
      test: ["CMD", "wget", "--no-check-certificate", "-qO-", "https://localhost:8200/v1/sys/health"]
      interval: 30s
      timeout: 10s
      retries: 3

networks:
  ai4infra:
    external: true
    name: ai4infra
```

