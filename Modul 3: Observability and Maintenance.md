# Modul 3: Observability and Maintenance

## API Version Object
```bash
kubectl api-versions
kubectl api-resources | head -15
kubectl api-resources --api-group=apps
kubectl explain deployment | head -5
## 1: Kubectl-convert
```
## Kubectl-Convert

```bash
cat <<EOF> deployment-old.yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
EOF
kubectl apply -f deployment-old.yaml
kubectl-convert -f deployment-old.yaml --output-version apps/v1 > deployment-new.yaml
```

## Liveness
```bash
cat <<EOF> pod-liveness.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: liveness
  name: pod-liveness-probes
spec:
  containers:
  - name: liveness
    image: registry.k8s.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
EOF

kubectl apply -f pod-liveness.yaml
kubectl get pods
kubectl describe pod pod-liveness-probes
```
## Readiness
```bash
cat <<EOF> pod-readiness.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: readiness
  name: pod-readiness-probes
spec:
  containers:
  - name: readiness
    image: registry.k8s.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    readinessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
EOF

kubectl apply -f pod-readiness.yaml
kubectl get pods
kubectl describe pod pod-readiness-probes
```
## stratup
```bash
cat <<EOF> pod-startup.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    test: startup
  name: pod-startup-probes
spec:
  containers:
  - name: startup
    image: registry.k8s.io/busybox
    args:
    - /bin/sh
    - -c
    - touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      failureThreshold: 1
      periodSeconds: 5
    startupProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      failureThreshold: 4
      periodSeconds: 5
EOF

kubectl apply -f pod-startup.yaml
kubectl get pods
kubectl describe pod pod-startup-probes
```
## Matrics Server Monitoring Addons
```bash
# Install metrics server

kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl get pods -n kube-system
kubectl edit deployment -n kube-system metrics-server



#dibagian argument tambahkan
- --kubelet-insecure-tls



# cara verifikasi metrics-server sudah berjalan dg baik atau tidak

kubectl get pods -n kube-system

#pastikan status nya running dan ready (1/1)

# cek utilisasi CPU / Memory
kubectl top pods
kubectl top nodes
```
## Troubleshoot

```bash
git clone https://github.com/esaanugraha/kubernetes-troubleshoot.git
cd kubernetes-troubleshoot
kubectl apply -f pod/
kubectl get pod | grep broken

kubectl apply -f service/
```

