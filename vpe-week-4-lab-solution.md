# Week 4 Lab Guide: Local Kubernetes Cluster (Kind), Core Workloads & Self-Healing

- **Estimated Completion Time:** 3.5 – 4.5 hours
- **Submission Deliverable:** Link to your merged Pull Request containing the `k8s/` declarative manifests, plus the output of the verification script at the end of this guide.

## Prerequisites

1. Completed Week 3 Lab (native Docker Engine running in Ubuntu WSL2 without `sudo`, `inotify` `sysctl` limits applied from Week 1, and public container image pushed to `ghcr.io/<YOUR_GITHUB_USER>/pe-capstone-app:v1.0.0`).
2. **WSL2 `iptables` `FORWARD` Policy (Kind Multi-Node Fix):** There may be a situation in your lab where you will hit a problem with `kind` cluster formation at the addition of worker nodes phase. On WSL2, `br_netfilter` passes Layer-2 container traffic on the `kind` Docker bridge through the host's `iptables` `FORWARD` chain, which Docker sets to policy `DROP` by default. Without an explicit `ACCEPT` policy on that bridge, worker nodes will silently drop packets to the control plane and time out during `kubeadm join`. Ensure the host `FORWARD` policy is set to `ACCEPT` (`sudo iptables -P FORWARD ACCEPT`, persisted via a Docker `systemd` drop-in) before creating your multi-node cluster:

   - **Apply immediately for the current WSL2 session:**

     ```bash
     sudo iptables -P FORWARD ACCEPT
     ```

   - **Persist across Docker / WSL2 restarts:**

     ```bash
     sudo mkdir -p /etc/systemd/system/docker.service.d
     cat <<'EOF' | sudo tee /etc/systemd/system/docker.service.d/forward-accept.conf >/dev/null
     [Service]
     ExecStartPost=/usr/sbin/iptables -P FORWARD ACCEPT
     EOF
     sudo systemctl daemon-reload
     ```

   - **Verify (expected: `Chain FORWARD (policy ACCEPT ...)`):**

     ```bash
     sudo iptables -L FORWARD -n | head -n 1
     ```

---

## Task 4.1 – Install `kubectl` and `kind` Inside WSL2

`kind` (Kubernetes in Docker) runs full Kubernetes nodes as Docker containers, making it ideal for testing multi-node clusters and CKA scenarios locally without heavy VM overhead.

### 1. Install the Latest Stable `kubectl` Binary

Download the official Kubernetes CLI binary, verify its SHA-256 checksum, and install it to `/usr/local/bin`:

```bash
KUBECTL_VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"

echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl kubectl.sha256
```

Enable `kubectl` bash autocompletion and a `k` alias (a standard productivity pattern for the CKA exam):

```bash
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

Verify `kubectl` installation:

```bash
kubectl version --client
```

### 2. Install `kind`

Install the latest `kind` binary (`v0.27.0` or newer) to `/usr/local/bin`:

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.27.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

---

## Task 4.2 – Provision a Multi-Node Kind Cluster with Host Port Mappings

Navigate to your repository directory and create a feature branch for Week 4:

```bash
cd /opt/platform-lab/src/pe-capstone-app
git checkout main
git pull origin main
git checkout -b feat/week-4-lab-k8s-core-workloads
mkdir -p k8s/cluster k8s/base
```

### 1. Write the Declarative Kind Cluster Configuration

By default, `kind` creates a single-node cluster with isolated container networking. To mirror a real cluster and prepare for Gateway API routing in Week 5, define a 3-node cluster (1 control-plane node + 2 worker nodes) with `extraPortMappings` forwarding host ports `80` and `443` directly to the control-plane node (where we will schedule the Envoy Gateway data-plane proxy next week):

```bash
cat << 'EOF' > k8s/cluster/kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: pe-lab
nodes:
  - role: control-plane
    image: kindest/node:v1.35.8
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
    image: kindest/node:v1.35.8
  - role: worker
    image: kindest/node:v1.35.8
