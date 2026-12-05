# Week 1 Lab Guide: WSL2 Architecture, Linux Filesystem & Shell Automation

- **Estimated Completion Time:** 2.5 – 3.5 hours
- **Prerequisites:** Windows 10 (Build 19041+) or Windows 11 with local administrator privileges.
- **Submission Deliverable:** A zip archive or text snippet containing the outputs of the verification commands at the end of this guide.

---

## Task 1.1 – Install WSL2, Enable Systemd & Tune Kernel Parameters

### 1. Verify Hardware Virtualization (Windows PowerShell)

Open PowerShell as Administrator and verify that CPU virtualization is enabled in BIOS/UEFI:

```powershell
systeminfo | findstr /C:"Virtualization Enabled In Firmware"
```

**Expected output:** `Virtualization Enabled In Firmware: Yes`. If `No`, reboot into UEFI/BIOS and enable Intel VT-x or AMD-V.

### 2. Install WSL2 and Ubuntu 24.04 LTS

In the same Administrator PowerShell window, install WSL2 with Ubuntu 24.04:

```powershell
wsl --install -d Ubuntu-24.04
```

> **Note:** If WSL was previously installed, ensure version 2 is set as the default:

```powershell
wsl --set-default-version 2
```

Reboot your Windows machine if prompted. Upon reboot, an Ubuntu terminal window will open automatically. Create your primary Linux user account (e.g., `devadmin`) and password.

### 3. Enable systemd and Configure WSL2 Resource Limits

`systemd` is mandatory for running native Docker Engine (Week 3) and background services (Week 2).

Inside your Ubuntu terminal, inspect or create `/etc/wsl.conf`:

```bash
sudo tee /etc/wsl.conf << 'EOF'
[boot]
systemd=true

[network]
generateResolvConf=true
EOF
```

Next, create a `.wslconfig` file in your Windows user profile (`C:\Users\<YourWindowsUser>\.wslconfig`) to prevent WSL2 from exhausting host RAM during Kubernetes labs. Run this from Ubuntu:

```bash
WIN_USER=$(cmd.exe /c "echo %USERNAME%" 2>/dev/null | tr -d '\r')
cat << 'EOF' > "/mnt/c/Users/${WIN_USER}/.wslconfig"
[wsl2]
memory=6GB
processors=4
swap=2GB
EOF
```

Restart WSL2 from PowerShell so the configuration takes effect:

```powershell
wsl --shutdown
```

Re-open your Ubuntu terminal and verify `systemd` is active:

```bash
systemctl is-system-running
```

**Expected output:** `running` (or `degraded` if a minor unit failed, which is acceptable).

### 4. Update System Packages & Apply Kubernetes Kernel Tuning

Update the APT cache, upgrade installed packages, and install essential LFCS/Platform Engineering CLI utilities:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git jq tree net-tools iproute2 ca-certificates gnupg lsb-release
```

Apply `inotify` `sysctl` limits now so Kind (Kubernetes in Docker) does not hit file-descriptor exhaustion in Week 4:

```bash
sudo tee /etc/sysctl.d/99-platform-lab.conf << 'EOF'
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512
EOF

sudo sysctl --system
```

> **Corporate VPN Troubleshooting Note:** If `sudo apt update` fails with DNS resolution errors while connected to a corporate VPN, set `generateResolvConf=false` in `/etc/wsl.conf`, run `wsl --shutdown`, and manually add `nameserver 8.8.8.8` or your corporate DNS IP to `/etc/resolv.conf`.

---

## Task 1.2 – Filesystem Hierarchy, Users, Groups & SGID Permissions

In production Linux environments, applications never run as `root` or as an interactive administrator. You will create a restricted service account and a shared project directory using the Set-Group-ID (SGID) bit so all files created inside inherit the group ownership automatically.

### 1. Create the Group and Service Account

Create a `platform-devs` group and a system user `appuser` (with no interactive login shell, following security best practices):

```bash
sudo groupadd platform-devs
sudo useradd -r -m -d /home/appuser -s /usr/sbin/nologin -g platform-devs appuser
```

Add your own interactive Ubuntu user to the `platform-devs` group:

```bash
sudo usermod -aG platform-devs $USER
```

Apply the new group membership to your current shell session without logging out:

```bash
newgrp platform-devs
```

### 2. Provision the Shared Workspace with SGID (2775)

Create `/opt/platform-lab`, assign ownership to `root:platform-devs`, and apply `2775` permissions:

```bash
sudo mkdir -p /opt/platform-lab/{src,scripts,logs}
sudo chown -R root:platform-devs /opt/platform-lab
sudo chmod -R 2775 /opt/platform-lab
```

### 3. Verify Inheritance & Permissions

Create a test file as your user and inspect its permissions and group ownership:

```bash
touch /opt/platform-lab/src/test.txt
ls -ld /opt/platform-lab /opt/platform-lab/src/test.txt
rm /opt/platform-lab/src/test.txt
```

**Expected output:** Directory permissions show `drwxrwsr-x` (note the `s` in the group execute bit), and `test.txt` automatically belongs to the `platform-devs` group.

---

## Task 1.3 – Shell Automation & Systemd Timers

Replace legacy cron jobs with a modern Bash diagnostics script triggered every 5 minutes by a `systemd` timer (a core LFCS exam topic).

### 1. Write the System Audit Script

Create `/opt/platform-lab/scripts/sys-audit.sh`:

```bash
cat << 'EOF' > /opt/platform-lab/scripts/sys-audit.sh
#!/usr/bin/env bash
set -euo pipefail

