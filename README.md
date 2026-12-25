# 🌡️ Server Room Monitor — a 24/7 Monitoring System (hardware → cloud → Telegram)

> An end-to-end monitoring system I designed and built myself for a data-center / server room: **custom sensor nodes → a metrics pipeline → a live web dashboard → instant Telegram alerts**. Hardware, firmware, backend, web and bot — all by one person.
>
> *All site addresses, IP ranges, hostnames, device models, people and the organization are intentionally omitted. This is a sanitized portfolio write-up, not an operations manual.*
>
> Author: Olimjon Usmonov (**CyberLab**) · [t.me/CyberLabz](https://t.me/CyberLabz)

---

## The problem
A server room was running hot (peaks above the safe limit), with one of two A/C units failing and **no monitoring at all** — no history, no alerting, nobody knew about a problem until someone walked in. I built a system that watches temperature, humidity, the A/C units, mains power/UPS and the servers' own sensors **around the clock**, shows everything on a dashboard, and messages Telegram the moment something goes wrong.

## Architecture in one line
```
Sensors → ESP32 nodes (ESPHome) ┐
Server BMCs (Redfish, read-only) ┤→  Prometheus → rules → Alertmanager → web + Telegram bot
Storage arrays (SNMP, read-only) ┘        └── hourly → PostgreSQL archive
```
Everything runs in **Docker on a small Ubuntu mini-PC**. The web app pushes live updates to the browser; the Telegram bot only speaks up when there's a problem.

## Hardware I built
- **Sensor nodes on ESP32 / ESP32-Ethernet** (ESPHome firmware): temperature (DS18B20), temperature+humidity (SHT31), **power metering (PZEM)**, A/C control via **IR**, and a current clamp.
- **Mains-loss detection without extra batteries:** a spare charger on the wall socket feeds 5 V through a resistor divider into a node's GPIO — when 5 V disappears, mains is down. Combined with the PZEM on the servers' UPS feed, the system reports *"mains lost, servers on UPS"* and *"mains back, was down N min."*
- The monitoring box has its **own small UPS** so it keeps reporting during an outage.

## Backend & pipeline
- **Prometheus** scrapes all nodes every 15 s; **Alertmanager** evaluates the rules.
- Server internals (inlet temp, CPU, fans, power) read over **Redfish (BMC, read-only)**; storage arrays over **SNMP**; GPU metrics via DCGM. **No write command is ever sent to a server** — no BIOS, fan or clock changes.
- **PostgreSQL archive:** every hour the avg/min/max of each sensor is written; if the box was down, missed hours are backfilled from Prometheus. **Data is never deleted** — the app's DB user has *no DELETE grant* on the archive tables.

## Web dashboard
Live pages (SSO login, role-based):
- **Overview** — room temp/humidity, power/UPS, per-A/C cards (supply/return air, delta, power draw), rack front/back temps, 24-h chart.
- **Servers** — per-server inlet, CPU, fans, watts; total IT load and a "is one A/C enough?" indicator.
- **A/C units** — status, charts, operator buttons (each behind a confirmation dialog).
- **Alerts** — active + history.
- **Archive** — a **month calendar heat-map** (green/yellow/red by temperature), click a day for a 24-h table and **Excel export**.
- **Sensor health** and an **admin-only audit log**.

Access is **SSO / OIDC** with three roles (viewer / operator / admin), 8-hour sessions, MFA for privileged roles. Nothing is exposed to the internet directly.

## Telegram bot
- Alerts arrive with an **Acknowledge button**; only operators/admins can ack.
- **Escalation tiers:** warning → group once; high → group + on-call every 10 min; critical → everyone, every 10 min, next person added after 30 min; emergency → every 5 min. Stops on acknowledge, a `✅ Resolved` follows.
- Commands: `/status`, `/alerts`, `/ac`, `/help` — only for listed chat IDs. Runs on **long-polling**, so no inbound port is opened.

## A/C defrost automation (feature-flagged)
A safe auto-defrost routine: detect a frozen unit (supply ≤ 0 °C for 10 min), **verify the other unit can carry the load** before acting, switch the frozen unit to *fan-only* (never OFF), return it to cooling once thawed, and bail out with an alert on timeout or if the room heats up. Every step is logged to the audit trail and Telegram. **The system has no "A/C OFF" command at all** — that IR code is deliberately not stored.

## Reliability
- ESPHome **watchdog** + auto-reboot on 5-min network loss; a silent sensor raises `up == 0` after 3 min (never a false "all good").
- Bad sensor readings (e.g. DS18B20's 85.0 / −127) are filtered out.
- **External watchdog** (Healthchecks.io): if the whole stack goes quiet, Healthchecks notifies — so a dead monitor can't hide.
- **Fallback path:** a sensor node messages Telegram directly on power-loss or over-temp even if the main box is dead.
- BIOS auto-power-on after an outage; Docker `restart: unless-stopped`; a **Clonezilla clone** of the working box for 1-hour recovery.
- **Monthly failure-injection tests:** cut power, drop Wi-Fi, heat a probe with a hair-dryer — each must fire the right alert.

## Security principles
- Secrets in `.env` / `secrets.yaml`, **never committed**.
- **SSH key-only**, password login disabled; Wi-Fi/Bluetooth off once wired — the box never bridges two networks.
- Docker's port bypasses the host firewall, so the web port is locked to the reverse proxy with an explicit `DOCKER-USER` rule.
- BMC accounts are **read-only**; sensor nodes can only reach the Telegram API; the public DNS name is IP-restricted at the proxy (mobile internet gets a 403 — verified).

## Tech stack
ESP32 · ESPHome · Prometheus · Alertmanager · PostgreSQL · Docker · Grafana (node_exporter / DCGM) · Telegram Bot API · OIDC SSO · reverse proxy + WAF · Redfish · SNMP · Ubuntu

## Status
Live: sensor pipeline, Prometheus/Alertmanager, PostgreSQL archive, web dashboard, Telegram bot (with escalation), external watchdog. **363+ automated tests** across the web, bot and archive layers. Remaining: full A/C control nodes (awaiting parts) and enabling the defrost automation after a technician sign-off.

---
This is one half of a pair of portfolio projects — its sibling is **ai-doctor** (on-site, offline PC diagnostics). One watches **many hosts, always on**; the other diagnoses **one PC, on the spot**.

*Follow the build on Telegram: [t.me/CyberLabz](https://t.me/CyberLabz) 🦉*
