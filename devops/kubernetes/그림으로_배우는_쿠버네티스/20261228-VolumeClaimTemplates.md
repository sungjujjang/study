# VolumeClaimTemplates

## VolumeClaimTemplates란?

StatefulSet에서 각 Pod에 필요한 PVC를 자동으로 생성하기 위한 템플릿이다.

- StatefulSet에서 사용 가능하다.
- 각 Pod마다 독립적인 PVC를 생성한다.
- Pod가 삭제되거나 재생성되어도 기존 PVC를 연결하여 저장된 데이터를 다시 사용할 수 있다.
- Headless Service를 통해 각 Pod에 고유한 DNS 주소를 부여할 수 있다.

## 동작 구조

```mermaid
flowchart LR
    STS[StatefulSet]

    STS --> P0[Pod-0]
    STS --> P1[Pod-1]
    STS --> P2[Pod-2]

    P0 --- PVC0[PVC-0]
    P1 --- PVC1[PVC-1]
    P2 --- PVC2[PVC-2]

    HS[Headless Service]

    HS --> P0
    HS --> P1
    HS --> P2

    D0[Domain 0] --> P0
    D1[Domain 1] --> P1
    D2[Domain 2] --> P2
```

## VolumeClaimTemplates YAML

```yaml
volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes:
        - ReadWriteOnce
      storageClassName: longhorn
      resources:
        requests:
          storage: 10Gi
```

StatefulSet의 이름이 `app`이고 replicas가 3이라면 다음과 같이 PVC가 생성된다.

| Pod | PVC |
| --- | --- |
| app-0 | data-app-0 |
| app-1 | data-app-1 |
| app-2 | data-app-2 |

## Headless Service

ClusterIP를 할당하지 않고 개별 Pod에 직접 접근할 수 있도록 하는 Service이다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  clusterIP: None
  selector:
    app: example
  ports:
    - port: 80
```

StatefulSet과 연결하면 각 Pod에 고유한 DNS 주소를 사용할 수 있다.

- app-0.app.default.svc.cluster.local
- app-1.app.default.svc.cluster.local
- app-2.app.default.svc.cluster.local

## 특징

- Pod마다 독립적인 스토리지 사용
- Pod 재생성 시 기존 데이터 유지
- Pod마다 고유한 네트워크 식별자 사용
- 데이터베이스와 같은 Stateful Application에 적합
