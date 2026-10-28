<p dir="ltr">Se ejecuta en el servidor como root (<code dir="ltr">sudo netkido …</code>). <code dir="ltr">netkido --help</code> y <code dir="ltr">netkido site --help</code> muestran la ayuda.</p>

<p dir="ltr"><code dir="ltr">&lt;sede&gt;</code> puede ser el nombre («Oficina Madrid»), su versión corta («oficina-madrid») o su identificador.</p>

<h2 dir="ltr">Sedes</h2>

<div dir="ltr">
Comando | Qué hace
-- | --
netkido site add <nombre> <LAN> [--ports eth1,eth2] [--no-dhcp] | Da de alta una sede y muestra su instalador (un solo uso, 24 h). <LAN> es la IP del router de la sede con su prefijo: 192.168.10.1/24
netkido site list | Todas las sedes: LAN, IP de túnel, estado, versión del agente y puertos
netkido site show <sede> | Todos los datos de una sede, en JSON (sin secretos), incluido el último error
netkido site link <sede> | Enlace de instalación nuevo (reinstalar o equipo nuevo)
netkido site lan <sede> <LAN> | Cambia la LAN de la sede
netkido site ports <sede> eth1,eth2 | Puertos del equipo que forman la LAN (- para ninguno)
netkido site dhcp <sede> on\|off | Activa o quita el servidor DHCP de la LAN
netkido site disable <sede> | Saca la sede de la red sin borrarla
netkido site enable <sede> | La vuelve a meter
netkido site remove <sede> | La borra

</div>

<h2 dir="ltr" style="">Ejemplos</h2>

<div role="group" aria-label="Código bash" tabindex="0" dir="ltr" style=""><div><div></div></div><div>bash</div><div><pre style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono);"><code class="language-bash" style="color: rgb(234, 236, 240); background: transparent; font-family: var(--font-mono); white-space: pre;"><span><span><span style="color: rgb(129, 136, 152);"># Dos sedes</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">site</span> <span style="color: rgb(155, 233, 99);">add</span> <span style="color: rgb(155, 233, 99);">"Oficina Madrid"</span> <span style="color: rgb(155, 233, 99);">192.168.10.1/24</span> <span style="color: rgb(155, 233, 99);">--ports</span> <span style="color: rgb(155, 233, 99);">eth1</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">site</span> <span style="color: rgb(155, 233, 99);">add</span> <span style="color: rgb(155, 233, 99);">"Almacén Getafe"</span> <span style="color: rgb(155, 233, 99);">192.168.20.1/24</span>
</span><span>
</span><span><span style="color: rgb(129, 136, 152);"># Tras instalar Getafe, decir qué puertos son su LAN</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">site</span> <span style="color: rgb(155, 233, 99);">ports</span> <span style="color: rgb(155, 233, 99);">"Almacén Getafe"</span> <span style="color: rgb(155, 233, 99);">enp2s0,enp3s0</span>
</span><span>
</span><span><span style="color: rgb(129, 136, 152);"># Ver cómo van</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">site</span> <span style="color: rgb(155, 233, 99);">list</span>
</span><span><span style="color: rgb(112, 184, 255);">sudo</span> <span style="color: rgb(155, 233, 99);">netkido</span> <span style="color: rgb(155, 233, 99);">status</span></span></span></code></pre></div></div>