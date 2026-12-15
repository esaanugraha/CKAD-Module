# CKAD-Module and Installation

install Environment LABS

#Kubernetes Cluster - Kubeadm with Ansible

```bash
# Update inventory (update dengan IP masing-masing)
#master
sudo apt-get update
sudo apt-get install ansible -y
git clone https://github.com/annesa123/kubeadm-ansible.git


#all node
export ANSIBLE_HOST_KEY_CHECKING=False
apt install -y sshpass

passwd root
root

vi /etc/ssh/sshd_config   —---> hapus # dan ubah menjadi PermitRootLogin yes
systemctl restart ssh


#master
cd kubeadm-ansible
vi inventory.ini
ansible -i inventory.ini kube_nodes -m ping
ansible-playbook -i inventory.ini kubeadm_playbook.yml
```
Initiate master / control plane (on master machine only)
```bash
sudo kubeadm init 
```
#install calico CNI (Flannel as networking, Calico as Network Policy)
```bash
curl https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml -O
kubectl apply -f calico.yaml
watch kubectl get pod -n kube-system

```
