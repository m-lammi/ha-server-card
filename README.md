# HA Server Card

A Home Assistant Lovelace card showing my home server rack as a rendered
scene, with live status callouts for each device in the rack:

- **Switch** — online state, client count, PoE used, uptime
- **Router** — internet up/down, latency, uptime, download/upload throughput
- **Proxmox** — online state, uptime, CPU, RAM, disk, temperature
- **TrueNAS** — online state, uptime, CPU, RAM, disk, temperature

Values are colour-coded (green / amber / red) and devices that go offline
show a red status dot with their metrics blanked.

> **Note:** the artwork is a rendering of my actual rack. This will not work
> with anyone else's setup, so there is no point forking it. It is public
> only so HACS can install and update it.

## Install (HACS custom repository)

1. HACS → ⋮ → Custom repositories → add this repository as an **Integration**.
2. Install **HA Server Card**, restart Home Assistant.
3. Settings → Devices & services → Add integration → **HA Server Card**.
4. Add the card to a dashboard and pick your entities in the visual editor.

## Card configuration

Entities are picked per device in the visual editor. When first added, the
card guesses Beszel machines (status/uptime/CPU/RAM/disk/temperature) and Omada
Open API router/switch devices; everything can be changed afterwards.

| Device | Entities |
|---|---|
| Switch | status, clients, PoE used, PoE budget, uptime, CPU/RAM (optional), per-port PoE sensors (port LEDs glow while supplying power) |
| Router | internet status, latency, uptime, download, upload, CPU/RAM (optional) |
| Proxmox / TrueNAS | status, uptime, CPU, RAM, disk, temperature |

Uptime sensors can report either a length of time (Beszel) or a start time
(Omada); the card works out the rest.

`mode` sets light or dark: `auto` (default, dark from sunset to sunrise),
`theme` (follows the Home Assistant theme), `day` or `night`.

## Licence

MIT. The rack artwork is a rendering of a private setup; please do not reuse
it to represent another system.
