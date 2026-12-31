# Rebuild from scratch

Written from the original setup sessions and the live config. It has **not** been
replayed end to end. Check device names (`lsblk`, `ip link`, `lsusb`) first, as
new hardware will differ. All commands run on the server.

**Fastest path:** do steps 1 to 4, then in HA onboarding choose "Restore from
backup", upload the newest tar and enter the encryption key. Then check steps 5
and 6. Without a backup, do everything.

## 1. Host packages and storage

```bash
sudo apt install qemu-system-x86 libvirt-daemon-system virtinst ovmf samba
sudo usermod -aG libvirt,kvm $USER   # log in again afterwards
```

This **erases the data disk**. If the old disk survived, mount it and copy
`/srv/data/backups` off instead of running this.

```bash
sudo parted /dev/sda --script mklabel gpt \
  mkpart vm-haos ext4 1MiB 64GiB \
  mkpart vm-spare ext4 64GiB 128GiB \
  mkpart data ext4 128GiB 100%
sudo mkfs.ext4 -L vm-haos /dev/sda1
sudo mkfs.ext4 -L vm-spare /dev/sda2
sudo mkfs.ext4 -L data /dev/sda3
sudo mkdir -p /srv/vms/haos /srv/vms/spare /srv/data
printf 'LABEL=vm-haos /srv/vms/haos ext4 defaults,nofail 0 2\nLABEL=vm-spare /srv/vms/spare ext4 defaults,nofail 0 2\nLABEL=data /srv/data ext4 defaults,nofail 0 2\n' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload && sudo mount -a
sudo chown $USER:libvirt-qemu /srv/vms/haos /srv/vms/spare
sudo chown $USER:$USER /srv/data
```

## 2. Network bridge

Back up `/etc/netplan/` first and have console access ready. Put this in
`/etc/netplan/00-ethernet.yaml` (mode 600):

```yaml
network:
  version: 2
  ethernets:
    enx00606e000286:
      dhcp4: false
  bridges:
    br0:
      interfaces: [enx00606e000286]
      addresses: [192.168.0.26/24]
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses: [1.1.1.1, 192.168.0.1]
```

```bash
sudo netplan try --timeout 60
```

Do not add bridge `parameters:`; `netplan try` cannot roll those back.

## 3. VM

```bash
cd /srv/vms/haos
curl -fLO https://github.com/home-assistant/operating-system/releases/download/18.4/haos_ova-18.4.qcow2.xz
xz -dc haos_ova-18.4.qcow2.xz > haos.qcow2
qemu-img resize haos.qcow2 32G

virt-install --connect qemu:///system --name haos --memory 2048 --vcpus 2 \
  --cpu host-passthrough --osinfo generic --machine q35 \
  --boot uefi,firmware.feature0.name=enrolled-keys,firmware.feature0.enabled=no,firmware.feature1.name=secure-boot,firmware.feature1.enabled=no \
  --import --disk /srv/vms/haos/haos.qcow2,bus=virtio \
  --network bridge=br0,model=virtio,mac=52:54:00:5e:3c:1a \
  --graphics none --noautoconsole
virsh -c qemu:///system autostart haos
```

Use a newer HAOS release if you like, but check it ships an x86-64 `haos_ova`
image (18.5 did not at the time). Secure Boot must stay off, or HAOS loops in the
UEFI boot menu.

On the router, reserve 192.168.0.240 for the MAC above. Then open
`http://192.168.0.240` (try `:8123` if 80 does not answer on a fresh install).

## 4. Zigbee stick

Plug it in (a short USB extension and a USB2 port reduce interference), then:

```bash
cat > /tmp/zbdongle.xml <<'XML'
<hostdev mode='subsystem' type='usb' managed='yes'>
  <source>
    <vendor id='0x10c4'/>
    <product id='0xea60'/>
  </source>
</hostdev>
XML
sudo virsh attach-device haos /tmp/zbdongle.xml --config --live
```

## 5. Backup share

```bash
mkdir -p /srv/data/backups
sudo tee -a /etc/samba/smb.conf >/dev/null <<'CONF'

[haos-backups]
   path = /srv/data/backups
   read only = no
   valid users = bbrrck
   create mask = 0660
   directory mask = 0770
CONF
sudo smbpasswd -a bbrrck
sudo testparm -s && sudo systemctl restart smbd
```

In HA: Settings > System > Storage > Add network storage. Name `haosbackups`, use
Backup, CIFS, server 192.168.0.26, share `haos-backups`. Then set automatic
backups to daily, keep 3, both locations, and save the new encryption key.

## 5b. Personal files share

For photos and other files. Same Samba user as the backup share. It is on the same
HDD as the backups, so keep a second copy of anything important elsewhere.

```bash
mkdir -p /srv/data/labiaci
sudo tee -a /etc/samba/smb.conf >/dev/null <<'CONF'

[labiaci]
   path = /srv/data/labiaci
   read only = no
   valid users = bbrrck
   create mask = 0660
   directory mask = 0770
CONF
testparm -s && sudo systemctl reload smbd
```

## 5c. Mount the shares on the laptop

Run on the laptop, not the server. Needs `cifs-utils`. The first command prompts
for the Samba password and stores it in a root-only file.

```bash
sudo sh -c 'umask 077; printf "Samba password: "; stty -echo; read -r p; stty echo; echo; printf "username=bbrrck\npassword=%s\n" "$p" > /etc/cifs-haos-backups.cred'
for s in haos-backups labiaci; do
  sudo mkdir -p /mnt/$s
  grep -q " /mnt/$s " /etc/fstab || echo "//192.168.0.26/$s /mnt/$s cifs credentials=/etc/cifs-haos-backups.cred,nohandlecache,uid=1000,gid=1000,nofail,_netdev,x-systemd.automount,x-systemd.mount-timeout=10s 0 0" | sudo tee -a /etc/fstab
done
sudo systemctl daemon-reload
sudo systemctl start mnt-haos\\x2dbackups.automount mnt-labiaci.automount
ls /mnt/haos-backups /mnt/labiaci
```

Traps we hit:

- **`/mnt/<share>` is empty right after setup:** the automount unit was not
  started, so you see the local folder. Start it as above, and check with
  `findmnt -t cifs`.
- **Files changed directly on the server do not show in `ls`** (but `cat` by name
  works): stale cached folder listing, hence `nohandlecache`. A changed option
  needs a remount: `sudo systemctl stop mnt-labiaci.mount`, then `ls`.
- **That stop fails with "target is busy":** a shell or file manager is inside the
  folder. Find it with `lsof /mnt/labiaci`, or detach with
  `sudo umount -l /mnt/labiaci`.

## 6. Home Assistant (only without a backup)

1. ZHA: accept the discovered Sonoff stick, then pair the plug (area Terasa,
   name "Zastrcka roh").
2. Marketplace: install `Ole-JH/ha-danfoss-link` (custom repository), restart,
   add "Danfoss Link" and pair with the code from the CC.
3. Marketplace: install `homeassistant-ai/ha-mcp`, restart, add "HA-MCP Server".
4. Add Roborock, LG TV, router, SolarEdge and the phone app.
5. Create floors, areas and the two automations from
   [home-assistant.md](home-assistant.md).

## Not covered

CasaOS and its apps (Uptime Kuma, virt-manager, OpenClaw) were set up outside the
recorded sessions, and their data is not in HA backups.
