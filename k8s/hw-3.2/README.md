# Установка Kubernetes

## Задание 1

Все 5 машин развернуты из шаблона Ubuntu 24 под VirtualBox.

![VirtualBox](img/img-00.png)

| Имя VM | Роль | Внутренний IP | SSH-порт |
|---|---|---|---:|
| `k8s-32-master` | master | `192.168.77.10` | `22221` |
| `k8s-32-worker1` | worker | `192.168.77.11` | `22222` |
| `k8s-32-worker2` | worker | `192.168.77.12` | `22223` |
| `k8s-32-worker3` | worker | `192.168.77.13` | `22224` |
| `k8s-32-worker4` | worker | `192.168.77.14` | `22225` |

### Подклоючение репозитория

```shell
sudo install -d -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-hw32.gpg

sudo chmod 644 /etc/apt/keyrings/kubernetes-hw32.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-hw32.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes-hw32.list

# Установка kubeadm
sudo apt-get update

sudo apt-get install -y \
  kubelet=1.35.11-1.1 \
  kubeadm=1.35.11-1.1 \
  kubectl=1.35.11-1.1

# Заморозка версий компонентов k8s  
sudo apt-mark hold kubelet kubeadm kubectl
```

### Инициализация кластера на master node

```shell
sudo kubeadm init \
  --apiserver-advertise-address=192.168.77.10 \
  --pod-network-cidr=10.244.0.0/16 \
  --kubernetes-version=v1.35.11

# контроль логов установки
sudo journalctl -u containerd -f  
```

#### Копирование kubeconfig и токена для worker'ов

![установка control-plane](img/img-01.png)

- [лог control-planeзации](logs/kubeadm-init.txt)

```shell
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# полученная команда присоединения к master
kubeadm join 192.168.77.10:6443 --token mlcb44.ijew07lo9gf00dch \
        --discovery-token-ca-cert-hash sha256:459ae85c32115791488e9054a63e4107e50e3d766a364e7cc579ea1418f9ae5d
```

#### Установка сетевого плагина (CNI) Flannel на control-plane

##### Установка Flannel на control-plane

- [Конфиг Flannel](kube-flannel.yaml)

```shell
kubectl apply -f "$HOME/kube-flannel.yaml"
kubectl get nodes -o wide
kubectl get pods -A -o wide
```

![Установка Flannel](img/img-02.png)

##### Проверка готовности control-plane

![Готовность control-plane](img/img-03.png)

#### Присоединение worker нод 

На каждой из worker-нод (192.168.77.11, 192.168.77.12, 192.168.77.13, 192.168.77.14): 

```shell
kubeadm join 192.168.77.10:6443 --token mlcb44.ijew07lo9gf00dch \
        --discovery-token-ca-cert-hash sha256:459ae85c32115791488e9054a63e4107e50e3d766a364e7cc579ea1418f9ae5d
```

#### Проверка размещения etcd на master

```shell
kubectl -n kube-system get pods -l component=etcd -o wide
```

![статус etcd](img/img-04.png)

#### Отображение списка работающих нод

```shell
kubectl get nodes -o wide
kubectl get pods -A -o wide

```

![всё работает](img/img-05.png)