# Aquarium monitor: implementation plan

Status: **draft for review**. No firmware or hardware work has started.

An ESP32-S3 board that measures temperature, TDS, water level and filter flow in a
freshwater shrimp tank, publishes them to Home Assistant (HA) through ESPHome, and shows
readings, 24 h graphs and alerts on a 4.26" ePaper display. Powered by USB.

## 1. Decisions

| Topic | Decision | Why |
|---|---|---|
| Custom PCB | **Not needed.** Perfboard with plug-in connectors | All sensors fit on free EE05 header pins; the only added parts are 4 resistors and a few capacitors |
| Tank | Freshwater with shrimp | TDS sensor range (0-1000 ppm) fits. No brass or copper in the water path |
| Flow | Inline on the canister filter's return hose | Hall sensor needs a hose. The return side carries filtered water, so less debris |
| Level | A02YYUW above the open-top tank | Non-contact |
| Graphs | ESPHome `graph`, RAM only, empty after a reboot | No custom code. HA keeps the full history |
| Alerts | Decided on the device, shown on screen, exposed to HA | On-screen alerts still work when Wi-Fi or HA is down. HA sends phone notifications |
| Power | USB-C, 5 V, 1 A or more | The header provides 5 V for the flow sensor |

## 2. Hardware

### Parts

| Part | Status | Notes |
|---|---|---|
| Seeed EE05 (XIAO ESP32-S3 Plus) | chosen | Both 7-pin headers are unpopulated and must be soldered |
| Seeed 4.26" mono ePaper, 800x480, SSD1677 | chosen | 24-pin ribbon plugs into the EE05 |
| DFRobot TDS sensor (SEN0244) | chosen | 83 cm probe lead. Signal board must stay dry |
| DS18B20, waterproof | chosen | Use a stainless probe with an intact seal; replace it if it rusts |
| DFRobot A02YYUW | chosen | 3-450 cm, 60 degree sensing angle |
| 3/4" plastic Hall flow sensor, 1-60 L/min | bought | 5-24 V supply, F(Hz) = 5.5 x L/min, so 330 pulses per litre |
| 2 plastic adapters, G3/4 to hose barb, plus hose clamps | **to buy** | Barb must match the canister hose. **Not brass.** Check the thread gender on the sensor first |
| Resistors: 2x 4.7k, 1x 10k, 1x 20k | to buy | |
| Capacitors: 1x 10 nF, 1x 100 nF, 1x 10 uF | to buy | Flow filter and supply decoupling |
| Perfboard, 2x 7-pin 2.54 mm headers, keyed connectors, enclosure, cable glands | to buy | |

### Pin map

Taken from the netlist in Seeed's EE05 V1.11 KiCad files.

| GPIO | Use | On header |
|---|---|---|
| 5 | TDS analog in (ADC1, usable while Wi-Fi is on) | J2-1 |
| 40 | DS18B20 data | J2-6 |
| 12 | UART RX, from A02YYUW TX | J4-3 |
| 13 | Flow pulses | J4-4 |
| 43 | Enable for the switched 3.3 V rail (display **and** header 3V3) | J2-3, leave unconnected |
| 7, 9, 44, 10, 38, 4 | ePaper CLK, MOSI, CS, DC, RESET, BUSY | 38 is on J2-4, leave unconnected |
| 2, 3, 8 | Key1, Key2, Key3 (pull-ups on board) | - |
| 6, 11 | Spare. 5 and 6 could become I2C for an external ADC | J2-2, J4-2 |

Header power: J4-5 = switched 3.3 V, J4-6 = GND, J4-7 = 5 V from USB.

### Sensor wiring

```
DS18B20   VDD - 3V3    GND - GND    DATA - GPIO40, with 4.7k from DATA to 3V3
TDS       VCC - 3V3    GND - GND    AOUT (0-2.3 V) - GPIO5
A02YYUW   VCC - 3V3    GND - GND    TX - GPIO12    RX - unconnected

Flow      VCC - 5V     GND - GND

          5V --[4.7k]--+
                       |
          SIGNAL ------+--[10k]--+-------- GPIO13
                                 |
                              [20k] || [10 nF]
                                 |
                                GND
```

