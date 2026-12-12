# Modul 4: Environment, Configuration and Security

## CRD
```bash
cat <<'EOF' > crd-custom.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: myapps.demo.com
spec:
  group: demo.com
  names:
    kind: MyApp
    plural: myapps
    singular: myapp
  scope: Namespaced
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                image:
                  type: string
                replicas:
                  type: integer
              # opsional, tapi bagus untuk validasi:
              required: ["image"]
EOF
kubectl apply -f crd-custom.yaml
kubectl get crd myapps.demo.com
kubectl api-resources | grep demo.com
kubectl explain myapp.spec

# Contoh objek custom (CR) dari CRD di atas
cat <<'EOF' > myapp-crd.yaml
apiVersion: demo.com/v1
kind: MyApp
metadata:
  name: myapp-demo
spec:
  image: nginx:1.27
  replicas: 2
EOF

kubectl apply -f myapp-crd.yaml
kubectl get myapp
kubectl get myapp nginx-demo -o yaml
```

## RBAC

```bash
#RBAC

# create user certificate
openssl genrsa -out nugraha.key 2048
openssl req -new -key nugraha.key -out nugraha.csr -subj "/CN=nugraha/O=development"

#CN: username
#O: namespace

sudo openssl x509 -req -in nugraha.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -out nugraha.crt -days 45

#verify
openssl x509 -in nugraha.crt -text -noout

# 3 file: private, csr, public (signed certificate)

# create context / kubeconfig credentials

kubectl config set-credentials nugraha --client-certificate=nugraha.crt --client-key=nugraha.key

kubectl config set-context nugraha-ctx --cluster=kubernetes --namespace=dev --user=nugraha
kubectl config get-contexts
kubectl config use-context nugraha-ctx
kubectl get nodes
	Error from server (Forbidden): nodes is forbidden: User "nugraha" cannot list resource "nodes" in API group "" at the cluster scope

#melihat configuration context
sudo cat ~/.kube/config

# create Role (membuat role/permission dg resource yg akan diizinkan beserta verbs/operasi yg bisa dilakukan)

#kembali menggunakan user admin
kubectl config use-context kubernetes-admin@kubernetes

cat <<EOF> role-developer.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: dev
rules:
- apiGroups: ["", "apps"]
  resources: ["deployments", "replicasets", "pods", "services"]
  verbs: ["list", "get", "watch", "create", "update", "patch", "delete"]
EOF

kubectl apply -f role-developer.yaml
kubectl get role -n dev developer
kubectl describe role -n dev developer

# create RoleBinding (menghubungkan role dengan user)

cat <<EOF> rolebinding-developer.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-nugraha-rolebinding
  namespace: dev
subjects:
- kind: User
  name: nugraha
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
EOF

kubectl apply -f rolebinding-developer.yaml
kubectl get rolebinding -n dev developer-nugraha-rolebinding
kubectl describe rolebinding -n dev developer-nugraha-rolebinding

# test RBAC

kubectl config get-contexts
kubectl config use-context nugraha-ctx
kubectl get nodes
```
# ServiceAccount
#Kubernetes Dashboard
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.6.1/aio/deploy/recommended.yaml

cat <<EOF> sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: admin-user
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: admin-user
  namespace: kubernetes-dashboard
EOF

kubectl apply -f sa.yaml

#generate token
kubectl -n kubernetes-dashboard create token admin-user



kubectl get svc -n kubernetes-dashboard
kubectl edit svc kubernetes-dashboard -n kubernetes-dashboard
```

## QOS
```bash
cat <<EOF> resource.yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource
spec:
  containers:
  - name: resource
    image: nginx
    resources:
      requests:
        memory: "128Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "250m"
EOF

kubectl apply -f resource.yaml
kubectl describe pod resource
```
## Resource Quota dan Limit Range
```bash
# ---------- ResourceQuota: batas TOTAL satu namespace ----------
cat <<EOF> demo-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: demo-quota
  namespace: demo
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
    pods: "10"
    services: "5"
    persistentvolumeclaims: "4"
EOF

kubectl apply -f demo-quota.yaml

# ---------- LimitRange: nilai default & batas per objek ----------
cat <<EOF> demo-limits.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: demo-limits
  namespace: demo
