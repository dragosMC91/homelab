# Homelab

Portable, modular homelab configuration running Docker containers on macOS (via OrbStack), Intel NUC, and Raspberry Pi — all packed into a desk-side mini rack.

Self-hosted everything: DNS ad-blocking, media streaming, photo management, NAS, and monitoring — no subscriptions, no cloud lock-in, no dependency on US services that can rug-pull pricing or access at any time. Your data stays on hardware you own.

Clone the repo, pick the services you need, and run `make up`.

## Table of Contents

- [The Rack](#the-rack)
- [Architecture](#architecture)
- [Services](#services)
- [Hosts](#hosts)
- [Tailscale Auth Key Setup](#tailscale-auth-key-setup)
- [Prerequisites](#prerequisites)
- [Quickstart (macOS)](#quickstart-macos)
- [Quickstart (Intel NUC)](#quickstart-intel-nuc)
- [Quickstart (Raspberry Pi 3B+ — pi-infra)](#quickstart-raspberry-pi-3b--pi-infra)
- [Usage](#usage)
- [Security](#security)
- [Maintenance](#maintenance)
  - [Updating services (per node)](#updating-services-per-node)
- [Adding a New Service](#adding-a-new-service)
- [3D Printed Parts](#3d-printed-parts)

## The Rack

A **GeeekPi DeskPi RackMate T1 Plus** mini rack housing all compute, storage, and networking in a compact desk-side form factor. Active cooling throughout with **ARCTIC P12 Pro PST** fans. Power distribution via **2x DIGITUS 4-Way Power Strip (1U)** mounted in the rear, alongside the MacBook cooling fan.

<p align="center">
  <img src="docs/images/homelab-front.jpeg" alt="Rack front view" width="220"/>
  &nbsp;&nbsp;
  <img src="docs/images/homelab-top.jpeg" alt="Rack back top" width="220"/>
  &nbsp;&nbsp;
  <img src="docs/images/homelab-back.jpeg" alt="Rack back view" width="220"/>
</p>

<p align="center">
  <img src="docs/images/internals-sketch.jpeg" alt="Rack internals diagram" width="700"/>
</p>

### Layer Breakdown

| Layer | Position | Contents |
|-------|----------|----------|
| **L0** | Bottom | 2x intake fans (base airflow) |
| **L1** | — | 2x HDDs (horizontal) + 1x vertical fan behind them; Penta SATA HAT with vertical SSDs beside the HDD cage |
| **L2** | — | 1x horizontal fan blowing down onto the Penta SATA HAT and SSDs |
| **L3** | — | Network switch + Noctua NA-FC1 fan controller |
| **L4** | — | Patch panel |
| **L5** | Top | Intel NUC 8 Pro |
| **Roof** | — | 1x intake fan blowing down onto the NUC |
| **Back wall** | — | MacBook Pro M1 (clamshell) + 1x fan blowing directly onto it from inside the rack |

An **Eaton Ellipse PRO** UPS sits beside the rack for power protection.

## Architecture

```
homelab/
  Makefile                          # Orchestration layer (make up, make down, etc.)
  scripts/
    setup-nuc.sh                    # Intel NUC first-time setup (Docker, VA-API, hostname)
    setup-pi.sh                     # Raspberry Pi first-time setup (Docker, hostname)
  services/
    adguard-home/docker-compose.yml # Network-wide DNS ad blocker
    tailscale/docker-compose.yml    # Mesh VPN for secure remote access
    uptime-kuma/docker-compose.yml  # Uptime monitoring dashboard
```

All services that expose ports share an external Docker network (`homelab`) so they can communicate with each other. Tailscale uses `network_mode: host` for subnet routing and is excluded from the shared network.

Each service is fully self-contained in its own directory with its own compose file, `.env.example`, `.gitignore`, and `data/` directory for persistent volumes.

## Services

| Service | Description | Ports | Host | Docs |
|---------|-------------|-------|------|------|
| **AdGuard Home** | Network-wide DNS ad blocker (web UI Tailscale-only) | `53` (DNS) / `5353` (macOS), `3000` (Web UI) | `pi-infra` | [adguard-home](services/adguard-home/) |
| **Tailscale** | Mesh VPN / secure remote access | Host networking | All nodes | [tailscale](services/tailscale/) |
| **Jellyfin** | Media streaming server (HW transcoding) | `8096` (Web UI), `7359/udp` (discovery) | `nuc` | [jellyfin](services/jellyfin/) |
| **Immich** | Self-hosted photo & video management | `2283` (Web UI) | MacBook Pro M1 | [immich](services/immich/) |
| **Filebrowser** | Web-based file manager (Tailscale-only) | `8082` | `dragospi5` | [filebrowser](services/filebrowser/) |
| ***arr* stack** | Prowlarr, Radarr, Sonarr, Bazarr, Seerr, qBittorrent (admin web UIs Tailscale-only) | `9696`, `7878`, `8989`, `6767`, `5055`, `8083` | `dragospi5` | [arr-stack](services/arr-stack/) |
| **Recyclarr** | Syncs quality profiles, size limits and custom formats into Radarr and Sonarr | None published | `dragospi5` | [recyclarr](services/recyclarr/) |
| **Uptime Kuma** | Uptime monitoring dashboard (Tailscale-only) | `3001` (Web UI) | `nuc` | [uptime-kuma](services/uptime-kuma/) |

## Hosts

| Host | Hardware | OS | Services | Hostname |
|------|----------|----|----------|----------|
| Raspberry Pi 3B+ | 1GB RAM | RPi OS Lite 64-bit | AdGuard Home, Tailscale | `pi-infra` |
| Raspberry Pi 3B+ (backup) | 1GB RAM | RPi OS Lite 64-bit | AdGuard Home (DNS backup), Tailscale | — |
| Intel NUC 8 Pro | i3-8145U, 16GB RAM | Ubuntu Server 24.04 LTS | Jellyfin, Uptime Kuma, Tailscale | `nuc` |
| Raspberry Pi 5 | 4GB RAM, Penta SATA HAT | RPi OS Lite 64-bit | NAS (Samba/NFS), *arr stack, Tailscale | `dragospi5` |
| MacBook Pro M1 | 32GB RAM | macOS (OrbStack) | Immich, Tailscale | — |
| Mac Mini 2018 | Intel i5, 8GB RAM | — | Backup homelab device, Tailscale | — |

Tailscale runs on every node for secure remote access. AdGuard Home is configured as the Tailscale DNS server so all remote devices (phone, laptop) get network-wide ad-blocking; a second Pi 3B+ runs AdGuard Home as a DNS backup.

## Tailscale Auth Key Setup

Each server joins the tailnet once with its own single-use auth key (`TS_AUTHKEY`). After that it stays logged in through its state in `services/tailscale/data/`, and the key is cleared from `.env`.

### Generate a key (one per node)

1. Go to [Tailscale Admin > Settings > Keys](https://login.tailscale.com/admin/settings/keys)
2. Click **Generate auth key...**
3. Configure these settings:
   - **Reusable** — off. The key adds one device, so a leaked `.env` can't add more.
   - **Expiration** — 1 day. You use it within minutes.
   - **Ephemeral** — off. Tailscale deletes ephemeral devices soon after they go offline, so a server that is down for a while would drop out of the tailnet and come back with a new IP.
   - **Tags** — on, with the node's role tag (`tag:dns`, `tag:nas` or `tag:media`). The node joins as that tag, not as your user: it gets its role's rules from the tailnet policy, and its login never expires.
4. Copy the key (starts with `tskey-auth-`)

### Use the key

```bash
# services/tailscale/.env on the joining node
TS_AUTHKEY=tskey-auth-kXXXXXXXXXXXXXXXXXX
make up-tailscale
```

Once the node appears under Admin > Machines with its tag, clear the key and recreate the container:

```bash
sed -i 's/^TS_AUTHKEY=.*/TS_AUTHKEY=/' services/tailscale/.env
make up-tailscale
docker exec tailscale env | grep TS_AUTHKEY     # TS_AUTHKEY= (empty)
```

### Key lifecycle

- The key is used only on **first join** (or after `services/tailscale/data/` is wiped). Restarts and upgrades use the stored state.
- If `data/` is lost, generate a new key the same way.
- To re-enroll a node, stop its container and remove it under Machines first, so its name and IP are free. Join with a new key, then restore the old IP under Machines → ⋯ → **Edit machine IPv4**. Other config points at these IPs: the tailnet DNS nameserver, `TAILSCALE_IP` (FileBrowser, arr stack, Uptime Kuma), `ADGUARD_BIND_IP` and the node's firewall rule ([docs/security.md](docs/security.md#tailscale-only-web-uis-setup-per-node)).

## Prerequisites

All hosts need **Git**, **Docker** (with Compose), and **Make**. You also need a free [Tailscale](https://tailscale.com/) account for the mesh VPN.

| Host | OS | Extra Requirements |
|------|----|--------------------|
| MacBook Pro M1 | macOS + [OrbStack](https://orbstack.dev/) | [Homebrew](https://brew.sh/) |
| Intel NUC 8 Pro | Ubuntu Server 24.04 LTS | Intel VA-API drivers (installed by `setup-nuc.sh`) |
| Raspberry Pi 3B+ | RPi OS Lite 64-bit | SD card, cgroup memory limits enabled |
| Raspberry Pi 5 | RPi OS Lite 64-bit | Penta SATA HAT for NAS drives |

## Quickstart (macOS)

### 1. Install OrbStack

[OrbStack](https://orbstack.dev/) is the Docker runtime used on the MacBook Pro M1 — lighter and faster than Docker Desktop.

```bash
brew install orbstack
open -a OrbStack
```

OrbStack ships with `docker` and `docker compose` CLIs.

### 2. Clone and set up

```bash
brew install gitleaks          # secret scanner the git hooks need (Linux: apt install gitleaks)
git clone https://github.com/<your-username>/homelab.git
cd homelab
make setup
```

This creates the shared Docker network, copies `.env.example` to `.env` in each service directory, and turns on the repo's git hooks. The hooks scan every commit and push for secrets with gitleaks, and refuse to run without it.

### 3. Configure

Edit the `.env` file in each service directory you want to run. At minimum:

- **Tailscale**: set `TS_AUTHKEY` in `services/tailscale/.env` (get a key from [Tailscale Admin](https://login.tailscale.com/admin/settings/keys))
- **AdGuard Home**: set `HOST_DNS_PORT=5353` in `services/adguard-home/.env` (macOS mDNSResponder occupies port 53)
- **Web UIs**: set `TAILSCALE_IP` in the arr-stack, Uptime Kuma and FileBrowser `.env` files, and `ADGUARD_BIND_IP` in AdGuard's, to this host's Tailscale IP (`tailscale ip -4`). These services refuse to start without it, because their web UIs publish on Tailscale only

### 4. Start services

```bash
# Start everything
make up

# Or start individual services
make up-adguard-home
make up-tailscale
make up-uptime-kuma
```

## Quickstart (Intel NUC)

### 1. Install Ubuntu Server

Download [Ubuntu Server 24.04 LTS](https://ubuntu.com/download/server) and flash it onto a USB stick. Boot the NUC from it and install to the internal drive.

During installation:
- Enable OpenSSH server
- Set hostname to `nuc`
- Set username and password
- Set timezone to `Europe/Bucharest`

### 2. SSH in and clone

```bash
ssh <your-user>@nuc.local
git clone https://github.com/<your-username>/homelab.git
cd homelab
```

### 3. Run the setup script

```bash
./scripts/setup-nuc.sh --hostname nuc
```

This sets the hostname, installs Intel VA-API drivers (for Jellyfin hardware transcoding), installs Docker, creates the Docker network, and copies `.env.example` files.

Log out and back in after setup so the `docker` group takes effect.

### 4. Verify hardware transcoding

```bash
vainfo
```

You should see VA-API profiles listed (H264, HEVC, VP9). Also confirm `/dev/dri/renderD128` exists -- Jellyfin needs this device passed through for HW transcoding.

### 5. Set a static IP

Assign a static IP to the NUC via your router's DHCP reservation (bind the NUC's MAC address to a fixed IP).

### 6. Configure and start

```bash
# Set Tailscale auth key and hostname
nano services/tailscale/.env
# TS_AUTHKEY=tskey-auth-...   (single-use tagged key, see Tailscale Auth Key Setup)
# TS_HOSTNAME=nuc

# Start Tailscale, then bind Uptime Kuma to this node's tailnet IP
make up-tailscale
docker exec tailscale tailscale ip -4    # set as TAILSCALE_IP in services/uptime-kuma/.env
make up-uptime-kuma
make up-jellyfin       # Once Jellyfin service is added
```

The first time a node runs a service that publishes on its Tailscale IP, do the one-time node steps in [docs/security.md](docs/security.md#tailscale-only-web-uis-setup-per-node) before `make up-<svc>`: a sysctl and a firewall rule. Without the sysctl, those containers stay down after a reboot.

## Quickstart (Raspberry Pi 3B+ — pi-infra)

This is the first node to deploy. It runs AdGuard Home (DNS ad-blocker) and Tailscale (VPN).

### 1. Flash the SD card

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to flash **Raspberry Pi OS Lite (64-bit)** onto the SD card.

In Imager's advanced settings (gear icon):
- Enable SSH
- Set hostname to `pi-infra`
- Set username and password
- Configure Wi-Fi (if not using Ethernet)
- Set timezone to `Europe/Bucharest`

### 2. Boot and connect

Insert the SD card, power on, and SSH in:

```bash
ssh <your-user>@pi-infra.local
```

### 3. Clone and run the setup script

```bash
git clone https://github.com/<your-username>/homelab.git
cd homelab
./scripts/setup-pi.sh --hostname pi-infra
```

This sets the hostname, configures 2GB swap, installs Docker, frees port 53 for AdGuard Home, creates the Docker network, and copies `.env.example` files.

Log out and back in after setup so the `docker` group takes effect.

### 4. Enable cgroup memory limits

Raspberry Pi OS does not enable cgroup memory accounting by default. Without this, Docker cannot enforce container memory limits (`mem_limit` / `deploy.resources.limits.memory`) and will log warnings on `docker compose up`.

Append these parameters to the **existing single line** in `/boot/firmware/cmdline.txt`:

```
cgroup_enable=memory cgroup_memory=1
```

Then reboot:

```bash
sudo reboot
```

Verify after reboot:

```bash
docker info | grep -i cgroup
# Should show: Cgroup Version: 2 (or 1) without warnings
```

> **Note:** This applies to all Raspberry Pi nodes (pi-infra, pi-nas). Without it, containers still run but are not memory-capped — risky on low-RAM Pis.

### 5. Set a static IP

Assign a static IP to the Pi via your router's DHCP reservation (bind the Pi's MAC address to a fixed IP). LAN clients that opt into AdGuard point at this IP, so it must not change.

All Pis should use Ethernet and disable WiFi to avoid dual-interface issues (the router may show stale DHCP entries from the WiFi interface):
```bash
echo "dtoverlay=disable-wifi" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

### 6. Configure and start

```bash
# Set Tailscale auth key and hostname
nano services/tailscale/.env
# TS_AUTHKEY=tskey-auth-...   (single-use tagged key, see Tailscale Auth Key Setup)
# TS_HOSTNAME=pi-infra

# Start Tailscale first, then bind AdGuard's admin pages to this node's tailnet IP
make up-tailscale
docker exec tailscale tailscale ip -4    # set as ADGUARD_BIND_IP in services/adguard-home/.env
make up-adguard-home
```

The first time a node runs a service that publishes on its Tailscale IP, do the one-time node steps in [docs/security.md](docs/security.md#tailscale-only-web-uis-setup-per-node) before `make up-<svc>`: a sysctl and a firewall rule. Without the sysctl, AdGuard, DNS included, stays down after a reboot.

### 7. Configure AdGuard Home

From a device on your tailnet, open `http://<pi-tailscale-ip>:3000` and complete the setup wizard.

### 8. Keep the router on public DNS

AdGuard is opt-in, not network-wide: the router's DHCP hands out public resolvers (`1.1.1.1`, `8.8.8.8`), so LAN devices bypass AdGuard by default. A device gets AdGuard by enabling Tailscale (step 9). To opt in a LAN device without Tailscale, set its DNS to the Pi's static IP manually.

### 9. Configure Tailscale DNS (remote ad-blocking)

In the [Tailscale admin console](https://login.tailscale.com/admin/dns):
1. Add a **Global Nameserver** — enter the Pi's Tailscale IP (find it with `tailscale ip -4` on the Pi)
2. Enable **Override local DNS** so all Tailscale-connected devices use AdGuard
3. Now when you connect via Tailscale on your iPhone/laptop, DNS queries go through AdGuard — ad-blocking everywhere

## Usage

```bash
make help             # Show all available commands

# All services
make up               # Start all services
make down             # Stop all services
make restart          # Restart all services
make pull             # Pull latest images
make status           # Show running containers

# Individual services
make up-adguard-home  # Start AdGuard Home
make down-adguard-home
make logs-adguard-home
make restart-adguard-home

make up-tailscale
make up-uptime-kuma
# ... same pattern for all services
```

## Security

Hardening measures in place (network edge, Tailscale, SSH, app auth, pinned images, secret scanning) and how to verify each are logged in [docs/security.md](docs/security.md). On every clone you commit from, install gitleaks and run `make setup` (or `make hooks`). That turns on two git hooks: `pre-commit` scans staged changes, and `pre-push` scans every commit being pushed, including ones made with `--no-verify`. Both fail with an explicit error if gitleaks is missing.

## Maintenance

### Updating services (per node)

Run on each node, in the reboot order under [OS upgrades](#os-upgrades-apt-and-reboots). Connect over the LAN IP, not the tailnet IP — updating the Tailscale container or Docker Engine drops tailnet sessions.

```bash
ssh -t <user>@<lan-ip> tmux new -A -s upd     # survives a dropped connection; re-run to reattach (Pis: sudo apt install tmux once)
sudo apt update && sudo apt full-upgrade -y   # OS, kernel, Docker Engine
cd ~/homelab && git pull                      # picks up bumped image tags
make pull-<svc> && make up-<svc>              # once per service on this node; only changed containers restart
docker image prune -f                         # drop superseded images
```

Then check whether a reboot is needed (see below) and confirm `make status` shows every container `healthy`.

Stick to the per-service targets: `make pull`, `make up` and `make restart` act on every directory under `services/`, so on a single node they also start services that belong on other nodes.

### View logs

```bash
make logs-adguard-home
make logs-uptime-kuma
```

### Full cleanup

```bash
make clean            # Stop all services and remove the homelab network
```

### OS upgrades (apt) and reboots

```bash
sudo apt update && sudo apt full-upgrade -y
```

`/var/run/reboot-required` is **not** created on Raspberry Pi OS, so compare the running kernel to the installed one instead:

```bash
uname -r          # running
ls /lib/modules   # installed — if a newer version is listed, reboot
```

Before rebooting a Pi, confirm the boot partition is consistent (a mismatch here leaves the Pi unreachable at an `(initramfs)` shell). The boot files are `kernel_2712.img` and `initramfs_2712` on the Pi 5, and `kernel8.img` and `initramfs8` on a Pi 3B+. The commands below use the Pi 5 names:

```bash
uptime -s; ls -l --time-style=long-iso /boot/firmware/config.txt /boot/firmware/kernel_2712.img /boot/firmware/initramfs_2712
grep -n '^initramfs' /boot/firmware/config.txt     # must print nothing — auto_initramfs=1 handles it
uname -r; ls /lib/modules                          # running kernel, then installed ones
lsinitramfs /boot/firmware/initramfs_2712 | grep -oE 'lib/modules/[^/]+' | sort -u   # must be the newest installed version of this board's flavour (-2712 or -v8)
lsinitramfs /boot/firmware/initramfs_2712 | grep ahci                              # Pi 5 only: ahci.ko and libahci.ko must be listed
cmp /boot/vmlinuz-<newest> /boot/firmware/kernel_2712.img && echo SAME             # the copy on the SD card is complete
cmp /boot/initrd.img-<newest> /boot/firmware/initramfs_2712 && echo SAME
```

If every boot file is older than the `uptime -s` time, nothing changed since the last successful boot. Name the board's file explicitly: a wildcard (`initramfs*`) only inspects the first match, and piping the listing into `grep -m1` prints a harmless `unmkinitramfs: ... failed` because it is cut short.

If `uname -r` is older than the newest installed kernel, the reboot starts a kernel this Pi has never run. Before that reboot, copy the running pair onto the SD card under names the firmware ignores:

```bash
sudo cp /boot/vmlinuz-$(uname -r) /boot/firmware/backup-kernel_2712.img
sudo cp /boot/initrd.img-$(uname -r) /boot/firmware/backup-initramfs_2712
sync
```

If the Pi does not come back, put the SD card in another machine, rename `kernel_2712.img` and `initramfs_2712` out of the way, rename the two `backup-` files to those names, and boot. This fallback has not been exercised yet.

Containers restart on their own after a reboot (`restart: unless-stopped`) — no `make up` needed. Afterwards run `make status` and `sudo iptables -S DOCKER-USER`: every container must be up and the firewall rule from [docs/security.md](docs/security.md#tailscale-only-web-uis-setup-per-node) must be listed. Reboot order: `dragospi5` (NAS) first, then `nuc`, then the two DNS Pis one at a time, verifying `dig @<pi-ip> example.com` answers before doing the next.

> **Pi 5 (`dragospi5`) gotcha:** root is on an SSD behind the Penta SATA HAT, so the initramfs must carry the AHCI modules. A manual `initramfs <file> followkernel` line in `config.txt` pins a file that never gets regenerated; the next kernel upgrade then boots with stale modules and fails with `ALERT! PARTUUID=... does not exist`. Never add that line — `auto_initramfs=1` plus `update-initramfs` keeps `initramfs_2712` in sync (see step 6 in `scripts/setup-pi-nas.sh`). Recovery: mount the SD card on another machine, check `initramfs_2712` is as new as `kernel_2712.img`, and remove the manual line.

## Adding a New Service

1. Create a new directory under `services/`:
   ```
   services/my-service/
     docker-compose.yml
     .env.example
     .gitignore
     data/.gitkeep
   ```

2. In the compose file, use the shared `homelab` network:
   ```yaml
   networks:
     homelab:
       external: true
   ```

3. Add a `.gitignore` to exclude `data/*` and `.env`, keeping `!data/.gitkeep`.

4. The Makefile auto-discovers services -- no changes needed. Just run:
   ```bash
   make setup
   make up-my-service
   ```

## 3D Printed Parts

Custom 3D-printed mounts and adapters for the rack live in [`3d-prints/`](3d-prints/). STL files are ready to slice and print.

| Part | STL | Description |
|------|-----|-------------|
| NAS 5U Slot | [`nas_slot_5u.stl`](3d-prints/nas_slot_5u.stl) | 5U caddy holding the HDDs, Penta SATA HAT, and vertical fan (L1) |
| Switch + Fan Controller Mount | [`TL-SG108+NA-FC1-v6.stl`](3d-prints/TL-SG108+NA-FC1-v6.stl) | Combined mount for the TP-Link TL-SG108 switch and Noctua NA-FC1 (L3) |
| 120mm Fan Rackmount | [`10-Inch-120mm-Fan-Rackmount.stl`](3d-prints/10-Inch-120mm-Fan-Rackmount.stl) | 10-inch rack panel with 120mm fan cutout (L2 horizontal fan) |
| Back Exhaust Fan Mount | [`120mm_back_exhaust.stl`](3d-prints/120mm_back_exhaust.stl) | Rear 120mm fan mount for MacBook cooling (back wall) |
| Dual Laptop Bracket (Left) | [`DualLaptopBracket-L.stl`](3d-prints/DualLaptopBracket-L.stl) | Left bracket for the clamshell MacBook mount |
| Dual Laptop Bracket (Right) | [`DualLaptopBracket-R.stl`](3d-prints/DualLaptopBracket-R.stl) | Right bracket for the clamshell MacBook mount |

### Reference Designs

Starting points used for some of the custom parts above:

- [Dual Laptop Stand](https://www.thingiverse.com/thing:4230307) — base design for the MacBook clamshell brackets
- [Blank 10-inch Rack 3U Plate](https://www.printables.com/model/1629106-blank-10-inch-rack-3u-plate-fits-core-one) — blank plate used as a starting template
- [10-inch Rack 1U 120mm Fan Mount](https://makerworld.com/en/models/1962259-10-inch-rack-1u-120mm-fan-mount#profileId-2109254) — fan mount panel reference
- [Customizable Fan Mount Plates for 10-inch Rack](https://makerworld.com/en/models/1878745-customizable-fan-mount-plates-for-10-inch-rack#profileId-2086173) — parametric fan mount reference
