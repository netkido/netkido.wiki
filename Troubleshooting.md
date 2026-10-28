[Español](Solución-de-problemas) · **English**

First of all: `sudo netkido site list` on the server and `sudo netkido-agent status` at the site. If you open a question in Discussions, include the logs too, **without keys, secrets or public IPs**.

| Where | Logs |
|---|---|
| Server | `journalctl -u netkido -n 100`, `journalctl -u frr -n 100`, `sudo netkido status` |
| Site | `journalctl -u netkido-agent -n 100`, `journalctl -u frr -n 100` |

## Server installation

**The certificate cannot be obtained**
- Check that the name points to the server: `dig +short vpn.example.com`.
- Port **80/TCP** must also be open in the provider's firewall (Let's Encrypt checks through it).

**`https://NAME/up` does not respond**
- `systemctl status netkido` and `journalctl -u netkido -n 50`.
- Port 443 open at the provider.

## Site installation

**"El enlace de instalación no es válido, ha caducado o ya se usó"** (the installation link is invalid, expired or already used)
Links work once and for 24 hours. Generate another: `sudo netkido site link <site>`.

**`curl` fails with a certificate error**
The site's clock is wrong (`timedatectl`) or the server has no valid certificate for that name.

## The tunnel does not come up

At the site:
```bash
sudo wg show nk0          # recent "latest handshake" = tunnel up
ping -c3 100.64.0.1
```
- **No handshake:** the site cannot reach the server's UDP port. Open that port at the server's provider; some site networks block UDP or unusual ports: reinstall the server with `WG_PORT=53` or `WG_PORT=443`.
- On the server: `sudo wg show wg0` must list the site as a *peer*. If it doesn't: `sudo netkido apply`.

## BGP is not established

```bash
sudo vtysh -c "show daemons"            # bgpd must be listed
sudo vtysh -c "show bgp summary"        # neighbour 100.64.0.1 "Established" (site)
```
- **`bgpd` is not listed:** `sudo systemctl restart frr` (with `bgpd=yes` in `/etc/frr/daemons`). The agent tries this on its own.
- **FRR log shows "Unable to set TCP MD5 option":** kernel without TCP MD5. The agent detects it and the server removes that site's password on the next contact (a minute or two). If not, restart the agent: `sudo systemctl restart netkido-agent`.
- On the server: `sudo vtysh -c "show bgp l2vpn evpn summary"`.

## Sites cannot reach each other

```bash
sudo vtysh -c "show bgp l2vpn evpn route type prefix"     # do the other LANs arrive?
ip route show vrf TENANT-1                                 # VRF routes at the site
```
- **A site's LAN does not arrive:** check that its LAN ports are configured (`netkido site ports`) and have link (`ip -br link`). With no ports or devices connected, the bridge may not be up.
- **Overlapping LANs:** two sites cannot use the same network; use `netkido site lan` to change it.
- **LAN devices** must use the site router as their gateway (Netkido's DHCP does this) or, if they have another one, a route to the other LANs through it.
- A firewall on the devices themselves (Windows, for instance) may block ping from other networks.

## LAN devices do not get an IP

- `netkido site show <site>`: `dhcp` must be `true`; if not, `sudo netkido site dhcp <site> on`.
- At the site: `systemctl status netkido-dhcp`.
- If there is another DHCP server on that LAN (the ISP router), remove it or use `--no-dhcp`.

## Pages don't load between sites, but ping works

An MTU problem. Check from the site:
```bash
ping -M do -s 1342 -c3 100.64.0.1     # must get replies
```
If it fails, something on the path has a smaller MTU than usual (PPPoE, ISP tunnels). Open a question in Discussions with the result.

## The site shows "sin conexión" (offline) but works

The agent cannot talk to `https://NAME` (the network keeps working with the last configuration):
- `journalctl -u netkido-agent -n 50` at the site.
- **401 errors:** the site's or the server's clock is more than 5 minutes off. Enable NTP (`timedatectl set-ntp true`).
- **403 error ("Sede desactivada", site disabled):** `sudo netkido site enable <site>`.

## None of the above

Ask in [Discussions → Q&A](https://github.com/netkido/netkido/discussions/categories/q-a) or, if it's a reproducible bug, open an [issue](https://github.com/netkido/netkido/issues/new/choose).
