<!-- wiki/Bootstrapping-Guide.md -->
<!-- USER-GUIDE: 이 문서는 사용자 전용 Guide입니다. -->

> 이 문서는 github remote repository로부터 특정 프로젝트를 로컬로 clone하고, 프로젝트를 준비하는 과정을 안내합니다.

# Prerequisites (전제조건)
## 필수 전제조건
- Git   
  프로젝트를 다운로드(=clone)하는 명령을 위해 필요합니니다.   
- R/Python   
  프로젝트에 따라 둘 중 하나가 필요합니다.
설치는 개발환경구축 가이드를 참고하시길 바랍니다.

## 권장 전제조건
- pyenv   
  파이썬 설치 시 버전별로 관리해주고 프로젝트별로 지정된 버전을 연결해 줍니다.
- Python 3.12.10   
  stalbe version이라 선택하였습니다.
- VS Code (with Python Extension)   
  RStudio로도 가능하기도 하지만 파이썬 프로젝트에서는 권장됩니다.
- make   
  일종의 자동화도구입니다. 연구회 프로젝트를 clone 한 후에 자동화 스크립트가 만들어져 있는 경우에는 유용합니다.
- rig   
  R 설치 시 버전별로 관리해줍니다. 아직은 프로젝트별로 지정된 버전을 연결하는 기능은 구현되지 않았으며 Windows에는 제한점이 많아 비추천입니다.
- R 4.4.3   
  stalbe version이라 선택하였습니다.      
- RStudio(or RStudio Server)   
  R로 구현된 프로젝트에는 강추입니다.
- Quarto
  연구회에서는 Quarto 문서작성으로 의학논문작성 예시가 때때로 포함되어 추천됩니다.

# Repository Cloning
- RStudio/RStudio-server/VS code 등의 IDE에서 git을 사용하여 프로젝트를 클론할 수 있습니다.
- 클론으로 생성하고자 하는 폴더 위에 빈 프로젝트 상태에서 터미널에서 시작합니다.
## Cloning with Wiki
- Clone 대상 프로젝트가 submodule로 Wiki 문서를 포함하고 있고,
- 사용자가 Wiki 문서까지 한번에 clone하기를 원한다면,
- 아래의 clone 명령으로 한번에 clone 할 수 있습니다.
- git clone --recurse-submodules <repository-url> <project-folder>
```
git clone --recurse-submodules https://github.com/RPythonStudy/rpy-quarto-template.git rpy-quarto-template
```
- 이후의 준비과정에서 <project-folder>는 PROJECT_NAME 등으로 사용되므로 신중하게 결정하시길 바랍니다.
- wiki 문서를 수정하지 않는다면 추가 작업은 필요 없습니다. 하지만 추가작업을 원한다면, submodule의 경우 clone 된 후 head가 detach 상태이므로 수정 작업을 하기전에 반드시 wiki 폴더로 이동하여 master branch로 checkout해야 합니다.
```bash
cd wiki
git checkout master
```

## Cloning without Wiki
- Wiki 문서 없이 clone 대상 프로젝트만만 clone하려면 아래의 clone 명령을 이용할 수 있습니다.
```
git clone https://github.com/RPythonStudy/rpy-quarto-template.git rpy-quarto-template
```

## Cloning 검증
- 원하는 <project-folder>가 생성됨을 IDE로 확인하시면 됩니다.

## 프로젝트 진입하기
- Clone된 프로젝트는 IDE 입장에서는 아직 프로젝트로 진입한 것이 아닙니다. 따라서 RStudio에서는 *.Rproj를 더블클릭하는 등의 방법으로 클론한 프로젝트에 진입해서 다음 단계를 진행합니다.
- VS code에서는 clone 된 프로젝트를 폴더열기로 진입하시면 됩니다. (이왕이면 `작업영역을 다른 이름으로 저장하기`까지를 완료해두면 좋습니다.)

# 프로젝트 준비

## Python 프로젝트 준비
- VS code에서 프로젝트에 진입했다면, Python Extension이 설치되어 있는지 확인합니다. 설치되어 있지 않다면 설치합니다.

