1) Включить к кластере minikube metrics-server (`minikube addons enable metrics-server`)
2) Создать отдельный namespace `scaling`
3) Докеризовать приложение https://github.com/anestesia001/k8s-scale/tree/main
4) Развернуть приложение в k8s через deployment (1 реплика) и service
5) Открыть приложение для тестирования через port-forward, проверить
```bash
curl localhost:8000/
curl localhost:8000/health
curl localhost:8000/cpu
curl localhost:8000/memory?mb=20
curl localhost:8000/memory/clear
```
6) Написать манифест HPA:
    - Минимальное количество реплик - 1
    - Максимальное количество реплик - 5
    - Метрика - CPU
    - Тип метрики - Utilization
    - Целевое использование CPU - 50%
7) Создать отдельный Pod:
```bash
kubectl run load-generator \
  -n autoscaling \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 86400
```
Запустить восемь параллельных циклов HTTP-запросов:
```bash
kubectl exec -n autoscaling load-generator -- sh -c '
for i in $(seq 1 8); do
  (
    while true; do
      wget -q -O /dev/null \
        "http://autoscale-app/cpu?duration=0.5"
    done
  ) &
done
wait
'
```
В отдельном терминале проверить работу HPA
```bash
kubectl get pods -n autoscaling -w
watch -n 2 kubectl top pods -n autoscaling
```
После масштабирования удалить генератор нагрузки:
```bash
kubectl delete pod load-generator -n autoscaling
```
8) Настроить HPA одновременно по двум метрикам:
    - CPU Utilization
    - Memory Utilization
