# Cordon & Drain

Kubernetes 클러스터에서 노드의 유지보수, 커널 업데이트, 하드웨어 교체 등을 수행할 때 사용하는 기능이다.

## Cordon (경계선)

특정 노드에 새로운 Pod가 스케줄링되지 않도록 설정하는 기능이다.

- 새로운 Pod의 스케줄링을 차단한다.
- 기존에 실행 중인 Pod에는 영향을 주지 않는다.
- 노드가 SchedulingDisabled 상태로 표시된다.

### 동작 구조

```mermaid
flowchart TD
    S[Scheduler]

    subgraph Kubernetes Cluster
        M[Control Plane]
        W1[Worker Node 1]
        W2[Worker Node 2]
        W3[Worker Node 3 - Cordon]
    end

    S -->|스케줄링 가능| W1
    S -->|스케줄링 가능| W2
    S -.->|스케줄링 차단| W3
```

### 명령어

노드에 새로운 Pod가 스케줄링되지 않도록 설정한다.

```bash
kubectl cordon <node>
```

Cordon 상태를 해제한다.

```bash
kubectl uncordon <node>
```

## Drain (드레인)

특정 노드에서 실행 중인 Pod를 퇴거시키는 기능이다.

Deployment, StatefulSet 등의 컨트롤러가 관리하는 Pod는 조건이 충족되면 다른 노드에서 재생성된다.

Drain을 실행하면 해당 노드에 Cordon도 자동으로 적용된다.

### 동작 구조

```mermaid
flowchart LR
    subgraph Worker Node 1
        P1[Pod A]
        P2[Pod B]
    end

    subgraph Worker Node 2
        P3[Pod A 재생성]
    end

    subgraph Worker Node 3
        P4[Pod B 재생성]
    end

    P1 -.->|Drain| P3
    P2 -.->|Drain| P4
```

### 명령어

```bash
kubectl drain <node>
```

DaemonSet이 관리하는 Pod를 제외하고 Drain을 수행한다.

```bash
kubectl drain <node> --ignore-daemonsets
```

## 노드 유지보수 과정

커널 업데이트가 필요한 경우 다음과 같은 과정을 거친다.

```mermaid
flowchart TD
    A[노드 유지보수 필요]
    A --> B[Drain 명령 실행]
    B --> C[Cordon 자동 적용]
    C --> D[기존 Pod 퇴거]
    D --> E[커널 업데이트 및 재부팅]
    E --> F[노드 상태 확인]
    F --> G[Uncordon]
    G --> H[정상적인 스케줄링 재개]
```

```bash
kubectl drain worker-1 --ignore-daemonsets

# 노드 유지보수 및 커널 업데이트

kubectl get nodes
kubectl uncordon worker-1
```

## Cordon과 Drain의 차이

| 구분 | Cordon | Drain |
| --- | --- | --- |
| 새로운 Pod 스케줄링 | 차단 | 차단 |
| 기존 Pod | 유지 | 퇴거 |
| Cordon 자동 적용 | 해당 없음 | O |
| 주요 목적 | 스케줄링 제한 | 노드 유지보수 |

## 주의 사항

- Drain은 Pod를 그대로 이동시키는 것이 아니라 퇴거시키는 방식이다.
- PodDisruptionBudget에 의해 Drain이 제한될 수 있다.
- DaemonSet이 관리하는 Pod는 일반적인 Drain으로 제거되지 않는다.
- 다른 노드의 리소스와 PV 접근 가능 여부를 확인해야 한다.
- 유지보수가 완료되면 Uncordon을 수행해야 한다.
