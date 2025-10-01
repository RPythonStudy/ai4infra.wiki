
# Logging Reference

이 문서는 R과 Python 프로젝트에서 일관된 로깅을 구현하기 위한 실무 가이드입니다.
스크립트 작성 시 아래 내용을 참고하여 로깅 코드를 제안하세요.

---

## 1. 로깅 아키텍처

- Python: `src/common/logger.py`
- 모든 로그는 콘솔(`stdout`)과 파일(`logs/dev.log`)에 출력
- 콘솔: `[timestamp] [level] [logger name] message`
- 파일: JSON 형식 로그 (ELK Stack 등 연동 가능)

---

## 2. 로그 레벨

| Level      | 설명                       | 예시                      |
|------------|----------------------------|---------------------------|
| CRITICAL   | 시스템 중단, 치명적 오류    | DB 연결 실패              |
| ERROR      | 오류 발생, 시스템 계속 동작 | 파일 처리 실패            |
| WARNING    | 주의 필요                  | 권한 부족, 설정 누락      |
| INFO       | 일반 정보                  | 작업 시작/완료            |
| DEBUG      | 상세 정보, 디버깅          | 변수 값, 함수 호출 흐름   |

---

## 3. Python 로깅 사용법


### 래퍼 함수 (권장)
```python
from common.logger import log_debug, log_info, log_warn, log_error, log_critical

log_debug("디버그 메시지")
log_info("정보 메시지")
log_warn("경고 메시지")
log_error("에러 메시지")
log_critical("심각한 오류")
```

### 감사 로그
```python
from common.logger import audit_log

audit_log(
    action="파일_처리_완료",
    detail={"파일명": "data.csv", "처리건수": 1000},
    compliance="개인정보보호법 제28조"
)
```
