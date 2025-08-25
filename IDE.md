# Cross-Platform 개발전략
> 연구회 내에서 각 회원들의 개발환경이 Windows, WSL2, macOS로 다양하다.   
> 따라서 연구회에서 예시로 개발하는 프로젝트 들이 운영체제 독립적이어야 한다.   
> 이를 구현하기 위해서 아래의 사항들을 고려해야 한다.   

## Base_DIR의 사용
## 경로 설정 방법
## 특정 운영체제에서만 통하는 패키지의 경우의 전략



그리고 프로젝트 개발 시의 R 및 Python Scripts 언어 및 사용되는 인프라성 오픈소소의 버전 (예시 PostgreSQL데이터베이스)을 일치 시키는 것이 바람직하다.
그래서 이 문서에서는 연구회에서 운영체제 독립적인 개발환경을 구축하기 위한 전략과 방법론을 제시한다.

# 프로젝트별 스크립트 언어 버전매칭 전략
- 저자도 처음에는 R과 Python 새로운 버전들이 나올 때마다 누적으로 시스템에 설치하고 최신 버전으로 경로를 설정하여 사용하였다. 그런데 특정 프로젝트에서 특정버전의 R/Python이 필요하다면 상당히 번거로움이 발생하게 되었다. 프로젝트를 변경할 때마다 경로 설정을 변경해야 했다. (Window RStudio에서는 옵션으로 비교적 편하게 변경할 수도 있다).

## R 프로젝트
- 기본적인 방법으로 RStudio에서 R 프로젝트를 관리한다면 RStudio에 설정된 R버전이 사용된다. (물론 RStudio 조차 사용하지 않는다면 )
rig는 Rstduo
# 프로젝트별 스크립트 언어 버전 관리
- 
선택할 수 있지만, 프로젝트마다 다르다면 
) 스크립트를 필요했었다. 그리고 특정 프로젝트에 특정 버전의 스크립트 언어를 사용해야 할 때 시스템의 경로를 변경하여 사용ㅇ하하는 경향이 있다.
- 고수가 되기 위해서는 원하는 프로젝트마나 원하는 버전의 스크립트 언어를 설치하고, 해당 버전으로 경로를 설정하는 것이 중요하다.
- 
의 과 운영체제 및 데이터베이스와 같은 오픈소스의 버전를  이를 반영하여 연구회 내에서 개발하는 프로젝트를 운영체제 독립적으로 구현하지만, 한가지 추가적을 사항 중에 하나가 개발환경 조차도 재현
개발가 들은 운영체제 독립적 프로젝트의 개발은 크게 두가지가 중요하다. R과 Python과 같은 스트립트 언어의 버전을 고정하는 것이다. 초보자들은 R과 Python을 설치할 때, 각 언어의 최신 버전을 설치하는 경향이 있다. 그러나 최신 버전은 종종 이전 버전과 호환되지 않는 변경 사항을 포함하고 있기 때문에, 특정 프로젝트에 필요한 버전을 명시적으로 지정하는 것이 중요하다. 이를 통해 개발자는 코드의 일관성을 유지하고, 예기치 않은 오류를 방지할 수 있다.

# Windows Scoop 설치
```powershell
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/ScoopInstaller/Install/master/install.ps1" -OutFile "$env:TEMP\install.ps1"
```
```powershell
 & "$env:TEMP\install.ps1" -RunAsAdmin
```
```powershell
scoop bucket add extras
```


- Scoop 설치 스크립트는 PowerShell 용인데, PowerShell에서는 드물게 설치 스크립트 실행이 허용되지 않는 경우가 있으므로 아래의 명령으로 인터넷으로 다운로드 한 설치 스크립트가 해당 사용자에서 실행이 가능하도록 설정 변경을 합니다.
```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```
- 위 명령이 잘 실행되었다면, 아래와 같이 기본값이 그대로 있었다면 실행되지 않으므로 
```powershell
Get-ExecutionPolicy -List
```
```powershell
CurrentUser RemoteSigned
```
- Window 운영체제에서 개발에 필요한 프로그램들은 보안 때문에 전역설치가 아니라 사용자별 설치를 권장합니다.
- 따라서 아래의 명령은 관리자권한이 아니어야 합니다.
- 실제 scoop 설치 명령은 아래과 같습니다.
```powershell
iwr get.scoop.sh | sh
```
