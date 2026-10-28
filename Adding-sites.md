[Español](Alta-de-sedes) · **English**

Each site needs a Linux box acting as the **router of its local network**: the Netkido agent sets up the tunnel to the hub, the site LAN (`nklan` bridge), DHCP and the routes to the other sites on it.

## The site machine

- **OS:** Debian 12 or 13, Ubuntu 22.04 or 24.04, Armbian or Raspberry Pi OS, 64-bit (amd64 or arm64), with systemd.
- **Network ports:** ideally **two**: one to the site's Internet router (with a DHCP or static IP, the one holding the default route) and one (or more) for the Netkido LAN. The Internet port is never added to the LAN.
- **Internet access:** outbound access is enough; no open ports or static IP needed (works behind CG-NAT). It must reach the server on TCP 443 and UDP 51820 (or the port you chose).
- See [[Tested hardware]].

## Plan the LAN

- Each site has **its own private network**, not overlapping with the others or with `100.64.0.0/16` (the tunnel network). For example `192.168.10.0/24`, `192.168.20.0/24`…
- When adding the site you give the **IP the site router will have** on that LAN, with its prefix: `192.168.10.1/24`.
- The site's DHCP hands out the **upper half** of the subnet (in a /24, .128 to .254), with the router as gateway and the DNS servers you set on the server. Keep the lower half for static IPs.

## Add the site

On the server:

```bash
sudo netkido site add "Madrid office" 192.168.10.1/24 --ports eth1
```

- `--ports eth1,eth2`: interfaces of the site machine that make up the LAN. If you don't know their names yet, leave it out and add them after installing (the installer lists them).
- `--no-dhcp`: if the LAN already has its own DHCP server.

The command prints the site installer, **single-use and valid for 24 hours**:

```
curl -fsSL https://vpn.example.com/install/<link> | sudo bash
```

## Installing at the site

Run that command as root on the site machine (add `?lang=en` to the URL for English messages). The installer:

1. Installs WireGuard, FRR, nftables, Python 3 and dnsmasq.
2. Downloads the agent and checks its SHA-256.
3. Generates the site's WireGuard key and enrols with the server (the link is now used up).
4. Applies the configuration and starts the `netkido-agent` service.
5. Checks that the tunnel to the hub responds and lists the machine's interfaces.

If NetworkManager or systemd-networkd manage the interfaces (Armbian, Ubuntu), the agent tells them to stop managing the Netkido interfaces and the LAN ports.

## After installing

```bash
sudo netkido site ports "Madrid office" eth1,eth2   # LAN ports ("-" for none)
sudo netkido site list                              # status of all sites
```

On the site machine: `sudo netkido-agent status` and `journalctl -u netkido-agent -f`.

Changes (ports, LAN, DHCP) reach the site in under a minute.

## Reinstall, disable, remove

- **Reinstall** (new machine, reinstalled disk): `sudo netkido site link <site>` gives you a new link. When it is used, the site gets new keys and the old ones stop working.
- **Disable** (the site leaves the network but is not deleted): `sudo netkido site disable <site>`; to bring it back, `enable`.
- **Remove:** `sudo netkido site remove <site>`. The site machine is disconnected; uninstall the agent there if you wish (`systemctl disable --now netkido-agent netkido-dhcp`).

## Kernels without TCP MD5

Some SBC kernels are built without `CONFIG_TCP_MD5SIG`. The agent detects it and the server configures that site's BGP session without a password; the session still runs inside WireGuard, which authenticates the site. Nothing to do.
