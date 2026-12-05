# Week 2 Lab Guide: Git SSH Setup, Twelve-Factor Web Application & Systemd Services

- **Estimated Completion Time:** 3 – 4 hours
- **Prerequisites:** Completed Week 1 Lab (`/opt/platform-lab` directory, `appuser` service account, and active `systemd` in Ubuntu WSL2).
- **Submission Deliverable:** Link to your public/internal GitHub repository (`pe-capstone-app`) with a merged Pull Request, plus the output of the verification block at the end of this guide. Ideally, please use your own, non-kyndryl GitHub account for the repo placement.

---

## Task 2.1 – Configure Git, SSH Authentication & Repository Structure

Before writing application code, establish version control using SSH key authentication and a clean repository layout.

### 1. Configure Git Identity & Default Branch

Inside your Ubuntu terminal, set your global Git identity and enforce `main` as the default branch name:

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

### 2. Generate an Ed25519 SSH Key Pair & Register with GitHub

Generate a modern Ed25519 SSH key pair and add it to the SSH agent:

```bash
ssh-keygen -t ed25519 -C "pe-capstone-app" -f ~/.ssh/id_ed25519 -N ""
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

1. Copy the output of `cat ~/.ssh/id_ed25519.pub`.
2. Go to **GitHub → Settings → SSH and GPG keys → New SSH key**, paste the key, and save.

Verify SSH authentication from WSL2:

```bash
ssh -T git@github.com
```

**Expected output:** `Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.`

### 3. Create & Clone the Capstone Repository

On GitHub, create a new repository named `pe-capstone-app` (initialize it empty without a README).

Clone it into your shared workspace `/opt/platform-lab/src/` (replacing `<YOUR_GITHUB_USER>` with your handle):

```bash
cd /opt/platform-lab/src
git clone git@github.com:<YOUR_GITHUB_USER>/pe-capstone-app.git
cd pe-capstone-app
```

> **Note:** Because `/opt/platform-lab/src` has the SGID bit `2775` set from Week 1, all cloned files automatically inherit the `platform-devs` group so `appuser` can read them.

---

## Task 2.2 – Build a Twelve-Factor Web Application

You will build a lightweight web service adhering to Twelve-Factor App principles: configuration is injected strictly via environment variables, state is stateless, and health checks are exposed for future Kubernetes probes.

Choose **Option A (Python Flask)** or **Option B (Node.js Express)**. Both implement the exact same behavior and endpoints:

- `GET /` — Renders an HTML page displaying the configured background color (`APP_COLOR`), custom banner text (`APP_MESSAGE`), and the host/container `HOSTNAME` (essential for visualizing load balancing across Kubernetes Pods in Week 4).
- `GET /healthz` — Returns HTTP `200 OK` with JSON `{"status": "healthy"}`.

### 1. Create a Feature Branch

Never commit directly to `main`. Create a feature branch for the initial application build:

```bash
git checkout -b feat/week-2-lab-initial-webapp
mkdir -p app
```

#### Option A: Python (Flask + Gunicorn)

Install Python 3, `venv`, and `pip`:

```bash
sudo apt update && sudo apt install -y python3 python3-venv python3-pip
```

Create `app/requirements.txt`:

```bash
cat << 'EOF' > app/requirements.txt
flask==3.1.0
gunicorn==23.0.0
EOF
```

Create `app/app.py`:

```bash
cat << 'EOF' > app/app.py
import os
import socket
from flask import Flask, jsonify, render_template_string

