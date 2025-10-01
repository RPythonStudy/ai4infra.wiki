<!-- wiki/R-Logging-Reference.md -->
<!-- AI Agent Reference -->

# 문서목적
개발자가 AI 에이전트에게 R 스크립트 자동생성을 요청할 때, logging framework를 어떻게 자동생성 스크립트에 포함시켜야 하는지에 대한 상세지침입니다.

# 참조모듈
- `src/R/logger.R`를 source하여 사용하세요.
- 아래는 사용자정의함수와 동시에 logger.R을 sourcing하는 예시입니다.
```r
# ./src/R/logger.R 호출
invisible(lapply(
  list.files(here::here("src", "R"), pattern = "\\.R$", full.names = TRUE),
  source,
  encoding = "UTF-8"
))
```
# 로거에 필요한 환경변수
- .env.example을 복사하여 .env를 생성하고 아래의 변수들을 설정하여 참조하도록 구현되어 있습니다.
```env
# .env.example - .env 복사용

# 프로젝트 이름
PROJECT_NAME=rpy-quarto-template

# 로그 레벨 (DEBUG, INFO, WARNING, ERROR, CRITICAL)
LOG_LEVEL=DEBUG

# 로그 경로 (운영체제별 예시)
# Linux(WSL2)
SERVICE_LOG_PATH=/home/ben/projects/rpy-quarto-template/logs/service.log
AUDIT_LOG_PATH=/home/ben/projects/rpy-quarto-template/logs/audit.log

# macOS
# SERVICE_LOG_PATH=$HOME/Template/logs/service.log
# AUDIT_LOG_PATH=$HOME/Template/logs/audit.log

# Windows
# SERVICE_LOG_PATH=%USERPROFILE%/Template/logs/service.log
# AUDIT_LOG_PATH=%USERPROFILE%/Template/logs/audit.log

```
- .env 환경변수의 로딩은 logger.R 내부적으로 dotenv를 호출하여 구현되어 있습니다.

# 사용가능한 로거함수
- 함수: log_debug, log_info, log_warn, log_error
- log_fatal은 파이썬과 함수명을 통일하기 위해 log_critical로 래핑

# 로그 디렉토리 정책
- 이 템플릿에 사용된 R logging framework는 개인정보보호와 관련된 프로젝트에서 차용해 왔습니다. 그래서 로그가 기록되는 디렉토리를 자동생성하지 않습니다.
- 내부적으로는 로그가 기록되지는 디렉토리가 없으면 오류를 출력하도록 되어 있습니다.
- 따라서 사용자가 직접 로그 디렉토리를 생성해야 합니다.

# 로그 포맷
- logger 패키지 개발자의 안내를 참고하길 바랍니다.
https://cran.r-project.org/web/packages/logger/vignettes/customize_logger.html


# 주의사항
- 로그 경로(`logs/`)는 직접 생성해야 하며, 자동 생성되지 않습니다. 권한 오류 발생 시 예외 처리 필요
- 환경변수 미설정 시 Quarto 렌더링 등에서 오류 발생 가능
- R의 경우 파이썬과 달리 로그 포맷, 핸들러 등은 `config/logging.yml`에서 관리하지 않습니다.
