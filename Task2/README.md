# Task2 — Динамическое масштабирование контейнеров

## Что сделано
1. Поднят локальный кластер Minikube.
2. Включен `metrics-server`.
3. Создан и применен `Deployment` для тестового приложения:
- 1 реплика на старте;
- лимит памяти `30Mi`.
4. Создан и применен `Service` для доступа к приложению.
5. Создан и применен `HPA` по метрике памяти:
- target memory utilization: `80%`;
- minReplicas: `1`;
- maxReplicas: `10`.
6. Подготовлен `locustfile.py` и выполнен нагрузочный тест (headless).
7. Собраны логи/статусы, подтверждающие масштабирование.

## Файлы задания
- `deployment.yaml` — Deployment приложения.
- `service.yaml` — Service (NodePort).
- `hpa.yaml` — HorizontalPodAutoscaler.
- `locustfile.py` — сценарий нагрузки.
- `hpa-scaling-log.txt` — таймлайн изменения реплик и метрик HPA во время нагрузки.
- `locust-summary.txt` — отчет Locust (headless run).
- `k8s-status.txt` — финальный статус Deployment/Pods/HPA.

## Примененные команды
```bash
minikube start --driver=docker
minikube addons enable metrics-server

kubectl apply -f Task2/deployment.yaml
kubectl apply -f Task2/service.yaml
kubectl apply -f Task2/hpa.yaml

kubectl top pod -l app=scaletestapp
kubectl get hpa scaletestapp-hpa -o wide
```

Для нагрузки в этой среде использовался `port-forward`:
```bash
kubectl port-forward svc/scaletestapp 18080:8080
locust -f Task2/locustfile.py --headless -u 300 -r 60 -t 30s --host http://127.0.0.1:18080 --only-summary
```

## Подтверждение масштабирования
В `hpa-scaling-log.txt` зафиксирован рост:
- было `replicas=1`, `hpa_desired=1`;
- под нагрузкой выросло до `replicas=2`, `hpa_desired=2`, `hpa_mem_util=146%`.

Финальный статус (`k8s-status.txt`):
- `Deployment/scaletestapp` в `2/2`;
- `HPA` показывает `memory: 70%/80%`, `REPLICAS=2`.
