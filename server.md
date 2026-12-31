# Server and VM

Access: `ssh bbrrck@192.168.0.26` (hostname `dushan`, key login). `sudo` asks for
a password. `virsh` and `virt-install` work without sudo (groups `libvirt`, `kvm`);
use `virsh -c qemu:///system`. Server clock is UTC, the house is Europe/Bratislava.

## Hardware and OS

- Ubuntu 26.04.1 LTS, i7-3517U (4 threads, VT-x), 3.4 GB RAM, 2 GB swap
- SSD 29.8 GB (SanDisk, `sdb`): EFI, swap, `/` (about 12 GB free)
- HDD 465 GB (WD 5400 rpm, `sda`), GPT, mounted by label:

| Partition | Label | Mount | Size | Holds |
|-----------|-------|-------|------|-------|
| sda1 | `vm-haos` | `/srv/vms/haos` | 64 G | `haos.qcow2` |
| sda2 | `vm-spare` | `/srv/vms/spare` | 64 G | empty, for a future VM |
| sda3 | `data` | `/srv/data` | 338 G | `backups/`, `labiaci/` |

## Network

- LAN 192.168.0.0/24, gateway 192.168.0.1 (TP-Link Archer AX55)
- NIC `enx00606e000286` (USB ethernet) is the only member of bridge `br0`
- `br0`: static 192.168.0.26/24, DNS 1.1.1.1 and 192.168.0.1
- Config: `/etc/netplan/00-ethernet.yaml` (root only)
- Unused: Wi-Fi, WWAN, libvirt NAT net `virbr0`

## Services

| Port | Service |
|------|---------|
| 22 | SSH |
| 139, 445 | Samba, shares `haos-backups` and `labiaci` (user `bbrrck`, own Samba password) |
| 80 | CasaOS web UI (v0.4.15) |
| 3001 | Uptime Kuma (CasaOS app) |
| 8185 | virt-manager web (CasaOS app) |
| 18790, 24190 | OpenClaw (CasaOS app; 24190 serves its control UI) |

Also running: Docker, libvirtd, rclone daemon (unix socket, no TCP port).
CasaOS app definitions are in `/var/lib/casaos/apps/<app>/docker-compose.yml`
(root only, contents not reviewed).

USB serial: the Sierra modem owns `ttyUSB1-3`. Never refer to devices by
`/dev/ttyUSB*`.

## VM `haos`

- Home Assistant OS 18.4 (`haos_ova` image), KVM/libvirt, autostart on
- 2 GB RAM, 2 vCPU (host-passthrough), 32 GB qcow2 (about 9 GB used)
- q35, UEFI with **Secure Boot off**, virtio disk and NIC, no graphics
- NIC on `br0`, MAC `52:54:00:5e:3c:1a`, IP 192.168.0.240
- USB passthrough: Sonoff ZBDongle-E, `10c4:ea60` (saved in the VM definition)
- Console: `virsh -c qemu:///system console haos` (needs a real terminal, exit `Ctrl+]`)

Verified on 2026-12-31: after a host reboot the VM, the USB stick and Samba all
came back without manual steps.