EOF
```

### 2. Create the Cluster & Inspect Control-Plane Components

Provision the cluster (this takes ~60–90 seconds on first run while Kind pulls the node image):

```bash
kind create cluster --config k8s/cluster/kind-config.yaml
```

Verify your `kubectl` context switched to `kind-pe-lab` and inspect all nodes and core system Pods:

```bash
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system
```

**Expected output:** Three nodes (`pe-lab-control-plane`, `pe-lab-worker`, `pe-lab-worker2`) in `Ready` status, plus core control-plane Pods (`etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `coredns`, `kindnet`, `kube-proxy`) all `Running`.

---

## Task 4.3 – Deploy Your Application via Declarative Manifests

Instead of imperative `kubectl run` commands, define your infrastructure declaratively using three manifests inside `k8s/base/`:

1. `namespace.yaml`: Isolates workloads into a dedicated `dev` namespace.
2. `deployment.yaml`: Runs 3 replicas of your public `ghcr.io` image spread across the worker nodes, injecting environment variables (`APP_COLOR`, `APP_MESSAGE`).
3. `service.yaml`: Creates a stable `ClusterIP` Service load-balancing traffic across all 3 Pods on port `80` → container port `5000`.

Replace `<YOUR_GITHUB_USER>` with your lowercase GitHub username before generating `deployment.yaml`:

```bash
export GH_USER="<YOUR_GITHUB_USER>"
```

### 1. Create `k8s/base/namespace.yaml`

```bash
cat << 'EOF' > k8s/base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environment: development
    managed-by: platform-lab
EOF
```

### 2. Create `k8s/base/deployment.yaml`

```bash
cat << EOF > k8s/base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pe-capstone-app
  namespace: dev
  labels:
    app: pe-capstone-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: pe-capstone-app
  template:
    metadata:
      labels:
        app: pe-capstone-app
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
      containers:
        - name: webapp
          image: ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 5000
              protocol: TCP
          env:
            - name: APP_COLOR
              value: "#4f46e5"
            - name: APP_MESSAGE
              value: "Running on Multi-Node Kind Kubernetes!"
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL
EOF
```

> **Note:** Notice how `securityContext` reinforces our Week 3 image hardening at the Kubernetes API level—enforcing `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, and dropping all Linux capabilities.

### 3. Create `k8s/base/service.yaml`

```bash
cat << 'EOF' > k8s/base/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: pe-capstone-svc
  namespace: dev
  labels:
    app: pe-capstone-app
spec:
  type: ClusterIP
  selector:
    app: pe-capstone-app
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http
EOF
```

### 4. Apply Manifests & Verify Multi-Node Pod Placement

Apply the entire `k8s/base/` directory and observe how the Kubernetes scheduler distributes the 3 Pods across `pe-lab-worker` and `pe-lab-worker2`:

```bash
kubectl apply -f k8s/base/
kubectl get all -n dev -o wide
```

Verify that the Service Endpoints list matches the exact IP addresses of your 3 running Pods:

```bash
kubectl get endpoints pe-capstone-svc -n dev
```

---

## Task 4.4 – Verify Load Balancing & Pod Self-Healing

### 1. Test Service Load Balancing via Port-Forward

Forward local host port `8081` to the Kubernetes Service (not an individual Pod) in the background:

```bash
kubectl port-forward -n dev svc/pe-capstone-svc 8081:80 &
PF_PID=$!
sleep 2
```

Send 6 sequential HTTP requests to `http://localhost:8081/` and observe whether the Pod hostname is rotating across your 3 replicas or not (tricky question :):

```bash
for i in {1..6}; do
  curl -s http://localhost:8081/ | grep "Served by Host"
done
```

> **Tip:** You can also open `http://localhost:8081` in your Windows browser and refresh several times to see the Indigo banner and rotating Pod names.

Stop the background port-forward process when finished:

