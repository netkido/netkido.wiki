[Español](Equipos-probados) · **English**

Hardware the community has used as a **site router**. If you've tried something else, add it (or tell us in [Discussions → Show and tell](https://github.com/netkido/netkido/discussions/categories/show-and-tell)) with the OS, the kernel and the throughput you measured.

## What to look for

- **64-bit** (amd64 or arm64) and a supported OS: Debian 12/13, Ubuntu 22.04/24.04, Armbian or 64-bit Raspberry Pi OS.
- At least **two network ports**: one to the Internet and one for the LAN. With only one you can use a USB-Ethernet adapter (preferably USB 3 with a Realtek RTL8153 or similar chip, well supported on Linux).
- **CPU:** WireGuard encryption is the heaviest load. Any recent ARM Cortex-A55/A76 or x86 moves hundreds of Mbit/s.
- **512 MB of RAM** is enough; 1 GB or more is comfortable.
- **Storage:** eMMC or SSD is better than an SD card for a box that's always on.

## List

| Hardware | OS | Status | Notes |
|---|---|---|---|
| x86 mini PC (Intel N100 or similar, 2× Ethernet) | Debian 12 / Ubuntu 24.04 | ✅ Recommended | The simplest option, with the most performance |
| Orange Pi 5 (RK3588S) | Armbian (Debian 13 "trixie") | ✅ Works | Single Ethernet port: add a USB-Ethernet adapter for the LAN |
| Banana Pi BPI-R4 (MT7988A) | Armbian 6.12 "current-filogic" | ✅ Works | Its kernel lacks TCP MD5: the BGP session runs without a password, automatically |
| Raspberry Pi 4 / 5 | 64-bit Raspberry Pi OS | ⚠️ Not tested yet | Should work; one Ethernet port + USB-Ethernet adapter |
| Virtual machine (Proxmox, VMware, Hyper-V) | Debian 12 / Ubuntu 24.04 | ✅ Works | Two network interfaces: one to the Internet and one connected to the LAN switch |

## How to add hardware

Edit this page and add a row with:

- hardware and chip;
- OS and kernel version (`uname -r`);
- status (✅ works · ⚠️ works with caveats · ❌ does not work) and why;
- throughput measured between sites, if you have it (`iperf3` between devices on two LANs).

Please also add the row to the Spanish page, [[Equipos probados]], or leave a note in Discussions and we'll do it.
