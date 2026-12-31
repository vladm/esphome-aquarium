# esphome-aquarium

ESP32-S3 aquarium monitor with ESPHome, Home Assistant and an ePaper display.

Status: the phase 1 (board and display) and phase 2 (sensors) firmware compiles. A [carrier board](hardware/wiring/aquarium-wiring.kicad_pcb) for home milling is designed, and the 3D-printed enclosure is modelled but not printed. Nothing has been tested on hardware yet. See the [implementation plan](docs/implementation-plan.md).

## Build and flash

Needs Python 3.12 or newer and ESPHome 2026.12.3 (`pip install esphome==2026.12.3`).

```bash
cd firmware
cp secrets.yaml.example secrets.yaml   # then fill it in; git ignores this file
esphome run aquarium.yaml              # first time over USB, then over Wi-Fi
```

To check a new display with ESPHome's built-in test card first:

```bash
esphome -s display_package display-test-card run aquarium.yaml
```
