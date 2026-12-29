1) Написать пайплайн для приложения https://github.com/anestesia001/docanalyzer, который
    - проверяет синтаксис кода приложения
    - проверяет синтаксис файлов docker
    - собирает docker image
    - сканирует собранный образ на уязвимости (trivy)
    - пушит в docker hub
2) Создать отдельный namespace и настроить Pod Security Admission:

| Режим PSA |	Уровень PSS |
| --------- | ----------- |
| enforce |	restricted |
| audit |	restricted |
| warn |	restricted |

3) Запустить postgresql в k8s c постоянным харнилищем данных на локальном диске через PV, PVC и StatefulSet
4) Развернуть backend через deployment. Конфигурацию приложения разделить между ConfigMap и Secret.
5) Организовать доступ к приложению через Ingress Controller без использования внешнего Load Balancer и без публикации NodePort для backend.
6) Настроить HPA для backend.
