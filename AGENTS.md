# For agents working on this house

Read [README.md](README.md), then [home-assistant.md](home-assistant.md) or
[server.md](server.md) as needed. These docs are a snapshot from 2026-12-31:
**check the live state before changing anything**, and update them afterwards.

## Access

- **Home Assistant:** MCP server `haos` (port 9584 on 192.168.0.240, LAN only).
  Its URL contains a secret token. It is in the user's Claude Code and skillshare
  config, and HA shows it under the HA-MCP Server integration. Never write it
  into this repo. Call `ha_get_skill_guide` first.
- **Server:** `ssh -o BatchMode=yes bbrrck@192.168.0.26`, `virsh -c qemu:///system`.

## Rules

- Read-only checks are fine. Ask before deleting, restoring backups, restarting
  HA or the VM, or changing the bridge, storage or USB passthrough.
- You cannot run `sudo`. Give the user the command to run in their own SSH
  terminal and ask for the output. The `!` prefix has no TTY and fails.
- Say "unverified" for any cause or state you have not checked. The user acts on
  what you report.
- Keep new load small: the server has 3.4 GB RAM and the VM has 2 GB.
- Prefer native HA helpers and automations over templates or new services.
- Room names are Slovak; see the table in home-assistant.md.
