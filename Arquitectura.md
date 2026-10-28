  Sede A                                                                     Sede B
 PCs 192.168.10.0/24                                                        PCs 192.168.20.0/24
   │                                                                          │
 nklan (192.168.10.1) ─ VRF TENANT-1 ─ nkbr1/nkvx1 ─┐            ┌─ nkvx1/nkbr1 ─ VRF TENANT-1 ─ nklan (192.168.20.1)
                                                    │  VXLAN     │
                     nk0 100.64.0.2 ═══ WireGuard ══╪═ wg0 100.64.0.1 (hub) ═╪══ WireGuard ═══ nk0 100.64.0.3
                                                    │   BGP EVPN (FRR, route reflector)