### Python 버전 일치시키기
- .python-version 파일에 개발에 사용된 Python 버전이 기록되어 있습니다. Clone된 프로젝트를 사용하기 위해서 Python 가상환경을 사용하게 되는데 이때 시스템에 해당버전이 설치되어 있어야 합니다.
- pyenv는 여러버전의 Python을 사용할 때 편리한 버전관리 툴입니다. 이를 통해서 Python을 설치해 두었다면 clone된 프로젝트에 원하는 버전을 적용시키는 것이 매우 쉽게 됩니다. 
- 수작업으로 터미널에서 아래의 명령 실행으로 설정토록 합니다.
```bash
pyenv local 3.12.10
```
- 검증은 터미널에서 Python의 버전을 확인하면 됩니다.
```bash
python --version
```

### Python 가상환경 설정
- R에서 renv로 패키지를 독립적으로 관리했듯이 Python에서도 가상환경을 만드는 패키지 venv를 통해 패키지를 독립적으로 관리합니다. Python에서는 가상환경이 Python 버전까지도 고정되는 장점이 있습니다.
- 파이썬의 일반적인 가상화는 `venv 패키지 사용` + `pip upgrade` + `requirements 적용` 등으로 구성되며, 링크를 이용하여 사용자가 직접 단계별로 진행하거나,
- 이 프로젝트에서는 위 3단계를 scripts/setup/setup_venv.py로 구현하여 제공하고 있으니, 이를 실행시키셔도 됩니다.
- 또한 위 과정을 Makefile에 아래의 자동화명령으로 등록해 두었으니 사용자의 시스템이 make가 가용하다면, 간편하게 아래의 자동화 명령을 사용하셔도 됩니다.
```bash
make venv
```
### 가상환경활성화
- 운영체제별로 가상환경활성화 명령이 달라 주의를 요합니다. 다음 단계 진행을 위해서 아래의 명령으로 가상환경을 활성화합니다. 이 단계는 자동화가 되어 있지 않으므로 수동으로 진행하셔야 합니다.
```bash
# Linux / macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate
```

### Module import path 지정
- R에서는 사용자정의함수들을 모아 둔 *.R파일을 source(=메모리에 로딩)하여 사용자정의함수를 사용합니다.
- 파이썬에서는 사용자정의함수들을 모아둔 파일을 module이라 부르고 source 대신에 import라는고 부릅니다.
- Module을 import할 때, 모든 module이 존재하는 상위폴더를 지정하는 개념을 파이썬은 사용하고 있습니다. 이 프로젝트에서는 해당하는 상위폴더가 {PROJECT_ROOT}/src 입니다.
- 파이썬에서 module의 import 경로를 지정하는 방법이 여러가지 이지만 이 프로젝트에서는 가상환경안의 site-package에 project_paths.pth 파일을 생성하여 src 폴더의 절대경로를 추가하는 방식을 사용하였습니다. 이는 운영체제와 무관하고 IDE에 독립적인 방법이기 때문입니다.
- 이 프로젝트에서는 위 단계를 scripts/setup/setup_syspath.py로 구현하여 제공하고 있으니, 이를 실행시키셔도 됩니다.
- 또한 위 과정을 Makefile에 아래의 자동화명령으로 등록해 두었으니 간편하게 아래의 자동화 명령을 사용하셔도 됩니다.
```bash
make syspath
```
- syspath가 잘 적용되었는지 검증은 `scripts/setup/check_syspath.py`를 실행하여 확인할 수 있으며 아래의 make 자동화 명령을 사용하셔도 됩니다.
```bash
make check
```

## .env 생성
- .env는 프로젝트 구동에 필요한 환경변수들이 정의되어 있는 파일입니다. Clone된 상태에서는 .env 파일은 없고 대신 .env.example 파일이 있습니다.
- Linux/WSL2는 그대로 복사해서 .env를 만들어 사용하셔도 됩니다.
- 그러나 다른 운영체제는 환경에 맞추어 수정하시길 바랍니다.
- 이 프로젝트에서는 운영체제를 인식하여 자동으로 환경변수를 설정해서 .env를 생성해주는 scripts/setup/setup_env.py로 구현하여 제공하고 있으니, 이를 실행시키셔도 됩니다. 
- 또한 위 과정을 Makefile에 아래의 자동화명령으로 등록해 두었으니 간편하게 아래의 자동화 명령을 사용하셔도 됩니다.
```bash
make env
```
- 편의를 위해서 .env가 생성된 후에는 .env.example도 다시 복사해서 생성토록 구현되어 있습니다.
- 아래는 .env의 내용입니다.
```bash
# .env & .env.example

PROJECT_NAME=rpy-quarto-template

PROJECT_ROOT=/home/ben/projects/rpy-quarto-template
# PROJECT_ROOT=/home/ben/projects/rpy-quarto-template    # Linux
# PROJECT_ROOT=$HOME/projects/rpy-quarto-template        # macOS
# PROJECT_ROOT=$USERPROFILE/projects/rpy-quarto-template # Windows

LOG_PATH=/var/log/{PROJECT_NAME}
# LOG_PATH=/var/log/{PROJECT_NAME}    # Linux
# LOG_PATH=$HOME/Library/Logs/{PROJECT_NAME} # macOS
# LOG_PATH=%USERPROFILE%\AppData\Local\{PROJECT_NAME}\logs # Windows

LOG_LEVEL=DEBUG   # (DEBUG, INFO, WARNING, ERROR, CRITICAL)

```
- 자동화과정에서는
 <project-folder>를 읽어서 PROJECT_NAME이 되도록 설정하였습니다.

