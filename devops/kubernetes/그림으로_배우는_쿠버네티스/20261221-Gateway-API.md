# Gateway API

## 등장 배경

- Ingress NGINX의 은퇴
- Gateway API로 교체

## Ingress와의 차이점

- 역할별 리소스 분리
  - GatewayClass → Gateway → HTTPRoute
- HTTP, gRPC, TCP, TLS 등 다양한 프로토콜 지원

## 1. GatewayClass

- 인프라 제공자가 정의하는 리소스
- `controllerName`으로 구현체 지정
  - Cilium
  - Istio 등

## 2. Gateway

- `gatewayClassName`으로 GatewayClass 참조
- Cluster 관리자가 생성하는 리소스

## 3. Listener

- `port`, `protocol`, `hostname` 지정
- 여러 Listener를 동시에 지정 가능

## 4. HTTPRoute 설정

| 필드 | 설명 |
| --- | --- |
| `parentRefs` | 참조할 Gateway |
| `hostnames` | 호스트 이름 |
| `matches` | 경로 매칭 조건 |
| `backendRefs` | 연결할 Service 및 Port |
