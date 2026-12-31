# Handover: enclosure design in Fusion 360

Written 2026-12-31. Read this with section 4 (Enclosure) and "Carrier board prototype" in the
[implementation plan](implementation-plan.md). This is phase 6, started early: the model exists, but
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
| USB-C breakout, gap to the board | 2.54 | 0.5, so its connector is about 2 mm lower |
| Ribbon notch, y | -13.5 to 13.5 | -13.5 to 15. The ribbon is not centred, see [What to watch](#what-to-watch) |

The ESP board, TDS board, terminals and all x positions have not moved. The origin is still the centre of
both the board and the glass.

## Where things stand

| Item | State |
|---|---|
| Carrier board | Laid out and routed, KiCad reports 0 errors. **Not milled, not tested** |
| Firmware, phases 1 and 2 | Compiles. Not tested on hardware |
| Enclosure | Modelled in Fusion and checked for overlaps, see [The model](#the-model). **Not exported, not printed** |
| Dimensions | From board files, datasheets and photos. **Only the flow jack is measured on the real part** |

## Working agreement

- Work directly on `main`: commit and push there, no feature branches or pull requests.
- The repository is public. Never commit `firmware/secrets.yaml` or personal details.
- Put the files in `enclosure/`: `aquarium-monitor.f3d`, `aquarium-monitor.step` (printed parts only) and one `.3mf` per printed part.
- Keep every dimension a user parameter, so that measured values can replace it later.

## The model

The Fusion document is called `Enclosure` and is saved in the user's Fusion cloud. The repository has no copy of it yet.
It includes the measured flow jack and the lowered USB-C breakout. If a value here differs from the model's parameters, the model wins.
The closed case is 130 x 72 x 23 mm.

| Component | Contents |
|---|---|
| `Reference` | Display with ribbon, EE05, flow jack, cables, plugs, screws and the imported carrier board. Not printed |
| `FrontHalf` | Window, four bosses for inserts, glass ribs, recess for the display's driver chip, four snap clips, the whole hole for the flow jack, lower halves of the three cable openings |
| `BackHalf` | Counterbored bosses, plunger guide, cable tie posts, bottom vents, USB-C opening, upper halves of the cable openings, two keyholes, engraved labels |
| `PlungerKey2`, `PlungerKey3` | One plunger each. Lay them into the back half before closing the case |
| `Stand` | Desk stand, 68 mm wide, screen leans back 15 degrees. Its round hooks go into the keyholes of the back half |

- **Openings on the USB side**, from top to bottom: TDS, flow jack, USB-C, level, temperature. The three cable openings lie in
  the seam between the halves at z = 4.5. The jack is at the same height, but its hole is completely in the front half: a tab of the
  front wall reaches up into a notch in the back half. Inside, the level cable crosses above the TDS board to J12 on the +y edge.
- **Screws:** M3 x 8 from the back. They end 2.5 mm before the front face. A 0.3 mm skin under each screw head lets the
  back print without support: push the screw through it the first time.
- **Stand:** print it on its side, with support under the upper hook. A push of about 1.4 N at the centre of the screen tips
  it back, calculated from estimated weights. The parameter `standRear` makes the base longer.
- **USB-C:** the opening is a slot in the back half, 13 mm wide and up to z 7.55. It is open at the bottom, and the edge of the front
  half closes it. The front half has no lip between the jack and the level cable, to leave room for the breakout. The height of the
  opening follows `usbGap`, the 0.5 mm between the breakout and the carrier board.
- **Thin spots:** about 1 mm of wall on each side of the jack's hole, and a strip 1.2 mm wide in the back half between that tab's notch and the USB-C opening.

### Joints

The joints are for looking inside and do not affect the printed parts.

| Joint | Moves | Range |
|---|---|---|
| `SlideBoard` | Board, display with ribbon, EE05, cables, away from the front half. The jack stays in the front half | 0 to 60 mm |
| `SlideBack` | Back half and plungers, away from the board | 0 to 60 mm |
| `SlideStand` | Stand, away from the back half | 0 to 60 mm |
| `PressKey2`, `PressKey3` | One plunger. It touches the key at -0.3 mm | -0.6 to 0.3 mm |

- Set every joint to 0 before exporting. If Fusion offers to capture the position after a drag, choose Revert.
- Joint limits are fixed numbers and do not follow the parameters.
- The imported board does not follow `pcbW` and `pcbH` either. After a board change, export it again as described below.

### Flow jack, measured by the user

| Item | Value | Parameter |
|---|---|---|
| Length without the contacts | 16 | |
| Thread | 5.75 in diameter, 4.5 long | `jackThreadD`, `jackThreadL` |
| Body behind the wall | 7.8 in diameter, 11.5 long | `jackBodyD`, `jackBodyL` |
| Contacts, straight back from the body | 7 more | |
| Contacts after bending, with wires | about 3, an estimate | `jackContactL` |

- **Bend the contacts.** Straight, they would reach about 3 mm over the TDS board at the height of its top side. Trim them to about
  5 mm, bend them up towards the back half, solder the wires and put heat-shrink on each one. Do not bend them towards the USB-C breakout.
- **Fit the jack after the board and before the back half.** Hold it tilted by about 15 degrees, push the thread through the hole from the inside, then
  lower the body beside the TDS board. In the model this works without touching anything.
- **Keep the hole at 6.5 mm** (`jackHoleD`). The jack cannot be tilted in through a hole close to the thread's own diameter.
- Print the corner with the jack first and try the bent jack in it.

### Sizes that are assumptions

| Item | Value | Parameters |
|---|---|---|
| Grommets, slit so that they fit around a cable | 5.5 hole, 7.5 flange, 1.5 panel | `grommetHoleD`, `grommetFlangeD`, `grommetPanelT` |
| Sensor cables | 4 in diameter | `cableD` |
| Travel of Key2 and Key3 | 0.3 | `keyTravel` |
| Heat-set inserts | 4.0 hole, 4.3 deep | `insertHoleD`, `insertHoleDepth` |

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
| TDS and ESP boards | 2.54 to 4.14 |
| USB-C breakout board, on 0.5 mm washers | 0.5 to 2.1 |
| Screw terminals, untrimmed header pins | up to 8.6 |
| J12 with the level sensor's plug in it | about 8, plus room for the wires to bend, about 13 in total |
| Battery connector on the ESP board | up to 9.7 |
| Connectors on the TDS board | up to about 10.3 (similar parts, measure) |

### In the board's plane

| Item | x | y |
|---|---|---|
| Carrier board, corner radius 4 | -61.5 to 61.5 | -33 to 33 |
| Mounting holes, 3.2 mm | ±57.5 | ±29 |
| Ribbon notch in the board | 56.3 to 61.5 | -13.5 to 15 |
| Glass | -52.7 to 52.7 | -31.2 to 31.2 |
| Active area, **3.5 mm off centre** | -49.9 to 42.9 | -27.8 to 27.8 |
| Ribbon, 23.5 wide at the glass, **1.6 mm off centre** | up to 59.9 | -10.2 to 13.3 |
| Ribbon, 12.5 wide at the connector | | -6.2 to 6.3 |
| Driver chip on the front of the glass, read off the drawing | about 48.8 to 50.8 | about -11 to 12 |
| USB-C breakout board | -62.5 to -50.5 | -12.5 to 9.5 |
| USB-C connector mouth | about -63.5 | -6 to 3, centre at y -1.5 and z of about 3.8 |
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
- **Driver chip under the rim.** The display's driver chip sits on the front of the glass near the ribbon, covered in silicone. The front
  half has a recess for it, 0.5 mm deep, x 48 to 54, y -14 to 14 (`chipRecessX`, `chipRecessEndX`, `chipRecessW`, `chipRecessD`).
  On the drawing, the film layers on the front of the glass (about 0.43 mm thick) end before the chip. Together with the recess, that
  leaves about 0.43 + 0.5 = 0.9 mm for chip and silicone.
  The drawing does not give the chip's height: check it on the real panel. The recess leaves 1.5 mm of front wall.
- **Silicone at the ribbon edge.** It may stick out up to 1 mm past the glass. The recess has room for it along the ribbon. The two glass ribs
  on that side, y 14.5 to 19.5 and -19.5 to -14.5, are only 0.2 mm from the edge of the glass. If the real silicone reaches them, move them
  further from the middle (`ribY`).
- **Protective film and pull tape.** Remove both before fitting the glass. The tape sticks out past the glass at the ribbon end.
- **Bosses.** An 8 mm wide boss leaves 0.8 mm to the glass. Do not make the bosses larger.
- **Long sides.** The board reaches 1.8 mm past the glass there. The long walls must clear the board, and the snap clips must stay
  below it, between the glass and z = -1.6.
- **Inserts.** With a 2 mm front wall, only about 6 mm lie between the outer face and the board. Use 3 mm long inserts, and choose
  the screw length so that the tip cannot push through the front.
- **Snap clips.** So short that they barely flex: cut relief slots beside them. Keep them off the ribbon side.
- **USB side wall.** The 22 mm wide breakout sticks out 1 mm past the board, up to the inner face of the wall. A 0.4 mm deep
  recess in the wall gives it clearance. The connector reaches 2 mm past the board, so 1 mm into the opening. The opening leaves room for the plug's housing.
- **Room beside the USB-C.** The jack and the three cable openings fill the space between the breakout and the bosses. Larger grommets or a larger jack
  do not fit beside each other at z = 4.5.
- **Cable openings.** The level and TDS cables end in plugs, and the level plug is about 10 x 5 mm. Notches in the seam between the two
  halves let the cables be laid in with the plugs on. Closed holes would have to be large enough for the plugs. Add a rubber
  grommet to each opening and a point inside to tie each cable down, so that a pull does not reach the connectors.
- **Cable routes.** Level, TDS and flow connect along the +y edge, temperature along the -y edge. Inside, the
  cables run from the USB side above the TDS board, or along the long edges. Keep them out of the plunger area.
- **TDS probe plug.** It is inserted from the +y side. Keep the space between the TDS board and the long wall free there, x -40 to -24.
- **Plungers.** 17.5 mm from the key to the edge of the glass, plus the clip space and the wall. Keep x 37 to 50, y 13 to 33 clear.
- **Ribbon.** Its wide part sits 1.6 mm towards the plungers (`ribbonY`), about 1.2 mm from the nearest glass rib. The model is simplified and shows it 23.5 mm wide up to the connector. It bulges to x of about 60. Leave space between it and the end wall, and no sharp edges.
- **Wi-Fi antenna.** Its position is not recorded and it is not in the model. Find it on the real board and keep metal and cables away from it.
- **Material and environment.** PETG or ASA. Low vents only, no openings on top except the plungers. Splash-resistant, not waterproof.

## Decisions

1. **Plungers on the top edge.** The firmware does not need a rotated display.
2. **Flow jack:** small type with a threaded barrel, in a hole that is completely in the front half. Notches in the seam with grommets for the other three cables.
3. **Desk stand and wall mount.** Both use the same two keyholes, 60 mm apart. Wall screws: head up to 8 mm wide and 3 mm high.

## Measure before printing the full case

- [ ] Glass: outline, thickness, active area and its offset. [Seeed's drawing](https://media-cdn.seeedstudio.com/media/wysiwyg/upload/image_4.26_22_Monochrome_ePaper_Display.png) confirms the values used here
- [ ] Height of the driver chip above the glass, and how far the silicone sticks out
- [ ] USB-C breakout: outline, hole positions, height and overhang of the connector, anything on its underside taller than 0.5 mm
- [ ] TDS board: outline, hole positions, height of the connectors, anything on its underside
- [ ] ESP board on its header strips: height and position of Key2 and Key3
- [x] Flow jack
- [ ] Housing of the flow plug, grommets, heat-set inserts and screws
- [ ] Diameter of the three sensor cables, and size of the level and TDS plugs
- [ ] Travel of Key2 and Key3
- [ ] Position of the Wi-Fi antenna

Print small test pieces first: the corner with the jack and the USB-C opening, the window corner with a clip and a boss, and the plunger area. The strength of the clips and of
the stand's hooks is untested.

## 3D reference for Fusion

Export the board with its parts as STEP and insert it into Fusion. Run this from the root of the repository. It is a reference, so do not commit it:

```powershell
& "C:\Program Files\KiCad\10.0\bin\kicad-cli.exe" pcb export step --force --user-origin 152.7x131mm -o "$env:TEMP\carrier.step" hardware\wiring\aquarium-wiring.kicad_pcb
```

- It prints three VRML warnings and returns exit code 2. That is expected: the file is still created.
- x and y match the table above. In the STEP file, the component side is at z of about 1.55 instead of 0.
- **The ESP board, glass and ribbon are missing from it**, because their models are VRML files. Model them as simple boxes from the tables.
- The USB-C and TDS boards in it are simplified stand-ins, not the manufacturers' models.

## Next steps

1. Print the corner with the jack and the USB-C opening, and try the real jack, breakout and plugs in it.
2. Measure the other real parts and put the values into the parameters.
3. Print the other test pieces, then correct the clearances.
4. Export `aquarium-monitor.f3d`, `aquarium-monitor.step` (printed parts only) and one `.3mf` per printed part to `enclosure/`.
5. Print the full case.
6. Design the A02YYUW sensor mount.
