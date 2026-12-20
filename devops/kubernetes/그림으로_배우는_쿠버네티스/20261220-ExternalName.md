# 외부이름 (ExternalName)

## Metadata

- name: ex-url-1
- namespace: default

## Spec

- type: ExternalName
- externalName: sungju.github.io

## 동작 구조

K8S
 ├── ex-url-1 → sungju.github.io
 └── ex-url-2 → ~~~

## 용도

- 외부 도메인의 별칭, 추상화
- Domain Name을 위한 서비스 객체
