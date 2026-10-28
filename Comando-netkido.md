**Español** · [English](Netkido-command)

Se ejecuta en el servidor como root (`sudo netkido …`). `netkido --help` y `netkido site --help` muestran la ayuda.

`<sede>` puede ser el nombre («Oficina Madrid»), su versión corta («oficina-madrid») o su identificador.

## Sedes

| Comando | Qué hace |
|---|---|
| `netkido site add <nombre> <LAN> [--ports eth1,eth2] [--no-dhcp]` | Da de alta una sede y muestra su instalador (un solo uso, 24 h). `<LAN>` es la IP del router de la sede con su prefijo: `192.168.10.1/24` |
| `netkido site list` | Todas las sedes: LAN, IP de túnel, estado, versión del agente y puertos |
| `netkido site show <sede>` | Todos los datos de una sede, en JSON (sin secretos), incluido el último error |
| `netkido site link <sede>` | Enlace de instalación nuevo (reinstalar o equipo nuevo) |
| `netkido site lan <sede> <LAN>` | Cambia la LAN de la sede |
| `netkido site ports <sede> eth1,eth2` | Puertos del equipo que forman la LAN (`-` para ninguno) |
| `netkido site dhcp <sede> on\|off` | Activa o quita el servidor DHCP de la LAN |
| `netkido site disable <sede>` | Saca la sede de la red sin borrarla |
| `netkido site enable <sede>` | La vuelve a meter |
| `netkido site remove <sede>` | La borra |

### Estados de una sede

| Estado | Significa |
|---|---|
| pendiente de instalar | Dada de alta; aún no se ha usado el enlace |
| conectada | Contacto en los últimos 3 minutos y configuración al día |
| aplicando | Tiene configuración nueva y aún no ha confirmado que la aplicó |
| error al aplicar | La sede no pudo aplicar su configuración: `netkido site show <sede>` muestra el error |
| sin conexión | Sin contacto en más de 3 minutos |
| desactivada | `netkido site disable` |

## Servidor

| Comando | Qué hace |
|---|---|
| `netkido status` | Resumen: sedes, túneles WireGuard y sesiones BGP establecidas |
| `netkido apply` | Vuelve a aplicar el hub (WireGuard, FRR y nftables) a partir de las sedes |
| `netkido serve` | El servicio HTTPS (lo arranca systemd: `systemctl status netkido`) |
| `netkido init --domain <nombre> [--wg-port 51820] [--dns 1.1.1.1,9.9.9.9]` | Crea o actualiza el estado; lo usa `server/install.sh` |
| `netkido --version` | Versión |

## Ejemplos

```bash
# Dos sedes
sudo netkido site add "Oficina Madrid" 192.168.10.1/24 --ports eth1
sudo netkido site add "Almacén Getafe" 192.168.20.1/24

# Tras instalar Getafe, decir qué puertos son su LAN
sudo netkido site ports "Almacén Getafe" enp2s0,enp3s0

# Ver cómo van
sudo netkido site list
sudo netkido status
```
