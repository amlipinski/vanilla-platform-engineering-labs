# Week 3 Lab Guide: Native Docker Engine in WSL2, Hardened Multi-Stage Builds & GHCR

- **Estimated Completion Time:** 3.5 – 4.5 hours
- **Prerequisites:** Completed Week 2 Lab (working Twelve-Factor web application committed to your GitHub repository with `systemd` active in Ubuntu WSL2).
- **Submission Deliverable:** Public image URL on GitHub Container Registry (`ghcr.io/<YOUR_GITHUB_USER>/pe-capstone-app:v1.0.0`), link to your merged Pull Request, and the output of the verification script at the end of this guide.

---

## Task 3.1 – Install Native Docker Engine Inside WSL2 (No Docker Desktop)

Installing Docker Engine natively inside Ubuntu WSL2 avoids Docker Desktop licensing constraints, reduces RAM overhead, and mirrors how containers run on production Linux servers.

### 1. Remove Conflicting Unofficial Packages

Ensure no outdated or unofficial Ubuntu container packages conflict with Docker's official repository:

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg 2>/dev/null || true
done
```

### 2. Configure Docker's Official APT Repository

Add Docker's official GPG key and repository for Ubuntu 24.04 (`noble`):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```

### 3. Install Docker Engine, Buildx & Compose Plugins

```bash
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 4. Configure Non-Root Docker Access & Enable Daemon

Add your user to the `docker` group so you do not need `sudo` for container commands, and ensure `docker.service` starts automatically via `systemd`:

```bash
sudo usermod -aG docker $USER
sudo systemctl enable --now docker
newgrp docker
```

Verify the installation without `sudo`:

```bash
docker version
docker run --rm hello-world
```

---

## Task 3.2 – Write a Hardened Multi-Stage Non-Root Dockerfile

Navigate to your repository directory (adjust the folder name, mine is `pe-capstone-app`) and create a feature branch:

```bash
cd /opt/platform-lab/src/pe-capstone-app
git checkout main
git pull origin main
git checkout -b feat/week-3-lab-containerize-app
```

### 1. Create `.dockerignore`

Prevent local virtual environments, `.git` history, and temporary files from bloating the build context or leaking sensitive data into image layers:

```bash
cat << 'EOF' > .dockerignore
.git
.gitignore
.venv
__pycache__
*.pyc
node_modules
.env
README.md
EOF
```

### 2. Create a Production Dockerfile

Choose the `Dockerfile` matching your Week 2 application stack. Both templates implement three mandatory production hardening controls:

- **Multi-Stage Build:** Compiles/installs dependencies in a builder stage and copies only runtime artifacts into a minimal `slim` final image—eliminating compilers, `pip`/`npm` caches, and package managers from the attack surface.
- **Non-Root Execution (`USER appuser`):** Creates a dedicated system user (`UID 10001`) so the container process never runs as `root`.
- **Built-in `HEALTHCHECK`:** Queries `/healthz` using the runtime's standard library (requiring zero extra tools like `curl` inside the minimal image).

#### Option A: Python (Flask + Gunicorn) Dockerfile

```bash
cat << 'EOF' > Dockerfile
# --- Stage 1: Dependency Builder ---
FROM python:3.12-slim AS builder

WORKDIR /build

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY app/requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# --- Stage 2: Minimal Hardened Runtime ---
FROM python:3.12-slim AS runtime

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    PORT=5000

# Create non-root user and group (UID/GID 10001)
RUN groupadd --gid 10001 appgroup && \
    useradd --uid 10001 --gid appgroup --shell /sbin/nologin --create-home appuser

# Copy virtual environment and application code from builder/context
COPY --from=builder /opt/venv /opt/venv
COPY --chown=appuser:appgroup app/ /app/

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=15s --timeout=3s --start-period=5s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/healthz')" || exit 1

CMD ["gunicorn", "--workers", "2", "--worker-tmp-dir", "/dev/shm", "--bind", "0.0.0.0:5000", "app:app"]
EOF
```

> **Note:** `--worker-tmp-dir /dev/shm` instructs Gunicorn to store worker heartbeat files in memory-backed `/dev/shm` rather than disk `/tmp`, preventing container filesystem I/O bottlenecks.

#### Option B: Node.js (Express) Dockerfile

```bash
cat << 'EOF' > Dockerfile
# --- Stage 1: Dependency Builder ---
FROM node:22-slim AS builder

WORKDIR /build

COPY app/package*.json ./
RUN npm ci --omit=dev

# --- Stage 2: Minimal Hardened Runtime ---
FROM node:22-slim AS runtime

WORKDIR /app

ENV NODE_ENV=production \
    PORT=5000

# Create non-root user and group (UID/GID 10001)
RUN groupadd --gid 10001 appgroup && \
    useradd --uid 10001 --gid appgroup --shell /sbin/nologin --create-home appuser

# Copy production node_modules and application code
COPY --from=builder --chown=appuser:appgroup /build/node_modules /app/node_modules
COPY --chown=appuser:appgroup app/ /app/

USER appuser

EXPOSE 5000

HEALTHCHECK --interval=15s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:5000/healthz').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
EOF
```

### 3. Build & Inspect Image Layers

Build the image locally using semantic versioning (`v1.0.0`) and inspect its size and layer history:

```bash
docker build -t pe-capstone-app:v1.0.0 .
docker images pe-capstone-app:v1.0.0
docker history pe-capstone-app:v1.0.0
```

---

## Task 3.3 – Container Operations, Port Mapping & Troubleshooting

First, stop the Week 2 native `systemd` service so port `5000` is freed (or map the container to host port `8080` so both can run side-by-side—we will use `8080:5000` here to demonstrate port translation).

### 1. Run Detached Container with Custom Environment & Restart Policy

```bash
docker run -d \
  --name hello-web \
  --network kind \
  --restart unless-stopped \
  -p 0.0.0.0:8080:5000 \
  -e APP_COLOR="#047857" \
  -e APP_MESSAGE="Running inside Hardened Docker Container" \
  pe-capstone-app:v1.0.0
