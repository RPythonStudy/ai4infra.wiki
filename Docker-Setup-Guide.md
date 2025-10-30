> Windows 10 WSL2에서는 systemd가 지원되지 않습니다.   
> 이는 부팅시마다 docker를 구동시켜야 하는 불편함이 있습니다.   
> Windows에 Docker Desktop을 관리자계정으로 설치하면 윈도우서비스로 등록할 수 있으며 부팅 시 구동되도록 할 수 있습니다.   
> 저자는 개발환경을 표준사용자계정에서 활성화한 WSL2에 구축하였으므로 이 환경에서 Windows 관리자계정에서 설치된 Docker Desktop이 사용 가능하도록 해야 했습니다.   
> 이 문서는 이 설치과정을 정리한 것입니다.

# 1. Windows 관리자계정에서 Docker Desktop 설치

## 1.1 Docker Desktop 다운로드 및 설치
- 윈도우용 설치파일을 다운로드: https://www.docker.com/products/docker-desktop/
- **관리자 권한으로** Docker Desktop 설치 실행
- 설치 시 "Use WSL 2 instead of Hyper-V" 옵션 선택

## 1.2 자동 시작 설정
Docker Desktop 설정에서 "Start Docker Desktop when you log in" 활성화

## 1.3 Windows 서비스 자동 시작 확인
`com.docker.service`가 등록되어야 자동구동되므로 아래의 명령으로 자동시작으로 되었는지 확인:

```powershell
Get-Service com.docker.service | Select-Object StartType
```

만약에 "Manual"로 나온다면 아래의 명령으로 자동으로 변경:
```powershell
Set-Service com.docker.service -StartupType Automatic
```

# 2. 표준사용자계정 권한 설정

## 2.1 docker-users 그룹에 사용자 추가
시스템에 설치하여도 관리자계정만 사용가능한 상태이므로 표준사용자계정을 docker-users 그룹에 추가:

```powershell
# {USERNAME}을 실제 사용자명으로 변경
net localgroup docker-users {USERNAME} /add
```

## 2.2 그룹 등록 확인
등록이 잘 되었는지 확인:
```powershell
net localgroup docker-users
```

# 3. Docker Desktop WSL2 통합 설정

## 3.1 WSL 2 엔진 활성화
Docker Desktop의 설정에서 "Use the WSL 2 based engine" 활성화

## 3.2 WSL Integration 설정 확인
**주의사항**: Resources → WSL integration에서 "WSL2 distros installed"가 없다고 나오더라도, 이는 표준사용자계정의 WSL2만 활성화하는 경우 정상적인 현상이므로 그대로 진행

# 4. 설치 검증

## 4.1 기본 연결 테스트
표준사용자계정 WSL2 bash terminal에서 다음 명령 실행:

```bash
# Docker 버전 확인 (모든 과정이 성공했다면 정상적으로 출력됨)
docker version

# Docker 정보 확인
sudo docker info

# 간단한 테스트 실행
sudo docker run hello-world
```
