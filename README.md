# ESPHome water meter (XIAO ESP32C6, battery + solar)

Counts pulses from a reed switch on a water meter and reports the total to Home Assistant
over WiFi. The board deep-sleeps between pulses and only turns WiFi on to report, so it can
run from a small LiPo topped up by a solar panel.

I use it on the water meter issued by **Sydney Water**, where the reed switch picks up
one pulse every **0.5 L** (`liters_per_pulse: "0.5"`). For other meters, check the meter's
face or datasheet for the litres per pulse and set it to match.

- `water-meter.yaml` — the ESPHome config (deploy with ESPHome Device Builder).
- `secrets.example.yaml` — the secrets it needs; copy to `secrets.yaml` (git-ignored).
- `board/` — board layout and renders.

## Hardware

- Seeed Studio XIAO ESP32C6
- Reed switch on the water meter (one pulse per `liters_per_pulse`, default 0.5 L)
- Always-on switch (keeps the board awake on WiFi for updates)
- 3.7 V LiPo on the BAT pads, charged from USB-C / a 5 V solar panel
- Battery divider: 2 × 1 MΩ (1 %) + 100 nF ceramic

| Connection | Pins |
|---|---|
| Reed switch | D1 (GPIO1) ↔ GND |
| Always-on switch | D2 (GPIO2) ↔ GND |
| Battery divider | BAT+ → 1 MΩ → A0 (GPIO0) → 1 MΩ → GND, 100 nF from A0 to GND |
| LiPo | BAT+ / BAT− pads on the back of the XIAO — **check polarity before connecting** |

## How it behaves

- Each reed pulse wakes the board, which counts it and goes back to sleep (no WiFi).
- It reports 1 min after the first unreported pulse, and at least every hour (heartbeat).
- Failed reports retry with backoff (10 min, doubling up to 1 h).
- **Always-on mode:** close D2 (LED solid) to keep it awake on WiFi for OTA updates.
- **Remote stay-awake:** turn on the Home Assistant toggle helper
  `input_boolean.water_meter_stay_awake`; at its next report the board stays awake for 15 min
  (LED pulsing), then turns the helper off and sleeps.

## Setup

1. Copy `secrets.example.yaml` to `secrets.yaml` (or add the keys under Secrets in Device
   Builder) and fill in WiFi, an API key and your meter's current reading in litres.
2. Check `liters_per_pulse` matches your meter.
3. Flash once over USB, then update wirelessly with D2 closed.
4. In Home Assistant:
   - Create a **Toggle** helper named "Water Meter Stay Awake".
   - In the ESPHome integration options for the device, enable
     **"Allow the device to perform Home Assistant actions"** (used to turn the helper off).
   - Add **Water Total** under Energy → Water consumption.

`meter_base` is applied once per new value; deploy a new reading to resync with the dial.
Before a full flash erase, update it to the current reading first.
