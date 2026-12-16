# Command와 args

## 컨테이너에 명령이 필요한 이유

### 1. 계속 동작하게 하고 싶을 때

```yaml
command: ["/bin/sh", "-c", "sleep 3600"]
```

### 2. 사용자가 원하는 명령을 내리고 싶을 때

```yaml
command: ["/bin/sh", "-c", "echo run ~~~"]
```

### 여러 줄도 처리 가능

```yaml
command:
  - "/bin/sh"
  - "-c"
  - ...
```

---

## 명령에 인자 추가하기

```yaml
command: ["/bin/sh", "-c"]

args:
  - |
    echo run multi-command-w-args
    ...
```

---

## Docker의 command와 Kubernetes의 차이

| Docker | K8s | 설명 |
|---|---|---|
| `ENTRYPOINT` | `command` | 컨테이너에서 실행되는 커맨드 |
| `CMD` | `args` | 커맨드에 전달되는 인자 |

> `command`로 실행 시 이미지의 의도와 달라질 수 있음  
> → `command` 사용 자체가 override  
> → 가능하면 `args` 사용
