<p dir="ltr">Antes de nada: <code dir="ltr">sudo netkido site list</code> en el servidor y <code dir="ltr">sudo netkido-agent status</code> en la sede. Si abres una pregunta en Discussions, pega también los logs <strong>sin claves, secretos ni IP públicas</strong>.</p>

<div dir="ltr">
Dónde | Logs
-- | --
Servidor | journalctl -u netkido -n 100, journalctl -u frr -n 100, sudo netkido status
Sede | journalctl -u netkido-agent -n 100, journalctl -u frr -n 100

</div>

<h2 dir="ltr">Instalación del servidor</h2>

<p dir="ltr"><strong>No se obtiene el certificado</strong></p>

<ul dir="ltr">
<li>Comprueba que el nombre apunta al servidor: <code dir="ltr">dig +short vpn.example.com</code>.</li>
<li>El puerto <strong>80/TCP</strong> tiene que estar abierto también en el cortafuegos del proveedor (Let's Encrypt comprueba por ahí).</li>
</ul>

<p dir="ltr"><strong><code dir="ltr">https://NOMBRE/up</code> no responde</strong></p>

<ul dir="ltr">
<li><code dir="ltr">systemctl status netkido</code> y <code dir="ltr">journalctl -u netkido -n 50</code>.</li>
<li>Puerto 443 abierto en el proveedor.</li>
</ul>

<h2 dir="ltr">Instalación de la sede</h2>

<p dir="ltr"><strong>«El enlace de instalación no es válido, ha caducado o ya se usó»</strong>
Los enlaces sirven una vez y durante 24 horas. Genera otro: <code dir="ltr">sudo netkido site link &lt;sede&gt;</code>.</p>

<p dir="ltr"><strong><code dir="ltr">curl</code> falla con un error de certificado</strong>
La hora de la sede está mal (<code dir="ltr">timedatectl</code>) o el servidor no tiene un certificado válido para ese nombre.</p>

<h2 dir="ltr">El túnel no sube</h2>

<p dir="ltr">En la sede:</p>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr"><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">wg</span> <span style="color: rgb(155, 233, 99);">show</span> <span style="color: rgb(155, 233, 99);">nk0</span>          <span style="color: rgb(129, 136, 152);"># «latest handshake» reciente = túnel arriba</span>
</span><span><span style="color: rgb(112, 184, 255);">ping</span> <span style="color: rgb(155, 233, 99);">-c3</span> <span style="color: rgb(94, 237, 237);">100.64.0.1</span></span></span></code></pre></div></div>

<ul dir="ltr">
<li><strong>Sin handshake:</strong> la sede no llega al puerto UDP del servidor. Abre ese puerto en el proveedor del servidor; algunas redes de sede bloquean UDP o puertos raros: reinstala el servidor con <code dir="ltr">WG_PORT=53</code> o <code dir="ltr">WG_PORT=443</code>.</li>
<li>En el servidor: <code dir="ltr">sudo wg show wg0</code> tiene que mostrar la sede como <em>peer</em>. Si no aparece: <code dir="ltr">sudo netkido apply</code>.</li>
</ul>

<h2 dir="ltr" style="">BGP no se establece</h2>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">vtysh</span> <span style="color: rgb(155, 233, 99);">-c</span> <span style="color: rgb(155, 233, 99);">"show daemons"</span>            <span style="color: rgb(129, 136, 152);"># tiene que aparecer bgpd</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">vtysh</span> <span style="color: rgb(155, 233, 99);">-c</span> <span style="color: rgb(155, 233, 99);">"show bgp summary"</span>        <span style="color: rgb(129, 136, 152);"># el vecino 100.64.0.1 en «Established» (sede)</span></span></span></code></pre></div></div>

<ul dir="ltr" style="">
<li><strong>No aparece <code dir="ltr">bgpd</code>:</strong> <code dir="ltr">sudo systemctl restart frr</code> (con <code dir="ltr">bgpd=yes</code> en <code dir="ltr">/etc/frr/daemons</code>). El agente lo intenta solo.</li>
<li><strong>En el log de FRR, «Unable to set TCP MD5 option»:</strong> kernel sin TCP MD5. El agente lo detecta y el servidor quita la contraseña de esa sede en el siguiente contacto (un minuto o dos). Si no, reinicia el agente: <code dir="ltr">sudo systemctl restart netkido-agent</code>.</li>
<li>En el servidor: <code dir="ltr">sudo vtysh -c "show bgp l2vpn evpn summary"</code>.</li>
</ul>

<h2 dir="ltr" style="">Las sedes no se ven entre sí</h2>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">vtysh</span> <span style="color: rgb(155, 233, 99);">-c</span> <span style="color: rgb(155, 233, 99);">"show bgp l2vpn evpn route type prefix"</span>     <span style="color: rgb(129, 136, 152);"># ¿llegan las LAN de las demás?</span>
</span><span><span style="color: rgb(112, 184, 255);">ip</span> <span style="color: rgb(155, 233, 99);">route</span> <span style="color: rgb(155, 233, 99);">show</span> <span style="color: rgb(155, 233, 99);">vrf</span> <span style="color: rgb(155, 233, 99);">TENANT-1</span>                                 <span style="color: rgb(129, 136, 152);"># rutas de la VRF en la sede</span></span></span></code></pre></div></div>

<ul dir="ltr" style="">
<li><strong>No llega la LAN de una sede:</strong> comprueba que sus puertos LAN están configurados (<code dir="ltr">netkido site ports</code>) y con enlace (<code dir="ltr">ip -br link</code>). Sin puertos ni equipos conectados, el puente puede no estar activo.</li>
<li><strong>LAN que se solapan:</strong> dos sedes no pueden usar la misma red; <code dir="ltr">netkido site lan</code> para cambiarla.</li>
<li><strong>Los equipos de la LAN</strong> tienen que usar el router de la sede como puerta de enlace (lo hace el DHCP de Netkido) o, si tienen otra, una ruta a las demás LAN por él.</li>
<li>Un cortafuegos en los propios equipos (Windows, por ejemplo) puede bloquear el ping desde otras redes.</li>
</ul>

<h2 dir="ltr" style="">Los equipos de la LAN no reciben IP</h2>

<ul dir="ltr" style="">
<li><code dir="ltr">netkido site show &lt;sede&gt;</code>: <code dir="ltr">dhcp</code> tiene que ser <code dir="ltr">true</code>; si no, <code dir="ltr">sudo netkido site dhcp &lt;sede&gt; on</code>.</li>
<li>En la sede: <code dir="ltr">systemctl status netkido-dhcp</code>.</li>
<li>Si en esa LAN hay otro servidor DHCP (el router del operador), quítalo o usa <code dir="ltr">--no-dhcp</code>.</li>
</ul>

<h2 dir="ltr" style="">Páginas que no cargan entre sedes, pero el ping funciona</h2>

<p dir="ltr" style="">Problema de MTU. Compruébalo desde la sede:</p>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">ping</span> <span style="color: rgb(155, 233, 99);">-M</span> <span style="color: rgb(155, 233, 99);">do</span> <span style="color: rgb(155, 233, 99);">-s</span> <span style="color: rgb(94, 237, 237);">1342</span> <span style="color: rgb(155, 233, 99);">-c3</span> <span style="color: rgb(94, 237, 237);">100.64.0.1</span>     <span style="color: rgb(129, 136, 152);"># tiene que responder</span></span></span></code></pre></div></div>

<p dir="ltr" style="">Si falla, hay algo en el camino con MTU menor de lo habitual (PPPoE, túneles del operador). Abre una pregunta en Discussions con el resultado.</p>

<h2 dir="ltr" style="">La sede aparece «sin conexión» pero funciona</h2>

<p dir="ltr" style="">El agente no consigue hablar con <code dir="ltr">https://NOMBRE</code> (la red sigue funcionando con la última configuración):</p>

<ul dir="ltr" style="">
<li><code dir="ltr">journalctl -u netkido-agent -n 50</code> en la sede.</li>
<li><strong>Errores 401:</strong> la hora de la sede o del servidor está desfasada más de 5 minutos. Activa NTP (<code dir="ltr">timedatectl set-ntp true</code>).</li>
<li><strong>Error 403 («Sede desactivada»):</strong> <code dir="ltr">sudo netkido site enable &lt;sede&gt;</code>.</li>
</ul>

<h2 dir="ltr" style="">Nada de esto</h2>

<p dir="ltr" style="">Abre una pregunta en <a href="https://github.com/netkido/netkido/discussions/categories/q-a">Discussions → Q&amp;A</a> o, si es un fallo reproducible, una <a href="https://github.com/netkido/netkido/issues/new/choose">incidencia</a>.</p>Antes de nada: sudo netkido site list en el servidor y sudo netkido-agent status en la sede. Si abres una pregunta en Discussions, pega también los logs sin claves, secretos ni IP públicas.

Dónde	Logs
Servidor	journalctl -u netkido -n 100, journalctl -u frr -n 100, sudo netkido status
Sede	journalctl -u netkido-agent -n 100, journalctl -u frr -n 100
Instalación del servidor

No se obtiene el certificado

Comprueba que el nombre apunta al servidor: dig +short vpn.example.com.
El puerto 80/TCP tiene que estar abierto también en el cortafuegos del proveedor (Let's Encrypt comprueba por ahí).

https://NOMBRE/up no responde

systemctl status netkido y journalctl -u netkido -n 50.
Puerto 443 abierto en el proveedor.
Instalación de la sede

«El enlace de instalación no es válido, ha caducado o ya se usó» Los enlaces sirven una vez y durante 24 horas. Genera otro: sudo netkido site link <sede>.

curl falla con un error de certificado La hora de la sede está mal (timedatectl) o el servidor no tiene un certificado válido para ese nombre.

El túnel no sube

En la sede:

bash
sudo wg show nk0          # «latest handshake» reciente = túnel arriba
ping -c3 100.64.0.1
Sin handshake: la sede no llega al puerto UDP del servidor. Abre ese puerto en el proveedor del servidor; algunas redes de sede bloquean UDP o puertos raros: reinstala el servidor con WG_PORT=53 o WG_PORT=443.
En el servidor: sudo wg show wg0 tiene que mostrar la sede como peer. Si no aparece: sudo netkido apply.
BGP no se establece
bash
sudo vtysh -c "show daemons"            # tiene que aparecer bgpd
sudo vtysh -c "show bgp summary"        # el vecino 100.64.0.1 en «Established» (sede)
No aparece bgpd: sudo systemctl restart frr (con bgpd=yes en /etc/frr/daemons). El agente lo intenta solo.
En el log de FRR, «Unable to set TCP MD5 option»: kernel sin TCP MD5. El agente lo detecta y el servidor quita la contraseña de esa sede en el siguiente contacto (un minuto o dos). Si no, reinicia el agente: sudo systemctl restart netkido-agent.
En el servidor: sudo vtysh -c "show bgp l2vpn evpn summary".
Las sedes no se ven entre sí
bash
sudo vtysh -c "show bgp l2vpn evpn route type prefix"     # ¿llegan las LAN de las demás?
ip route show vrf TENANT-1                                 # rutas de la VRF en la sede
No llega la LAN de una sede: comprueba que sus puertos LAN están configurados (netkido site ports) y con enlace (ip -br link). Sin puertos ni equipos conectados, el puente puede no estar activo.
LAN que se solapan: dos sedes no pueden usar la misma red; netkido site lan para cambiarla.
Los equipos de la LAN tienen que usar el router de la sede como puerta de enlace (lo hace el DHCP de Netkido) o, si tienen otra, una ruta a las demás LAN por él.
Un cortafuegos en los propios equipos (Windows, por ejemplo) puede bloquear el ping desde otras redes.
Los equipos de la LAN no reciben IP
netkido site show <sede>: dhcp tiene que ser true; si no, sudo netkido site dhcp <sede> on.
En la sede: systemctl status netkido-dhcp.
Si en esa LAN hay otro servidor DHCP (el router del operador), quítalo o usa --no-dhcp.
Páginas que no cargan entre sedes, pero el ping funciona

Problema de MTU. Compruébalo desde la sede:

bash
ping -M do -s 1342 -c3 100.64.0.1     # tiene que responder

Si falla, hay algo en el camino con MTU menor de lo habitual (PPPoE, túneles del operador). Abre una pregunta en Discussions con el resultado.

La sede aparece «sin conexión» pero funciona

El agente no consigue hablar con https://NOMBRE (la red sigue funcionando con la última configuración):

journalctl -u netkido-agent -n 50 en la sede.
Errores 401: la hora de la sede o del servidor está desfasada más de 5 minutos. Activa NTP (timedatectl set-ntp true).
Error 403 («Sede desactivada»): sudo netkido site enable <sede>.
Nada de esto

Abre una pregunta en [Discussions → Q&A](https://github.com/netkido/netkido/discussions/categories/q-a) o, si es un fallo reproducible, una [incidencia](https://github.com/netkido/netkido/issues/new/choose).