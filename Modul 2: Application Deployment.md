# Modul 2: Application Deployment

## 1: Deployment rolling update

```bash
kubectl rollout status deployment kubeapp
kubectl annotate deployment kubeapp kubernetes.io/change-cause="versi.1.0.0"
kubectl set image deployment <NAMA DEPLOYMENT> <NAMA CONTAINER>=<IMAGE BARU>

# update version 1.0.0 ---> 1.1.0

kubectl set image deployment kubeapp kubeapp=esanugraha/kubeapp:1.1.0
kubectl rollout status deployment kubeapp
kubectl rollout history deployment kubeapp
kubectl annotate deployment kubeapp kubernetes.io/change-cause="versi.1.1.0"

# update version 1.1.0 ---> 1.2.0

kubectl set image deployment kubeapp kubeapp=esanugraha/kubeapp:1.2.0
kubectl rollout status deployment kubeapp
kubectl rollout history deployment kubeapp
kubectl annotate deployment kubeapp kubernetes.io/change-cause="versi.1.2.0"

```

## 2. Deployment rollback

```bash
#akan melakukan rollback ke satu versi di sebelumnya
kubectl rollout undo deployment kubeapp
#
kubectl rollout undo deployment kubeapp --to-revision=<REVISION NUMBER>
```

## 3. Blue Green Strategy
```bash
cat <<EOF> blue-green.yaml
# ---------- Versi LAMA ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
      version: blue
  template:
    metadata:
      labels:
        app: demo
        version: blue
    spec:
      containers:
        - name: app
          image: nginx:1.25
          ports:
            - containerPort: 80
---

# ---------- Versi BARU ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo
      version: green
  template:
    metadata:
      labels:
        app: demo
        version: green
    spec:
      containers:
        - name: app
          image: nginx:1.27
          ports:
            - containerPort: 80
---

# ---------- Service: INI SAKLARNYA ----------
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  selector:
    app: demo
    version: blue      # ganti ke "green" untuk memindahkan seluruh trafik
  ports:
    - port: 80
      targetPort: 80
EOF
kubectl apply -f blue-green.yaml
kubectl get svc
kubectl get ep
kubectl get pod
```
## 4. Canary
```bash
cat <<EOF> canary.yaml
# ---------- Versi stabil ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-stable
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo2
      track: stable
  template:
    metadata:
      labels:
        app: demo2
        track: stable
    spec:
      containers:
        - name: app
          image: nginx:1.25
          ports:
            - containerPort: 80
---
# ---------- Versi canary ----------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo2
      track: canary
  template:
    metadata:
      labels:
        app: demo2
        track: canary
    spec:
      containers:
        - name: app
          image: nginx:1.27
          ports:
            - containerPort: 80
---
# ---------- Service memilih KEDUA versi ----------
apiVersion: v1
kind: Service
metadata:
  name: app-canary-svc
spec:
  selector:
    app: demo2          # hanya "app", tanpa "track" -> kedua Deployment masuk
  ports:
    - port: 80
      targetPort: 80
EOF
kubectl apply -f canary.yaml
kubectl get pod -l track=stable -owide
kubectl get pod -l track=canary -owide
kubectl get svc
kubectl get ep
```
## 5. Helm Package Manager
```bash
kubectl create ns nginx
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/nginx
helm repo --help

helm install nginx bitnami/nginx \
  --namespace nginx \
  --set replicaCount=2 \
  --set service.type=NodePort

helm list -n nginx
kubectl get deployment -n nginx
kubectl get pods -n nginx -o wide
kubectl get svc -n nginx

helm upgrade nginx bitnami/nginx \
  --namespace nginx \
  --set replicaCount=3 \
  --set service.type=NodePort

helm history nginx -n nginx
helm rollback nginx 1 -n nginx
kubectl get svc -n nginx
minikube service nginx -n nginx  --url 0.0.0.0.0
curl <ip tunnel minikube>
helm uninstall nginx -n nginx


```
## 6. Kustomize
```bash
git clone https://github.com/esaanugraha/Kustomize.git
cd Kustomize

# Validasi Kustomize (Dry Run)
kubectl kustomize overlays/dev
kubectl kustomize overlays/staging
kubectl kustomize overlays/prod


# Deploy ke Kubernetes
kubectl apply -k overlays/dev
kubectl apply -k overlays/staging
kubectl apply -k overlays/prod

# verifikasi
kubectl get namespaces
kubectl get deployments -n <value-namespace>
kubectl get pods -n <value-namespace>
kubectl get svc -n <value-namespace>

kubectl get pods -n nginx-prod -o wide
```

