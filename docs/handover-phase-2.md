# Handover: phase 2, sensors

Written 2026-12-30, at commit `ca8bdcc`. Read this with the
[implementation plan](implementation-plan.md), which holds the pin map, wiring and risks.

## Where things stand

| Item | State |
|---|---|
| Phase 1 firmware | Written. Rebuilt from a clean copy: compiles on ESPHome 2026.12.3, 11.8% of the app slot. The test-card variant compiles too, with the phase 2 sensors included |
| Phase 1 hardware checks | **Not done yet.** Phase 1 is code-complete, not finished |
| Phase 2 firmware | Written (part 2a done). Compiles together with phase 1, 12.4% of the app slot |
| Hardware | Some parts are bought, see the parts list in the plan. No hardware test has been done |

Phase 2 therefore has two parts. **2a** is done. **2b** waits for hardware, and
starts with the phase 1 checks.

## Working agreement

- Work directly on `main`: commit and push there, no feature branches or pull requests.
- `firmware/secrets.yaml` is git-ignored. Never commit it or paste its contents in a chat.
- To validate or compile without real credentials, copy `firmware/` to a temporary folder
  and use dummy secrets there. The API key must be valid base64: `openssl rand -base64 32`.

## 2a. Firmware, no hardware needed (done)

The steps and draft are kept for reference. The current code is in
[`firmware/packages/sensors.yaml`](../firmware/packages/sensors.yaml).

1. Create `firmware/packages/sensors.yaml` from the draft below.
2. In `aquarium.yaml`, add `sensors: !include packages/sensors.yaml` under `packages:`,
   and these substitutions (whole numbers and decimals both work):

   ```yaml
   # Calibration, measured in phase 3
   flow_pulses_per_litre: "330"     # from the sensor listing, F = 5.5 x L/min
   tds_k: "1.0"
   level_full_distance_cm: "10.0"   # sensor to water surface when the tank is full
   ```
3. Show the four readings on the display test page, with `--` when a reading is unavailable.
4. Validate, compile, and update the status lines in `README.md` and the plan.

*Done when:* it compiles and is pushed. Leave alerts, limits, graphs and the final layout
for phase 4.

### Draft `packages/sensors.yaml`

```yaml
one_wire:
  - platform: gpio
    pin: GPIO40
uart:
  rx_pin: GPIO12
  baud_rate: 9600
sensor:
  - platform: dallas_temp
    id: water_temperature
    name: Water temperature
    update_interval: 30s
    filters:
      - filter_out: nan     # one bad read is not a fault
      - timeout: 2min
  - platform: pulse_counter
    id: filter_flow
    name: Filter flow
    pin: GPIO13
    update_interval: 10s
    unit_of_measurement: L/min
    device_class: volume_flow_rate
    icon: mdi:pump
    accuracy_decimals: 1
    filters:
      - multiply: !lambda return 1.0f / float(${flow_pulses_per_litre});
  - platform: a02yyuw
    id: water_distance
    name: Water distance
    entity_category: diagnostic
    filters:
      - median: {window_size: 31, send_every: 30, send_first_at: 15}   # about 3 s
      - throttle: 10s
      - timeout: 2min
  - platform: template
    id: water_level
    name: Water level
    unit_of_measurement: cm
    device_class: distance
    state_class: measurement
    accuracy_decimals: 1
    update_interval: 10s
    # above full = positive, below full = negative
    lambda: return float(${level_full_distance_cm}) - id(water_distance).state / 10.0f;
  - platform: adc
    id: tds_voltage
    name: TDS voltage
    entity_category: diagnostic
    pin: GPIO5
    attenuation: 12db
    samples: 32
    update_interval: 2s
    accuracy_decimals: 3
    filters:
      - median: {window_size: 15, send_every: 15}
  - platform: template
    id: tds
    name: TDS
    unit_of_measurement: ppm
    state_class: measurement
    accuracy_decimals: 0
    update_interval: 30s
    lambda: |-
      const float v = id(tds_voltage).state / (1.0f + 0.02f * (id(water_temperature).state - 25.0f));
      return (133.42f * v * v * v - 255.86f * v * v + 857.39f * v) * 0.5f * float(${tds_k});
```