- 자동화과정에서는
	- <project-folder>를 읽어서 PROJECT_NAME을 대체하도록 
	- <project-foler>의 절대경로른 PROJECT_ROOT에 대체하도록
	- LOG_PATH는 자동설정 되도록 하였습니다.
- LOG_PATH 설정은 개인정보보호에서 요구되는 것을 차용했습니다.
- 일반 사용자는 LOG_LEVEL=INFO로 설정 변경하시는 것을 추천합니다.

### LOG_PATH 생성
- .env에 설정된 LOG_PATH를 생성하는 단계입니다.
- 이 단계를 scripts/setup/create_logs.py로 구현하였으니, 이를 실행시키셔도 됩니다.  단 LOG_PATH는 생성위치에 따라 sudo 권한이 필요하므로 아래의 명령이 필요합니다.
```bash
sudo python scripts/setup/create_logs.py
```
- 또한 위 과정을 Makefile에 아래의 자동화명령으로 등록해 두었으니 간편하게 아래의 자동화 명령을 사용하셔도 됩니다.
```bash
make logs
```



## R 프로젝트 준비

### R 버전선택
- 이 프로젝트 개발에 사용된 R 버전은 프로젝트폴더 .R-version 파일에 기록되어 있으며, 가급적 같은 버전을 사용하시기 바랍니다.
- Windows RStudio에서는 Global option에서 system에서 설치된 R 버전들 주에서 선택할 수 있으므로 이를 이용하시면 됩니다.
- RStudio server에서는 R 버전관리툴 rig를 사용하실 수 있습니다.

### renv 패키지 관리
- R 프로젝트에서는 `renv` 패키지를 사용하여 패키지 의존성을 관리합니다.
- Clone된 프로젝트에 진입한 상태에서 R console에서 아래의 명령으로 `renv`를 초기화하고 필요한 패키지를 설치할 수 있습니다.
```R
renv::restore()
```
- 최초의 renv::restore()는 1.2.3 옵션이 있으며 1번을 선택하시면 됩니다.
- 그리고 1번에 의한 실행 후에는 renv::restore()를 다시 한번 실행해주시면 됩니다.

### .env 생성
- 파이썬과 완전히 같습니다.
- 만약 파이썬 단계를 이미 진행했다면, 이 단계는 건너뛰셔도 됩니다.

### LOG_PATH 생성
- 파이썬과 완전히 같습니다.
- 만약 파이썬 단계를 이미 진행했다면, 이 단계는 건너뛰셔도 됩니다.

### R 프로젝트 준비 완료 검증
- posts/about.qmd 파일을 열어서 setup 청크를 실행하여 로그가 잘 출력되는지 확인합니다.



## Quarto 프로젝트 준비
- R 프로젝트 진행과 완전히 같습니다.
- 만약 R 프로젝트 단계를 이미 진행했다면, 다음의 검증 단계만 진행하시면 됩니다.

### Quarto 프로젝트 준비 완료 검증
- 다음 단계의 preview에 앞서 posts/about.qmd 파일을 열어서 setup 청크를 실행하여 로그가 잘 출력되는지 확인을 해서 메모리에 환경변수가 올라가 있도록 합니다.
- 그 상태에서 posts/about.qmd 파일을 열어서 Preview를 실행하고 터미널에서 quarto render가 오류없이 실행되면 준비가 완료된 것입니다.

