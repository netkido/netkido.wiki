[Español](Instalación-del-servidor) · **English**

The server is the **hub**: every site connects to it over WireGuard, and it distributes routes between them with BGP EVPN. It also runs an HTTPS service (`netkido serve`) to install and manage the sites. There is no web dashboard: everything is done with the [[Netkido command]].

## Requirements

| | |
|---|---|
| **OS** | Debian 12 or 13, Ubuntu 22.04 or 24.04 (amd64 or arm64) |
| **Machine** | 1 vCPU and 1 GB of RAM are enough for dozens of sites; throughput depends on the CPU (WireGuard) |
| **Network** | Static public IP (IPv4) |
| **DNS** | A name (e.g. `vpn.example.com`) with an **A** record pointing to that IP |
| **Inbound ports** | 22/TCP (SSH), 80/TCP (certificate), 443/TCP (site service), 51820/UDP (WireGuard) |

If your provider has its own firewall (Oracle Cloud, AWS, Azure, Hetzner…), open those ports there as well as in the system firewall.

> **Choose the name carefully.** The certificate is issued for that name, and the sites use it to find the hub (`https://NAME` and `NAME:51820`). If you change it later, sites that are already installed will have to be reinstalled.

## Install

```bash
git clone https://github.com/netkido/netkido.git
cd netkido
sudo DOMAIN=vpn.example.com EMAIL=admin@example.com ./server/install.sh
```

Or from a published version (*Releases* tab): download `netkido-X.Y.Z.tar.gz`, check its SHA-256 and run `server/install.sh` from the extracted folder.

### Variables

| Variable | Default | Purpose |
|---|---|---|
| `DOMAIN` | *(required)* | Server name; certificate and hub address |
| `EMAIL` | *(required)* | Let's Encrypt notices |
| `WG_PORT` | `51820` | WireGuard UDP port. If sites are on networks that block unusual ports, try `53` or `443` (UDP) |
| `DNS` | `1.1.1.1,9.9.9.9` | DNS servers that the sites' DHCP hands out to devices on their LANs |
| `FIREWALL` | `yes` | `no` if you manage the server firewall yourself |
| `CERT` | `letsencrypt` | `existing` if there is already a certificate in `/etc/letsencrypt/live/DOMAIN` |

## What it installs

- **Packages:** WireGuard, FRR (official FRR repository), nftables, Python 3, certbot.
- **Hub:** `wg0` interface (100.64.0.1/16), FRR with `bgpd`, and `netkido-hub-apply`, which generates the WireGuard, FRR and isolation (nftables) configuration from the registered sites.
- **`netkido` service** (user `netkido`, port 443): one-time installer, site enrolment and agent API. It can only apply the hub through `sudo netkido-hub-apply`.
- **Let's Encrypt certificate**, renewed automatically (on renewal it is copied and the service restarted).
- **Inbound firewall** (`netkido-firewall`): SSH (rate-limited), 80, 443 and the WireGuard port.
- **`netkido-hub-restore`:** re-applies the hub at boot.

| Path | Contents |
|---|---|
| `/var/lib/netkido/state.json` | Sites, their secrets and the BGP password (**back it up**) |
| `/etc/netkido/wg0.key` | Hub private key (**back it up**) |
| `/etc/netkido/hub.conf` | Local hub settings (port, MTU) |
| `/etc/netkido/tls/` | Copy of the certificate for the service |
| `/usr/local/sbin/netkido`, `/usr/local/sbin/netkido-hub-apply` | Command and hub applier |
| `/usr/local/lib/netkido/` | Agent and installer served to the sites |

## Check

```bash
curl -s https://vpn.example.com/up          # {"ok": true, "service": "netkido", ...}
sudo systemctl status netkido wg-quick@wg0 frr
sudo netkido status
```

## Backups

Keep `/var/lib/netkido/state.json` and `/etc/netkido/` off the server (they contain secrets: encrypt them). To restore on a new server with the **same name**: install, stop the service (`systemctl stop netkido`), restore those files, run `sudo netkido apply` and start the service. The sites reconnect on their own, because the hub key has not changed.

## Update

```bash
cd netkido && git pull          # or extract the new version
sudo DOMAIN=vpn.example.com EMAIL=admin@example.com ./server/install.sh
```

The script can be run again safely: it does not change keys or sites. If the new version ships a new agent, the sites update themselves on their next contact (within a minute).

Next step: [[Adding sites]].
