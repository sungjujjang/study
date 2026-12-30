# Node Label & Node Selector

## Node Label

Kubernetes의 노드에 Key-Value 형태의 메타데이터를 부여하는 기능이다.

노드의 하드웨어, 용도, 역할 등을 구분하기 위해 사용한다.

## 노드 구성

```mermaid
flowchart TD
    subgraph Kubernetes Cluster
        M[Master Node]
        W1[Worker Node 1]
        W2[Worker Node 2]
        W3[Worker Node 3]

        W1 --- L1["gpu=nvidia"]
        W2 --- L2["gpu=nvidia"]
        W3 --- L3["inmemory=redis"]
    end

    P[Redis Pod] -->|nodeSelector| W3
```

## Node Label 설정

```bash
kubectl label nodes w1-k8s gpu=nvidia
kubectl label nodes w2-k8s gpu=nvidia
kubectl label nodes w3-k8s inmemory=redis
```

노드의 Label을 확인한다.

```bash
kubectl get nodes --show-labels
```

특정 Label을 삭제한다.

```bash
kubectl label nodes w3-k8s inmemory-
```

## Node Selector

노드의 Label을 기반으로 특정 조건을 만족하는 노드에 Pod를 스케줄링하는 기능이다.

### YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis-pod
spec:
  containers:
    - name: redis
      image: redis
  nodeSelector:
    inmemory: redis
```

위와 같이 설정하면 `inmemory=redis` Label을 가진 노드에만 Pod가 스케줄링된다.

## 동작 과정

```mermaid
flowchart TD
    A[Pod 생성] --> B[Scheduler]
    B --> C[nodeSelector 확인]
    C --> D{Label 일치 여부}
    D -->|일치| E[스케줄링 후보 노드]
    D -->|불일치| F[후보에서 제외]
    E --> G[다른 스케줄링 조건 확인]
    G --> H[Pod 배치]
```

## 특징

- Key-Value 기반으로 노드를 구분한다.
- 특정 하드웨어나 용도에 맞는 노드에 Pod를 배치할 수 있다.
- 여러 Label 조건을 지정하면 모든 조건을 만족해야 한다.
- 조건을 만족하는 노드가 없으면 Pod는 Pending 상태로 유지된다.
- Label을 지정하는 것만으로 다른 Pod의 배치를 제한하지는 않는다.
