# 로드밸런서 (Load Balancer)

## Spec

### Selector

- app: deploy-nginx
  - deploy 명과 동일

### Ports

- name: http
- port: 80
- targetPort: 80

### Type

- type: LoadBalancer

## 트래픽 흐름

Client
  ↓
LoadBalancer
  ↓ (port: 80)
Service
  ↓ (targetPort: 80)
Pod (80)
