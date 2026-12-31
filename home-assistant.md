# Home Assistant

- UI: <http://192.168.0.240> (**port 80**, not 8123)
- Core 2026.12.3, Supervisor 2026.12.4, time zone Europe/Bratislava
- No apps (add-ons), no external URL, no Home Assistant Cloud login
- Only extra dashboard: Map
- Entity IDs contain Slovak room names without diacritics; friendly names have them

## Integrations

| Integration | What | Notes |
|-------------|------|-------|
| `zha` | Zigbee, coordinator Sonoff ZBDongle-E | one device, the terrace plug |
| `danfoss_link` 0.5.1 | Heating, "LabiaciDom" CC | custom, see below |
| `ha_mcp_tools` 10.0.1 | MCP server for agents | see [AGENTS.md](AGENTS.md) |
| `roborock` | Vacuum S7 with dock | maps "Prízemie" and "Poschodie " (trailing space) |
| `webostv`, `cast`, `homekit_controller` | LG OLED55C31LA TV | three entries for one TV |
| `upnp` | Archer AX55 router | WAN status, speeds, external IP |
| `mobile_app` | Phone TibbsS25 | `notify.tibbss25` |
| `solaredge` | Solar | loaded, no entities |
| `met`, `sun`, `backup`, `shopping_list`, `google_translate`, `radio_browser` | built-ins | |

Installed from Marketplace (formerly HACS): `Ole-JH/ha-danfoss-link`,
`homeassistant-ai/ha-mcp`.

## Heating (Danfoss Link CC)

- Link CC v4.2 on Wi-Fi. It has no local API, so the integration goes through
  Danfoss's cloud relay. It is unofficial and reverse-engineered. Without internet
  the entities go unavailable and the CC keeps its own schedule.
- Paired with a code shown on the CC. Polls every 60 s by default.

| Floor | Room | Climate entity |
|-------|------|----------------|
| Prízemie (ground) | Obývačka, living room | `climate.living_room_obyvacka` |
| | Kuchyňa, kitchen | `climate.kitchen_kuchyna` |
| | Vstup, entrance | `climate.vstup_vstup` |
| | Technická miestnosť, utility | `climate.technicka_miestnost_technicka_miestnost` |
| | Pracovňa L, study | `climate.pracovna_l_pracovna_l` |
| Poschodie (upstairs) | Spálňa, bedroom | `climate.bedroom_spalna` |
| | Kúpeľňa, bathroom | `climate.kupelna_kupelna` |
| | Detská izba, kids' room | `climate.detska_detska_izba` |
| | Chodba, hallway | `climate.chodba_poschodie_chodba_poschodie` |
| | Pracovňa T, study | `climate.pracovna_t_pracovna_t` |

Terasa (terrace) is an 11th area, on the ground floor, with no heating.

Per room, with the same prefix as the climate entity: `sensor.*_temperature`,
`select.*_mode` (`schedule`, `manual`, `at_home`), `number.*_at_home_temperature`,
`number.*_away_temperature`, `binary_sensor.*_living_zone`. Climate modes are
`auto` and `heat`, range 6 to 35 °C.

Whole house: `select.labiacidom_house_mode` (`schedule`, `at_home`, `vacation`,
`pause`), `number.labiacidom_vacation_temperature`, `sensor.labiacidom_*`
(house state, vacation/pause times, unread alarms, living zone).

Actions: `danfoss_link.set_schedule` (a living-zone room changes the whole zone),
`pause`, `cancel_pause`, `plan_vacation`, `cancel_vacation`.

## Terrace plug and Christmas lights

`switch.terasa_zastrcka_tz3210_qnahi7v1_ts011f` ("Zastrcka roh"), a Zigbee
TS011F plug with power, current, voltage and energy sensors. Probably the EMOS
GoSmart IP-3008F outdoor socket.

| Automation | Trigger | Action |
|------------|---------|--------|
| `automation.turn_on_christmas_lights` | sunset | plug on |
| `automation.turn_off_christmas_lights` | solar midnight | plug off |

Both are UI automations, mode `single`, no conditions.

## Vacuum, TV, phone

- `vacuum.kitchen_s7`, plus `select.kitchen_s7_*` (mop, cleaning mode, map) and
  consumable sensors
- `media_player.lg_webos_tv_oled55c31la_2` (webOS),
  `media_player.lg_webos_tv_oled55c31la` (Cast),
  `media_player.living_room_lg_webos_tv_aa90` (HomeKit)
- `notify.tibbss25`, `device_tracker.tibbss25`, phone battery sensors

## Backups

- Daily, automatic, encrypted, keeps 3 copies, includes database
- Two targets: inside the VM (`hassio.local`) and network storage `haosbackups`
- `haosbackups`: CIFS, server 192.168.0.26, share `haos-backups`, user `bbrrck`
- Files land in `/srv/data/backups` on the server, about 50 MB each
