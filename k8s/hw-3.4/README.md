# K8s: обновление приложений

## Задание 1. Выбор стратегии обновления

Исходя из ограничения задачи в 20% свободных ресурсов, Rolling Update и тем более Blue/Green ни пройдут - уже из-за этого придется использовать Recreate.

Также в п.4 сказано, что новые версии не умеют работать со старыми, что может привести к ошибкам в работе с базой данных.

То есть простоя избежать не получится. Придется искать время на окно обслуживания и вероятно временно вывешивать статическую заглушку на главной странице.


## Задание 2. Обновить приложение

### п.1 Создание Deployment

- порт Nginx использует 80
- порты multitool 8080 и 8443.

Для повторения задания с начала укажи в `deploy.yaml` образ nginx 1.19.

```bash
kubectl apply -f deploy.yaml
kubectl get deployments,pods,services -o wide
```

![Создание Deployment](img/img-01.png)

### п.2. Обновление nginx до 1.20

```bash
yq -y -i '(.spec.template.spec.containers | arrays | .[0].image) = "nginx:1.20"' deploy.yaml
kubectl apply -f deploy.yaml
kubectl get deployments,pods,services -o wide
kubectl exec client -- curl -fsSI http://web
kubectl rollout history deployment/web
```

![Обновление nginx до 1.20](img/img-02.png)

![История ревизий Deployment](img/img-03.png)

### п.3.. Попытка обновления до nginx:1.50

```bash
kubectl set image deployment/web nginx=nginx:1.50
kubectl get deployments,pods,replicasets -o wide
kubectl rollout history deployment/web
```
#### Попытка обновления nginx:1.50

![Попытка обновления nginx:1.50](img/img-04.png)

### п.4. Откат после неудачного обновления

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl get deployments,pods,replicasets -o wide
kubectl exec client -- curl -fsSI http://web
kubectl rollout history deployment/web
```

#### Откат к nginx:1.20

![Откат к nginx:1.20](img/img-05.png)