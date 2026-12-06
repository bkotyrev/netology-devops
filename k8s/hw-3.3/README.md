# ДЗ "Сеть K8s"

## Установка и проверка Calico

В использумом `MicroK8s 1.35.6` Calico предустановлен.

```shell
kubectl status --wait-ready
kubectl get daemonset calico-node -n kube-system -o wide
kubectl get deployment calico-kube-controllers -n kube-system -o wide
kubectl get pods -n kube-system -l k8s-app=calico-node -o wide
kubectl get pods -n kube-system -l k8s-app=calico-kube-controllers -o wide
```

![Проверка компонентов Calico](img/img-01.png)

## 1-3. Deploy Helm приложения

```shell
helm install network-app ./helm -n app --create-namespace --wait
helm list -n app
kubectl get deployments,pods,services -n app -o wide
```

![Deploy Helm](img/img-02.png)

## 4. Создание и применение политик Calico

- [calico-policies.yaml](calico-policies.yaml).

`default-deny` запрещает входящий (`ingress`) и исходящий (`egress`) трафик в `app`..Потребовалось сохранить доступ к CoreDNS, чтобы наши поды могли обращаться к другим по именам.

```shell
kubectl apply -f calico-policies.yaml
```

![Применение политик](img/img-03.png)

## 5. Демонстрация работы политик Calico

Проверки политик и разрешение имени сервиса через CoreDNS:

```shell
kubectl get networkpolicy -n app
kubectl exec -n app deployment/frontend -- nslookup backend
```

![Проверки политик](img/img-04.png)

### Разрешённые соединения:

```shell
kubectl exec -n app deployment/frontend -- curl --noproxy '*' -fsS --connect-timeout 3 http://backend
kubectl exec -n app deployment/backend -- curl --noproxy '*' -fsS --connect-timeout 3 http://cache
```

### Запрещённые соединения:

```shell
kubectl exec -n app deployment/frontend -- curl --noproxy '*' -fsS --connect-timeout 3 http://cache
kubectl exec -n app deployment/backend -- curl --noproxy '*' -fsS --connect-timeout 3 http://frontend
kubectl exec -n app deployment/cache -- curl --noproxy '*' -fsS --connect-timeout 3 http://frontend
kubectl exec -n app deployment/cache -- curl --noproxy '*' -fsS --connect-timeout 3 http://backend
```

![Проверки соединений](img/img-05.png)