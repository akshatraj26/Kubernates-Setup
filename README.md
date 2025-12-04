---

### **Prerequisites**

| Component | Requirement |
| --- | --- |
| OS | Ubuntu 20.04/22.04 recommended |
| Nodes | 1 Master + >=1 Worker Machines |
| RAM | Master 2GB+ , Worker 2GB+ |
| Networking | Nodes must ping each other |
| SSH access | sudo privileges |

---

## STEP 1 — Update system on ALL nodes

```bash
sudo apt update -y
sudo apt upgrade -y

```

---

## STEP 2 — Disable Swap (Required for kubeadm)

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

```

---

## STEP 3 — Enable required modules

```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

```

### Network settings

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-ip6tables=1
EOF

sudo sysctl --system

```

---

## STEP 4 — Install container runtime (containerd)

```bash
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

```

---

## STEP 5 — Install Kubernetes (kubeadm, kubelet, kubectl)

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

```

---

## STEP 6 — Initialize Kubernetes (MASTER ONLY)

Replace `10.0.0.0/16` with your own Pod CIDR if needed.

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16

```

---

### After initialization, run as your user:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

```

---

## STEP 7 — Install Network Plugin (Master Only)

### Calico (Recommended)

```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

```

---

## STEP 8 — Join Worker Nodes

On the master, get join command:

```bash
kubeadm token create --print-join-command

```

Example output:

```bash
kubeadm join <MASTER-IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>

```

Run above command on EACH worker node.

---

Make sure to allow 6443 port in each master and worker node

## STEP 9 — Verify Cluster

On master:

```bash
kubectl get nodes
kubectl get pods -A

```

You should see master + workers in `Ready` state.

---

# OPTIONAL — Useful Commands

### Remove node

```bash
kubectl drain <node-name> --delete-local-data --ignore-daemonsets
kubectl delete node <node-name>

```

### Restart kubelet

```bash
sudo systemctl restart kubelet

```

---

# Quick Troubleshooting

| Issue | Fix |
| --- | --- |
| `connection refused 6443` | kubelet/kube-apiserver not running |
| Worker not joining | Check firewall, token expired |
| Nodes `NotReady` | Network plugin missing/calico not applied |
| Swap enabled | Run `swapoff -a` again |

---