### Behaviour to know about

Read from the ESPHome 2026.12.3 source:

- **DS18B20 missing at boot:** the driver never publishes anything, so the `timeout` filter
  never starts and the value stays unknown. Fix the wiring, then restart the board. The
  phase 4 fault alert must treat "never had a value" as a fault too.
- **DS18B20 bad read:** the driver publishes "no value". The draft drops single bad reads
  and only reports a loss after 2 minutes.
- **A02YYUW at 30 mm or less:** the reading is dropped with a log warning, so an overfilled
  tank looks the same as a lost sensor.
- **Flow sensor unplugged:** reads 0 L/min, the same as a stopped filter. Software cannot
  tell them apart.
- **TDS needs temperature:** it becomes unavailable when temperature is unavailable.

The TDS formula and the temperature compensation match DFRobot's sample code. It reads
about 1120 ppm at the sensor's 2.3 V maximum, above the rated 1000 ppm, so treat anything
over 1000 as out of range.

## 2b. Bench test, when hardware arrives

Power everything from the EE05's own USB-C. Do not use the carrier board's USB-C (J1) here: it cannot power the ESP32 without the
wire bridge described in the plan, and the two USB-C ports must never be connected at the same time.

### First, finish phase 1

Use the board and display only, with no sensors connected. Follow the README.

- [ ] The test card shows correctly
- [ ] On the test page, all four edges are visible, and text and fine lines are sharp
- [ ] Key1 and Key2 do a partial refresh, Key3 a full one, and each counter goes up by one
- [ ] An over-the-air update works, and the "Built" time on the page changes
- [ ] The board connects to Home Assistant

### Then add one sensor at a time

**Disconnect USB before changing any wiring.** Schematic: [PDF](../hardware/wiring/aquarium-wiring.pdf), [KiCad project](../hardware/wiring/aquarium-wiring.kicad_pro).

| Order | Sensor | Check | If it fails |
|---|---|---|---|
| 1 | DS18B20 | Its address is in the boot log. Reads room temperature and rises in your hand | Check the 4.7k pull-up to 3V3, then restart |
| 2 | A02YYUW | Matches a ruler within about 1 cm at 10, 20 and 30 cm from a flat surface | Checksum warnings: check TX goes to GPIO12, and GND. If it stays unreliable at 3.3 V, stop: a 5 V supply may need a divider on TX |
| 3 | TDS | Near 0 in air, clearly higher in tap water. Keep the probe away from the container walls | Watch the TDS voltage entity, which should be 0-2.3 V |
| 4 | Flow | See below | |

Flow sensor, before connecting GPIO13:

1. Connect 5 V, GND and the resistor network, but **leave GPIO13 disconnected**
   (JP1 open on the schematic).
2. Turn the rotor slowly by blowing gently through the sensor. Measure the divider output (TP1)
   with a multimeter as it switches between low and high.
3. High must be about 2.6-3.5 V and low near 0 V. **Do not connect GPIO13 if it goes above 3.5 V.**
4. Connect GPIO13 and check that flow rises when you blow and returns to 0.

Do this on the bench. The sensor goes into the filter hose in phase 5, after a leak test.

*Done when:* all four sensors read plausibly for 24 h with no dropouts in Home Assistant.
With no water moving, 0 L/min is the correct flow reading.

## Before phase 3

- Measure the Fluval hose bore and check the flow sensor's thread. Check that the adapters fit both.
- Have ready: a thermometer, a TDS meter or 707 ppm standard solution (DFRobot's
  recommendation), a measuring jug or bucket, a timer and a ruler.

## Prompt for the bench test

```text
Work directly on main: commit and push there, no feature branches or pull requests.

Read docs/handover-phase-2.md and hardware/wiring/aquarium-wiring.pdf. The hardware is here.
Walk me through part 2b one step at a time, and wait for my result before each next step.
```
