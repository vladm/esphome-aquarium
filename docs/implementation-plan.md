# Aquarium monitor: implementation plan

Status, 2026-12-31: phase 1 and 2 firmware is written and compiles. The carrier board is laid out,
but not milled. The enclosure is modelled in Fusion, but not exported or printed. Nothing has been tested on hardware yet.
Of the real parts, only the flow jack is measured.
The enclosure is fitted to that jack and to the lowered USB-C breakout.
Next: print the corner with both as a test, and measure the other parts, see the [enclosure handover](handover-enclosure.md). The bench test, part 2b of the
[phase 2 handover](handover-phase-2.md), starts when hardware arrives.

An ESP32-S3 board that measures temperature, TDS, water level and filter flow in a
freshwater guppy tank, publishes them to Home Assistant (HA) through ESPHome, and shows
readings, 24 h graphs and alerts on a 4.26" ePaper display. Powered by USB, in a 3D-printed
enclosure designed in Fusion 360.

## 1. Decisions

| Topic | Decision | Why |
|---|---|---|
| Custom PCB | Home-milled single-sided carrier board | Holds the EE05, the TDS board and USB-C, and fixes them and the screen in the enclosure. Few parts: 4 resistors and 3 capacitors. Replaces the earlier perfboard plan |
| Tank | Freshwater, guppies only for now | TDS sensor range (0-1000 ppm) fits. Still no brass or copper in the water path, so shrimp can be added later |
| Filter | Fluval 206 | Rated 780 L/h = 13 L/min (about 72 Hz from the sensor). Real flow will be lower, but should be well above the sensor's 1 L/min minimum |
| Flow | Inline on the canister filter's return hose | Hall sensor needs a hose. The return side carries filtered water, so less debris |
| Level | A02YYUW above the open-top tank | Non-contact |
| Graphs | ESPHome `graph`, RAM only, empty after a reboot | No custom code. HA keeps the full history |
| Alerts | Decided on the device, shown on screen, exposed to HA | On-screen alerts still work when Wi-Fi or HA is down. HA sends phone notifications |
| Limits and units | Set in the firmware config; Celsius and litres by default | One place to edit, then update over the air |
| Enclosure | 3D-printed, parametric Fusion 360 design kept in this repo | See section 4 |
| Power | USB-C, 5 V, 1 A or more | The flow sensor needs 5 V. The carrier board's USB-C (J1) powers the finished device, the EE05's own USB-C the bench test |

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
| 2 plastic adapters, G3/4 to hose barb | bought | **Check the fit before phase 5:** sellers list Fluval 206 hose as both 14.5 mm and 16 mm. **Not brass.** Check the thread gender on the sensor |
| Hose clamps | to buy | |
| Short length of smooth hose | **may be needed** | The Fluval hose is ribbed, and a clamp may not seal on ribs. Test the joint before relying on it |
| Resistors: 2x 4.7k, 1x 10k, 1x 20k | bought | |
| Capacitors: 1x 10 nF, 1x 100 nF, 1x 10 uF | bought | Flow filter and supply decoupling |
| 2x 7-pin 2.54 mm headers | bought | Mount the EE05 on the carrier board |
| Perfboard, keyed connectors | bought | No longer planned; spare |
| 2.54 mm screw terminals for the carrier board: 3x 3-pin | **confirm** | Check that the pins fit 1.2 mm holes |
| USB-C breakout, 22 x 12 mm, 6 pins, for the carrier board | bought | Its 5.1k CC resistors are on board. **Measure its hole positions before drilling**: the footprint takes them from a photo |
| JST PH 2.0 mm 4-pin header, vertical, for the level sensor (J12) | check the sensor's box | DFRobot lists one loose PH2.0-4P connector with the sensor. A side-entry one fits the same holes |
| 1x 3.5 mm stereo (3-contact) panel jack | bought | For the flow sensor. Measured: thread 5.75 mm in diameter and 4.5 mm long, body 7.8 mm in diameter, 16 mm long without its 7 mm contacts. **Confirm that it has 3 contacts** |
| 1x 3.5 mm stereo (3-contact) plug | to buy | For the flow sensor's cable. Its housing can be up to 10 mm wide |
| 3x rubber grommets for the temperature, level and TDS cables | to buy | For a 5.5 mm hole in a 1.5 mm wall, flange up to 7.5 mm. Slit them to fit around the cables |
| About 1 cm of thin insulated wire | to buy | The 5 V bridge on the EE05, see [Carrier board prototype](#carrier-board-prototype) |
| 4x M3 x 8 screws for the case, head up to 6 mm wide; M2 and M3 screws for the boards | to buy | |
| 4x M3 heat-set inserts, 3 mm long | to buy | For the enclosure front. Longer ones may not fit the 6 mm between the front face and the PCB |
| 4x M3 spacers, 2.5 mm, nylon | to buy | Hold the TDS signal board on the carrier board |
| 2x M3 washers, 0.5 mm, and 6 bare 2.54 mm header pins or stiff wire | to buy | Mount the USB-C breakout on the carrier board |
| Filament, PETG or ASA | bought | Handles warmth and humidity better than PLA |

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

Header power: J4-5 = switched 3.3 V, J4-6 = GND, J4-7 = 5 V from USB. **J4-7 is an output:** a one-way switch on the EE05 (U5,
TPS22916CN) feeds it from the EE05's own USB-C and blocks current the other way. 5 V fed into J4-7 does not power the ESP32
unless the wire bridge described under [Carrier board prototype](#carrier-board-prototype) is fitted.

### Sensor wiring

Full schematic: [PDF](../hardware/wiring/aquarium-wiring.pdf), [KiCad project](../hardware/wiring/aquarium-wiring.kicad_pro). Summary:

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
  aquarium.yaml            settings (limits, units), board, Wi-Fi, API, OTA, package includes
  packages/sensors.yaml    raw sensors, filters, calibration
  packages/alerts.yaml     thresholds, alert logic, maintenance mode
  packages/display.yaml    ePaper, fonts, graphs, layout
  packages/display-test-card.yaml  built-in test card, for display bring-up
  secrets.yaml.example     template; the real secrets.yaml is git-ignored
```

### Settings

All user settings are substitutions at the top of `aquarium.yaml`:

```yaml
substitutions:
  temperature_unit: "C"        # C or F, for the display
  volume_unit: "L"             # L or gal, for the display
  temp_min_c: "22.0"
  temp_max_c: "28.0"
  tds_min_ppm: "150"
  tds_max_ppm: "600"
  flow_stopped_lpm: "1.0"
  flow_low_percent: "60"
  level_low_cm: "3.0"
```

Limits are always written in Celsius and litres. The unit settings change what the ePaper
shows. HA always receives metric values and converts them to its own unit settings.
Changing a setting means re-flashing over the air.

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

Limits come from the settings above. The temperature range is for guppies: Seriously Fish
lists 17-28 C and the OATA care sheet 20-28 C, so 22 C warns early if the heater fails.
I found no published TDS range for guppies. The TDS limits are placeholders to reset around
your tank's normal reading after calibration. Revisit both before adding shrimp.

| Alert | Starting rule |
|---|---|
| Filter stopped | Below 1 L/min for 2 min |
| Filter flow low | Below 60% of the calibrated clean-filter flow for 30 min |
| Temperature | Below 22 C or above 28 C for 10 min, clears 0.5 C inside the range |
| Water low | 3 cm below full for 10 min |
| TDS | Outside 150-600 ppm for 1 h |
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

## 4. Enclosure

Designed in Fusion 360 with user parameters, printed in PETG or ASA. It sits near the
aquarium, within reach of the 83 cm TDS probe lead.

```
enclosure/
  aquarium-monitor.f3d     Fusion source
  aquarium-monitor.step    printed parts only, for other CAD tools
  *.3mf                    print files: front, back, two plungers, desk stand, sensor mount
```

Front, back, plungers and desk stand are modelled. The files above are not exported yet. The sensor mount is still to be designed.
The closed case is 130 x 72 x 23 mm. The [enclosure handover](handover-enclosure.md) describes the model and its assumed sizes.

| Item | Size | Source |
|---|---|---|
| EE05 board | 52.2 x 25.0 mm | Seeed KiCad file |
| EE05 mounting holes | 4 holes, 2.5 mm, spaced 27.1 x 21.0 mm | Seeed KiCad file |
| TDS signal board | 42 x 32 mm | DFRobot |
| ePaper glass, ribbon cable extends beyond it | 105.33 x 62.37 mm, about 0.9 mm thick | Seeed's drawing, same as Good Display GDEQ0426T82. **Measure the real panel** |
| ePaper active area | 92.8 x 55.68 mm | same, **measure** |
| Carrier board | 123 x 66 mm, holes 115 x 58 mm apart | KiCad file |

Requirements:

- **Front half:** window sized to the active area, which sits 3.5 mm off the glass centre, away from the ribbon, so its rim forms the ledge the glass rests on, with no pressure
  points. Small snap clips hold the glass during assembly. Put them on the long sides, below
  the PCB, which reaches 1.8 mm past the glass there, and keep the ribbon side free. Clips this short barely flex, so cut relief slots beside them.
- The front half has a 0.5 mm deep recess over the display's driver chip, which sits on the front of the glass near the ribbon.
- Strips of soft foam, about 3 mm, between the PCB and the glass keep the glass seated. Keep them off solder joints.
- **Mounting:** four 8 mm bosses with M3 heat-set inserts in the front half, at 115 x 58 mm, centred on the glass.
  The PCB lies on them, matching 8 mm bosses on the back half press on it, and M3 screws go in from the back.
  The front bosses stand 3 mm above the back of the glass. This sets the gap between glass and PCB, and the ribbon length depends on it.
- With a 2 mm front wall there are about 6 mm between the outer face and the PCB, so use 3 mm inserts and check that
  the screws end before the front wall. Counterbore the back bosses to keep the screws short.
- Key2 and Key3 reachable from outside through printed plungers, about 18 mm long plus the case wall.
  The ribbon holds the EE05 at the middle of a short side, so its buttons sit 17.5 mm inside the screen's
  long edge. Reset and Key1 are on the opposite long edge and stay inside: restart by unplugging USB.
- USB-C, the flow sensor's jack and the temperature, level and TDS cables share one short side, opposite the ribbon.
  The cables enter through openings with grommets and are tied down inside. The TDS signal board sits on the carrier board, inside the case.
- The plungers are on the top edge. No other openings on top.
- Two keyholes in the back take wall screws or the hooks of the desk stand.
- The ribbon bends through the notch in the PCB's edge and reaches about 7 mm beyond the glass. Keep the case wall clear of it.
- The USB-C breakout sticks out 1 mm past the PCB and its connector about 2 mm. Recess the inside of the side wall for
  the 22 mm wide breakout, and shape the opening so that a plug's housing fits. The opening is in the back half, open at
  the bottom, and the front half closes it.
- The hole for the flow sensor's jack is completely in the front half. The jack goes in after the PCB and before the back half.
- Low vents only. Splash-resistant, not waterproof.
- Keep the Wi-Fi antenna away from metal and cables.
- A separate clip-on mount holds the A02YYUW about 10 cm above the water.

## 5. Phases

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
5. **Carrier board and flow plumbing.** Mill, solder, fit the 5 V wire bridge and connectors, install the flow sensor.
   *Done when:* the ESP32 starts with only J1 plugged in, the flow joint passes the 24 h leak test and all readings match phase 3.
6. **Enclosure.** Modelled early, from datasheets. Measure the real parts, correct the model, print a small test piece for the
   window and buttons, then print the full case and the level sensor mount.
   *Done when:* everything fits, buttons work, and the level reading is stable in its mount.
7. **Home Assistant.** Dashboard and phone notification examples.
   *Done when:* a stopped filter sends a phone notification.
8. **One-week soak test** on the tank. Review false alerts and tune the thresholds.

### Carrier board prototype

A single-sided board for home CNC milling is laid out and routed in
[`hardware/wiring/aquarium-wiring.kicad_pcb`](../hardware/wiring/aquarium-wiring.kicad_pcb).
It is built in phase 5. It has not been milled or tested.

- 123 x 66 mm with an M3 hole in each corner, 4 mm from both edges. The holes lie 4.8 mm beyond the short sides of the
  105.33 x 62.37 mm glass, so 8 mm bosses fit beside it. A 28.5 mm wide notch on the right edge lets the ribbon through.
  It reaches 1.5 mm further towards the top edge, because the wide part of the ribbon is 1.6 mm off centre.
- Copper on the back only, 2 mm tracks, no vias or wire jumpers. The board's teardrop settings suit these wide tracks, so
  "Set teardrops" can be run again at any time. Only pin 4 of J12 has none: its track is wider than its pad.
- Some pads were enlarged on the board only. Do not update the footprints from the library, or they shrink again.
- The screen sits behind the copper side, facing away from the board. The EE05 and the terminals face the back of the case.
  The gap to the screen is about 3 mm: trim all leads and use low-profile M3 screws.
- Seen from the component side, USB-C (J1) is at the left edge and the ribbon at the right.
  From the front of the device this is reversed.
- J1 powers the finished device; the EE05's own USB-C is inside the case. J1 carries power only.
- **The EE05 needs a wire bridge, or the finished device does not start.** Without it, 5 V from J1 reaches only the flow sensor
  circuit. Solder a short insulated wire on the EE05's component side from J4-7 to the 5V pad of the XIAO module, about 3 mm away.
  With all USB unplugged, check with a multimeter that the bridge connects J4-7 to that pad and is not shorted to GND: the XIAO's
  GND pad is right beside its 5V pad.
- **Never connect both USB-C ports at the same time,** with or without the bridge: their 5 V lines are joined.
- There are about 16 mm between the EE05's own USB-C and the TDS signal board: enough for a short or right-angle plug.
  With a longer plug, flash before fitting the TDS board.
- The TDS signal board (MOD1) stands on four 2.5 mm M3 spacers, level with the EE05, with nothing under it. Its signal connector points at the
  bottom edge and its probe connector at the top edge. Check that nothing on its underside is taller than 2.5 mm.
  Its hole positions were measured from a photo.
- The USB-C breakout sits 1.5 mm below the middle of the left edge, to leave room for the cables, and sticks out 1 mm past it. Its two screws go through open slots in the edge, because
  whole holes no longer fit there.
- The USB-C breakout sits 0.5 mm above the PCB, on a 0.5 mm M3 washer at each screw. Six bare pins (a header without its
  plastic, or stiff wire) go through both boards: solder them on top of the breakout and on the copper side of the PCB, then
  trim both ends. Check first that nothing on the breakout's underside is taller than 0.5 mm.
- The EE05 is soldered on two 7-pin 2.54 mm header strips, whose plastic sets a 2.54 mm gap,
  plus four 2.5 mm high M2 stands. Trim the pins. Do not use sockets: they would lift it too far for the 24 mm ribbon.
  Test that the pins fit the EE05's 0.89 mm holes before soldering.
- **The EE05's pin rows are 22.30 mm apart (Seeed KiCad file),
  which is not a multiple of 2.54 mm, so the EE05 does not fit perfboard directly.**
- Keep the strip between the EE05's Key2 and Key3 and the top edge clear for the plungers.
- Flow: a 3.5 mm jack in the case wall, tip = supply, ring = signal, sleeve = GND, with short wires to J14.
  Its contacts touch each other while the plug moves, so plug and unplug it with the power off.
- Level: the sensor's own PH2.0 plug goes into J12, pins 1 VCC, 2 GND, 3 RX (unconnected), 4 TX. **Before the first use, check
  with a multimeter that 3V3 and GND on J12 meet the sensor's VCC and GND wires.** The wire order in the plug is not documented.
- J12's pads are only 1.5 mm wide because of the 2 mm pitch, with 0.5 mm gaps. Check them for shorts after milling.
- Temperature: bare wires in J11. TDS: the probe plugs into the TDS signal board, whose signal cable goes to J13.
- Terminal pins, seen from the component side with USB-C on the left, left to right: J14 (flow) signal, GND, 5V;
  J12 (level) TX, RX, GND, 3V3; J13 (TDS) GND, 3V3, signal; J11 (temperature) data, GND, 3V3. J14 and J12 are
  on the top edge, J13 and J11 on the bottom edge. **The terminals are not keyed and the order differs.
  Check every wire before powering up.**
- JP1 still stays open until TP1 is measured, as in the bench test.

## 6. Risks

| Risk | Response |
|---|---|
| TDS accuracy is +/-10% of full scale (about +/-100 ppm) | Calibrate at your tank's TDS and rely on trends. Keep a handheld meter for decisions |
| TDS probe drifts or fouls when permanently immersed | Clean and check monthly. If needed, power it only while sampling |
| False ultrasonic echoes from glass, ripples or droplets | Test placement in phase 2. Fallback: non-contact capacitive level switch |
| Flow reading unreliable near 1 L/min | Fine for detecting a stop. Confirm normal flow is well above 1 L/min |
| Seeed panel behaves differently on the EE05 | A forum user has this panel working with ESPHome on another Seeed driver board. Phase 1 tests it first |
| The device itself loses power or crashes | HA alerts when the device is unavailable for 5 min |

## 7. What has and has not been verified

- **Verified:** EE05 pin map against Seeed's netlist; a draft ESPHome config using these
  pins, the display model and `power_supply` passes `esphome config`.
- **Compiles:** the phase 1 and 2 firmware, on ESPHome 2026.12.3 (about 12% of an app slot).
- **Checked in a simulated render:** the test page fits, and shows `--` for missing readings.
- **Checked in Seeed's files and TI's datasheet:** J4-7 cannot power the EE05 without the wire bridge.
- **Not verified:** nothing has been run on hardware. Powering the EE05 through the wire bridge, flow sensor output type,
  panel behaviour on the EE05 and ultrasonic placement need the tests above.

## 8. To measure or confirm

1. Inner diameter of the Fluval hose, and the thread gender on the flow sensor. Check that the adapters fit both.
2. Outline and active area of the actual ePaper panel, before printing the case.
3. Normal TDS of the tank and normal filter flow, during calibration.
4. Before milling the carrier board: size and hole positions of the USB-C breakout (17 mm apart) and the TDS signal board
   (35.4 x 25.2 mm between centres), and the size of the glass.
5. Button functions: only Key2 and Key3 are reachable in the case, so the page change planned for Key1 has to move.

## Sources

- [EE05 wiki, schematic and KiCad files](https://wiki.seeedstudio.com/epaper_ee05/)
- [TI TPS22916 datasheet, reverse current blocking](https://www.ti.com/lit/ds/symlink/tps22916.pdf)
- [Seeed 4.26" ePaper](https://www.seeedstudio.com/4-26-Monochrome-SPI-ePaper-Display-p-6398.html)
- [ESPHome ePaper SPI](https://esphome.io/components/display/epaper_spi/)
- [Forum: this panel working in ESPHome](https://community.home-assistant.io/t/epaper-driver-board-and-4-26-monochrome-display-and-xiao-esp32-s3/979099)
- [DFRobot A02YYUW](https://wiki.dfrobot.com/_A02YYUW_Waterproof_Ultrasonic_Sensor_SKU_SEN0311)
- [DFRobot TDS sensor](https://wiki.dfrobot.com/Gravity__Analog_TDS_Sensor___Meter_For_Arduino_SKU__SEN0244)
- [Waveshare 4.26" manual (refresh guidance)](https://www.waveshare.com/wiki/4.26inch_e-Paper_HAT_Manual)
- [Guppy profile, Seriously Fish](https://seriouslyfish.com/species/poecilia-reticulata)
- [Guppy care sheet, OATA](https://ornamentalfish.org/wp-content/uploads/Guppies-and-mollies-Sept-2022.pdf)
- [Fluval 206 flow rating](https://www.tropicalfishsite.com/?p=1975)
- [Seeed 4.26" ePaper drawing](https://media-cdn.seeedstudio.com/media/wysiwyg/upload/image_4.26_22_Monochrome_ePaper_Display.png)
- [Good Display GDEQ0426T82 datasheet](https://www.laskakit.cz/user/related_files/gdeq0426t82.pdf)
