# Handover: enclosure design in Fusion 360

Written 2026-12-31. Read this with section 4 (Enclosure) and "Carrier board prototype" in the
[implementation plan](implementation-plan.md). This is phase 6, started early: the design can begin now, but
nothing should be printed in full before the parts are measured.

## Changed since the first version (commit `1d0eb7a`)

Only the flow sensor keeps a 3.5 mm jack. The other sensor cables run into the case and connect on the boards:

| Sensor | Connection |
|---|---|
| Flow | 3.5 mm jack in the case wall, short wires to screw terminal J14 |
| Temperature | Cable into the case, bare wires in screw terminal J11 |
| Ultrasonic level | Cable into the case, its own PH2.0 4-pin plug in J12 |
| TDS probe | Cable into the case, its own plug in the TDS board |

J12 is now a pin header instead of a screw terminal, in the same place.

The board changed to make room for the cables:

| Item | First version | Now |
|---|---|---|
| Board | 123 x 62 | 123 x 66, 2 mm more on each long side |
| Mounting holes, y | ±27 | ±29, still 4 mm from the edges |
| USB-C breakout, centre y | 0 | -1.5, away from the plungers |

The ESP board, TDS board, terminals, ribbon notch and all x positions have not moved. The origin is still the centre of
both the board and the glass.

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

Everything external is on one short side: USB-C, one 3.5 mm jack (flow) and three cables (temperature, level, TDS probe).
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
| J12 with the level sensor's plug in it | about 8, plus room for the wires to bend, about 13 in total |
| Battery connector on the ESP board | up to 9.7 |
| Connectors on the TDS board | up to about 10.3 (similar parts, measure) |

### In the board's plane

| Item | x | y |
|---|---|---|
| Carrier board, corner radius 4 | -61.5 to 61.5 | -33 to 33 |
| Mounting holes, 3.2 mm | ±57.5 | ±29 |
| Ribbon notch in the board | 56.3 to 61.5 | -13.5 to 13.5 |
| Glass | -52.7 to 52.7 | -31.2 to 31.2 |
| Active area, **3.5 mm off centre** | -49.9 to 42.9 | -27.8 to 27.8 |
| Ribbon, 23.5 wide at the glass | up to 59.9 | -11.8 to 11.8 |
| USB-C breakout board | -62.5 to -50.5 | -12.5 to 9.5 |
| USB-C connector mouth | about -63.5 | -6 to 3, centre at y -1.5 and z of about 5.8 |
| ESP board (EE05) | 2.2 to 54.4 | -12.5 to 12.5 |
| Key2, tip of the actuator | 46.7 | 13.7, body z 4.1 to 5.9 |
| Key3, tip of the actuator | 40.9 | 13.7, body z 4.1 to 5.9 |
| TDS board | -47.7 to -15.7 | -20 to 22 |
| J14 flow terminal | -0.3 to 8.0 | 19.2 to 25.8, wires enter from +y |
| J12 level connector | 20.9 to 30.8 | 20.7 to 25.2, plugged in from the back (+z) |
| Probe connector on the TDS board | about -36 to -27 | opens towards +y, mouth at about 23 |
| J13 TDS, J11 temperature terminals | -0.4 to 7.8, 16.3 to 24.6 | -25.1 to -18.4, wires enter from -y |

## What to watch

- **The window is not centred.** The active area sits 3.5 mm away from the ribbon side. The ledge can be about 2.8 mm wide
  on the USB side, 9.8 mm on the ribbon side and 3.3 mm on the long sides.
- **Bosses.** An 8 mm wide boss leaves 0.8 mm to the glass. Do not make the bosses larger.
- **Long sides.** The board reaches 1.8 mm past the glass there. The long walls must clear the board, and the snap clips must stay
  below it, between the glass and z = -1.6.
- **Inserts.** With a 2 mm front wall, only about 6 mm lie between the outer face and the board. Use 3 mm long inserts, and choose
  the screw length so that the tip cannot push through the front.
- **Snap clips.** So short that they barely flex: cut relief slots beside them. Keep them off the ribbon side.
- **USB side wall.** Recess the inside for the 22 mm wide breakout, which sticks out 1 mm past the board. The connector
  reaches 2 mm past the board, so keep the wall thin around it and leave room for the plug's housing.
- **Side wall.** Between the breakout and the bosses it is free for 15.5 mm on the +y side and 12.5 mm on the -y side, and above
  it from z of about 9. A jack centred at z of 9 or more can reach in above the flat part of the TDS board.
- **Cable openings.** The level and TDS cables end in plugs, and the level plug is about 10 x 5 mm. Notches in the seam between the two
  halves let the cables be laid in with the plugs on. Closed holes would have to be large enough for the plugs. Add a rubber
  grommet to each opening and a point inside to tie each cable down, so that a pull does not reach the connectors.
- **Cable routes.** Level, TDS and flow connect along the +y edge, temperature along the -y edge. Inside, the
  cables run from the USB side above the TDS board, or along the long edges. Keep them out of the plunger area.
- **TDS probe plug.** It is inserted from the +y side. Keep the space between the TDS board and the long wall free there, x -40 to -24.
- **Plungers.** 17.5 mm from the key to the edge of the glass, plus the clip space and the wall. Keep x 37 to 50, y 13 to 33 clear.
- **Ribbon.** It bulges to x of about 60. Leave space between it and the end wall, and no sharp edges.
- **Wi-Fi antenna.** Its position is not recorded. Find it on the real board and keep metal and cables away from it.
- **Material and environment.** PETG or ASA. Low vents only, no openings on top. Splash-resistant, not waterproof.

## Decide with the user first

1. Plungers on the top or the bottom edge? Bottom needs the display rotated by 180 degrees in the firmware, and moves USB from the right to the left.
2. Which 3.5 mm jack? Its thread, body length and nut size are needed. Are cable notches in the seam with grommets fine?
3. Desk stand, wall mount or both?

## Measure before printing the full case

- [ ] Glass: outline, thickness, active area and its offset
- [ ] USB-C breakout: outline, hole positions, height and overhang of the connector
- [ ] TDS board: outline, hole positions, height of the connectors, anything on its underside
- [ ] ESP board on its header strips: height and position of Key2 and Key3
- [ ] Jack, grommets, heat-set inserts and screws
- [ ] Diameter of the three sensor cables, and size of the level and TDS plugs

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
