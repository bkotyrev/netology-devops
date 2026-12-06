# Helm

## Задание 1

- [Chart.yaml](./task-1/Chart.yaml) — описание Helm-чарта.
- [values.yaml](./task-1/values.yaml) — параметры приложения и образы контейнеров.
- [configmap.yaml](./task-1/templates/configmap.yaml) — веб-страница в ConfigMap.
- [nginx-deployment.yaml](./task-1/templates/nginx-deployment.yaml) — Deployment nginx.
- [multitool-deployment.yaml](./task-1/templates/multitool-deployment.yaml) — Deployment network-multitool.
- [nginx-service.yaml](./task-1/templates/nginx-service.yaml) — Service для nginx.

### Первичный деплой приложения

```shell
# Инициализация Helm
cd task-1
helm create .
helm lint .

# Установка Helm
helm install app1 . -n app1 --create-namespace --wait
helm list  -n app1

# Проверка версии nginx и вывод страницы
kubectl get deployments,pods,services,configmaps -n app1
kubectl exec -n app1 deployment/app1-multitool -- curl -fsS http://app1-nginx
```
![task-1 img-01.png](task-1/img/img-01.png)


### Изменение версии приложения

Команды выполняются из папки `task-1`, после первичной установки релиза `app1`. Команда `yq` изменяет тег образа nginx в `values.yaml` с `1.27-alpine` на `1.28-alpine`:

```shell
yq -Yi '.nginx.image.tag = "1.28-alpine"' values.yaml

# Апгрейд Helm и проверка истории
helm upgrade app1 . -n app1 --wait
helm history app1 -n app1

# Проверка версии nginx и вывод страницы
kubectl exec -n app1 deployment/app1-nginx -- nginx -v
kubectl exec -n app1 deployment/app1-multitool -- curl -fsS http://app1-nginx
```

![task-1 img-02.png](task-1/img/img-02.png)

### Удаление приложения

```shell
helm uninstall app1 -n app1 --wait
helm list -A
```

## Задание 2

- [Chart.yaml](./task-2/Chart.yaml) — описание Helm-чарта.
- [values.yaml](./task-2/values.yaml) — параметры приложения и образы контейнеров.
- [configmap.yaml](./task-2/templates/configmap.yaml) — веб-страница в ConfigMap.
- [nginx-deployment.yaml](./task-2/templates/nginx-deployment.yaml) — Deployment nginx.
- [multitool-deployment.yaml](./task-2/templates/multitool-deployment.yaml) — Deployment network-multitool.
- [nginx-service.yaml](./task-2/templates/nginx-service.yaml) — Service для nginx.

```shell
cd task-2

# Запуск двух копий приложения в namespace=app1
helm install app-one . -n app1 --create-namespace --set nginx.image.tag=1.27-alpine --wait
helm install app-two . -n app1 --create-namespace --wait

# Запуск третьей копии в namespace=app2
helm install app-three . -n app2 --create-namespace --wait

# Проверка релизов и ресурсов
kubectl get deployments -n app1
kubectl get deployments -n app2

# Проверки nginx
kubectl exec -n app1 deployment/app-one-nginx -- nginx -v
kubectl exec -n app1 deployment/app-two-nginx -- nginx -v
kubectl exec -n app2 deployment/app-three-nginx -- nginx -v
```

![task-2 img-01.png](task-2/img/img-01.png)

### Удаление приложения

```shell
helm uninstall app-one -n app1 --wait
helm uninstall app-two -n app1 --wait
helm uninstall app-three -n app3 --wait
helm list -A
```