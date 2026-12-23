# KoboAgentTools

Pure-stdlib Python 3 CLI utilities for driving a Kobo eReader over Telnet during automated on-device testing (originally built for qualifying NickelMenu on Kobo OS 6.0 / Qt 6).

Designed for both humans and coding agents:
- **Zero external dependencies** — pure Python 3 socket Telnet client (compatible with Python 3.13+/3.14+ where `telnetlib` was removed).
- **Binary-safe over Telnet** — uses `printf '\x..'` for Linux `input_event` injection and `openssl base64` / BusyBox `base64` for file push/pull and PNG screenshots.
- **Validated screenshots** — `kobo-power -s` polls for a newly created `/mnt/onboard/screen_*.png`, waits for the PNG `IEND` trailer to flush, pulls via temp file, and validates chunk framing + CRC32s before replacing the output file.
- **Multi-touch Protocol A & B support** — `kobo-calibrate` auto-detects `ABS_MT_SLOT` vs `SYN_MT_REPORT` (supporting Kobo OS 6.0 `cyttsp5_mt` Protocol A as well as Protocol B panels) and infers axis transforms (`SWAP_XY`, `INVERT_X`, `INVERT_Y`).
- **Fail fast with structured `--json` output** — deterministic exit codes (`0` = success, `1` = error) and bounded timeouts (`--timeout`, default 15s).

## Installation

Clone directly into a project's `tools/` directory (or anywhere on your `PATH`):

```sh
git clone https://github.com/VTWoods/KoboAgentTools.git tools
```

All tools load calibration from `.env` using the following lookup order:
1. `KOBO_ENV` environment variable (if set)
2. `./.env` in the current working directory (if it exists)
3. `.env` inside the `KoboAgentTools` directory

## Tools

### `kobo-shell`
Runs single-line shell commands, pushes/pulls files, or waits for Telnet on the Kobo (default port `23`; override with `KOBO_PORT`).

```sh
# Run a shell command (use single-line ';'-separated commands)
./kobo-shell "id; pidof nickel" --json

# Push a file to the Kobo
./kobo-shell --push Kobo.tgz /mnt/onboard/.kobo/Kobo.tgz --json

# Pull a file from the Kobo
./kobo-shell --pull "/mnt/onboard/.kobo/Kobo/Kobo eReader.conf" "./backups/Kobo eReader.conf.bak" --json

# Wait up to 60s for Telnet to come up
./kobo-shell --wait 60 --json
```

### `kobo-calibrate`
Calibrates `KOBO_HOST`, power-button, and touchscreen settings into `.env`.

```sh
# Interactive one-time calibration (requires TTY + 3 physical corner taps)
./kobo-calibrate --host 10.0.0.99

# Non-interactive device/env discovery (for agents)
./kobo-calibrate --detect --host 10.0.0.99 --json

# Non-interactive .env write (for scripted setups)
./kobo-calibrate --non-interactive --json \
  --host 10.0.0.99 --port 23 --pwr-dev /dev/input/event2 --touch-dev /dev/input/event1 \
  --protocol A --shot ./shots/00_home.png \
  --raw-max-x 1448 --raw-max-y 1072 --swap-xy 1 --invert-x 1 --invert-y 0
```

### `kobo-power`
Injects a `KEY_POWER` press/release into `PWR_DEV` from `.env`, optionally capturing, pulling, and CRC-validating Kobo's built-in screenshot.

```sh
# Press power button
./kobo-power --json

# Capture and pull a built-in screenshot (requires [FeatureSettings] Screenshots=true)
./kobo-power -s ./shots/home.png --json
```

### `kobo-touch`
Injects a calibrated touchscreen tap (or long-press with `--hold`) at screenshot pixel coordinates `(x, y)` using `.env`.

```sh
# Tap at screenshot pixel (965, 1380)
./kobo-touch 965 1380 --json

# Long-press for 1.0s (e.g. to select text in a book)
./kobo-touch --hold 1.0 180 385 --json

# Preview coordinate mapping without connecting
./kobo-touch 965 1380 --dry-run --json
```

## `.env` Keys

| Key | Description |
|---|---|
| `KOBO_HOST` | Kobo IP address or hostname (e.g. `10.0.0.99`). |
| `KOBO_PORT` | Optional Telnet port (default: `23`). |
| `KOBO_USER` | Optional login user (default: `root`). |
| `PWR_DEV` | Power-button Linux evdev node (e.g. `/dev/input/event2`). |
| `TOUCH_DEV` | Touchscreen Linux evdev node (e.g. `/dev/input/event1`). |
| `MT_PROTOCOL` | Multi-touch protocol: `A` (`SYN_MT_REPORT`, e.g. `cyttsp5_mt`) or `B` (`ABS_MT_SLOT`). |
| `SCREEN_W`, `SCREEN_H` | Screenshot PNG dimensions in pixels. |
| `RAW_MAX_X`, `RAW_MAX_Y` | Touch controller maximum raw X and Y values. |
| `SWAP_XY`, `INVERT_X`, `INVERT_Y` | Axis transform flags (`0` or `1`) from screenshot space to raw touch space. |

## License

Copyright (C) 2026 Mike Woods

KoboAgentTools is licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**. See [LICENSE](LICENSE) for the full text.

