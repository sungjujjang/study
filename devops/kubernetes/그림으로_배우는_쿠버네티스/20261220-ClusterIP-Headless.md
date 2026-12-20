# 클러스터주소, 헤드리스

## Spec

- Selector: ~
- Ports:
  - name: http
  - port: 80
  - targetPort: 80
- type: ClusterIP

→ 파드와 파드 연결을 위한 내부용 IP

### Headless

- type: None이면 headless가 됨
- Headless: ClusterIP와 동일하지만 IP가 없음

## 예시

> kubectl get svc

| Name | Type | Cluster-IP |
|---|---|---|
| CIP | ClusterIP | 10.0.1.13 |
| headless | ClusterIP | None |

IP 소진 없이 도메인 이름으로 통신!
