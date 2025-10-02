> AI4INFRA 프로젝트는 의료 데이터 보안/인증/감사 인프라 서비스를 도커기반으로 제공하기 위한 서비스입니다.


# 서비스 개요
## HashiCorp Vault
- 비밀/키/정책 관리, File Seal 지원
## ELK Stack
- Elasticsearch, Logstash, Kibana: 이중 로그 및 감사
## Keycloak
- ID/Token 인증
## OpenLDAP
- 계정관리
## Bitwarden
- 비밀번호관리
## Filebeat
- 로그발생감시
## Database
- PostgreSQL

# 설계방침

## 크로스플랫폼 지원
> **WSL2, Linux, Windows** 모든 환경에서 동일한 명령어로 구동 가능
> 플랫폼 자동 감지를 통한 조건부 설정 적용
> Docker Desktop과 네이티브 Docker 모두 지원
> 플랫폼별 조건부 Compose 파일 활용 (docker-compose.{linux|windows}.yml)

## 표준화된 디렉터리 구조
> .env 운영체제별로 SERVICE_PATH를 지정하여 표준화
```
SERVICE_PATH=/opt/{PROJECT_NAME}
# SERVICE_PATH=/opt/{PROJECT_NAME}    # Linux
# SERVICE_PATH=/usr/local/{PROJECT_NAME}  # macOS
# SERVICE_PATH=%USERPROFILE%\{PROJECT_NAME}  # Windows (사용자별)
```
> 각 서비스별 data/, config/, backup/, logs/ 하위 디렉터리 분리
> 상대 경로 기반 설정으로 이식성 보장

## 통합 설정 관리
> `.env` 파일을 통한 환경변수 중심 설정
> `config/{service}.yml` 파일을 통한 서비스별 정책 관리
> `config/ai4rm.yml`을 통한 전역 설정 통합 관리
> 플랫폼별 기본값 자동 적용

## AI4RM CLI 아키텍처
> **ai4rm-cli.py** 단일 진입점을 통한 모든 서비스 관리
> 서비스별 모듈화된 관리자 (postgres, vault, elk, bitwarden, ldap)
> 통합된 백업/복원, 보안 정책, 모니터링 시스템
> Python Typer 기반 직관적 명령어 인터페이스

## 보안 및 감사 체계
> **src/common/logger.py** 기반 표준화된 로깅 프레임워크
> 개인정보보호법 제28조 준수를 위한 감사 로그 자동 생성
> 권한 분리 원칙에 따른 역할 기반 접근 제어 (RBAC)
> 인증서 자동 생성 및 갱신 시스템

## 서비스 독립성 및 확장성
> 각 컨테이너의 개별/전체 설치 및 구동 지원
> 서비스 간 의존성 자동 관리
> 무중단 업그레이드 및 롤백 지원
> 플러그인 방식의 새로운 서비스 추가 구조



# 구성예시

## AI4RM CLI 통합 명령어 체계

### 서비스 설치 및 관리
```bash
# 개별 서비스 설치 (플랫폼 자동 감지)
ai4rm-cli install postgres --config=/opt/ai4rm/postgres/
ai4rm-cli install vault --with-certs --backup-existing

# 전체 서비스 설치
ai4rm-cli install all --platform=auto

# 서비스 제어
ai4rm-cli start postgres
ai4rm-cli stop all
ai4rm-cli restart elk
ai4rm-cli status
```

### 설정 및 템플릿 관리
```bash
# 설정 동기화 (플랫폼별 조건부 적용)
ai4rm-cli config sync postgres
ai4rm-cli config validate all
ai4rm-cli config backup --output=/backup/configs/

# 템플릿 관리
ai4rm-cli template sync all
ai4rm-cli template validate postgres
```

### 디렉터리 및 권한 관리
```bash
# 표준 디렉터리 구조 생성
ai4rm-cli directory create postgres --base=/opt/ai4rm/
ai4rm-cli directory create all --force

# 플랫폼별 권한 설정
ai4rm-cli security fix-permissions postgres
ai4rm-cli security setup-certs vault elk
ai4rm-cli security audit-check all
```

### 백업 및 복원
```bash
# 통합 백업 시스템
ai4rm-cli backup all --output=/backup/ai4rm-$(date +%Y%m%d)
ai4rm-cli backup postgres --compress

# 복원
ai4rm-cli restore postgres --from=/backup/postgres-20241002
ai4rm-cli restore all --from=/backup/ai4rm-20241002
```

## 크로스플랫폼 환경 설정

### Linux/WSL2 환경 설정
```bash
# sudoers 설정 (자동화를 위한 패스워드 없는 docker 실행)
sudo visudo /etc/sudoers.d/docker
# 다음 내용 추가: <USERNAME> ALL=(ALL) NOPASSWD: /usr/bin/docker, /usr/bin/docker-compose

# 환경변수 설정
export AI4RM_BASE_PATH="/opt/ai4rm"
export AI4RM_PLATFORM="linux"

# 검증
sudo -n docker ps
ai4rm-cli platform detect
```

