> Windows 10 WSL2에서는 systemd가 지원되지 않습니다.   
> 이는 부팅시마다 docker를 구동시켜야 하는 불편함이 있습니다.   
> Windows에 Docker Desktop을 관리자계정으로 설치하면 윈도우서비스로 등록할 수 있으며 부팅 시 구동되도록 할 수 있습니다.   
> 저자는 개발환경을 표준사용자계정에서 활성화한 WSL2에 구축하였으므로 이 환경에서 Windows 관리자계정에서 설치된 Docker Desktop이 사용 가능하도록 해야 했습니다.   
> 이 문서는 이 설치과정을 정리한 것입니다.   

# Windows 관리자계정에서 Docker Desktop 시스템으로 설치
> 윈도우용 설치파일을 다운로드
https://www.docker.com/products/docker-desktop/
> 자동으로 구동되도록 설정에서 로그인하면 시작되도록 설정   
> `com.docker.service`가 등록되어야 자동구동되므로 아래의 명령으로 자동시작으로 되었는지 확인할 수 있습니다.
```powershell
Get-Service com.docker.service | Select-Object StartType
```
> 만약에 Manual로 나온다면 아래의 명령으로 자동으로 변경합니다.
```powershell
Set-Service com.docker.service -StartupType Automatic
```
> 시스템에 설치하여도 관리자계정만 사용가능한 상태이므로 표준사용자계정을 docker-users 그룹에 추가해야 합니다.
```powershell
net localgroup docker-users Ben /add
```
> 등록이 잘 되었는지 확인은 아래의 명령으로 합니다.
```powershell
net localgroup docker-users
```
> Docker Desktop의 설정에서 Use the WSL 2 based engine을 사용하도록 되었으며   
> Resources에서는 WSL integration에 WSL2 dostros installed가 없다고 나오더라도 이는 표준사용자계정의 WSL2만 활성화하는 경우 정상소견이므로 그대로 진행하시면 됩니다.


# Windows 11에서 WSL2에 도커 설치하기
> 링크를 참고하시면 됩니다.   
https://benkorea.github.io/NMIQ/posts/tools/docker.html