# Firmware

> **Do not put firmware v1.4.2 (the current source) on a drifter you will release.** When waking from sleep, the board can restart over and over until the signal stops and the battery runs out. It happens mostly on boards without the flash-voltage eFuse set, which is usually how new boards ship. Do not burn the eFuse to work around it: that cannot be undone, and a mistake can make the board unusable. Do not go back to an older version either, because older versions have this or other problems. On unit 1, set to behave like such a board and running on battery only, the signal stopped after 11 days (2026-11-04 to 11-16). A fixed version has not been tested yet. Details: [CHANGELOG](drifter_a7670_cat1/CHANGELOG).

> **펌웨어 v1.4.2(지금 이 저장소의 소스)를 물에 띄울 기기에 넣지 마세요.** 잠에서 깰 때 재시작을 되풀이하다 신호가 끊기고 전지를 다 쓸 수 있습니다. 주로 플래시 전압 eFuse를 설정하지 않은 보드에서 생기며, 새로 산 보드는 대개 설정되어 있지 않습니다. 이 문제를 피하려고 eFuse를 직접 굽지 마세요. 되돌릴 수 없고, 잘못 구우면 보드를 쓰지 못할 수 있습니다. 옛 버전에도 이 문제나 다른 문제가 있으니 대신 쓰지 마세요. 1호기를 그런 보드와 같은 조건으로 전지만 써서 시험했더니 11일 뒤 신호가 끊겼습니다(2026-11-04~11-16). 수정한 버전은 아직 시험 전입니다. 자세한 내용은 [CHANGELOG](drifter_a7670_cat1/CHANGELOG)에 있습니다.

ESP32 + A7670 (LTE Cat.1 bis) + L76K GNSS. **FF-ID schema v1.1** ([data/schema.md](../data/schema.md)).

Wake on a timer → **GPS fix first** (so an observation is kept even with no coverage) → append to an RTC store-and-forward buffer with a monotonic `seq` → modem on → network → POST buffered records oldest-first → deep sleep. The device sends points; the server assembles the track and never trusts arrival order (it orders by `ts_fix`/`seq`).

Reference firmware: [`drifter_a7670_cat1/drifter_a7670_cat1.ino`](drifter_a7670_cat1/drifter_a7670_cat1.ino) (MIT).

## v1.1 payload (what each ping carries)

```json
{"device_id":"ff-kr-bs-u0001","site_id":"nakdong-hakjang","seq":1487,
 "lat":35.105600,"lon":128.943100,"batt":4.02,
 "sample_interval_s":1800,"fix_quality":1.4,"gnss_source":"l76k",
 "ts_fix":"2026-07-10T09:00:00Z","ts":"2026-07-10T09:00:00Z"}
```

- `seq` — monotonic per-device counter. Survives deep sleep (RTC memory) **and** power loss (NVS). The server dedups and detects gaps by `seq`.
- `ts_fix` — the GPS UTC time of the fix (the observation time). Legacy `ts` is sent with the same value for older ingest servers (schema 1.0→1.1 mapping).
- `sample_interval_s` — the sleep time chosen after this record (voltage-adaptive since 2026-09-26; required by the schema for mixed-cadence weighting).
- `flags` — recovery bits (2026-09-26): `0x01` recover-request · `0x02` out of recovery zone · `0x04` stranded (within 50 m for 6 h) · `0x08` last report before shutdown (first time below 3.55 V) · `0x10` revived (was low, recovered above 3.75 V). `0` = normal.
- `fix_quality` — HDOP from the L76K (omitted when invalid); `gnss_source:"l76k"`.
- **Store-and-forward**: up to 16 records buffer in RTC memory across sleep cycles; a cellular dead zone does not lose observations. Power loss drops the buffer (documented tradeoff) but never reuses a `seq`.

## Test paths and recovery mode (2026-09-26)

- **Release vs bench build** (`RELEASE_BUILD`, v1.3, 2026-09-28): the default is now the **release build** (`RELEASE_BUILD 1` forces `USE_WIFI 0`, `BENCH_HTTP 0`, `USE_INA219 0` — LTE + HTTPS to the production server). Until v1.2 the defaults were Wi-Fi + bench, so a unit sealed without editing would never use LTE. For bench tests build with `RELEASE_BUILD=0` (commands under Toolchain) or change that one line in the IDE.
- **Wi-Fi test mode** (bench build, `USE_WIFI 1`, added 2026-09-12): the ESP32 sends over Wi-Fi (phone hotspot or office AP, 2.4 GHz only) so you can prove GPS and server round-trip before a SIM arrives. Wi-Fi drops within tens of metres of the bank — **release units use the release build (LTE).**
- **v1.3 changes** (expert review 2026-09-28; compiled only, not yet run on a board): see [`drifter_a7670_cat1/CHANGELOG`](drifter_a7670_cat1/CHANGELOG).
- **Voltage-adaptive interval** (`ADAPTIVE_INTERVAL`): ≥3.90 V 60 min · ≥3.70 V 120 min · ≥3.50 V 360 min · below 720 min. Out of the recovery zone with ≥3.90 V: 30 min.
- **Recovery zone**: set `ZONE_LAT`, `ZONE_LON`, `ZONE_RADIUS_M` per release site (radius 0 disables).
- **Low-battery memory in NVS**: the protection circuit may cut power and wipe RTC memory, so the "was low" mark survives in NVS to produce the `revived` flag.
- All thresholds are initial values. **Compiles as of 2026-09-26 in all three modes (Wi-Fi, LTE bench HTTP, LTE HTTPS); not yet bench-tested on a board.**

