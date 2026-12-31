# LabiaciDom: the house setup

One small Ubuntu server runs Home Assistant in a VM. Last checked against the
live system on **2026-12-31**.

```mermaid
flowchart LR
  R[Router Archer AX55<br/>192.168.0.1] --- S
  subgraph S[Server dushan 192.168.0.26]
    VM[VM haos 192.168.0.240<br/>Home Assistant]
    SMB[Samba: HA backups, files]
    C[CasaOS apps]
  end
  Z[Zigbee stick] -->|USB passthrough| VM
  Z -.-> P[Terrace plug]
  VM -->|cloud relay| D[Danfoss Link CC<br/>10 heating rooms]
  VM --- L[TV, vacuum, phone]
  VM -->|CIFS| SMB
```

| File | What is in it |
|------|---------------|
| [server.md](server.md) | Host hardware, disks, network, services, the VM |
| [home-assistant.md](home-assistant.md) | Integrations, rooms, entities, automations, backups |
| [rebuild.md](rebuild.md) | How to recreate everything, and the traps we hit |
| [AGENTS.md](AGENTS.md) | Start here if you are an AI agent |

## Known problems and open items

| Priority | Item |
|----------|------|
| High | **All backups are on this one server.** The VM disk and the backup share are two partitions of the same HDD. If that disk dies, both are lost. Copy backups elsewhere. |
| High | **Backups are encrypted.** Keep the encryption key (HA: Settings > System > Backups) somewhere off this server. It is deliberately not in this repo. |
| High | **`labiaci` (photos and files) is on the same HDD** as the VM and the backups. Keep a second copy of anything important elsewhere. |
| Medium | Router DHCP reservation for 192.168.0.240 (MAC `52:54:00:5e:3c:1a`): never confirmed. |
| Medium | Server RAM is tight: 3.4 GB total, about 470 MB available, 1 GB of swap in use. |
| Low | HA shows a "backup could not be uploaded" repair from 2026-12-31. It ran 10 s after Samba stopped for a reboot, so that is the likely cause. The next scheduled backup should confirm. |
| Low | The SolarEdge integration is loaded but has no devices or entities. |

No secrets are stored in this repo.
