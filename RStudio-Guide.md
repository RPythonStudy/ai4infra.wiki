# RSudio R 버전 관리

> R 프로젝트 별로 R 버전을 관리하는 방법입니다.

## macOS RStudio Desktop

> rig를 설치하고 `.R-version` 파일을 사용하면 자동으로 인식됩니다.

## Windows RStduio Desktop

> Windows 운영체제에서는 R 버전 관리가 자동으로 되지 않습니다. 저자도 아직 적절한 방법을 찾지 못해서, 수동으로 하고 있습니다.

## WSL2 RStudio Server

### rig에서 R 버전관리 방식

-   아래와 같이 current 폴더에 심볼릭 링크를 생성하여 current version을 지정하는 방식입니다.

```         
/opt/R/
├── 4.4.2
├── 4.4.3
├── 4.5.0
├── 4.5.1
└── current -> /opt/R/4.5.1
```

-   그리고 원래의 경로에 /usr/local/bin/ `R -> /opt/R/current/bin/R`로 심볼릭 링크를 설정하여 사용합니다.
-   원래의 rstudio server는 이 경로를 인식하여 rig에서 current로 설정된 버전을 사용하는 구조입니다.

### rserver.conf 설정

-   rstudio server 전용 파일이라 desktop에서는 인식되지 않습니다.

-   `rsession-which-r=/usr/local/bin/R` 옵션 설정으로 통해 특정 버전의 R을 지정하는 기능이 있습니다.

### rig의 shim 실행파일을 rsession-which-r에 지정

-   그리고 이를 자동화하는 파일까지 작성하는 가능
