# Ubuntu Barrier Headless Auto-Boot Guide

## Overview

This guide documents a fully autonomous Barrier setup between two Ubuntu machines operating over Ethernet.

The configuration achieves:

* Keyboard and mouse control from a primary machine (Server) to a secondary machine (Client)
* Fully automatic startup at boot
* No GUI dependency
* No manual intervention required
* Persistence after reboot
* Stable, invisible background operation

This document is designed to be fully reproducible from scratch.

---

## Architecture

### Network

Both machines are connected via Ethernet through a network switch.

Server:

* Static IP (example): 192.168.12.39

Client:

* Dynamic IP within the same subnet

Communication verified using:

```
ping <server-ip>
```

---

## Software Version

Barrier version tested:

```
Barrier 2.4.0
```

---

## Requirements

Before starting, ensure the following conditions are met:

* Two Ubuntu machines (tested on Ubuntu 24.04+)
* Both connected via Ethernet to the same local network
* SSH access or local terminal access to both machines
* Sudo privileges
* Barrier installed on both machines
* Known hostname for the Client (recommended but optional)
* Server IP address identified

Optional but recommended:

* Static IP assigned to the Server

---

## Installation

On both machines (Server and Client):

```bash
sudo apt update
sudo apt install barrier -y
```

Verify installation:

```bash
barrier --version
```

Expected output (example):

```
Barrier 2.4.0
```

Ensure no Barrier instances are running before proceeding:

```bash
ps aux | grep barrier
```

---

## Server Configuration (Headless Mode)

Create Barrier configuration directory if it does not exist:

```bash
mkdir -p ~/.config/barrier
```

Create the configuration file:

```bash
nano ~/.config/barrier/barrier.conf
```

Example minimal configuration:

```
section: screens
    SERVER-MACHINE:
    CLIENT-MACHINE:
end

section: links
    SERVER-MACHINE:
        right = CLIENT-MACHINE
    CLIENT-MACHINE:
        left = SERVER-MACHINE
end
```

Replace screen names as needed using actual hostnames.

Server is executed using:

```bash
/usr/bin/barriers -f --no-tray --disable-crypto --config $HOME/.config/barrier/barrier.conf
```

Flag explanation:

* `-f` → run in foreground (required for systemd)
* `--no-tray` → disables GUI tray dependency
* `--disable-crypto` → avoids SSL negotiation issues in local trusted network
* `--config` → explicit configuration path

---

## Server systemd Service (Final Stable Version)

Create the user-level systemd service file:

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/barrier-server.service
```

Use the following configuration:

```ini
[Unit]
Description=Barrier Server
After=graphical-session.target network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/barriers -f --no-tray --disable-crypto --config %h/.config/barrier/barrier.conf
Restart=on-failure
RestartSec=2

