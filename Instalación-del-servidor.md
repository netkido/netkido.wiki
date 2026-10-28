El servidor hace de **hub**: todas las sedes se conectan a él por WireGuard y él reparte las rutas entre ellas con BGP EVPN. Tiene además un servicio HTTPS (`netkido serve`) para instalar y gestionar las sedes. No hay panel web: todo se hace con el comando [[Comando netkido]].
**Español** · [English](Server-installation)

El servidor hace de **hub**: todas las sedes se conectan a él por WireGuard y él reparte las rutas entre ellas con BGP EVPN. Tiene además un servicio HTTPS (`netkido serve`) para instalar y gestionar las sedes. No hay panel web: todo se hace con el comando [[Comando netkido|netkido]].
>>>>>>> 3bb7ea7 (Wiki en inglés y enlaces de idioma)
>>>>>>> 66b12ea (Wiki en inglés y enlaces de idioma)

## Requisitos

| | |
|---|---|
| **Sistema** | Debian 12 o 13, Ubuntu 22.04 o 24.04 (amd64 o arm64) |
| **Máquina** | 1 vCPU y 1 GB de RAM bastan para decenas de sedes; el caudal depende de la CPU (WireGuard) |
| **Red** | IP pública fija (IPv4) |
| **DNS** | Un nombre (p. ej. `vpn.example.com`) con un registro **A** que apunte a esa IP |
| **Puertos de entrada** | 22/TCP (SSH), 80/TCP (certificado), 443/TCP (servicio de las sedes), 51820/UDP (WireGuard) |

Si tu proveedor tiene cortafuegos propio (Oracle Cloud, AWS, Azure, Hetzner…), abre allí esos puertos además del cortafuegos del sistema.

> **Elige bien el nombre.** El certificado se emite para ese nombre y las sedes lo usan para encontrar el hub (`https://NOMBRE` y `NOMBRE:51820`). Si más adelante lo cambias, las sedes ya instaladas tendrán que reinstalarse.

## Instalar

```bash
git clone https://github.com/netkido/netkido.git
cd netkido
sudo DOMAIN=vpn.example.com EMAIL=admin@example.com ./server/install.sh
```

O desde una versión publicada (pestaña *Releases*): descarga `netkido-X.Y.Z.tar.gz`, comprueba su SHA-256 y ejecuta `server/install.sh` desde la carpeta descomprimida.

### Variables

| Variable | Por defecto | Para qué |
|---|---|---|
| `DOMAIN` | *(obligatoria)* | Nombre del servidor; certificado y dirección del hub |
| `EMAIL` | *(obligatoria)* | Avisos de Let's Encrypt |
| `WG_PORT` | `51820` | Puerto UDP de WireGuard. Si las sedes están en redes que bloquean puertos raros, prueba `53` o `443` (UDP) |
| `DNS` | `1.1.1.1,9.9.9.9` | Servidores DNS que el DHCP de las sedes da a los equipos de sus LAN |
| `FIREWALL` | `yes` | `no` si gestionas tú el cortafuegos del servidor |
| `CERT` | `letsencrypt` | `existing` si ya hay un certificado en `/etc/letsencrypt/live/DOMAIN` |

## Qué instala

- **Paquetes:** WireGuard, FRR (repositorio oficial de FRR), nftables, Python 3, certbot.
- **Hub:** interfaz `wg0` (100.64.0.1/16), FRR con `bgpd`, y `netkido-hub-apply`, que genera la configuración de WireGuard, FRR y el aislamiento (nftables) a partir de las sedes dadas de alta.
- **Servicio `netkido`** (usuario `netkido`, puerto 443): instalador de un solo uso, inscripción de sedes y API de los agentes. Solo puede aplicar el hub a través de `sudo netkido-hub-apply`.
- **Certificado** de Let's Encrypt, que se renueva solo (al renovarse se copia y se reinicia el servicio).
- **Cortafuegos** de entrada (`netkido-firewall`): SSH (con límite de conexiones), 80, 443 y el puerto de WireGuard.
- **`netkido-hub-restore`:** vuelve a aplicar el hub al arrancar.

| Ruta | Contenido |
|---|---|
| `/var/lib/netkido/state.json` | Las sedes, sus secretos y la contraseña BGP (**copia de seguridad**) |
| `/etc/netkido/wg0.key` | Clave privada del hub (**copia de seguridad**) |
| `/etc/netkido/hub.conf` | Ajustes locales del hub (puerto, MTU) |
| `/etc/netkido/tls/` | Copia del certificado para el servicio |
| `/usr/local/sbin/netkido`, `/usr/local/sbin/netkido-hub-apply` | Comando y aplicador del hub |
| `/usr/local/lib/netkido/` | Agente e instalador que se sirven a las sedes |

## Comprobar

```bash
curl -s https://vpn.example.com/up          # {"ok": true, "service": "netkido", ...}
sudo systemctl status netkido wg-quick@wg0 frr
sudo netkido status
```

## Copias de seguridad

Guarda fuera del servidor `/var/lib/netkido/state.json` y `/etc/netkido/` (contienen secretos: cífralos). Con ellos, en un servidor nuevo con el **mismo nombre**: instala, para el servicio (`systemctl stop netkido`), restaura esos ficheros, `sudo netkido apply` y arranca el servicio. Las sedes se reconectan solas, porque la clave del hub no cambia.

## Actualizar

```bash
cd netkido && git pull          # o descomprime la versión nueva
sudo DOMAIN=vpn.example.com EMAIL=admin@example.com ./server/install.sh
```

El script se puede repetir: no cambia claves ni sedes. Si la versión trae un agente nuevo, las sedes se actualizan solas en su siguiente contacto (como mucho un minuto).

Siguiente paso: [[Alta de sedes]].
