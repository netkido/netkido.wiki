[Español](Comando-netkido) · **English**

Run on the server as root (`sudo netkido …`). `netkido --help` and `netkido site --help` show the help.

The command's own messages are in Spanish; this page explains them.

`<site>` can be the name ("Madrid office"), its short form ("madrid-office") or its identifier.

## Sites

| Command | What it does |
|---|---|
| `netkido site add <name> <LAN> [--ports eth1,eth2] [--no-dhcp]` | Adds a site and prints its installer (single-use, 24 h). `<LAN>` is the site router's IP with its prefix: `192.168.10.1/24` |
| `netkido site list` | All sites: LAN, tunnel IP, status, agent version and ports |
| `netkido site show <site>` | All of a site's data, as JSON (no secrets), including the last error |
| `netkido site link <site>` | New installation link (reinstall or new machine) |
| `netkido site lan <site> <LAN>` | Changes the site's LAN |
| `netkido site ports <site> eth1,eth2` | Ports of the machine that make up the LAN (`-` for none) |
| `netkido site dhcp <site> on\|off` | Turns the LAN's DHCP server on or off |
| `netkido site disable <site>` | Takes the site off the network without deleting it |
| `netkido site enable <site>` | Brings it back |
| `netkido site remove <site>` | Deletes it |

### Site status

| Shown as | Meaning |
|---|---|
| pendiente de instalar | Added; the link has not been used yet |
| conectada | Contact in the last 3 minutes and configuration up to date |
| aplicando | Has a new configuration and has not yet confirmed applying it |
| error al aplicar | The site could not apply its configuration: `netkido site show <site>` shows the error |
| sin conexión | No contact for more than 3 minutes |
| desactivada | `netkido site disable` |

## Server

| Command | What it does |
|---|---|
| `netkido status` | Summary: sites, WireGuard tunnels and established BGP sessions |
| `netkido apply` | Re-applies the hub (WireGuard, FRR and nftables) from the sites |
| `netkido serve` | The HTTPS service (started by systemd: `systemctl status netkido`) |
| `netkido init --domain <name> [--wg-port 51820] [--dns 1.1.1.1,9.9.9.9]` | Creates or updates the state; used by `server/install.sh` |
| `netkido --version` | Version |

## Examples

```bash
# Two sites
sudo netkido site add "Madrid office" 192.168.10.1/24 --ports eth1
sudo netkido site add "Getafe warehouse" 192.168.20.1/24

# After installing Getafe, set its LAN ports
sudo netkido site ports "Getafe warehouse" enp2s0,enp3s0

# See how they're doing
sudo netkido site list
sudo netkido status
```