app = Flask(__name__)

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Platform Engineering Capstone</title>
    <style>
        body {
            background-color: {{ color }};
            color: #ffffff;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            text-align: center;
        }
        .card {
            background: rgba(0, 0, 0, 0.45);
            padding: 2.5rem 3.5rem;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0,0,0,0.25);
        }
        code {
            background: rgba(255,255,255,0.15);
            padding: 0.2rem 0.5rem;
            border-radius: 4px;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>{{ message }}</h1>
        <p>Served by Host / Pod: <code>{{ hostname }}</code></p>
        <p>Active Theme Color: <code>{{ color }}</code></p>
    </div>
</body>
</html>
"""

@app.route("/")
def index():
    color = os.getenv("APP_COLOR", "#1e3a8a")
    message = os.getenv("APP_MESSAGE", "Vanilla Platform Engineering Lab")
    hostname = socket.gethostname()
    return render_template_string(HTML_TEMPLATE, color=color, message=message, hostname=hostname)

@app.route("/healthz")
def healthz():
    return jsonify({"status": "healthy"}), 200

if __name__ == "__main__":
    port = int(os.getenv("PORT", "5000"))
    app.run(host="0.0.0.0", port=port)
EOF
```

Set up a virtual environment inside `/opt/platform-lab/src/pe-capstone-app/app/.venv` and install dependencies:

```bash
python3 -m venv app/.venv
app/.venv/bin/pip install -r app/requirements.txt
```

#### Option B: Node.js (Express)

Install Node.js 22 LTS and `npm`:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

Create `app/package.json`:

```bash
cat << 'EOF' > app/package.json
{
  "name": "pe-capstone-app",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.21.2"
  }
}
EOF
```

Create `app/server.js`:

```bash
cat << 'EOF' > app/server.js
const express = require('express');
const os = require('os');

const app = express();
const port = process.env.PORT || 5000;

app.get('/', (req, res) => {
  const color = process.env.APP_COLOR || '#1e3a8a';
  const message = process.env.APP_MESSAGE || 'Vanilla Platform Engineering Lab';
  const hostname = os.hostname();

  res.send(`
    <!DOCTYPE html>
    <html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Platform Engineering Capstone</title>
        <style>
            body {
                background-color: ${color};
                color: #ffffff;
                font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
                display: flex;
                justify-content: center;
                align-items: center;
                height: 100vh;
                margin: 0;
                text-align: center;
            }
            .card {
                background: rgba(0, 0, 0, 0.45);
                padding: 2.5rem 3.5rem;
                border-radius: 12px;
                box-shadow: 0 8px 24px rgba(0,0,0,0.25);
            }
            code {
                background: rgba(255,255,255,0.15);
                padding: 0.2rem 0.5rem;
                border-radius: 4px;
            }
        </style>
    </head>
    <body>
        <div class="card">
            <h1>${message}</h1>
            <p>Served by Host / Pod: <code>${hostname}</code></p>
            <p>Active Theme Color: <code>${color}</code></p>
        </div>
    </body>
    </html>
  `);
});

app.get('/healthz', (req, res) => {
  res.status(200).json({ status: 'healthy' });
});

app.listen(port, '0.0.0.0', () => {
  console.log(`Server listening on port ${port}`);
});
EOF
```

Install dependencies:

```bash
cd app && npm install && cd ..
```

### 2. Add `.gitignore` and Verify Locally

Create a `.gitignore` file so virtual environments, `node_modules`, and environment files are never committed to Git:

```bash
cat << 'EOF' > .gitignore
.venv/
__pycache__/
*.pyc
node_modules/
.env
EOF
```

Test the application briefly in the foreground (press `Ctrl+C` after verifying):

- **Python:** `APP_COLOR="#0f766e" app/.venv/bin/gunicorn --bind 0.0.0.0:5000 --chdir app app:app`
- **Node.js:** `APP_COLOR="#0f766e" node app/server.js`

Open `http://localhost:5000` in your Windows browser to confirm the teal background renders properly.

---

## Task 2.3 – Run the Application as a Hardened systemd Daemon

Before containerizing the workload in Week 3, configure Linux to manage its lifecycle natively via `systemd` under the unprivileged `appuser` service account created in Week 1.

### 1. Create an External Environment Configuration File

Store runtime configuration in `/etc/default/pe-webapp` (a standard Linux convention for `EnvironmentFile` directives):

```bash
sudo tee /etc/default/pe-webapp << 'EOF'
PORT=5000
APP_COLOR=#1d4ed8
APP_MESSAGE="Running natively via systemd on WSL2"
EOF

sudo chown root:platform-devs /etc/default/pe-webapp
sudo chmod 640 /etc/default/pe-webapp
```

### 2. Create the systemd Service Unit

Create `/etc/systemd/system/pe-webapp.service`. Use the `ExecStart` line matching your chosen stack.

If you chose **Python (Flask + Gunicorn)**:

```bash
sudo tee /etc/systemd/system/pe-webapp.service << 'EOF'
[Unit]
Description=Platform Engineering Capstone Web Application
After=network.target

[Service]
Type=simple
User=appuser
Group=platform-devs
WorkingDirectory=/opt/platform-lab/src/pe-capstone-app/app
Environment="PYTHONDONTWRITEBYTECODE=1"
EnvironmentFile=/etc/default/pe-webapp
ExecStart=/opt/platform-lab/src/pe-capstone-app/app/.venv/bin/gunicorn --workers 2 --bind 0.0.0.0:${PORT} app:app
Restart=always
RestartSec=3

# Systemd Security Hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

If you chose **Node.js (Express)**:

```bash
sudo tee /etc/systemd/system/pe-webapp.service << 'EOF'
[Unit]
Description=Platform Engineering Capstone Web Application
After=network.target

[Service]
Type=simple
User=appuser
Group=platform-devs
WorkingDirectory=/opt/platform-lab/src/pe-capstone-app/app
EnvironmentFile=/etc/default/pe-webapp
ExecStart=/usr/bin/node /opt/platform-lab/src/pe-capstone-app/app/server.js
Restart=always
RestartSec=3

# Basic Systemd Security Hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
EOF
```

### 3. Enable, Start & Test Persistence Across Reboots

Reload `systemd`, start the service, and verify it listens on port `5000`:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pe-webapp.service
sudo systemctl status pe-webapp.service --no-pager
```

Test both endpoints via `curl`:

```bash
curl -i http://localhost:5000/healthz
curl -s http://localhost:5000/ | grep -E "<h1>|<code>"
```

Verify survival across a full WSL2 restart:

1. Open PowerShell and run `wsl --shutdown`.
2. Re-open Ubuntu WSL2 and immediately run `curl -s http://localhost:5000/healthz` without manually starting anything. It should return `{"status":"healthy"}`.

---

## Task 2.4 – Commit, Push & Merge via Pull Request

Stage and commit your application files on the feature branch:

```bash
cd /opt/platform-lab/src/pe-capstone-app
git status
git add .
git commit -m "feat: scaffold twelve-factor web application with healthz endpoint"
git push -u origin feat/week-2-lab-initial-webapp
```

Open your repository on GitHub, create a Pull Request from `feat/initial-webapp` into `main`, review the diff, and merge it.

Sync your local `main` branch:

```bash
git checkout main
git pull origin main
```

---

## Week 2 Verification & Grading Checklist

Run the following verification script and submit the output alongside your GitHub repository URL:

```bash
echo "=== 1. GIT REMOTE & LOG ===" && cd /opt/platform-lab/src/pe-capstone-app && git remote -v && git log -n 2 --oneline
echo "=== 2. SERVICE STATUS ===" && systemctl status pe-webapp.service --no-pager | head -n 12
echo "=== 3. PROCESS OWNER ===" && ps -ef | grep -E "gunicorn|node" | grep -v grep
echo "=== 4. HEALTH ENDPOINT ===" && curl -s http://localhost:5000/healthz && echo ""
echo "=== 5. JOURNALD LOGS ===" && journalctl -u pe-webapp.service -n 5 --no-pager
```

### Pass Criteria

- [ ] Git remote uses SSH (`git@github.com:...`) and `main` contains the merged commit from `feat/week-2-lab-initial-webapp` (no `.venv/` or `node_modules/` committed).
- [ ] `pe-webapp.service` is `active (running)` and enabled on boot.
- [ ] `ps -ef` confirms the worker process is running as `appuser` (never `root`).
- [ ] `curl -s http://localhost:5000/healthz` returns `{"status":"healthy"}`.