```bash
kill $PF_PID
```

Or stop it by port:

```bash
kill $(lsof -t -i:8081)
```

**Expected behavior:** Unlike a real load balancer, `kubectl port-forward svc/...` resolves the Service's first backing Pod once and pins a single tunnel to it—so it never demonstrates round-robin load balancing. To observe genuine `kube-proxy` load balancing across all 3 replicas, send requests directly to the internal CoreDNS Service name (`http://pe-capstone-svc/`) from an ephemeral `curl` Pod inside the `dev` namespace.

### 2. Test ClusterIP Service Load Balancing via In-Cluster DNS

Run a temporary `curl` Pod that sends 6 sequential HTTP requests to `pe-capstone-svc` and automatically deletes itself upon exit (`--rm`):

```bash
kubectl run curl-test --rm -it --restart=Never \
  --image=curlimages/curl:8.10.1 \
  -n dev -- \
  sh -c 'for i in 1 2 3 4 5 6; do curl -s http://pe-capstone-svc/ | grep "Served by Host"; done'
```

**Expected behavior:** The output prints 6 lines with the `Served by Host / Pod:` hostname rotating across your 3 distinct `pe-capstone-app-xxxxx-yyyyy` Pod replicas, proving both CoreDNS service discovery and `kube-proxy` load balancing work properly.

### 3. Test ReplicaSet Self-Healing

Open a watch on Pods in the `dev` namespace, or delete one Pod manually and immediately inspect the state:

```bash
POD_TO_KILL=$(kubectl get pods -n dev -l app=pe-capstone-app -o jsonpath='{.items[0].metadata.name}')
echo "Deleting Pod: ${POD_TO_KILL}"
kubectl delete pod "${POD_TO_KILL}" -n dev
kubectl get pods -n dev -o wide
```

**Expected behavior:** The ReplicaSet controller detects that actual state (2 Pods) deviates from desired state (3 Pods) and immediately schedules a replacement Pod with a new generated suffix (`pe-capstone-app-xxxxx-yyyyy`).

---

## Task 4.5 – Commit, Push & Merge via Pull Request

```bash
cd /opt/platform-lab/src/pe-capstone-app
git add k8s/
git commit -m "feat: add multi-node kind config and base k8s deployment manifests"
git push -u origin feat/week-4-lab-k8s-core-workloads
```

Open a Pull Request on GitHub, merge `feat/week-4-lab-k8s-core-workloads` into `main`, and sync `main` locally.

---

## Week 4 Verification & Grading Checklist

Run this verification block and submit the terminal output alongside your PR link:

```bash
echo "=== 1. CLI VERSIONS ===" && kubectl version --client --short 2>/dev/null || kubectl version --client && kind version
echo "=== 2. CLUSTER NODES ===" && kubectl get nodes -o wide
echo "=== 3. DEV WORKLOADS & ENDPOINTS ===" && kubectl get deploy,rs,pods,svc,ep -n dev -o wide
echo "=== 4. SECURITY CONTEXT CHECK ===" && kubectl get deploy pe-capstone-app -n dev -o jsonpath='{.spec.template.spec.securityContext}{"\n"}'
echo "=== 5. RECENT NAMESPACE EVENTS ===" && kubectl get events -n dev --sort-by='.lastTimestamp' | tail -n 10
```

### Pass Criteria

- [ ] `kubectl get nodes` displays 3 nodes (1 control-plane, 2 worker) in `Ready` state.
- [ ] `Deployment/pe-capstone-app` in namespace `dev` shows `3/3` `READY` Pods scheduled across the worker nodes.
- [ ] `Endpoints/pe-capstone-svc` lists 3 active Pod IP endpoints on port `5000`.
- [ ] `securityContext` confirms `runAsNonRoot: true` and `runAsUser: 10001`.
- [ ] Recent events confirm a manual Pod deletion triggered automatic ReplicaSet recreation (`SuccessfulCreate`).
