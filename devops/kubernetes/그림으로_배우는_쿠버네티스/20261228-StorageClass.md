# StorageClass

## PV, PVC 할당의 문제점

기존의 정적 프로비저닝 방식에서는 사용자가 PVC를 사용하기 위해 관리자가 PV를 미리 생성해 두어야 한다.

StorageClass를 사용하면 PVC 요청에 따라 PV를 동적으로 생성할 수 있다.

## StorageClass 동작 구조

```mermaid
flowchart LR
    subgraph 관리자
        Admin[관리자] -->|생성| SC[StorageClass]
        SC -->|2. 동적 프로비저닝| PV[PV 10Gi]
    end

    subgraph 사용자
        Pod[Pod] --> PVC[PVC 10Gi]
    end

    PVC -->|1. 요청| SC
    PV <-->|3. Binding| PVC
```

## Volume / Claim의 생명 주기

```mermaid
flowchart TD
    A[Provisioning] --> B[Binding]
    B --> C[Using]
    C --> D[Releasing]
    D --> E[Reclaiming]
```

### Provisioning (프로비저닝)

- 정적 프로비저닝: 관리자가 PV를 직접 생성
- 동적 프로비저닝: StorageClass를 기반으로 PV를 자동 생성

### Binding (바인딩)

- PV와 PVC를 연결하는 과정
- 연결이 완료되면 Bound 상태가 된다.

### Using (사용)

- Pod가 PVC를 통해 PV를 사용한다.

### Releasing (반환)

- PVC가 삭제되면 PV가 반환된다.

### Reclaiming (회수)

- 반환 정책에 따라 볼륨을 보존하거나 삭제한다.

## StorageClass에서 사용할 수 있는 스토리지

- GCE Persistent Disk
- AWS EBS
- CSI 기반 스토리지
- 기타 스토리지
