<p dir="ltr">El servidor hace de <strong>hub</strong>: todas las sedes se conectan a él por WireGuard y él reparte las rutas entre ellas con BGP EVPN. Tiene además un servicio HTTPS (<code dir="ltr">netkido serve</code>) para instalar y gestionar las sedes. No hay panel web: todo se hace con el comando [[Comando netkido|netkido]].</p>

<h2 dir="ltr">Requisitos</h2>

<div dir="ltr">
  |  
-- | --
Sistema | Debian 12 o 13, Ubuntu 22.04 o 24.04 (amd64 o arm64)
Máquina | 1 vCPU y 1 GB de RAM bastan para decenas de sedes; el caudal depende de la CPU (WireGuard)
Red | IP pública fija (IPv4)
DNS | Un nombre (p. ej. vpn.example.com) con un registro A que apunte a esa IP
Puertos de entrada | 22/TCP (SSH), 80/TCP (certificado), 443/TCP (servicio de las sedes), 51820/UDP (WireGuard)

</div>

<h2 dir="ltr" style="">Comprobar</h2>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">curl</span> <span style="color: rgb(155, 233, 99);">-s</span> <span style="color: rgb(155, 233, 99);">https://vpn.example.com/up</span>          <span style="color: rgb(129, 136, 152);"># {"ok": true, "service": "netkido", ...}</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">systemctl</span> <span style="color: rgb(155, 233, 99);">status</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">wg-quick@wg0</span> <span style="color: rgb(155, 233, 99);">frr</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">status</span></span></span></code></pre></div></div>

<h2 dir="ltr" style="">Copias de seguridad</h2>

<p dir="ltr" style="">Guarda fuera del servidor <code dir="ltr">/var/lib/netkido/state.json</code> y <code dir="ltr">/etc/netkido/</code> (contienen secretos: cífralos). Con ellos, en un servidor nuevo con el <strong>mismo nombre</strong>: instala, para el servicio (<code dir="ltr">systemctl stop netkido</code>), restaura esos ficheros, <code dir="ltr">sudo netkido apply</code> y arranca el servicio. Las sedes se reconectan solas, porque la clave del hub no cambia.</p>

<h2 dir="ltr" style="">Actualizar</h2>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(112, 184, 255);">cd</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(211, 215, 222);">&amp;&amp;</span> <span style="color: rgb(112, 184, 255);">git</span> <span style="color: rgb(155, 233, 99);">pull</span>          <span style="color: rgb(129, 136, 152);"># o descomprime la versión nueva</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">DOMAIN=vpn.example.com</span> <span style="color: rgb(155, 233, 99);">EMAIL=admin@example.com</span> <span style="color: rgb(155, 233, 99);">./server/install.sh</span></span></span></code></pre></div></div>

<p dir="ltr" style="">El script se puede repetir: no cambia claves ni sedes. Si la versión trae un agente nuevo, las sedes se actualizan solas en su siguiente contacto (como mucho un minuto).</p>

<p dir="ltr" style="">Siguiente paso: [[Alta de sedes]].</p>