**Español** · [English](Adding-sites)

Cada sede necesita un equipo Linux que haga de **router de su red local**: el agente de Netkido monta en él el túnel con el hub, la LAN de la sede (puente `nklan`), el DHCP y las rutas hacia las demás sedes.

## El equipo de la sede

- **Sistema:** Debian 12 o 13, Ubuntu 22.04 o 24.04, Armbian o Raspberry Pi OS, de 64 bits (amd64 o arm64), con systemd.
- **Puertos de red:** lo ideal son **dos**: uno hacia el router de Internet de la sede (con IP por DHCP o fija, el que tenga la ruta por defecto) y otro (o varios) para la LAN de Netkido. El puerto de Internet nunca se mete en la LAN.
- **Salida a Internet:** basta con que pueda salir; no hace falta abrir puertos ni IP fija (funciona con CG-NAT). Tiene que llegar al servidor por TCP 443 y UDP 51820 (o el puerto que elegiste).
- Ver [[Equipos probados]].

## Planificar la LAN

- Cada sede tiene **su propia red privada**, sin solaparse con las demás ni con `100.64.0.0/16` (la red de túneles). Por ejemplo `192.168.10.0/24`, `192.168.20.0/24`…
- Al dar de alta se indica la **IP que tendrá el router de la sede** en esa LAN, con su prefijo: `192.168.10.1/24`.
- El DHCP de la sede reparte la **mitad alta** de la subred (en una /24, de .128 a .254) con el router como puerta de enlace y los DNS que configuraste en el servidor. Deja la mitad baja para IP fijas.

## Alta

En el servidor:

```bash
sudo netkido site add "Oficina Madrid" 192.168.10.1/24 --ports eth1
```

- `--ports eth1,eth2`: interfaces del equipo de la sede que forman la LAN. Si aún no sabes cómo se llaman, omítelo y añádelas después de instalar (el instalador las muestra).
- `--no-dhcp`: si la LAN ya tiene su propio servidor DHCP.

El comando muestra el instalador de la sede, **de un solo uso y válido 24 horas**:

```
curl -fsSL https://vpn.example.com/install/<enlace> | sudo bash
```

## Instalación en la sede

Ejecuta ese comando como root en el equipo de la sede (añade `?lang=en` a la URL para los mensajes en inglés). El instalador:

1. Instala WireGuard, FRR, nftables, Python 3 y dnsmasq.
2. Descarga el agente y comprueba su SHA-256.
3. Genera la clave WireGuard de la sede y se inscribe en el servidor (el enlace queda gastado).
4. Aplica la configuración y arranca el servicio `netkido-agent`.
5. Comprueba que el túnel con el hub responde y muestra las interfaces del equipo.

Si NetworkManager o systemd-networkd gestionan las interfaces (Armbian, Ubuntu), el agente les pide que dejen de gestionar las de Netkido y los puertos de la LAN.

## Después de instalar

```bash
sudo netkido site ports "Oficina Madrid" eth1,eth2   # puertos de la LAN («-» para ninguno)
sudo netkido site list                               # estado de todas las sedes
```

En el equipo de la sede: `sudo netkido-agent status` y `journalctl -u netkido-agent -f`.

Los cambios (puertos, LAN, DHCP) llegan a la sede en menos de un minuto.

## Reinstalar, desactivar, borrar

- **Reinstalar** (equipo nuevo, disco reinstalado): `sudo netkido site link <sede>` da un enlace nuevo. Al usarlo, la sede recibe claves nuevas y las anteriores dejan de valer.
- **Desactivar** (la sede sale de la red, sin borrarla): `sudo netkido site disable <sede>`; para volver, `enable`.
- **Borrar:** `sudo netkido site remove <sede>`. El equipo de la sede deja de estar conectado; desinstala el agente allí si quieres (`systemctl disable --now netkido-agent netkido-dhcp`).

## Kernels sin TCP MD5

Algunos kernels de placas SBC vienen sin `CONFIG_TCP_MD5SIG`. El agente lo detecta y el servidor configura la sesión BGP de esa sede sin contraseña; la sesión sigue dentro de WireGuard, que autentica la sede. No hay que hacer nada.