### Windows Docker Desktop 환경 설정
```bash
# 환경변수 설정 (PowerShell)
$env:AI4RM_BASE_PATH = "C:\ProgramData\ai4rm"
$env:AI4RM_PLATFORM = "windows"

# Docker Desktop 연동 확인
docker ps
ai4rm-cli platform detect
```

### 플랫폼별 자동 구성
```bash
# 플랫폼 자동 감지 및 최적 설정 적용
ai4rm-cli platform setup --auto
ai4rm-cli config generate --platform-defaults
```

#### Bitwarden server 도커 컨테이너 설치
https://github.com/bitwarden/server#building
- DNS 설정은 패스
- Docker와 Docker Compose가 설치는 이미 되어 있어야 합니다.
- Bitwarden 서버를 설치하기 위해 아래 명령어를 실행합니다.


#### Docker 서비스 컨트롤
```bash
python security-infra-cli.py compose up --service all
python security-infra-cli.py compose down --service vault
python security-infra-cli.py compose restart --service elk
```
- `--service` 옵션으로 특정 서비스 컨트롤 가능# 모든 명령은 sudo docker compose 기반 (sudoers 설정 권장)

#### Vault 초기화 및 unseal 키 안전보관
- 보안을 위해 이 단계는 터미널에서 수동으로 진행됩니다.
```bash
sudo docker exec -it vault vault operator init -key-shares=5 -key-threshold=3
```
Unseal Key 1 ~5 까지를 Bitwarden에 안전하게 보관

## 기술 스택 및 아키텍처

### 핵심 기술 스택
- **컨테이너화**: Docker, Docker Compose
- **오케스트레이션**: AI4RM CLI (Python Typer)
- **설정 관리**: YAML, 환경변수 (.env)
- **로깅**: 구조화된 감사 로그 (src/common/logger.py)
- **보안**: 자체 서명 인증서, RBAC, 암호화

### 모듈 구조
```
ai4rm-cli/
├── core/           # 플랫폼 관리, 설정, 보안
├── services/       # 서비스별 관리자
├── managers/       # 디렉터리, 인증서, 백업, 네트워크
└── utils/          # 공통 유틸리티
```

### 확장 계획
- **모니터링**: Prometheus + Grafana 통합
- **알림 시스템**: 서비스 상태 자동 알림
- **API 서버**: REST API를 통한 원격 관리
- **웹 UI**: 관리자 대시보드

## 컴플라이언스 및 보안

### 개인정보보호법 준수
- **감사 로그**: 모든 관리 작업 자동 기록
- **접근 제어**: 역할 기반 권한 분리
- **데이터 보호**: 암호화된 볼륨, 안전한 키 관리

### 역할 분리 설계

#### 개인정보보호를 위한 역할분담 예시

1. Vault Unseal Key Keeper 역할 분장 설계

| Vault 내 역할명     | 계정ID         | 이메일                                                           | 역할설명                | Unseal Key 보관 | 비고 |
| --------------- | ------------ | ------------------------------------------------------------- | ------------------- | ------------- | -- |
| 볼트 최고관리자        | vault-root   | [vault-root@rpython.stdy](mailto:vault-root@rpython.stdy)     | Vault Root 권한       | 1번            |    |
| 볼트 운영자          | vault-ops    | [vault-ops@rpython.stdy](mailto:vault-ops@rpython.stdy)       | Vault 차기운영/복구 권한    | 2번            |    |
| 가명화정보담당자        | pseudo-info  | [pseudo-info@rpython.stdy](mailto:pseudo-info@rpython.stdy)   | 가명화 정보 총괄           | 3번            |    |
| pseudonymee 책임자 | pseudo-chief | [pseudo-chief@rpython.stdy](mailto:pseudo-chief@rpython.stdy) | pseudonymee 프로젝트 책임 | 4번            |    |
| pseudonymee 운영자 | pseudo-ops   | [pseudo-ops@rpython.stdy](mailto:pseudo-ops@rpython.stdy)     | pseudonymee 운영/일상관리 | 5번            |    |

2. Bitwarden/LDAP/서버 최고관리자 역할 분리 설계

| 시스템구분           | 계정ID        | 이메일                                                         | 역할설명                 | 비고    |
| --------------- | ----------- | ----------------------------------------------------------- | -------------------- | ----- |
| Bitwarden 최고관리자 | bw-admin    | [bw-admin@rpython.stdy](mailto:bw-admin@rpython.stdy)       | Bitwarden Root/Owner | 별도 보관 |
| LDAP 최고관리자      | ldap-admin  | [ldap-admin@rpython.stdy](mailto:ldap-admin@rpython.stdy)   | OpenLDAP 최고권한        | 별도 보관 |
| 서버(공통) 관리자      | infra-admin | [infra-admin@rpython.stdy](mailto:infra-admin@rpython.stdy) | 서버/OS/컨테이너 등 총괄      | 별도 보관 |
