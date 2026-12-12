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
### 3.1 Init Container

```bash
cat <<EOF >nginx-with-init-container-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-with-init-container
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
     - name: html
       mountPath: /usr/share/nginx/html
  initContainers:
  - name: install
    image: busybox:1.37
    command:
    - wget
    - -O
    - /usr/share/nginx/html/index.html
    - https://www.detik.com
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  volumes:
  - name: html
    emptyDir: {}
EOF
kubectl apply -f nginx-with-init-container-pod.yaml
kubectl get pods nginx-with-init-container

# di terminal 1 master node
kubectl port-forward nginx-with-init-container 8080:80
# di terminal 2 master node
curl -v localhost:8080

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
        image: esanugraha/kubeapp:1.0.0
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
# Deployment
```bash
cat <<EOF> kubeapp.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubeapp
spec:
  replicas: 5
  selector:
    matchLabels:
      app: kubeapp
      service: checkout
  template:
    metadata:
      labels:
        app: kubeapp
        service: checkout
    spec:
      containers:
      - name: kubeapp
        image: esanugraha/kubeapp:1.0.0
EOF

kubectl apply -f kubeapp.yaml
kubectl get deployment
kubectl get replicaset
kubectl get pods
kubectl get pods --show-labels
```
# daemonset
```bash
cat <<EOF> daemonset-agent.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      tolerations:                 # supaya tetap jalan di node control-plane
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: agent
          image: busybox:1.36
          command: ["/bin/sh", "-c", "while true; do echo agent $(date); sleep 30; done"]
EOF
kubectl apply -f daemonset-agent.yaml
kubectl get ds
kubectl get pod -n kube-system
```

# Job
```bash
cat <<EOF> job-pi.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: job-pi
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.34.0
        command: ["bash"]   
        args:
        - -c
        - echo "Hello world!"
      restartPolicy: Never
  backoffLimit: 4
EOF

kubectl apply -f job-pi.yaml
kubectl get job
kubectl describe job job-pi
kubectl get pod
Kubectl logs <name-pod-jobs>
```

# CronJobs
```bash
cat <<EOF> cronjob-hello.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello
spec:
  successfulJobsHistoryLimit: 5 # default 3
  schedule: "* * * * *"
  jobTemplate:
    metadata:
      labels:
        app: hello
    spec:
      template:
        spec:
          containers:
          - name: hello
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo Hello from the Kubernetes cluster
          restartPolicy: OnFailure
EOF

kubectl apply -f cronjob-hello.yaml
kubectl get cronjob
kubectl get job
kubectl get pod
```
# Storage

```bash
# install NFS Client di master dan worker
ssh <master/worker>
sudo apt-get install nfs-common -y

# create PV
cat <<EOF> pv-nfs.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: filenfs
spec:
  storageClassName: ""
  capacity:
    storage: 1Gi
  accessModes:
   - ReadWriteMany
  nfs:
    # change this
    server: 157.20.254.9
    path: /mnt/nfs_share
EOF

kubectl apply -f pv-nfs.yaml

kubectl get pv
kubectl describe pv filenfs

# create PVC
cat <<EOF> pvc-nfs.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-claim
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF

kubectl apply -f pvc-nfs.yaml
kubectl get pvc
kubectl describe pvc nfs-claim

# Pod with volume
cat <<EOF> pod-nginx-pvc.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pvc
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: nfs
      mountPath: /usr/share/nginx/html
  volumes:
  - name: nfs
    persistentVolumeClaim:
      claimName: nfs-claim
EOF

kubectl apply -f pod-nginx-pvc.yaml
kubectl get pods nginx-pvc
kubectl describe pods nginx-pvc

# test buat file
kubectl exec -it nginx-pvc -- bash
cd /usr/share/nginx/html/
touch <NAMA>.txt
```

## Dynamic provisioning

#install Helm
```bash
sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list

sudo apt-get update
sudo apt-get install helm
```

#setup nfs provisioner
```bash
helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner

helm install nfs-subdir-external-provisioner nfs-subdir-external-provisioner/nfs-subdir-external-provisioner --set nfs.server=157.20.254.9 --set nfs.path=/mnt/nfs_share --set storageClass.create=false --set storageClass.provisionerName=esa/nfs

#pastikan running

kubectl get pods -l app=nfs-subdir-external-provisioner
kubectl logs -l app=nfs-subdir-external-provisioner

cat <<EOF> sc-kn.yaml
allowVolumeExpansion: true
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  labels:
    app: nfs-subdir-external-provisioner
  name: nfs-training
parameters:
  archiveOnDelete: "true"
provisioner: esa/nfs
reclaimPolicy: Delete
volumeBindingMode: Immediate
EOF

kubectl apply -f sc-kn.yaml
kubectl get sc

# create pvc
cat <<EOF> pvc-dynamic.yaml
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: nfs-dynamic
spec:
  storageClassName: nfs-training
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
EOF

kubectl apply -f pvc-dynamic.yaml

kubectl get pvc
kubectl get pv

#createpod dengan pvc-dynamic

cat <<EOF> pod-nginx-pvc-dynamic.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pvc-dynamic
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - name: nfs
      mountPath: /usr/share/nginx/html
  volumes:
  - name: nfs
    persistentVolumeClaim:
      claimName: nfs-dynamic
EOF

kubectl apply -f pod-nginx-pvc-dynamic.yaml
kubectl exec -it nginx-pvc-dynamic -- bash
cd /usr/share/nginx/html
touch <nama>.txt
```

