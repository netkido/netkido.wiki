**Español** · [English](Architecture)

```
 Sede A                                                                     Sede B
 PCs 192.168.10.0/24                                                        PCs 192.168.20.0/24
   │                                                                          │
 nklan (192.168.10.1) ─ VRF TENANT-1 ─ nkbr1/nkvx1 ─┐            ┌─ nkvx1/nkbr1 ─ VRF TENANT-1 ─ nklan (192.168.20.1)
                                                    │  VXLAN     │
                     nk0 100.64.0.2 ═══ WireGuard ══╪═ wg0 100.64.0.1 (hub) ═╪══ WireGuard ═══ nk0 100.64.0.3
                                                    │   BGP EVPN (FRR, route reflector)
```

## Plano de datos

- **Túneles WireGuard** de cada sede al hub. La sede inicia la conexión (sin puertos abiertos en la sede, funciona con CG-NAT). Red de túneles `100.64.0.0/16`: el hub es `100.64.0.1` y cada sede recibe una IP al darla de alta. MTU 1420.
- **VXLAN** sobre WireGuard (VNI 100001, MTU 1370) transporta el tráfico entre las LAN de las sedes. El hub reenvía entre sedes sin desencapsular.
- **VRF `TENANT-1`** (tabla 1001) en cada sede: la LAN de Netkido (`nklan`) y el VXLAN viven en ella, separados de la tabla principal del equipo. El equipo de la sede sigue saliendo a Internet por su tabla principal, como siempre.
- **MSS clamping** en las sedes, para que TCP se ajuste al MTU del túnel sin fragmentar.

## Plano de control

- **BGP EVPN (FRR)**, sistema autónomo 65000, sesiones iBGP entre cada sede y el hub sobre las IP de túnel. El hub es **route reflector**: lo que anuncia una sede llega a las demás.
- Cada sede anuncia su LAN como **ruta EVPN tipo 5** (prefijo IP) con la L3VNI 100001.
- **Filtro por sede en el hub:** de cada sede solo se acepta su propia LAN. Una sede comprometida no puede anunciar la LAN de otra y desviar su tráfico.
- **Contraseña TCP MD5** en las sesiones BGP cuando el kernel de la sede la admite (protección adicional; la sesión ya va dentro de WireGuard).

## Aislamiento en el hub (nftables)

Tabla `inet netkido_iso`, generada por `netkido-hub-apply`:

- Desde el túnel, el hub solo acepta **ping y BGP** de sedes registradas; ningún otro servicio del hub queda expuesto a las sedes.
- Entre sedes solo pasa el tráfico de sedes registradas.
- Las sedes **no salen a Internet por el hub** y nada de fuera del túnel se reenvía hacia ellas.

El cortafuegos de entrada del servidor (`netkido-firewall`) es aparte: SSH, 80, 443 y el puerto de WireGuard.

## Gestión: servidor y agente

- **`netkido serve`** (HTTPS en el puerto 443, certificado de Let's Encrypt): instalador de un solo uso, inscripción y API de los agentes.
- **Inscripción:** el instalador canjea el enlace (una vez) enviando la clave pública WireGuard de la sede; el servidor le devuelve su identificador, un secreto propio y su configuración, y añade la sede al hub.
- **Peticiones firmadas:** después, cada petición del agente va firmada con HMAC-SHA256 con su secreto, con marca de tiempo (±5 minutos) y un valor único para que no se pueda repetir.
- **Cada minuto** el agente informa de su estado (versión, configuración aplicada, errores, latencia) y el servidor le dice qué versión de configuración le toca. Si hay una nueva, la descarga y la aplica sin cortar lo que no cambia. Si el servidor tiene un agente más reciente, la sede se actualiza sola (con comprobación de SHA-256 y copia de la versión anterior).
- **El estado** está en `/var/lib/netkido/state.json`. El comando `netkido` y el servicio lo comparten (con bloqueo), y cada cambio que afecta al hub se aplica con `netkido-hub-apply`, que valida de forma estricta lo que recibe antes de tocar nada.
- **Si el servidor no está disponible**, la red sigue funcionando con la última configuración; al arrancar, cada sede vuelve a aplicar la última que recibió.

## Límites de la edición abierta

Una sola organización (una VRF). La edición comercial añade el panel web, varias organizaciones aisladas entre sí en el mismo hub, planes y ancho de banda por sede, detección y bloqueo de intrusiones y sedes con OpenWrt.
