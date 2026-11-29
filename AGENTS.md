# AGENTS.md

This file provides guidance to agents when working with code in this repository.

Personal fork of OpenEnergyMonitor `emontx3` (Arduino/AVR firmware for an emonTx V3.4, plus hardware files and docs). There is no unit-test suite and no linter.

## Which firmware is actually deployed
- Only `firmware/emonTx34/emonTx34_DS_jeelib_classic/` is the author's own deployed sketch (see README "My Setup"). It carries local patches; other firmware dirs are untouched upstream copies. Do not "fix" or reformat them.
- Local patches in the deployed sketch (commits 4df6717, 3034123) that look like bugs but are intentional:
  - `if (ACAC && 0)` for CT2/CT3/CT4 forces apparent power (`Vrms` × current) instead of real power. Leave as is. Only CT1 can report real power.
  - `Vrms = 230` and `Vcal = 245` (EU AC-AC adapter) are tuned values. The old 268.97/250 values are commented out.
  - `nodeID = 10`, `RF69_COMPAT 0` (JeeLib classic RFM12B-compatible packet format, 433 MHz). The receiver (emonHub on a Raspberry Pi) expects that format, so don't change it.
- The `version` constant is `35` while the changelog and header stop at V3.4. Bump `version` when changing firmware behaviour.
- The changelog is duplicated: the header comment in the `.ino` and `changelog.md`. Update both.

## Build / upload
- No toolchain is installed locally. The author uploads with the Arduino IDE through a USB-UART programmer (README "Uploading"). Serial monitor: 115200 baud, "Both CR & NL".
- PlatformIO configs exist per sketch (`platformio.ini` with `src_dir = .`, so the `.ino` files sit next to the ini). Build one sketch with `pio run -d firmware/emonTx34/emonTx34_DS_jeelib_classic`.
- Never run `pio run -d firmware`. That is what the legacy `.travis.yml` does, but there is no `platformio.ini` at `firmware/` and the Travis badge in README points at upstream. Treat CI as dead.
- Library pins matter: `DallasTemperature @3.7.7`, and JeeLib pinned by git SHA `f097c00...` in the deployed sketch's ini. `emonTx34_CM` uses unpinned openenergymonitor GitHub libs.
- `.gitignore` ignores `*.hex` (including the `compiled/` hex files under `firmware/emonTH/`, which are not tracked). Use `git add -f` if you really need to commit one.

## Sketch conventions
- Each sketch is split into `<name>.ino` and `<name>_config.ino` (serial/EEPROM config menu). Arduino concatenates them, so there are no headers and globals are shared across the two files.
- Pin/hardware constants (e.g. `DIP_switch1`=D8, `pulse_count_pin`=3) are emonTx V3.4-specific. V3.2 uses INT0/D2 for pulses.
- Radio payload is the packed `emontx` struct in the `.ino`. Field order and types must match the `datacodes` in the emonHub decoder (the sketch header documents it). Changing them breaks the Home Assistant sensors.
- `library/emonEProm` is a local copy of the EEPROM config library. The CM/3Phase sketches don't use it; their `platformio.ini` fetches it from GitHub. The deployed `emonTx34_DS_jeelib_classic` sketch doesn't include it at all.

## Repo layout gotchas
- `docs/` is the upstream OpenEnergyMonitor documentation (Sphinx-style `index.rst` plus markdown). `README.md` holds the author's personal setup notes (CT-to-fuse mapping, MQTT topic `emonhub/rx/10/values`, 5 values `power1..4,Vrms`).
- `hardware/V3.x.y/` holds Eagle `.brd`/`.sch` files and Gerber zips for each board revision. The author's board is V3.4.x. Treat them as binary or large XML and don't hand-edit them.
- `testing/` holds standalone PlatformIO sketches for DS18B20 (counterfeit detection). They are unrelated to the main firmware.
- `.DS_Store` is gitignored (macOS).
