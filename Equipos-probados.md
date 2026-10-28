<p dir="ltr">Equipos que la comunidad ha usado como <strong>router de sede</strong>. Si has probado otro, añádelo (o cuéntalo en <a href="https://github.com/netkido/netkido/discussions/categories/show-and-tell">Discussions → Show and tell</a>) con el sistema, el kernel y el caudal que mediste.</p>

<h2 dir="ltr">Qué buscar</h2>

<ul dir="ltr">
<li><strong>64 bits</strong> (amd64 o arm64) y un sistema soportado: Debian 12/13, Ubuntu 22.04/24.04, Armbian o Raspberry Pi OS de 64 bits.</li>
<li><strong>Dos puertos de red</strong> como mínimo: uno hacia Internet y otro para la LAN. Con uno solo se puede usar un adaptador USB‑Ethernet (mejor USB 3 con chip Realtek RTL8153 o similar, con buen soporte en Linux).</li>
<li><strong>CPU:</strong> el cifrado de WireGuard es lo que más pesa. Cualquier ARM Cortex‑A55/A76 o x86 de los últimos años mueve cientos de Mbit/s.</li>
<li><strong>512 MB de RAM</strong> bastan; 1 GB o más, holgado.</li>
<li><strong>Almacenamiento:</strong> mejor eMMC o SSD que tarjeta SD para un equipo que va a estar encendido siempre.</li>
</ul>

<h2 dir="ltr">Lista</h2>

<div dir="ltr">
Equipo | Sistema | Estado | Notas
-- | -- | -- | --
Mini PC x86 (Intel N100 o similar, 2× Ethernet) | Debian 12 / Ubuntu 24.04 | ✅ Recomendado | La opción más sencilla y con más rendimiento
Orange Pi 5 (RK3588S) | Armbian (Debian 13 «trixie») | ✅ Funciona | Un solo puerto Ethernet: añade un adaptador USB‑Ethernet para la LAN
Banana Pi BPI‑R4 (MT7988A) | Armbian 6.12 «current-filogic» | ✅ Funciona | Su kernel no trae TCP MD5: la sesión BGP va sin contraseña, automáticamente
Raspberry Pi 4 / 5 | Raspberry Pi OS de 64 bits | ⚠️ Sin probar todavía | Debería funcionar; un puerto Ethernet + adaptador USB‑Ethernet
Máquina virtual (Proxmox, VMware, Hyper‑V) | Debian 12 / Ubuntu 24.04 | ✅ Funciona | Dos interfaces de red: una hacia Internet y otra conectada al switch de la LAN

</div>

<h2 dir="ltr">Cómo añadir un equipo</h2>

<p dir="ltr">Edita esta página y añade una fila con:</p>

<ul dir="ltr">
<li>equipo y chip;</li>
<li>sistema y versión del kernel (<code dir="ltr">uname -r</code>);</li>
<li>estado (✅ funciona · ⚠️ funciona con matices · ❌ no funciona) y por qué;</li>
<li>caudal medido entre sedes, si lo tienes (<code dir="ltr">iperf3</code> entre equipos de dos LAN).</li></ul>Equipos que la comunidad ha usado como router de sede. Si has probado otro, añádelo (o cuéntalo en [Discussions → Show and tell](https://github.com/netkido/netkido/discussions/categories/show-and-tell)) con el sistema, el kernel y el caudal que mediste.

Qué buscar
64 bits (amd64 o arm64) y un sistema soportado: Debian 12/13, Ubuntu 22.04/24.04, Armbian o Raspberry Pi OS de 64 bits.
Dos puertos de red como mínimo: uno hacia Internet y otro para la LAN. Con uno solo se puede usar un adaptador USB‑Ethernet (mejor USB 3 con chip Realtek RTL8153 o similar, con buen soporte en Linux).
CPU: el cifrado de WireGuard es lo que más pesa. Cualquier ARM Cortex‑A55/A76 o x86 de los últimos años mueve cientos de Mbit/s.
512 MB de RAM bastan; 1 GB o más, holgado.
Almacenamiento: mejor eMMC o SSD que tarjeta SD para un equipo que va a estar encendido siempre.
Lista
Equipo	Sistema	Estado	Notas
Mini PC x86 (Intel N100 o similar, 2× Ethernet)	Debian 12 / Ubuntu 24.04	✅ Recomendado	La opción más sencilla y con más rendimiento
Orange Pi 5 (RK3588S)	Armbian (Debian 13 «trixie»)	✅ Funciona	Un solo puerto Ethernet: añade un adaptador USB‑Ethernet para la LAN
Banana Pi BPI‑R4 (MT7988A)	Armbian 6.12 «current-filogic»	✅ Funciona	Su kernel no trae TCP MD5: la sesión BGP va sin contraseña, automáticamente
Raspberry Pi 4 / 5	Raspberry Pi OS de 64 bits	⚠️ Sin probar todavía	Debería funcionar; un puerto Ethernet + adaptador USB‑Ethernet
Máquina virtual (Proxmox, VMware, Hyper‑V)	Debian 12 / Ubuntu 24.04	✅ Funciona	Dos interfaces de red: una hacia Internet y otra conectada al switch de la LAN
Cómo añadir un equipo

Edita esta página y añade una fila con:

equipo y chip;
sistema y versión del kernel (uname -r);
estado (✅ funciona · ⚠️ funciona con matices · ❌ no funciona) y por qué;
caudal medido entre sedes, si lo tienes (iperf3 entre equipos de dos LAN).