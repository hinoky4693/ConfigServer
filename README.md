# DowaDream | Config Server

분리된 마이크로서비스의 애플리케이션 설정을 중앙에서 관리하기 위한 Spring Cloud Config 서버입니다.

## Tech Stack

Java 17 / Spring Boot / Spring Cloud Config Server / Spring Security / Gradle

## Configuration Flow

```mermaid
flowchart LR
    R[Configuration repository] --> S[Config Server]
    S --> G[API Gateway]
    S --> C[CustomerCare]
```

## Role

- Git 기반 설정 저장소와 연동하는 중앙 설정 관리 구조
- 서비스별 설정 변경을 한곳에서 관리할 수 있도록 구성
- 개별 서비스는 Config Client를 통해 필요한 설정 조회

## Code Guide

- [Application](src/main/java/com/dowadream/configserver/ConfigserverApplication.java)
- [Security configuration](src/main/java/com/dowadream/configserver/security/SecurityConfig.java)

## Security

실제 접속 주소, 계정, 키 및 비밀번호는 공개 문서에 포함하지 않습니다. 외부 설정 저장소 연동에는 별도의 접근 권한 및 안전한 인증 설정이 필요합니다. Deploy key를 사용할 경우 공개 키만 등록하고 개인 키는 안전하게 관리해야 합니다.

## Related Services

[CustomerCare](https://github.com/hinoky4693/CustomerCare) / [API Gateway](https://github.com/hinoky4693/GateWayServer) / [Eureka Server](https://github.com/hinoky4693/EurekaServer)
