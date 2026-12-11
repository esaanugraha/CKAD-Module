# Modul 1: Application Design and Build

## 1: Docker, Container Image, dan Registry

untuk installasi bisa  ke link documentasi docker installation
```bash
https://docs.docker.com/engine/install/
```

### 2. Single-Container

```bash
cat <<EOF> pod-single-container.yaml
apiVersion: v1
kind: Pod
metadata:
  name: single-container
spec:
  containers:
  - name: nginx
    image: nginx
EOF

kubectl apply -f pod-single-container.yaml
kubectl get pods 
kubectl describe pods single-container
```

### 3. Multi Container

```bash
cat <<EOF> multi-container.yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-container
spec:
  containers:
  - name: container-1
    image: nginx
  - name: container-2
    image: redis
EOF

kubectl apply -f multi-container.yaml
kubectl get pods
kubectl describe pods multi-container
kubectl logs multi-container -c container-1
kubectl logs multi-container -c container-2
```

### 4. Workloads

# Replicaset
```bash
cat <<EOF> kubeapp-rs.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: kubeapp-rs
  labels:
    rs: replicaset-demo-1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kubeapp-rs
      svc: kubeapp
  template:
    metadata:
      labels:
        app: kubeapp-rs
        svc: kubeapp
    spec:
      containers:
      - name: kubeapp
        image: kubenesia/kubeapp:1.0.0
EOF


kubectl apply -f kubeapp-rs.yaml
kubectl get rs
kubectl describe rs <nama replicaset>
kubectl get pods
kubectl get pods --show-labels
kubectl edit rs <nama replicaset>
    #ganti angka replicas 3 > 5

#update replicas by kubectl
kubectl scale rs/kubeapp-rs --replicas=<new-replicas>
```

