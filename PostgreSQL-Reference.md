> AI4INFRA 프로젝트에서는 데이터베이스 서비스를 제공하기 위해 PostgreSQL 도커를 사용하고 있습니다.   

# 매뉴얼 링크
> 컨테이너 설정은 아래의 공식 매뉴얼을 참고했습니다.   
> https://hub.docker.com/_/postgres?utm_source=chatgpt.com

# 컨테이너 설정 전략
> 민감정보는 .env에 설정하고 컴포즈폴더에 .env에 설정이 복사되도록 하였습니다. 사용되는 변수명은 공식적인 환경변수명이 있으면 그대로 사용하여 매뉴얼로 구동 시 실행변수의 인자로 전달될 수 있도록 하였습니다. 
> 민감하지 않은 정보는 config/posgres.yml에 설정하고 컴포즈폴더에 .env에 설정이 복사되도록 하였습니다. 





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





