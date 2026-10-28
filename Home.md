# Wiki de Netkido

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

**English:** Netkido open edition documentation. Start with the [README](https://github.com/netkido/netkido#readme); ask questions in [Discussions](https://github.com/netkido/netkido/discussions). Pages in English are welcome.