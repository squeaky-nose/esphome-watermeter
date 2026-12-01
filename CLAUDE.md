# CLAUDE.md — working notes for this project

ESPHome firmware for a battery/solar water meter on a Seeed XIAO ESP32C6.
User-facing overview, wiring and setup are in `README.md`; this file is the "why" and the gotchas.

## Working on it

- **Never `git commit` or `git push` unless the owner explicitly asks.** Not after a change
  "works", not "while I'm at it". Say it's ready to test and wait.
- Validate locally: `esphome config water-meter.yaml`, then `esphome compile water-meter.yaml`.
  Keep the local ESPHome version in step with the owner's Device Builder (Homebrew `esphome`).
- Deploy: the owner pastes `water-meter.yaml` into **ESPHome Device Builder** and installs
  wirelessly with **D2 bridged** (always-on), or over USB.
- Secrets (`wifi_ssid`, `wifi_password`, `api_key`, `meter_base`) live in `secrets.yaml`
  (git-ignored) and in Device Builder's Secrets. `secrets.example.yaml` lists the keys.
  The repo is **public**: never commit meter readings, IPs, network names or keys.
- Test-only values (short heartbeat/retry/stay-awake) must be reverted before deploying for real.
  The normal values are in the `substitutions` comments.

## Design decisions

- **WiFi + deep sleep, not Zigbee.** On the ESP32-C6, ESPHome only supports *sleepy* Zigbee end
  devices on nRF52, so a Zigbee C6 must stay awake (~20-30 mA), which drains a LiPo in hours to
  days. Zigbee also showed USB/boot problems on the first board (cause never fully pinned down).
  WiFi with deep sleep averages ~0.2 mA. The Zigbee variant was dropped from the repo.
- **Pulses are counted from deep sleep.** The reed (D1) is the deep-sleep wake pin with
  `INVERT_WAKEUP`: the board wakes on the reed closing (counts a pulse) and, if it was still closed
  at sleep time, on it opening (not counted). `armed_for_close` records which way it was armed.
- **Batched reporting.** Report `report_delay_s` after the first unreported pulse, a heartbeat every
  `heartbeat_s`, and failed reports back off (`retry_s` doubling up to `retry_max_s`). While a retry
  is pending, only the retry time decides the next wake (otherwise overdue deadlines caused a 5 s
  wake loop during outages).
- **Timers use `esp_rtc_get_time_us()`**, a never-jumping clock that runs through deep sleep and
  resets at power-on. The system clock is set from Home Assistant (`time: homeassistant`) and is
  used only for displayed timestamps (Sleeps At, Last Boot, Last Check-in), always sent as UTC.
- **Battery is read before WiFi starts.** WiFi transmit bursts make a small LiPo sag 0.2-0.3 V.
  Divider factor is calibrated (`multiply: 2.035`); percentage uses a LiPo discharge table.
  Readings while charging (USB/solar) show the charger voltage, not the true level.
- **Counts are stored as pulses.** `meter_base` (litres) is applied once per new value
  (`applied_meter_base`, sentinel `UINT32_MAX`). If `liters_per_pulse` changes, stored counts are
  converted so the litres stay the same (`applied_lpp_milli`).
- **Remote stay-awake:** the HA toggle `input_boolean.water_meter_stay_awake` is read after each
  report; if on, the board stays awake for `stay_awake_s`, then turns the helper off (needs
  "Allow the device to perform Home Assistant actions"; `HA Actions` shows whether it's allowed).
  If it can't turn the helper off, it ignores it until it sees it off (`stay_awake_expired`).
- **Sub-devices** (Network, Power, Activity, Remote Access, Settings) keep the main device tidy.
  ESPHome 2026.11+ requires `relation: child` on each. Water Total stays on the main device so its
  history and the Energy dashboard are never affected by moves.

## Gotchas (learned the hard way)

- **ESP-IDF pull resistors in deep sleep:** with `CONFIG_ESP_SLEEP_GPIO_ENABLE_INTERNAL_RESISTORS`
  on (default), a pin that wakes on HIGH gets a *pull-down*, so "reed opened" could never wake the
  board and pulses were missed. It's disabled; pull-ups are set manually before sleeping.
- **USB serial on the C6:** opening the port can reset the chip, and badly timed opens (repeated
  reconnects, or at the moment R is pressed) can leave it in ROM download mode
  (`boot:0x16 DOWNLOAD`). Recover with a plain unplug/replug (don't hold B). The USB log also
  disappears on every deep sleep; attach once at boot and stay attached rather than looping.
- **Safe mode counts every short boot**, including USB-induced resets. Forcing WiFi on in
  `on_safe_mode` once caused a boot loop on the old board; safe mode now only lights the LED.
- **LiPo polarity is not standardised.** A reversed battery made the first board boot-loop and
  likely damaged its charger (red LED flashing on battery alone). Check red = BAT+ with a meter.
- **Red charge LED:** flashing = charging (or no battery); off = full/no input. Flashing on battery
  alone means a charger fault.
- **A full flash erase re-applies `meter_base`.** Update it to the current dial reading first.
- **UniFi client blocks can linger** on the access points after unblocking (board associates but
  never gets an IP); restarting the APs cleared it. The firmware's retry backoff handled the outage.
- **Device Builder "online" status lags** for a sleeping device; installs work whenever the board is
  awake. A short `stay_awake_s` can expire during compile; use D2 for installs.
- **HA needs re-setup after a board swap** (it pins the device MAC): delete and re-add the ESPHome
  device, re-enable "allow actions", fix any `_2` entity IDs.
- ESPHome sensor values are 32-bit floats: totals are exact only up to ~16.7 million.

## Test checklist (after firmware changes)

1. **Pulse:** with D2 open, tap D1 to GND; Water Total rises by `liters_per_pulse` ~1 min later.
2. **Hold:** hold one tap ~3 s (reed closed at sleep) and confirm the next taps still count.
3. **Always-on:** bridge D2 → LED solid, stays connected; remove → Always-on Mode off, sleeps.
4. **Remote stay-awake:** helper on, tap D1 → LED pulses, Sleeps At in ~15 min; helper off → sleeps.
5. **Heartbeat:** Last Wake Reason `heartbeat` and Last Check-in updating hourly.
6. **Backoff:** block the device on WiFi; Failed Reports climbs slowly, recovers when unblocked.
7. **Battery:** on battery only, Battery Voltage within ~0.05 V of a multimeter.