## Toolchain

- Arduino IDE, ESP32 Arduino core 3.0.x, board "ESP32 Dev Module"
- Command line (core 3.0.7, arduino-cli 1.3.1):
  - Release build (default): `arduino-cli compile -b esp32:esp32:esp32 firmware/drifter_a7670_cat1`
  - Bench build, Wi-Fi + local plain HTTP: `arduino-cli compile -b esp32:esp32:esp32 --build-property "build.defines=-DRELEASE_BUILD=0" firmware/drifter_a7670_cat1`
  - Bench build, LTE + plain HTTP (ngrok tcp): `arduino-cli compile -b esp32:esp32:esp32 --build-property "build.defines=-DRELEASE_BUILD=0 -DUSE_WIFI=0" firmware/drifter_a7670_cat1`
  - Flash use v1.3 (2026-09-28): see the CHANGELOG. v1.2 (2026-09-26): Wi-Fi mode 949,785 bytes (72%), LTE bench 335,389 (25%), LTE HTTPS 338,797 (25%).
- Libraries: **lewisxhe/TinyGSM-fork** (required; stock TinyGSM lacks the A7670 macro — uninstall stock), TinyGPSPlus, ArduinoHttpClient. `Preferences` ships with the core.

## Configure

- Device ID — not a setting since v1.3.1. Each board creates its own from the chip ID (`ff-` + 12 hex digits) and prints it on the serial monitor. Use it when you register the device.
- `APN` for your SIM (Soracom `soracom.io` user/pass `sora`; 1NCE `iot.1nce.net`; KT MVNO `lte.ktfwing.com`; SKT MVNO `lte.sktelecom.com`; LG U+ and U+ MVNOs such as HelloMobile `internet.lguplus.co.kr`). The A7670G covers the LTE bands of all three Korean carriers (B1/B3/B5/B7/B8). The "no LG U+" limit applies only to **global IoT roaming SIMs** (1NCE / Soracom roam on KT/SKT only); a participant's own domestic LG U+ SIM is fine on paper, but not yet tested on this board. In Korea use a **voice-inclusive plan** and activate the SIM in a phone first, then move it to the board.
- `SERVER_HOST` / `SERVER_PATH` — bench with the bundled `ingest_server.py` (`BENCH_HTTP 1`), then promote to HTTPS (`BENCH_HTTP 0`).
- `ADAPTIVE_INTERVAL` — `true` by default (voltage-adaptive interval). For bench tests set it to `false` **together with** `SLEEP_MINUTES = 5`; otherwise the voltage tiers override `SLEEP_MINUTES`.
- `SLEEP_MINUTES` — see [hardware/ELECTRONICS_POWER.md](../hardware/ELECTRONICS_POWER.md) for the honest endurance table (all figures estimates pending bench measurement).

## SIM attach test (`sim_check/`)

[`sim_check/sim_check.ino`](sim_check/sim_check.ino) checks only whether a SIM attaches to a network on this board, without our server: modem AT response → SIM ready (`AT+CPIN?`, ICCID, IMEI) → network registration (`AT+CEREG?`, up to 3 min; 1 = home, 5 = roaming) → IP → one plain HTTP GET to `http://example.com`. Results print on the serial monitor at 115200; afterwards the monitor passes AT commands straight to the modem. Default APN is `internet.lguplus.co.kr`; uncomment the SKT or KT line for those networks. Before inserting the SIM: power off, connect the LTE antenna first, and turn off the SIM PIN lock and the carrier's SIM-protection service. Compiles as of 2026-09-26; not yet run on a board.

## Gotchas

- GPS is the separate L76K chip on its own UART (NMEA via TinyGPSPlus), not the modem's AT GNSS.
- Test with the 18650 installed. USB-only power browns out on the ~2 A transmit peak and looks like a modem fault.
- The v1.1 flow order (GPS → modem) differs from the original bench-validated v1.0 order (modem → GPS). Primitives are unchanged, but **re-run the bench sequence before deploying a fleet** (honesty: no improvement claims before measurement).
- Start with plain HTTP, promote to HTTPS after the pipeline works end to end.

