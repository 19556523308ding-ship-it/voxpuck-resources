# VoxPuck Resources

Official resources for **VoxPuck** — an ESP32-S3 (N16R8) AI voice kit.
*The little puck that talks back.*

- Pre-order / product page: https://voxpuck.eyuwan.cn/
- Community forum: https://forum-nodebb.eyuwan.cn/

## Two editions

| | Edition A — Xiaozhi AI | Edition B — Voice Satellite |
|---|---|---|
| Brain | Xiaozhi cloud conversation service | Your own Home Assistant + Assist pipeline (ESPHome) |
| Account | Xiaozhi account required; audio is sent to the cloud service | No third-party cloud account; you run the server |
| Best for | Talk to an AI assistant out of the box | Home control inside your own Home Assistant |

Both editions: USB-powered, **no battery, no power adapter included**, firmware pre-flashed.

## Status (2026-12-11)

Pre-order validation stage. The sample unit has not completed our own
verification yet, so this repository currently contains templates and
checklists only. Verified firmware builds, the Edition B ESPHome YAML and
the original enclosure files will be published here (and as Releases)
after sample testing — nothing here is marked "verified" before that.

## Layout

- `templates/` — help-request template (copy into forum posts)
- `hardware/` — wiring checklist, BOM (after verification)
- `firmware/` — Edition A/B firmware notes and builds (after verification)
- `enclosure/` — original enclosure STL/3MF (after print testing)
- `docs/` — quick-start guides

## Third-party resources

Third-party firmware, wake-word models, STL files and artwork are **not**
hosted here. The forum keeps an index with author, license and original
links. XiaoZhi / ESP32 / Espressif names are used only to describe
compatibility; VoxPuck is not affiliated with those projects.
