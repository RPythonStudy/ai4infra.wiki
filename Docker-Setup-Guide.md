> Windows 10 WSL2에서는 systemd가 지원되지 않습니다.   
> 이는 부팅시마다 docker를 구동시켜야 하는 불편함이 있습니다.   
> Windows에 Docker Desktop을 관리자계정으로 설치하면 윈도우서비스로 등록할 수 있으며 부팅 시 구동되도록 할 수 있습니다.   
> 저자는 개발환경을 표준사용자계정에서 활성화한 WSL2에 구축하였으므로 이 환경에서 Windows 관리자계정에서 설치된 Docker Desktop이 사용 가능하도록 해야 했습니다.   
> 이 문서는 이 설치과정을 정리한 것입니다.   

# Windows 관리자계정에서 Docker Desktop 시스템으로 설치

# 
> 윈도우의 서비스로 Docker Desktop이 구동되어야 하기 때문에 관리자계정에 설치되어야만 합니다.   

### 1. Docker Desktop 다운로드 및 설치
1. [Docker Desktop for Windows](https://docs.docker.com/desktop/windows/install/) 공식 페이지에서 설치 파일 다운로드
2. **관리자 계정으로** Docker Desktop 설치 실행
3. 설치 중 다음 옵션 확인:
   - ✅ "Use WSL 2 instead of Hyper-V" 체크
   - ✅ "Add shortcut to desktop" 체크 (선택사항)

### 2. Docker Desktop 초기 설정
설치 완료 후 Docker Desktop 실행하여 다음 설정:
1. **Settings** → **General**
   - ✅ "Use the WSL 2 based engine" 체크
   - ✅ "Start Docker Desktop when you log in" 체크 (선택사항)

2. **Settings** → **Resources** → **WSL Integration**
   - ✅ "Enable integration with my default WSL distro" 체크
   - 사용하려는 WSL 배포판(예: Ubuntu) 활성화

## WSL2 설정

### Ubuntu 배포판 설치 (예시)
```bash
# Microsoft Store에서 Ubuntu 설치 또는 다음 명령 사용
wsl --install -d Ubuntu
```

### WSL에서 Docker 클라이언트 확인
WSL 터미널에서 다음 명령으로 Docker가 정상 작동하는지 확인:
```bash
# Docker 버전 확인
docker --version

# Docker 데몬 상태 확인
docker info

# 간단한 테스트 실행
docker run hello-world
```

## 사용자 권한 설정

### 표준 사용자 계정에서 Docker 접근 허용

#### 방법 1: Docker 그룹 추가 (권장)
1. **관리자 권한**으로 Computer Management 실행
2. **Local Users and Groups** → **Groups** → **docker-users**
3. 표준 사용자 계정을 `docker-users` 그룹에 추가
4. 로그아웃 후 다시 로그인

#### 방법 2: WSL에서 사용자 권한 설정
WSL 터미널에서 현재 사용자를 docker 그룹에 추가:
```bash
# 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER

# 그룹 변경사항 적용을 위해 새 세션 시작
newgrp docker

# 권한 확인
groups $USER
```

### 파일 권한 설정
프로젝트 디렉토리에서 Docker 관련 파일 권한 설정:
```bash
# Docker Compose 파일 실행 권한 부여
chmod +x docker-compose.yml

# 스크립트 파일들 권한 설정
find ./scripts -name "*.sh" -exec chmod +x {} \;
find ./make -name "*.sh" -exec chmod +x {} \;
```

## Docker 연결 확인

### 기본 연결 테스트
```bash
# Docker 데몬 연결 확인
docker version

# 이미지 목록 확인
docker images

# 컨테이너 목록 확인
docker ps -a
```

### Docker Compose 테스트
프로젝트에서 Docker Compose 작동 확인:
```bash
# 프로젝트 루트 디렉토리로 이동
cd /home/ben/projects/ai4infra

# Docker Compose 파일 검증
docker-compose config

# 서비스 상태 확인 (실행 중인 경우)
docker-compose ps
```

## 문제해결

### 일반적인 문제와 해결방법

#### 1. "docker: command not found" 오류
```bash
# Docker Desktop이 실행 중인지 확인
# Windows에서 Docker Desktop 애플리케이션 시작

# WSL에서 PATH 확인
echo $PATH | grep docker

# 필요시 WSL 재시작
wsl --shutdown
# Windows에서 WSL 재시작
```

#### 2. "permission denied" 오류
```bash
# docker 그룹 멤버십 확인
groups $USER

# docker.sock 권한 확인
ls -la /var/run/docker.sock

# 필요시 권한 수정
sudo chmod 666 /var/run/docker.sock
```

#### 3. WSL2 통합 문제
1. Docker Desktop 설정에서 WSL Integration 다시 활성화
2. WSL 배포판 재시작: `wsl --terminate Ubuntu`
3. Docker Desktop 재시작

#### 4. 네트워크 연결 문제
```bash
# Docker 네트워크 상태 확인
docker network ls

# 기본 네트워크 재생성 (필요시)
docker network prune
```

### 로그 확인 방법
```bash
# Docker 로그 확인
journalctl -u docker.service

# WSL에서 Docker Desktop 로그 확인 (Windows 경로)
# C:\Users\{USERNAME}\AppData\Local\Docker\log.txt
```

## 보안 고려사항

### 최소 권한 원칙
- 표준 사용자 계정에만 필요한 최소한의 Docker 권한 부여
- 민감한 데이터가 포함된 컨테이너는 별도 격리 환경에서 실행

### 네트워크 보안
- Docker 컨테이너 포트 노출 최소화
- 필요시 방화벽 규칙 적용

```bash
# 현재 열린 포트 확인
netstat -tuln | grep LISTEN

# Docker 컨테이너 포트 매핑 확인
docker port {container_name}
```

## 참고 자료
- [Docker Desktop for Windows 공식 문서](https://docs.docker.com/desktop/windows/)
- [WSL2에서 Docker 사용하기](https://docs.docker.com/desktop/windows/wsl/)
- [Windows Docker 문제해결 가이드](https://docs.docker.com/desktop/windows/troubleshoot/)