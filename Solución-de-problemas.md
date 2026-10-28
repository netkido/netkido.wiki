**Español** · [English](Troubleshooting)

Antes de nada: `sudo netkido site list` en el servidor y `sudo netkido-agent status` en la sede. Si abres una pregunta en Discussions, pega también los logs **sin claves, secretos ni IP públicas**.

| Dónde | Logs |
|---|---|
| Servidor | `journalctl -u netkido -n 100`, `journalctl -u frr -n 100`, `sudo netkido status` |
| Sede | `journalctl -u netkido-agent -n 100`, `journalctl -u frr -n 100` |

## Instalación del servidor

**No se obtiene el certificado**
- Comprueba que el nombre apunta al servidor: `dig +short vpn.example.com`.
- El puerto **80/TCP** tiene que estar abierto también en el cortafuegos del proveedor (Let's Encrypt comprueba por ahí).

**`https://NOMBRE/up` no responde**
- `systemctl status netkido` y `journalctl -u netkido -n 50`.
- Puerto 443 abierto en el proveedor.

## Instalación de la sede

**«El enlace de instalación no es válido, ha caducado o ya se usó»**
Los enlaces sirven una vez y durante 24 horas. Genera otro: `sudo netkido site link <sede>`.

**`curl` falla con un error de certificado**
La hora de la sede está mal (`timedatectl`) o el servidor no tiene un certificado válido para ese nombre.

## El túnel no sube

En la sede:
```bash
sudo wg show nk0          # «latest handshake» reciente = túnel arriba
ping -c3 100.64.0.1
```
- **Sin handshake:** la sede no llega al puerto UDP del servidor. Abre ese puerto en el proveedor del servidor; algunas redes de sede bloquean UDP o puertos raros: reinstala el servidor con `WG_PORT=53` o `WG_PORT=443`.
- En el servidor: `sudo wg show wg0` tiene que mostrar la sede como *peer*. Si no aparece: `sudo netkido apply`.

## BGP no se establece

```bash
sudo vtysh -c "show daemons"            # tiene que aparecer bgpd
sudo vtysh -c "show bgp summary"        # el vecino 100.64.0.1 en «Established» (sede)
```
- **No aparece `bgpd`:** `sudo systemctl restart frr` (con `bgpd=yes` en `/etc/frr/daemons`). El agente lo intenta solo.
- **En el log de FRR, «Unable to set TCP MD5 option»:** kernel sin TCP MD5. El agente lo detecta y el servidor quita la contraseña de esa sede en el siguiente contacto (un minuto o dos). Si no, reinicia el agente: `sudo systemctl restart netkido-agent`.
- En el servidor: `sudo vtysh -c "show bgp l2vpn evpn summary"`.

## Las sedes no se ven entre sí

```bash
sudo vtysh -c "show bgp l2vpn evpn route type prefix"     # ¿llegan las LAN de las demás?
ip route show vrf TENANT-1                                 # rutas de la VRF en la sede
```
- **No llega la LAN de una sede:** comprueba que sus puertos LAN están configurados (`netkido site ports`) y con enlace (`ip -br link`). Sin puertos ni equipos conectados, el puente puede no estar activo.
- **LAN que se solapan:** dos sedes no pueden usar la misma red; `netkido site lan` para cambiarla.
- **Los equipos de la LAN** tienen que usar el router de la sede como puerta de enlace (lo hace el DHCP de Netkido) o, si tienen otra, una ruta a las demás LAN por él.
- Un cortafuegos en los propios equipos (Windows, por ejemplo) puede bloquear el ping desde otras redes.

## Los equipos de la LAN no reciben IP

- `netkido site show <sede>`: `dhcp` tiene que ser `true`; si no, `sudo netkido site dhcp <sede> on`.
- En la sede: `systemctl status netkido-dhcp`.
- Si en esa LAN hay otro servidor DHCP (el router del operador), quítalo o usa `--no-dhcp`.

## Páginas que no cargan entre sedes, pero el ping funciona

Problema de MTU. Compruébalo desde la sede:
```bash
ping -M do -s 1342 -c3 100.64.0.1     # tiene que responder
```
Si falla, hay algo en el camino con MTU menor de lo habitual (PPPoE, túneles del operador). Abre una pregunta en Discussions con el resultado.

## La sede aparece «sin conexión» pero funciona

El agente no consigue hablar con `https://NOMBRE` (la red sigue funcionando con la última configuración):
- `journalctl -u netkido-agent -n 50` en la sede.
- **Errores 401:** la hora de la sede o del servidor está desfasada más de 5 minutos. Activa NTP (`timedatectl set-ntp true`).
- **Error 403 («Sede desactivada»):** `sudo netkido site enable <sede>`.

## Nada de esto

Abre una pregunta en [Discussions → Q&A](https://github.com/netkido/netkido/discussions/categories/q-a) o, si es un fallo reproducible, una [incidencia](https://github.com/netkido/netkido/issues/new/choose).