```

### 2. Verify Health Status, Logs & Non-Root Execution

Wait ~15 seconds for the `HEALTHCHECK` interval to pass, then inspect the container:

```bash
docker ps
docker logs hello-web
```

**Expected output** in `docker ps` `STATUS` column: `Up ... (healthy)`.

Verify that the process inside the container is running as `appuser` (`UID 10001`) and not `root`:

```bash
docker top hello-web
docker exec hello-web head -n 5 /proc/1/status
```

Test HTTP access via the mapped host port `8080`:

```bash
curl -i http://localhost:8080/healthz
curl -s http://localhost:8080/ | grep -E "<h1>|<code>"
```

> **Note:** If `http://localhost:8080/` is not working due to IPv6 `::1` resolution in Windows browsers, bypass it by opening `http://127.0.0.1:8080/`.

Notice that `Served by Host / Pod:` now displays the 12-character Docker Container ID rather than your Windows desktop hostname.

### 3. Simulate Failure & Self-Healing Restart Policy

Simulate an abrupt crash by killing the main container process (`PID 1`) and watch Docker automatically restart it:

```bash
docker inspect --format '{{.State.Pid}}' hello-web
sudo kill -9 $(docker inspect --format '{{.State.Pid}}' hello-web)
sleep 2
docker ps -f name=hello-web
```

Confirm the container restarted automatically (`Up Less than a minute`) because of `--restart unless-stopped`.

Clean up the test container once verified (and optionally disable the Week 2 `pe-webapp.service` so it doesn't consume background RAM during Kubernetes weeks):

```bash
docker rm -f hello-web
sudo systemctl disable --now pe-webapp.service
```

---

## Task 3.4 – Publish Image to GitHub Container Registry (ghcr.io)

Rather than creating a separate Docker Hub account, use GitHub Container Registry (`ghcr.io`), which integrates directly with your GitHub identity and will be used by GitHub Actions in Week 7.

### 1. Create a GitHub Personal Access Token (PAT Classic)

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.
2. Set a note (e.g., `wsl2-ghcr-push`) and select the `write:packages` scope (which automatically selects `read:packages`).
3. Generate and copy the token.

### 2. Authenticate Docker CLI to `ghcr.io`

Replace `<YOUR_GITHUB_USER>` with your lowercase GitHub username:

```bash
export GH_USER="<YOUR_GITHUB_USER>"
echo "<PASTE_YOUR_PAT_HERE>" | docker login ghcr.io -u "${GH_USER}" --password-stdin
```

**Expected output:** `Login Succeeded`.

### 3. Tag & Push the Image

GHCR requires lowercase repository names formatted as `ghcr.io/<OWNER>/<IMAGE_NAME>:<TAG>`:

```bash
docker tag pe-capstone-app:v1.0.0 ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0
docker tag pe-capstone-app:v1.0.0 ghcr.io/${GH_USER}/pe-capstone-app:latest

docker push ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0
docker push ghcr.io/${GH_USER}/pe-capstone-app:latest
```

### 4. Set Package Visibility to Public (Important for Week 4 Kubernetes!)

By default, newly pushed GHCR packages are private, which causes Kubernetes `ImagePullBackOff` errors in Week 4 unless an `imagePullSecret` is configured:

1. Open your **GitHub profile → Packages tab →** click `pe-capstone-app`.
2. Click **Package settings** (bottom right) **→ Change visibility →** select **Public**.

Verify you can pull the image without credentials after logging out:

```bash
docker logout ghcr.io
docker rmi ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0
docker pull ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0
```

---

## Task 3.5 – Commit, Push & Merge via Pull Request

```bash
cd /opt/platform-lab/src/pe-capstone-app
git add Dockerfile .dockerignore
git commit -m "feat: add hardened multi-stage non-root Dockerfile"
git push -u origin feat/week-3-lab-containerize-app
```

Open a Pull Request on GitHub, merge `feat/week-3-lab-containerize-app` into `main`, and pull `main` locally.

---

## Week 3 Verification & Grading Checklist

Run this verification block (replacing `<YOUR_GITHUB_USER>` with your lowercase GitHub handle) and submit the output:

```bash
export GH_USER="<YOUR_GITHUB_USER>"
echo "=== 1. DOCKER ENGINE & GROUP ===" && docker version --format 'Client: {{.Client.Version}} | Server: {{.Server.Version}}' && id -nG
echo "=== 2. IMAGE METADATA & NON-ROOT USER ===" && docker inspect ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0 --format 'User: {{.Config.User}} | ExposedPorts: {{.Config.ExposedPorts}} | Size: {{.Size}} bytes'
echo "=== 3. HEALTHCHECK CONFIG ===" && docker inspect ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0 --format '{{json .Config.Healthcheck}}'
echo "=== 4. PUBLIC REGISTRY PULL TEST ===" && docker manifest inspect ghcr.io/${GH_USER}/pe-capstone-app:v1.0.0 | head -n 10
```

### Pass Criteria

- [ ] `docker version` executes without `sudo` and returns both `Client` and `Server` versions.
- [ ] `docker inspect` confirms `User: appuser` (never empty or `root`).
- [ ] `Healthcheck` configuration is present and targets `/healthz`.
- [ ] `docker manifest inspect` succeeds unauthenticated against `ghcr.io/<YOUR_GITHUB_USER>/pe-capstone-app:v1.0.0`, confirming the package is public and ready for Kubernetes deployment in Week 4.
