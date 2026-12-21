# Zigbee Scanner for SMHUB

A small app for **SMLIGHT SMHUB OS** that brings the "Zigbee channel energy" tool of the SLZB-06 coordinators to the SMHUB, and goes a bit further:

- **Finds nearby Zigbee networks** (active beacon scan): channel, PAN ID, Extended PAN ID, RSSI, LQI, permit-join.
- **Measures energy on channels 11–26** (min / average / peak over several passes).
- **Ranks the channels** from best to worst, taking into account noise, other Zigbee networks on the channel and whether the channel is one of the "safe" ones (11 / 15 / 20 / 25).
- Shows up in the hub panel like any other app (sidebar + iframe), with a **Spanish / English** UI and light/dark theme.
- **Stops Zigbee2MQTT during the scan and restarts it automatically** (only if it was running).

## Requirements

- SMHUB with **SMHUB OS 1.0.x** (tested on a **SMHUB Nano MG24**, SMHUB OS 1.0.2, smhub-services 1.x and 2.x).
- A Silicon Labs radio running **EmberZNet (EZSP)** firmware, as used by Zigbee2MQTT with `adapter: ember`. TI (CC2652) and Thread/RCP firmware are not supported.
- No extra dependencies: Python 3 standard library only (the SMHUB CPU is RISC-V and `pip` packages with native code are not available).

## How it works

| File | Purpose |
|---|---|
| `app/scanner.py` | Minimal ASH + EZSP implementation: reset, version handshake, `startScan` (active and energy scans), result parsing and channel ranking |
| `app/server.py` | HTTP server and API (`/api/status`, `POST /api/scan`, `/api/result`). Reads the serial port and baud rate from the Zigbee2MQTT configuration and controls the `zigbee2mqtt` OpenRC service |
| `app/index.html` | Web UI (ES/EN) |
| `app/hubauth.py` | Sign-in with the hub's account (see below) |
| `app/icon.svg` | The app's icon |
| `control/` | Package metadata: `control`, `schema.json` (`iframe_port: 8099`, data folder, icon, which hubs it is for), `openrc`, `postinst`, `prerm`, `postrm` |
| `translations/` | The package description in other languages |

Ranking score (lower is better):

```
score = average + 0.25 × (peak − average) + 8 × networks_on_channel + 4 (if not 11/15/20/25) + 2 (if channel 26)
```

## Sign-in

The app uses the **hub's own account**: the same user (e-mail) and password as the hub's panel. The app does not store passwords; it asks the hub's backend on `127.0.0.1:8000` to check them (`POST /api/v2/session` on smhub-services 2.x, `POST /api/v1/login/access-token` on 1.x) and then keeps its own session cookie for 7 days (`app/hubauth.py`). After 5 wrong passwords from one address it waits 5 minutes.

When the hub does not ask for a sign-in (no account set in the hub's security settings), anyone on the network can open the hub's panel, so the app does not ask either, and its page shows a warning. Set an account in the hub to protect both.

## Why it runs as root

The hub shows **Runs as root** on the app's card. The app needs it because it stops and restarts the Zigbee2MQTT service (`rc-service`) around a scan and opens the radio's serial port, which belongs to root. It touches nothing else and does not download or run code from elsewhere.

## Install

**From the hub** (smhub-services 2.2.2 or later): **Apps > Community**, then **zigbee-scanner** and **Install**. Hubs offer updates by themselves.

**By hand** (also on smhub-services 1.x): download `zigbee-scanner_<version>_all.ipk` from the [latest release](https://github.com/gluoncompany/smhub-zigbee-scanner/releases/latest), copy it to the hub and, in the hub's terminal or over SSH:

```bash
sudo opkg install ./zigbee-scanner_<version>_all.ipk
sudo rc-service smhub-services restart   # 1.x only: shows the app in the panel
```

The app is under **Apps** and in the menu, and also at `http://<hub-ip>:8099`.

## Uninstall

**Remove** on the app's page in the hub, or `sudo opkg remove zigbee-scanner`.

## Build

The packaging tool of [smhub-community-apps](https://github.com/smlight-smhub/smhub-community-apps) makes the `.ipk`:

```bash
git clone https://github.com/smlight-smhub/smhub-community-apps
python3 smhub-community-apps/tools/apps.py package . --out out
```

A push to `main` with a new `Version` in `control/control` makes the release by itself (`.github/workflows/release.yml`).

## License

MIT, see [LICENSE](LICENSE).

## Notes

- This is not an official SMLIGHT app. It is listed in the hub's **Community** apps, which SMLIGHT does not check or support. Issues: [here](https://github.com/gluoncompany/smhub-zigbee-scanner/issues).
- The scan needs exclusive access to the radio, so Zigbee2MQTT is offline for 1–2 minutes while it runs.