LOG_FILE="/opt/platform-lab/logs/sys-audit.log"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

{
  echo "=========================================="
  echo "AUDIT TIMESTAMP: ${TIMESTAMP}"
  echo "HOSTNAME: $(hostname)"
  echo "--- CPU & LOAD ---"
  uptime
  echo "--- MEMORY (MB) ---"
  free -m
  echo "--- DISK USAGE (/) ---"
  df -h /
  echo "--- LISTENING TCP/UDP PORTS ---"
  ss -tulpn
  echo ""
} >> "${LOG_FILE}"
EOF

chmod 750 /opt/platform-lab/scripts/sys-audit.sh
```

Test the script manually and verify log creation:

```bash
/opt/platform-lab/scripts/sys-audit.sh
tail -n 20 /opt/platform-lab/logs/sys-audit.log
```

### 2. Create the systemd Service Unit

Create `/etc/systemd/system/sys-audit.service` to execute the script under the `appuser` service account:

```bash
sudo tee /etc/systemd/system/sys-audit.service << 'EOF'
[Unit]
Description=Platform Lab System Diagnostics Audit
After=network.target

[Service]
Type=oneshot
User=appuser
Group=platform-devs
ExecStart=/opt/platform-lab/scripts/sys-audit.sh
EOF
```

### 3. Create and Enable the systemd Timer Unit

Create `/etc/systemd/system/sys-audit.timer` to run the service 1 minute after boot and every 5 minutes thereafter:

```bash
sudo tee /etc/systemd/system/sys-audit.timer << 'EOF'
[Unit]
Description=Run Platform Lab System Diagnostics every 5 minutes

[Timer]
OnBootSec=1min
OnUnitActiveSec=5min
Unit=sys-audit.service

[Install]
WantedBy=timers.target
EOF
```

Reload the `systemd` daemon, enable and start the timer, and verify its schedule:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sys-audit.timer
systemctl list-timers sys-audit.timer
```

---

## Week 1 Verification & Grading Checklist

Students must run the following single verification block and submit the terminal output to pass Week 1:

```bash
echo "=== 1. WSL & KERNEL ===" && uname -a && systemctl is-system-running
echo "=== 2. SYSCTL ===" && sysctl fs.inotify.max_user_watches
echo "=== 3. PERMISSIONS ===" && ls -ld /opt/platform-lab /opt/platform-lab/scripts/sys-audit.sh
echo "=== 4. USER & GROUP ===" && id appuser && groups $USER
echo "=== 5. SYSTEMD TIMER ===" && systemctl status sys-audit.timer --no-pager
echo "=== 6. AUDIT LOG ===" && head -n 15 /opt/platform-lab/logs/sys-audit.log
```

### Pass Criteria

- [ ] `systemctl is-system-running` reports `running` (or `degraded`).
- [ ] `fs.inotify.max_user_watches` returns `524288`.
- [ ] `/opt/platform-lab` shows `drwxrwsr-x` owned by `root:platform-devs`.
- [ ] `appuser` exists with `platform-devs` primary group and `/usr/sbin/nologin` shell.
- [ ] `sys-audit.timer` is `active (waiting)` and `/opt/platform-lab/logs/sys-audit.log` contains valid timestamped telemetry.