The flow sensor listing does not say whether its output is open-collector or driven to
5 V. This network is safe for both: GPIO13 sees 2.9-3.3 V high at a 5.0 V supply
(2.65-3.5 V across 4.6-5.25 V). **Never connect SIGNAL straight to the ESP32.**

### Installation and safety

- **A leak in the filter hose can drain the tank.** Mount the flow sensor on the return
  hose as high as practical, clamp both barbs, and leak-test it in a bucket for 24 h first.
- Follow the flow arrow on the sensor body. Expect to clean the rotor with the filter.
- Mount the A02YYUW about 10 cm above the full water line and at least 6 cm from glass,
  hoses and equipment. The 60 degree cone is about 12 cm wide at that height.
- Put drip loops in every cable. Keep the USB supply and boards out of splash range, and
  plug the supply into a GFCI/RCD-protected outlet.

## 3. Firmware

Baseline: ESPHome 2026.12.3 with the ESP-IDF framework.

```
firmware/
  aquarium.yaml            substitutions, board, Wi-Fi, API, OTA, package includes
  packages/sensors.yaml    raw sensors, filters, calibration
  packages/alerts.yaml     thresholds, alert logic, maintenance mode
  packages/display.yaml    ePaper, fonts, graphs, layout
  secrets.yaml.example     template; the real secrets.yaml is git-ignored
```

### Startup order

The sensors share the display's switched 3.3 V rail. If only the display driver turns it
on (`enable_pin`), the DS18B20 bus is scanned while the sensor is still unpowered.
Use `power_supply` on GPIO43 with `enable_on_boot: true` instead: it starts before the
buses. Keep the rail on permanently.

The logger must use `USB_SERIAL_JTAG`, because GPIO43 is also the default UART TX pin.

### Sensors

| Reading | ESPHome platform | Processing |
|---|---|---|
| Temperature | `dallas_temp` | Every 30 s |
| Flow (L/min) | `pulse_counter` | Every 10 s, pulses/min / 330, then calibrated |
| Water level | `a02yyuw` | Sends several readings a second, so median filter and throttle. Level = calibrated "full" distance minus measured distance |
| TDS (ppm) | `adc` + `template` | Median of samples, temperature-compensated to 25 C, DFRobot cubic formula, calibration factor |

ESPHome ignores A02YYUW readings of 30 mm or less, so an overfilled tank would otherwise
look like a frozen, healthy value. A timeout marks the level unavailable and raises a
sensor fault.

### Alerts

Thresholds are HA `number` entities stored on the device. **Starting values need your
confirmation; they depend on your shrimp species.**

| Alert | Starting rule |
|---|---|
| Filter stopped | Below 1 L/min for 2 min |
| Filter flow low | Below 60% of the calibrated clean-filter flow for 30 min |
| Temperature | Below 20 C or above 26 C for 10 min |
| Water low | 3 cm below full for 10 min |
| TDS | Outside 150-300 ppm for 1 h |
| Sensor fault | No valid reading for 2 min |

Buttons: Key1 changes page, Key2 toggles maintenance mode (mutes alerts for 60 min during
filter cleaning or water changes), Key3 forces a full display refresh.

### Display

```
+--------------------------------------------------------------+
| AQUARIUM                                 Wi-Fi  HA   14:35   |
+------------------------------+-------------------------------+
| TEMPERATURE        24.3 C    | TDS                 212 ppm   |
| [24 h graph]                 | [24 h graph]                  |
+------------------------------+-------------------------------+
| FLOW             9.8 L/min   | LEVEL               -0.6 cm   |
| [24 h graph]                 | [24 h graph]                  |
+------------------------------+-------------------------------+
| OK - all readings normal     (or an inverted ALERT banner)   |
+--------------------------------------------------------------+
```