spec:
  limits:
    - type: Container
      default:                 # limit default bila Pod tidak menulis limit
        cpu: 500m
        memory: 256Mi
      defaultRequest:          # request default
        cpu: 100m
        memory: 64Mi
      max:                     # batas maksimum per container
        cpu: "2"
        memory: 1Gi
      min:
        cpu: 50m
        memory: 32Mi
EOF

kubectl apply -f demo-limits.yaml
kubectl get resourcequota -n demo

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
## HPA
```bash
kubectl autoscale deployment kubeapp --min=3 --max=10 --cpu=70%

# simulasi 100000 user mengakses deployment Kubeapp secara bersamaan

sudo apt install apache2-utils -y

#terminal 1
kubectl port-forward deployment/kubeapp --address 0.0.0.0 8080:8000

#terminal 2
watch kubectl get hpa

#terminal 3
ab -n 100000 -c 1000 http://<IP PUBLIC MASTER>:8080/
```

## Configmap
```bash
# create ConfigMap
cat <<EOF> configmap-kubeapp.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: kubeapp-config
data:
  MODE: development
  COLOR: blue
  SERVICE: kubeapp
EOF

kubectl apply -f configmap-kubeapp.yaml
kubectl get cm kubeapp-config
kubectl describe cm kubeapp-config

# create Pod with Configmap
cat <<EOF> pod-kubeapp-with-configmap.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kubeapp-with-configmap
spec:
  containers:
  - name: kubeapp
    image: kubenesia/kubeapp
    envFrom:
    - configMapRef:
        name: kubeapp-config
EOF

kubectl apply -f pod-kubeapp-with-configmap.yaml
kubectl exec -it kubeapp-with-configmap -- sh
printenv

### Using ConfigMap as file

cat <<EOF> configmap-nginx.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: configmap-nginx
data:
  index.html: |
    <h1> ini web kita belajar </h1>
    <h2> CKA </h2>
  index2.html: 
EOF

kubectl apply -f configmap-nginx.yaml
kubectl get cm
kubectl describe cm/configmap-nginx

cat <<EOF> pod-kubeapp-with-nginx.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-web
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - mountPath: /usr/share/nginx/html #mount index.html to /usr/share/nginx/html
      name: nginx-mounts
  volumes:
  - name: nginx-mounts
    configMap:
      name: configmap-nginx
      items:
      - key: index.html
        path: index.html
EOF

```
## Secret
```bash
# Create Secret

cat <<EOF> kubeapp.env
DATABASE_HOST=mysqlserver
DATABASE_PORT=3306
DATABASE_NAME=db
DATABASE_USERNAME=username
DATABASE_PASSWORD=P\$ssw0rdGoB222
EOF

#convert file kubeapp.env menjadi object secret
kubectl create secret generic kubeapp-creds --from-file=kubeapp.env

kubectl get secret kubeapp-creds
kubectl describe secret kubeapp-creds
kubectl get secret kubeapp-creds -o yaml


# Create pod with secret

cat <<EOF> pod-secret.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kubeapp-secret
spec:
  containers:
  - name: kubeapp
    image: kubenesia/kubeapp
    volumeMounts:
    - name: kubeapp-creds-volume
      mountPath: /app/.env
      subPath: .env
      readOnly: true
  volumes:
  - name: kubeapp-creds-volume
    secret:
      secretName: kubeapp-creds
      items:
      - key: kubeapp.env
        path: .env
EOF

kubectl apply -f pod-secret.yaml
kubectl exec -it kubeapp-secret -- ls -la
kubectl exec -it kubeapp-secret -- cat .env
kubectl exec -it kubeapp-secret -- sh
cat /app/.env
```
## Security Context dan Capabilities
```bash
cat <<EOF> pod-secure-simple.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-simple
spec:
  securityContext:              # level Pod
    runAsUser: 1000             # proses jalan sebagai UID 1000
    runAsGroup: 3000
    runAsNonRoot: true          # tolak start bila image tetap root
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      securityContext:          # level container, menimpa Pod
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp       # hanya folder ini yang bisa ditulis
  volumes:
    - name: tmp
      emptyDir: {}
EOF

kubectl apply -f pod-secure-simple.yaml
kubectl get pod
kubectl exec secure-simple -- id
kubectl exec secure-simple -- touch /test.txt
kubectl exec secure-simple -- echo BERHASIL
```


