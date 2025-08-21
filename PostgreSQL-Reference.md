# ai4infra와 applicaton app의 기능 구분
- ai4infra는 databasea설치와 백업등 공통 기능을 구현   
- database 설치 등은 각 app에서 담당

# 기본설정
## superuser and superpassword
- .env에 설정하도록 구현   
- 환경변수로 구현하였고 config/postgres.yml에서 치환되도록 구현

# 기타 설정에 필요한 정보
- config/postgres.yml에 설정
- 설치폴더, 데이터폴더, 백업폴더를 사용자가 지정하도록 구현
- 포트도 여기서 설정
- 사용자가 직접 지정하도록 하여 운영체제에 따른 차이를 극복





