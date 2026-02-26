# Runbook: Raspberry Pi 5 — Initial Setup

**Purpose:** Reproducible steps to go from a blank MicroSD card to a hardened,
Docker-ready Pi on the network. Run this any time you rebuild.

---

## Prerequisites
- MicroSD card (64GB+, Samsung Pro Endurance or SanDisk Max Endurance recommended)
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) installed on your Windows machine
- Network cable to connect Pi directly to the TP-Link switch

---

## Step 1 — Flash the OS

1. Open Raspberry Pi Imager
2. **Device:** Raspberry Pi 5
3. **OS:** Raspberry Pi OS Lite (64-bit) — *no desktop needed, this is a headless server*
4. **Storage:** your MicroSD card
5. Click the **gear icon (⚙️) before flashing** to pre-configure:
   - Set hostname: `pi-homelab`
   - Enable SSH: checked
   - Set username: `pi` (or your preferred username)
   - Set password: strong password — document it in your password manager
   - Configure Wi-Fi: leave blank (we're using ethernet)
6. Flash and wait for completion

---

## Step 2 — First Boot

1. Insert MicroSD into Pi 5, connect ethernet to switch, power on
2. Wait ~60 seconds for first boot
3. Find the Pi's IP from your router's DHCP client list (or use `nmap -sn 192.168.x.0/24`)
4. SSH in from your Windows machine:
   ```
   ssh pi@<pi-ip-address>
   ```

---

## Step 3 — System Updates

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git vim ufw
```

---

## Step 4 — Set a Static IP

Edit the DHCP client config:
```bash
sudo vim /etc/dhcpcd.conf
```

Add at the bottom (replace with your values):
```
interface eth0
static ip_address=192.168.x.xxx/24
static routers=192.168.x.1
static domain_name_servers=192.168.x.1
```

Restart networking:
```bash
sudo systemctl restart dhcpcd
```

> Once Pi-hole is running, update `domain_name_servers` to point to the Pi itself.
> Document the assigned IP in `docs/ip-scheme.md`.

---

## Step 5 — Firewall (UFW)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 53    # DNS (Pi-hole)
sudo ufw allow 80    # Pi-hole web UI
sudo ufw allow 3000  # Grafana
sudo ufw allow 3001  # Uptime Kuma
sudo ufw allow 9443  # Portainer
sudo ufw enable
sudo ufw status
```

---

## Step 6 — Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Follow the auth link printed in the terminal. After joining the Tailscale network,
you can disconnect the monitor/keyboard and manage everything remotely.

---

## Step 7 — Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

Install Docker Compose plugin:
```bash
sudo apt install -y docker-compose-plugin
docker compose version
```

---

## Step 8 — Clone This Repo

```bash
git clone https://github.com/<your-username>/homelab.git ~/homelab
```

---

## Step 9 — Verify

```bash
docker run hello-world
```

If you see "Hello from Docker!" — you're done. Pi is ready for service deployment.

---

## Post-Setup Checklist
- [ ] Static IP assigned and documented in `docs/ip-scheme.md`
- [ ] SSH working from remote machine
- [ ] Tailscale connected
- [ ] Docker running
- [ ] Repo cloned to Pi
- [ ] Entry added to `docs/change-log.md`
