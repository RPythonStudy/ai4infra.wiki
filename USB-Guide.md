> USB 디바이스 연결 지원은 WSL에서 기본적으로 사용할 수 없으므로 오픈 소스 usbipd-win 프로젝트를 설치해야 합니다.
> [[usbipd-win 프로젝트의 최신 릴리스 페이지로](https://github.com/dorssel/usbipd-win/releases) 이동합니다.](https://learn.microsoft.com/ko-kr/windows/wsl/connect-usb)
> winget이 설치되어 있다면 아래의 명령으로 설치합니다.

```bash
winget install --interactive --exact dorssel.usbipd-win
```
- 새로운 PowerShell

USB 디바이스 나열
```bash
usbipd list
```
디바이스 공유
```bash
usbipd bind --busid 1-11
```
디바이스 연결
```bash
usbipd attach --wsl --busid 1-11
```
이제는 Ubuntu에서 디바이스 나열
```bash
lsusb
```
사용완료 후에는 detach @ PowerShell
```bash
usbipd detach --busid 1-11
```
블록디바이스의 목록을 조호하여 디바이스 파일이름을 확인하기
```bash
lsblk
```
마운트하기
```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdf1 /mnt/usb
```
검증
```bash
ls /mnt/usb
```
