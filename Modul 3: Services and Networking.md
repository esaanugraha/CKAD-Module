# Modul 3: Services and Networking

## Service
### ClusterIP

```bash
#ClusterIP
cat <<EOF> service-clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: kubeapp
spec:
  type: ClusterIP
  selector:
    app: kubeapp
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8000
EOF

kubectl apply -f service-clusterip.yaml

kubectl get svc
kubectl describe svc kubeapp
kubectl get ep
kubectl describe ep
kubectl get pods -o wide

#verifikasi service
kubectl run test -it --rm --image=kubenesia/kubebox -- sh
curl kubeapp
curl <IP SERVICE>
exit
```
### External Name

```bash
cat <<EOF> service-externalname.yaml
apiVersion: v1
kind: Service
metadata:
  name: dt
spec:
  type: ExternalName
  externalName: detik.com
EOF

kubectl apply -f service-externalname.yaml
kubectl describe svc dt
kubectl run test -it --rm --image=kubenesia/kubebox -- sh
nslookup dt
exit
```

### NodePort

```bash
cat <<EOF> service-nodeport.yaml 
apiVersion: v1
kind: Service
metadata:
  name: kubeapp-nodeport
spec:
  type: NodePort
  selector:
    app: kubeapp
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8000
EOF

kubectl apply -f service-nodeport.yaml
kubectl get svc kubeapp-nodeport
kubectl describe svc kubeapp-nodeport

<IP PUBLIC MASTER/WORKER>:<NODE-PORT>
```

### LoadBalancer

```bash
cat <<EOF> service-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: kubeapp-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: kubeapp
  ports:
  - port: 80
    protocol: TCP
    targetPort: 8000
  
EOF

kubectl apply -f service-loadbalancer.yaml
kubectl get svc kubeapp-loadbalancer
kubectl describe svc kubeapp-loadbalancer
```
# NetworkPolicy
```bash
# create network policy (block traffic dari namespace lain)
# 2 tipe traffic:
Ingress (in traffic)
Egress (out traffic
# untuk menentukan policy ini akan di terapkan kemana itu berdasarkan selector
podselector
namespaceselector

cat <<EOF> netpol-deny-from-other-ns.yaml
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  namespace: default
  name: deny-from-other-namespaces
spec:
  podSelector: {}
  ingress:
  - from:
    - podSelector: {}
EOF

kubectl apply -f netpol-deny-from-other-ns.yaml

kubectl get networkpolicy


# dari namespace berbeda (ns dev)
kubectl get ns
kubectl run test2 -it -n dev --rm --image=kubenesia/kubebox -- sh


wget -qO- --timeout=2 kubeapp.default
wget: download timed out

# dari namespace yang sama (ns default)
kubectl run test -it --rm --image=kubenesia/kubebox -- sh
kubectl exec -it test -- sh
	
# wget -qO- --timeout=2 kubeapp
	Hello World!

# delete networkPolicy (netpol)

kubectl delete netpol deny-from-other-namespaces
```

# GatewayAPI
```bash
# Install Gateway CRD
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.3.0/standard-install.yaml
```

```bash
# Install Gateway controller implementation
cat <<EOF >/tmp/nginx-gateway.yaml
nginx:
  kind: daemonSet
  service:
    type: NodePort
    nodePorts:
      - port: 30080
        listenerPort: 80
EOF
```
upgrade helm nginx-gateway
```bash
helm upgrade -i nginx-gateway oci://ghcr.io/nginx/charts/nginx-gateway-fabric --version 2.0.2 --create-namespace -n nginx-gateway -f /tmp/nginx-gateway.yaml

```
Create Gateway
```bash
kubectl apply -f- <<EOF
kind: Gateway
apiVersion: gateway.networking.k8s.io/v1
metadata:
  name: nginx-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
  - protocol: HTTP
    port: 80
    name: http
    allowedRoutes:
      namespaces:
        from: All
EOF
```
Route by host header
```bash
kubectl create deployment blue --image=mendhak/http-https-echo:31
kubectl create deployment green --image=mendhak/http-https-echo:31

kubectl expose deployment blue --port=80 --target-port=8080
kubectl expose deployment green --port=80 --target-port=8080

kubectl apply -f - <<EOF
kind: HTTPRoute
apiVersion: gateway.networking.k8s.io/v1
metadata:
  name: blue
  labels:
    app: blue
spec:
  hostnames:
  - blue.example.com
  parentRefs:
  - name: nginx-gateway
    namespace: nginx-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - kind: Service
      name: blue
      port: 80
EOF

kubectl apply -f - <<EOF
kind: HTTPRoute
apiVersion: gateway.networking.k8s.io/v1
metadata:
  name: green
  labels:
    app: green
spec:
  hostnames:
  - green.example.com
  parentRefs:
  - name: nginx-gateway
    namespace: nginx-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - kind: Service
      name: green
      port: 80
EOF
```
test
```bash
curl --connect-to ::$WORKER_IP:30080 blue.example.com
curl --connect-to ::$WORKER_IP:30080 green.example.com

curl -H "Host: blue.example.com" http://<IP MASTER/WORKER Node>:30080/ --head
```

