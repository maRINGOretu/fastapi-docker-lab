# Лабораторна робота 8 — Kubernetes (kind)

Локальний кластер kind, без хмарних ресурсів.

## Підготовка

```bash
kind create cluster --name lab8 --wait 180s
docker tag fastapi-lab:lab7 fastapi-lab:lab8-v2
kind load docker-image fastapi-lab:lab7 --name lab8
kind load docker-image fastapi-lab:lab8-v2 --name lab8
```

## Розгортання

```bash
kubectl apply -f k8s/lab8/namespace.yaml
kubectl apply -f k8s/lab8/deployment.yaml
kubectl apply -f k8s/lab8/service.yaml
kubectl apply -f k8s/lab8/preview-deployment.yaml
kubectl apply -f k8s/lab8/preview-service.yaml
kubectl rollout status deployment/fastapi -n lab8
kubectl rollout status deployment/fastapi-preview -n lab8
```

- `fastapi` — 3 репліки, образ `fastapi-lab:lab7`, `RELEASE_VERSION=v1`
- `fastapi-preview` — 2 репліки, образ `fastapi-lab:lab8-v2`, `RELEASE_VERSION=preview`

## Доступ

```bash
kubectl port-forward -n lab8 svc/fastapi 8088:80
```

http://127.0.0.1:8088/docs

## Очищення

```bash
kind delete cluster --name lab8
```