- Page 2: larger temperature and flow graphs. Page 3: diagnostics (IP, signal, uptime, raw values).
- Model `seeed-ee04-mono-4.26`; its pins match the EE05.
- Refresh every 5 min with partial updates and a full refresh about once an hour. Alerts
  and button presses refresh immediately. Waveshare advises at least 180 s between
  routine refreshes for its 4.26" panel.

## 4. Phases

Each phase ends with a check that must pass before the next one starts.

1. **Board and display.** Firmware skeleton, display test page, buttons, OTA.
   *Done when:* the page is sharp, partial refresh works, and OTA succeeds.
2. **Sensors on a breadboard.** Add one at a time. Measure the flow signal at the divider
   with a multimeter before connecting GPIO13.
   *Done when:* all four read plausibly for 24 h without dropouts.
3. **Calibration.** Temperature against a thermometer, TDS against a handheld meter or
   solution, flow with a timed bucket fill, level with a ruler at full.
   *Done when:* results are recorded in `docs/calibration.md`.
4. **Display and alerts.** Full layout, graphs, thresholds, maintenance mode.
   *Done when:* every alert has been triggered on purpose, including with Wi-Fi off.
5. **Perfboard and enclosure.** Solder, fit connectors, mount away from splashes.
   *Done when:* the flow sensor passes the 24 h leak test and all readings match phase 3.
6. **Home Assistant.** Dashboard and phone notification examples.
   *Done when:* a stopped filter sends a phone notification.
7. **One-week soak test** on the tank. Review false alerts and tune the thresholds.

A carrier PCB stays optional after phase 7, for looks rather than function.

## 5. Risks

| Risk | Response |
|---|---|
| TDS accuracy is +/-10% of full scale (about +/-100 ppm) | Calibrate at your tank's TDS and rely on trends. Keep a handheld meter for decisions |
| TDS probe drifts or fouls when permanently immersed | Clean and check monthly. If needed, power it only while sampling |
| False ultrasonic echoes from glass, ripples or droplets | Test placement in phase 2. Fallback: non-contact capacitive level switch |
| Flow reading unreliable near 1 L/min | Fine for detecting a stop. Confirm normal flow is well above 1 L/min |
| Seeed panel behaves differently on the EE05 | A forum user has this panel working with ESPHome on another Seeed driver board. Phase 1 tests it first |
| The device itself loses power or crashes | HA alerts when the device is unavailable for 5 min |

## 6. What has and has not been verified

- **Verified:** EE05 pin map against Seeed's netlist; a draft ESPHome config using these
  pins, the display model and `power_supply` passes `esphome config`.
- **Not verified:** nothing has been compiled or run on hardware. Flow sensor output type,
  panel behaviour on the EE05 and ultrasonic placement need the tests above.

## 7. Open questions

1. Canister model and hose size? (sets the adapters and the normal flow)
2. Where will the display sit? *Assumed:* on the stand or a shelf within reach of the
   83 cm TDS lead, away from splashes.
3. Shrimp species, and the temperature and TDS ranges you aim for?
4. Units: *assumed* Celsius, litres and centimetres.

## Sources

- [EE05 wiki, schematic and KiCad files](https://wiki.seeedstudio.com/epaper_ee05/)
- [Seeed 4.26" ePaper](https://www.seeedstudio.com/4-26-Monochrome-SPI-ePaper-Display-p-6398.html)
- [ESPHome ePaper SPI](https://esphome.io/components/display/epaper_spi/)
- [Forum: this panel working in ESPHome](https://community.home-assistant.io/t/epaper-driver-board-and-4-26-monochrome-display-and-xiao-esp32-s3/979099)
- [DFRobot A02YYUW](https://wiki.dfrobot.com/_A02YYUW_Waterproof_Ultrasonic_Sensor_SKU_SEN0311)
- [DFRobot TDS sensor](https://wiki.dfrobot.com/Gravity__Analog_TDS_Sensor___Meter_For_Arduino_SKU__SEN0244)
- [Waveshare 4.26" manual (refresh guidance)](https://www.waveshare.com/wiki/4.26inch_e-Paper_HAT_Manual)
