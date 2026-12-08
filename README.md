# Hardened Linux Server & SSH Setup (Debian)

This repository documents the end-to-end setup and security hardening of a **Debian** Linux server (`prod-server-01`) running on **Hyper-V**. It covers static IP networking, least-privilege user administration (`sudo`), key-based SSH hardening, and host-based firewall configuration (`UFW`).

---

## Environment Overview

| Component | Configuration |
| :--- | :--- |
| **Operating System** | Debian GNU/Linux |
| **Virtualization** | Microsoft Hyper-V (Default Switch) |
| **Hostname** | `prod-server-01` |
| **Network Interface** | `eth0` |
| **Static IP Address** | `172.25.49.50/20` |
| **Default Gateway** | `172.25.48.1` |
| **DNS Servers** | `1.1.1.1`, `8.8.8.8` |
| **Admin User** | `hohops` (member of `sudo` group) |
| **Firewall** | UFW (Uncomplicated Firewall) |

---

## 1. Hostname & Static IP Configuration

### Set the Hostname
```bash
hostnamectl set-hostname prod-server-01
```
Updated `/etc/hosts` to resolve the local hostname:
```text
127.0.0.1 localhost
127.0.1.1 prod-server-01
```

### Configure Static IP (`ifupdown`)
Identified the active interface (`eth0`) and gateway (`172.25.48.1`) using `ip a` and `ip route | grep default`.

Backed up the original configuration and updated `/etc/network/interfaces`:
```bash
cp /etc/network/interfaces /etc/network/interfaces.bak
```

```text
source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
auto eth0
iface eth0 inet static
    address 172.25.49.50/20
    gateway 172.25.48.1
    dns-nameservers 1.1.1.1 8.8.8.8
```

### Configure DNS & Apply Changes
Configured `/etc/resolv.conf` directly to ensure name resolution persists without DHCP:
```bash
printf "nameserver 1.1.1.1\nnameserver 8.8.8.8\n" > /etc/resolv.conf
```

Flushed the old DHCP lease and restarted the networking service:
```bash
ip addr flush dev eth0 && systemctl restart networking
```

> **Hyper-V Note:** Hyper-V's Default Switch dynamically changes its subnet after Windows host reboots. For a permanent static IP that survives host reboots, attach the VM to an **External Virtual Switch** in Hyper-V Manager.

---

## 2. User & Sudo Administration

On minimal Debian installations, `sudo` is not installed by default, and switching to root with `su` (without `-`) omits `/usr/sbin` from `$PATH`.

1. **Open a full root login shell:**
   ```bash
   su -
   ```
2. **Install `sudo` and `ufw`:**
   ```bash
   apt update && apt install -y sudo ufw
   ```
3. **Grant administrative privileges to `hohops`:**
   ```bash
   usermod -aG sudo hohops
   ```
4. **Verify `sudo` access:**
   ```bash
   su - hohops
   sudo whoami   # Outputs: root
   ```

---

## 3. SSH Key Authentication & Hardening

### Generate and Deploy SSH Keys (Windows Host)
Generated an Ed25519 key pair from Windows PowerShell and deployed the public key to the Debian server:

```powershell
ssh-keygen -t ed25519 -C "hohops@prod-server-01"

type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh hohops@172.25.49.50 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

### Lock Down the SSH Daemon
Created a drop-in hardening file at `/etc/ssh/sshd_config.d/99-hardening.conf` to disable root login and password-based authentication:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
MaxAuthTries 3
X11Forwarding no
AllowUsers hohops
```

Validated the configuration syntax and restarted the SSH service:
```bash
sshd -t
systemctl restart ssh
```

---

## 4. Firewall Configuration (UFW)

Configured UFW with a default-deny incoming policy while explicitly allowing SSH before enabling the firewall:

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow OpenSSH
ufw enable
```

> **Docker & Tailscale Note:** This host also runs Docker (`docker0`, `br-*`) and Tailscale (`tailscale0`). Note that Docker modifies `iptables` directly and can bypass UFW rules for published container ports.

---

## 5. Verification & Security Testing

| Test | Command | Expected Result |
| :--- | :--- | :--- |
| **Static IP** | `ip -br a show eth0` | Displays `172.25.49.50/20` |
| **Internet & DNS** | `ping -c 2 google.com` | 0% packet loss |
| **Sudo Privileges** | `groups hohops` | Lists `sudo` group |
| **Key-Based SSH** | `ssh hohops@172.25.49.50` | Logs in without a password prompt |
| **Root SSH Blocked** | `ssh root@172.25.49.50` | `Permission denied (publickey)` |
| **Password SSH Blocked** | `ssh -o PubkeyAuthentication=no hohops@172.25.49.50` | `Permission denied (publickey)` |
| **Firewall Status** | `sudo ufw status verbose` | `Status: active`, `OpenSSH` allowed |

---

## Troubleshooting Notes

* **`usermod: command not found` / `adduser: command not found`:** Resolved by using `su -` instead of `su` so that `/usr/sbin` is loaded into the root user's `$PATH`.
* **Static IP ignored in `/etc/network/interfaces`:** Resolved by changing `iface eth0 inet dhcp` to `iface eth0 inet static` and matching the Hyper-V Default Switch subnet (`172.25.48.0/20`).