[Install]
WantedBy=default.target
```

Reload and enable the service:

```bash
systemctl --user daemon-reload
systemctl --user enable --now barrier-server
```

Verify status:

```bash
systemctl --user status barrier-server --no-pager
```

Expected state:

```
Active: active (running)
```

---

## Enable Linger (Autostart Without Interactive Login)

Because these are *user-level* systemd services, they will not reliably start at boot unless user lingering is enabled.

Enable lingering for the target user (run once as root):

```bash
sudo loginctl enable-linger $USER
```

Verify linger status:

```bash
loginctl show-user $USER -p Linger
```

Expected output:

```
Linger=yes
```

After enabling linger, reboot both machines and confirm services are still running:

```bash
systemctl --user status barrier-server --no-pager
systemctl --user status barrier-client --no-pager
```

---

## Common Errors & Root Causes

### 1. `no configuration available` (Server exits immediately)

**Symptom:**

```
barriers: no configuration available
```

**Root Cause:**

* `~/.config/barrier/barrier.conf` does not exist
* Incorrect `--config` path in systemd service

**Resolution:**

* Create the configuration file
* Ensure service uses:

```
--config %h/.config/barrier/barrier.conf
```

---

### 2. `start-limit-hit` (Client repeatedly fails)

**Symptom:**

```
Failed with result 'start-limit-hit'
```

**Root Cause:**

* `barrierc` was started without `-f`
* Process forked to background
* systemd assumed it exited
* systemd restarted it repeatedly
* Server detected duplicate client connections

**Resolution:**
Ensure client service uses:

```
/usr/bin/barrierc -f --name CLIENT-MACHINE --disable-crypto <server-ip>
```

---

### 3. Duplicate Client Name

**Symptom:**

```
server already has a connected client with name "CLIENT-MACHINE"
```

**Root Cause:**

* Multiple client instances running
* Background instance conflicting with systemd-managed process

**Resolution:**

```bash
pkill barrierc
systemctl --user restart barrier-client
```

---

### 4. SSL / Crypto Negotiation Failures

**Symptom:**
Connection attempts fail silently or drop immediately.

**Root Cause:**

* SSL negotiation instability in local trusted network

**Resolution:**
Use:

```
--disable-crypto
```

---

## Recovery Procedures

If Barrier becomes unstable or fails after reboot:

### 1. Kill all instances

```bash
pkill barriers
pkill barrierc
```

### 2. Reset failed state

```bash
systemctl --user reset-failed barrier-server
systemctl --user reset-failed barrier-client
```

### 3. Restart services

```bash
systemctl --user restart barrier-server
systemctl --user restart barrier-client
```

### 4. Verify connectivity

```bash
systemctl --user status barrier-server --no-pager
systemctl --user status barrier-client --no-pager
```

---

## Operational Helper Scripts

The following optional helper scripts simplify monitoring and recovery.

---

### barrier-status

Create the script:

```bash
nano ~/bin/barrier-status
```

Add:

```bash
#!/bin/bash

echo "===== Barrier Server ====="
systemctl --user status barrier-server --no-pager

echo

echo "===== Barrier Client ====="
systemctl --user status barrier-client --no-pager

echo

echo "===== Listening Port 24800 ====="
ss -tlnp | grep 24800 || echo "Port 24800 not listening"
```

Make executable:

```bash
chmod +x ~/bin/barrier-status
```

Usage:

```bash
barrier-status
```

---

### barrier-fix

Create the script:

```bash
nano ~/bin/barrier-fix
```

Add:

```bash
#!/bin/bash

pkill barriers 2>/dev/null
pkill barrierc 2>/dev/null

systemctl --user reset-failed barrier-server
systemctl --user reset-failed barrier-client

systemctl --user restart barrier-server
systemctl --user restart barrier-client

sleep 2

systemctl --user status barrier-server --no-pager
systemctl --user status barrier-client --no-pager
```

Make executable:

```bash
chmod +x ~/bin/barrier-fix
```

Usage:

```bash
barrier-fix
```

---

## Final Validation Checklist

After completing the setup, verify the following:

### Installation

* [ ] Barrier installed on both machines
* [ ] Correct version confirmed with `barrier --version`

### Server

* [ ] `barrier.conf` exists in `~/.config/barrier/`
* [ ] Server service enabled (`systemctl --user enable barrier-server`)
* [ ] Server service running (`Active: active (running)`)
* [ ] Port 24800 listening

### Client

* [ ] Client service enabled (`systemctl --user enable barrier-client`)
* [ ] Client service running (`Active: active (running)`)
* [ ] Client connects successfully to Server
* [ ] No duplicate client name errors

### Persistence

* [ ] `loginctl show-user $USER -p Linger` returns `Linger=yes`
* [ ] After reboot, both services start automatically

### Operational Stability

* [ ] No `start-limit-hit` errors
* [ ] No SSL negotiation errors
* [ ] No background/duplicate instances running

If all items above are validated, the setup is considered fully autonomous and stable.

---

## Client systemd Service (Final Stable Version)

Create the user-level systemd service file:

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/barrier-client.service
```

Use the following configuration:

```ini
[Unit]
Description=Barrier Client
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/barrierc -f --name CLIENT-MACHINE --disable-crypto <server-ip>
Restart=always
RestartSec=2

[Install]
WantedBy=default.target
```

Replace `<server-ip>` with the actual IP address of the Server machine.

Reload and enable the service:

```bash
systemctl --user daemon-reload
systemctl --user enable --now barrier-client
```

Verify status:

```bash
systemctl --user status barrier-client --no-pager
```

Expected state:

```
Active: active (running)
```
