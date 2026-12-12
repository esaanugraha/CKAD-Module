# Modul 5: Observability and Maintenance

## API Version Object
```bash
kubectl api-versions
kubectl api-resources | head -15
kubectl api-resources --api-group=apps
kubectl explain deployment | head -5

```
## Kubectl-Convert

```bash
kubectl convert --help
## Install Kubectl-convert (Optional)
cd /tmp
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl-convert.sha256"
install -o root -g root -m 0755 kubectl-convert /usr/local/bin/kubectl-convert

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
kubectl convert -f deployment-old.yaml \
  --output-version apps/v1 \
  -o yaml > deployment-new.yaml
cat deployment-new.yaml
kubectl apply --dry-run=client -f deployment-new.yaml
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
    image: registry.k8s.io/busybox:1.27.2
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
    image: registry.k8s.io/busybox:1.27.2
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
    image: registry.k8s.io/busybox:1.27.2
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

## Troubleshoot

```bash
git clone https://github.com/esaanugraha/kubernetes-troubleshoot.git
cd kubernetes-troubleshoot
kubectl apply -f pod/
kubectl get pod | grep broken

```