## Security & supply chain

Two hard requirements before any **real** deployment. Both are honest gaps in the reference build today — documented here rather than silently assumed fixed.

**1. TLS is encrypted but not yet authenticated.** In production mode (`BENCH_HTTP 0`) the firmware POSTs over HTTPS/443 with `TinyGsmClientSecure`. But on the A76xx the secure client **does not verify the server certificate unless you configure a CA certificate and enable server authentication** — so out of the box it is open to a man-in-the-middle (a hostile cell/roaming network could impersonate the server and read/alter observations). To close it:

- Obtain the server's CA/root certificate (PEM) — e.g. the Let's Encrypt / ISRG Root for `openc.caresea.kr`.
- Before the first `client.connect(...)`, set it and require verification, then **verify hostname** matches: `client.setCACert(PROD_CA_PEM);` plus the fork's SSL auth-mode / SNI configuration (`AT+CSSLCFG` "authmode" = verify server, "sni"/"servername" = the host). The reference `.ino` marks the exact call site with a `TLS-AUTH` comment and a commented hook.
- **Verify on hardware.** Per this repo's ethic (no improvement claims before measurement), do not treat TLS auth as working until you have watched a build *reject* a wrong/self-signed cert on the bench. A cert that never expires-checks is not authentication.

**2. Pin the modem library to a commit.** The build requires **lewisxhe/TinyGSM-fork** (stock `vshymanskyy/TinyGSM` lacks the `A7670` macro). "Use the fork" is a supply-chain risk if it means "whatever HEAD is today." For a fleet build, **install a pinned commit**, not a moving branch:

```
git clone https://github.com/lewisxhe/TinyGSM ~/Arduino/libraries/TinyGSM-fork
cd ~/Arduino/libraries/TinyGSM-fork && git checkout <COMMIT_SHA_YOU_VERIFIED>
```

Record the SHA you bench-verified next to your build (Arduino Library Manager cannot pin, so a production build must use a manually checked-out commit). Re-verify after any bump. Same discipline for TinyGPSPlus and ArduinoHttpClient versions.

Bench mode (`BENCH_HTTP 1`) is **plaintext HTTP over an ngrok tcp tunnel** — correct for a bench loop, never for real observations. Do not collect real data in bench mode.

## Bench re-verification checklist (v1.1, after the adversarial-review fixes)

1. **GPS power gate**: with `BENCH_HTTP 1`, confirm NMEA bytes arrive **before** the modem PWRKEY runs (serial shows a fix, or on failure `NMEA chars=` > 0).
   - ★**Schematic-confirmed** (docs/구멍_해결_2026-07-11.md, hole A2): the L76K VCC sits on the **V3V rail gated by GPIO12 (BOARD_POWERON) OR USB VBUS** — it does **not** depend on modem power-on. `getFix()` already raises `BOARD_POWERON` HIGH first, so GPS-first is expected to work. The old "move `modemPowerOn()` earlier" fallback is therefore **not** needed if `BOARD_POWERON` is HIGH.
   - ★**Verify on battery only** (USB disconnected): with USB, VBUS keeps V3V alive regardless of GPIO12, masking the gate. If `chars=0` on battery, probe V3V (TF-card VDD pad / PX header pin 16): it should read 0 V at GPIO12 LOW and 3.3 V at HIGH.
2. **Full cycle**: fix → buffer → POST 200 → deep sleep → wake, `seq` +1 each wake. Then kill coverage (unscrew LTE antenna) for 2–3 cycles and confirm the buffer flushes in one batch on recovery.
3. **HTTPS build**: `BENCH_HTTP 0` compiles under `TINY_GSM_MODEM_A76XXSSL` and POSTs over 443 (the modem class changes — re-verify attach; check the SSL client's CA-validation default).
4. **Sleep current**: measure before/after the GPIO-hold fix and update [hardware/ELECTRONICS_POWER.md](../hardware/ELECTRONICS_POWER.md) estimates with measured values.

> ★**First attach is the hardest step — instrument it or lose days.** A cold unit (no cached network) takes a while to register, and a silent failure looks identical whether the cause is a loose antenna, the wrong band, a roaming rejection, or a SIM that was never activated. Before you trust attach: enable `#define TINY_GSM_DEBUG Serial` (AT echo), and log `getSignalQuality()` (CSQ), `getRegistrationStatus()`, `getOperator()`, `getModemInfo()` around the attach; give the **first** attach **120–180 s** (a 60 s `waitForNetwork` is too short for a cold roam); and on failure retry 1–2× within the same wake before deep-sleeping. Global IoT SIMs attach on **KT/SKT only** — confirm the operator you actually landed on, not the one you expected.
