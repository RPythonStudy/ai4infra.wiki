> AI4INFRA 인증서 가이드: 2025-10-08

> 서버 클라이언트 인증시스템의 구축은 보안을 위해 사실상 필수입니다. 크게 3가지 방식이 있습니다.
1) 외부 공인 CA(상용 인증기관)를 이용한 공개 네트워크용 인증시스템
2) 내부 네트워크에서 운영되는 Private CA 기반의 조직 단위 인증시스템
3) 파일 기반으로 간단히 구축하는 소규모·내부용 사설 인증시스템

AI4INFRA에서 파일 기반의 내부용 사설 인증시스템이 적합하므로 진행하였습니다.

서비스는 독립적으로 Private Key(service.key)를 생성하고,
이를 기반으로 CSR(service.csr)을 만든 뒤 Root CA에게 전달합니다.
Root CA는 rootCA.key로 CSR의 해시값을 서명하여
서비스 인증서(service.crt)를 발급합니다.
클라이언트는 rootCA.pem을 신뢰 anchor로 갖고 있으며,
서버가 제공하는 service.crt의 서명을 rootCA.pem으로 검증합니다.
이를 통해 서버의 신원을 확인하고 안전한 TLS 연결을 수립합니다.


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


