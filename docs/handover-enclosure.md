# Handover: enclosure design in Fusion 360

Written 2026-12-31. Read this with section 4 (Enclosure) and "Carrier board prototype" in the
[implementation plan](implementation-plan.md). This is phase 6, started early: the design can begin now, but
nothing should be printed in full before the parts are measured.

## Where things stand

| Item | State |
|---|---|
| Carrier board | Laid out and routed, KiCad reports 0 errors. **Not milled, not tested** |
| Firmware, phases 1 and 2 | Compiles. Not tested on hardware |
| Enclosure | Concept agreed, nothing modelled |
| Dimensions | From board files, datasheets and photos. **None measured on real parts** |

## Working agreement

- Work directly on `main`: commit and push there, no feature branches or pull requests.
- The repository is public. Never commit `firmware/secrets.yaml` or personal details.
- Put the files in `enclosure/`: `aquarium-monitor.f3d`, `aquarium-monitor.step` and one `.3mf` per printed part.
- Make every dimension below a user parameter, so that measured values can replace it later.

## Agreed concept

From front to back:

1. **Front half.** Its opening is slightly smaller than the glass. The rim is the ledge the glass rests on. Small snap
   clips on the long sides hold the glass.
2. **Glass**, then about 3 mm of soft foam strips.
3. **Carrier board**, copper side towards the glass. It lies on four bosses in the front half, 8 mm in diameter,
   with M3 heat-set inserts. Their tops are 3 mm above the back of the glass, at z = -1.6.
4. **Back half.** Matching bosses, 8 mm in diameter and counterbored to keep the screws short, press on the board. M3 screws go in from the back, through the board, into the inserts.

Everything external is on one short side: USB-C, three 3.5 mm jacks (temperature, level, flow) and the TDS probe cable.
Two printed plungers on one long side reach Key2 and Key3. Reset and Key1 stay inside.

The A02YYUW sensor mount is a separate part and is not covered here.

## Coordinates

Origin at the centre of the carrier board, which is also the centre of the glass. Seen from the **back** of the device
(component side): +x points right, towards the ribbon, and +y points up, towards the plungers. z = 0 is the component side
of the board and +z points to the back of the case. All values in mm.

**From the front everything is mirrored left to right:** with the plungers on top, the ribbon is on the left and USB-C on the right.

### Along z

| Item | z |
|---|---|
| Glass, front to back | -5.5 to -4.6 (0.93 thick) |
| Carrier board | -1.6 to 0 |
| Gap from glass to board | 3.0. The ribbon length depends on it, so do not change it |
| USB, TDS and ESP boards | 2.54 to 4.14 |
| Screw terminals, untrimmed header pins | up to 8.6 |
| Battery connector on the ESP board | up to 9.7 |
| Connectors on the TDS board | up to about 10.3 (similar parts, measure) |

### In the board's plane

| Item | x | y |
|---|---|---|
| Carrier board, corner radius 4 | -61.5 to 61.5 | -31 to 31 |
| Mounting holes, 3.2 mm | ±57.5 | ±27 |
| Ribbon notch in the board | 56.3 to 61.5 | -13.5 to 13.5 |
| Glass | -52.7 to 52.7 | -31.2 to 31.2 |
| Active area, **3.5 mm off centre** | -49.9 to 42.9 | -27.8 to 27.8 |
| Ribbon, 23.5 wide at the glass | up to 59.9 | -11.8 to 11.8 |
| USB-C breakout board | -62.5 to -50.5 | -11 to 11 |
| USB-C connector mouth | about -63.5 | -4.5 to 4.5, centre at z of about 5.8 |
| ESP board (EE05) | 2.2 to 54.4 | -12.5 to 12.5 |
| Key2, tip of the actuator | 46.7 | 13.7, body z 4.1 to 5.9 |
| Key3, tip of the actuator | 40.9 | 13.7, body z 4.1 to 5.9 |
| TDS board | -47.7 to -15.7 | -20 to 22 |
| J14 flow, J12 level terminals | -0.3 to 8.0, 22.2 to 30.4 | 19.2 to 25.8, wires enter from +y |
| J13 TDS, J11 temperature terminals | -0.4 to 7.8, 16.3 to 24.6 | -25.1 to -18.4, wires enter from -y |

## What to watch

- **The window is not centred.** The active area sits 3.5 mm away from the ribbon side. The ledge can be about 2.8 mm wide
  on the USB side, 9.8 mm on the ribbon side and 3.3 mm on the long sides.
- **Bosses.** An 8 mm wide boss leaves 0.8 mm to the glass. Do not make the bosses larger.
- **Inserts.** With a 2 mm front wall, only about 6 mm lie between the outer face and the board. Use 3 mm long inserts, and choose
  the screw length so that the tip cannot push through the front.
- **Snap clips.** So short that they barely flex: cut relief slots beside them. Keep them off the ribbon side.
- **USB side wall.** Recess the inside for the 22 mm wide breakout, which sticks out 1 mm past the board. The connector
  reaches 2 mm past the board, so keep the wall thin around it and leave room for the plug's housing.
- **Jacks.** On the USB side, the wall is free for about 12 mm on each side of the breakout, between it and the bosses, and above
  it from z of about 9. A jack centred at z of 9 or more can reach in above the flat part of the TDS board.
- **Plungers.** 17.5 mm from the key to the edge of the glass, plus the clip space and the wall. Keep x 37 to 50, y 13 to 31 clear.
- **Ribbon.** It bulges to x of about 60. Leave space between it and the end wall, and no sharp edges.
- **Wi-Fi antenna.** Its position is not recorded. Find it on the real board and keep metal and cables away from it.
- **Material and environment.** PETG or ASA. Low vents only, no openings on top. Splash-resistant, not waterproof.

## Decide with the user first

1. Plungers on the top or the bottom edge? Bottom needs the display rotated by 180 degrees in the firmware, and moves USB from the right to the left.
2. Which 3.5 mm jacks and which gland? Their thread, body length and nut size set the layout of the side wall.
3. Desk stand, wall mount or both?

## Measure before printing the full case

- [ ] Glass: outline, thickness, active area and its offset
- [ ] USB-C breakout: outline, hole positions, height and overhang of the connector
- [ ] TDS board: outline, hole positions, height of the connectors, anything on its underside
- [ ] ESP board on its header strips: height and position of Key2 and Key3
- [ ] Jacks, gland, heat-set inserts and screws

Print a small test piece first: the window corner with a clip and a boss, and the plunger area.

## 3D reference for Fusion

Export the board with its parts as STEP and insert it into Fusion. Run this from the root of the repository. It is a reference, so do not commit it:

```powershell
& "C:\Program Files\KiCad\10.0\bin\kicad-cli.exe" pcb export step --force --user-origin 152.7x131mm -o "$env:TEMP\carrier.step" hardware\wiring\aquarium-wiring.kicad_pcb
```

- It prints three VRML warnings and returns exit code 2. That is expected: the file is still created.
- x and y match the table above. In the STEP file, the component side is at z of about 1.55 instead of 0.
- **The ESP board, glass and ribbon are missing from it**, because their models are VRML files. Model them as simple boxes from the tables.
- The USB-C and TDS boards in it are simplified stand-ins, not the manufacturers' models.

## Prompt for the enclosure design

```text
Work directly on main: commit and push there, no feature branches or pull requests.

Read docs/handover-enclosure.md and section 4 of docs/implementation-plan.md. Design the
enclosure in Fusion 360 as a parametric model for 3D printing. Ask me the open questions in
the handover first. Then model the reference parts, the front half and the back half, and
show me each step before moving on.
```
