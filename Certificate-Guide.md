> AI4INFRA 인증서 가이드: 2025-10-08

# 개요
AI4INFRA에서 Vault 프로덕션 모드 운영을 위한 SSL/TLS 인증서 관리 가이드입니다.

# 자체서명 인증서 생성
가장 초보적인 단계로 WSL2 시스템에 설치된 openSSL을 사용하도록 아래와 같이 설정했습니다.
```
    cmd = [
        'sudo', 'openssl', 'req', '-x509', '-nodes',
        '-newkey', 'rsa:2048',
        '-keyout', str(key_file),
        '-out', str(cert_file),
        '-days', str(days),
        '-subj', f'/CN={service}',
        '-addext', f'subjectAltName = {san}'
    ]
```
이렇게 만들어진 키로도 vault production mode가 오류 없이 진행됩니다.


