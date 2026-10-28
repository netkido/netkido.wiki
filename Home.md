# Wiki de Netkido

**Español** · [English](#english)

Documentación de la **edición abierta** de Netkido: red privada entre las sedes de una empresa con un servidor hub (WireGuard + BGP EVPN) y un agente en cada sede.

> La guía rápida de instalación está en el [README](https://github.com/netkido/netkido#readme). Esta wiki amplía lo que no cabe ahí y recoge experiencias de la comunidad.

## Páginas

- **[[Instalación del servidor]]**: requisitos, DNS, puertos, certificado y comprobaciones.
- **[[Alta de sedes]]**: equipos recomendados, puertos LAN, DHCP y reinstalación.
- **[[Arquitectura]]**: cómo encajan WireGuard, VXLAN, BGP EVPN, VRF y nftables.
- **[[Comando netkido]]**: referencia de `netkido site …`, `status` y `apply`.
- **[[Solución de problemas]]**: túnel que no sube, BGP sin sesión, la sede no recibe rutas…
- **[[Equipos probados]]**: placas y mini PC que funcionan como router de sede.

## Ayuda

- Preguntas: [Discussions → Q&A](https://github.com/netkido/netkido/discussions/categories/q-a)
- Fallos: [Issues](https://github.com/netkido/netkido/issues/new/choose)
- Seguridad: [aviso privado](https://github.com/netkido/netkido/security/advisories/new)

---

## English

Documentation for the Netkido **open edition**: a private network between a company's sites, with a hub server (WireGuard + BGP EVPN) and an agent at each site.

> The quick install guide is in the [README](https://github.com/netkido/netkido/blob/main/README.en.md). This wiki covers what doesn't fit there and collects the community's experience.

- **[[Server installation]]**: requirements, DNS, ports, certificate and checks.
- **[[Adding sites]]**: recommended hardware, LAN ports, DHCP and reinstalling.
- **[[Architecture]]**: how WireGuard, VXLAN, BGP EVPN, VRF and nftables fit together.
- **[[Netkido command]]**: reference for `netkido site …`, `status` and `apply`.
- **[[Troubleshooting]]**: tunnel not coming up, no BGP session, a site not getting routes…
- **[[Tested hardware]]**: boards and mini PCs that work as a site router.

Questions in [Discussions → Q&A](https://github.com/netkido/netkido/discussions/categories/q-a) (English or Spanish), bugs in [Issues](https://github.com/netkido/netkido/issues/new/choose), security reports through a [private advisory](https://github.com/netkido/netkido/security/advisories/new).

Prefer not to run your own server? [Netkido at netkido.tech](https://netkido.tech/en/) is the hosted service, with a web dashboard, alerts and intrusion detection. Try it free with up to two sites.
