# DaemonSet (데몬셋)

→ 노드마다 하나씩 배포되는 Set

- Worker Node마다 배포
- DaemonSet에는 `replicas` 옵션이 없음

---

# StatefulSet (스테이트풀셋)

```yaml
spec:
  replicas: ~~

  serviceName: sts-svc-domain
```

> `serviceName` 사용을 위해 서비스 이용이 필수

## StatefulSet 특징

- 고정된 이름을 가진다.
- 순서대로 배포하기에 적합하다.
- 상태를 가지고 있음.
- 독립적이다.
