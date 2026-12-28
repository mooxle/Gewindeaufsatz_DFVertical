# DF Vertical transport tube: screw cap and MOLLE mount

3D-printed parts that turn a 20 mm electrical conduit into a transport tube for the telescopic whip of a [Draussenfunker Vertical](https://draussenfunker.de/diy/teleskop-viertelwellen-vertical.html) antenna, and fix that tube to the outside of a backpack with MOLLE webbing.

Plain push-on caps get lost quickly in the field. This one screws on.

<img src="images/backpack.jpg" alt="Printed parts in orange: tube with screw cap, two MOLLE holders and bottom cap on a khaki backpack" width="500">

| Module | Printed parts | Use it for |
|---|---|---|
| **Threaded closure** | threaded collar, screw cap | opening and closing the top of the tube |
| **Bottom cap** | bottom cap with drain hole | closing the lower end for good |
| **MOLLE mount** | 2 holders, 2 backing plates | fixing the tube upright to a backpack |

You can use the closure and the bottom cap without the MOLLE mount.

> **Status:** the first set is printed and mounted, see the photo. It has not been proven in long-term use, and the strength figures are calculated only. Dry-fit everything before you glue, and have someone experienced look over the mount before you rely on it.

## The antenna

The tube carries the whip of the DIY telescopic quarter-wave vertical from Draussenfunker, a portable antenna for the 10 to 20 m bands with a 5.6 m telescopic whip. The antenna itself is not part of this repository. Both pages are in German:

- [Build guide on draussenfunker.de](https://draussenfunker.de/diy/teleskop-viertelwellen-vertical.html): parts, assembly, radials and tuning
- [Antenna poster](https://mooxle.github.io/draussenfunken-poster/poster/antennen.html): overview of self-built portable antennas, including this one

## Will it fit?

| Dimension | Designed for |
|---|---|
| Tube, outside diameter | 20 mm |
| Tube, wall thickness | 1.64 mm (16.72 mm inside) |
| Whip diameter | 16.2 mm |
| Whip sticking out above the tube end | about 3.8 mm at most with the cap closed |
| MOLLE webbing | sewn webbing, 25 mm high, about 1.5 mm thick, loops 40 mm wide |

The tightest spot is the tube itself, where the whip has only 0.52 mm of clearance on the diameter. Conduit with a thicker wall may be too narrow.

The mount was designed around a Tasmanian Tiger Essential Pack L MK II. Each holder grips a single strip of webbing, so uneven spacing between strips does not matter.

## Files

| Folder | Contents |
|---|---|
| `print/` | 3MF files with print settings, plus every part as STL |
| `step/` | every part and both assemblies as STEP |
| `cad/threaded_closure/` | parametric source of the closure (Partdown, Claude 3D Builds) |
| `cad/molle_mount/` | parametric source of the mount and the bottom cap |
| `images/` | pictures for this README |

Labels and comments inside the CAD sources, and the part names in the 3MF files, are in German.

## Printing

All parts are designed for PETG, a 0.4 mm nozzle and 0.2 mm layers, without supports.

| Part | Quantity | STL | Walls | Infill | Orientation |
|---|---|---|---|---|---|
| Threaded collar | 1 | `Threaded_collar.stl` | 4 | 40 % | wide flange on the bed |
| Screw cap | 1 | `Screw_cap.stl` | 4 | 40 % | closed top on the bed |
| Bottom cap | 1 | `Bottom_cap.stl` | 4 | 40 % | closed bottom on the bed |
| MOLLE holder | 2 | `MOLLE_holder.stl` | 5 | 50 % | upright |
| Backing plate | 2 | `Backing_plate.stl` | 5 | 60 % | **on its narrow edge, with a brim** |

- `Threaded_closure_complete.3mf` holds the collar and the screw cap, about 17 g.
- `MOLLE_mount_complete.3mf` holds both holders, both backing plates and the bottom cap, about 96 g.
- The parts are already oriented in all files. The 3MF files are set up for a Bambu Lab A1, P1 or X1.
- **Switch the brim on yourself** for the backing plates, it is not stored in the 3MF.
- Do not print the backing plates flat, they are weaker that way.

Print one backing plate first and check that it slides behind your webbing. Its ends are 5.9 mm thick.

## Hardware

| Quantity | Part | Standard |
|---|---|---|
| 4 | Button head screw M4 x 10 | ISO 7380 |
| 4 | Hex nut M4 | ISO 4032 or DIN 934 |
| 2 | Socket head screw M5 x 20 | ISO 4762 or DIN 912 |
| 2 | Lock nut M5, low profile | ISO 10511 or DIN 985 |

Stainless steel is a good choice outdoors. Do not use longer M4 screws, they would stick out towards the backpack fabric.

You also need two-part epoxy, 120 grit sandpaper, isopropyl alcohol, disposable gloves, narrow tape, and 2.5 mm (long) and 4 mm hex keys.

## Assembly

The order matters: neither the collar nor the bottom cap fits through the holders.

### 1. Glue the threaded collar to the top of the tube

![Threaded collar on the tube with the screw cap above it](images/closure.png)

1. **Dry-fit first.** The collar slides on flange first, up to its stop. The cap must screw all the way on and off, and the whip must pass through freely.
2. Cut the tube end square and deburr it inside and out. Sand the last 19 mm outside and the bore of the collar, then wipe both with isopropyl alcohol.
3. Put the whip and the cap aside. Spread a thin layer of epoxy on the outside of the tube, leaving the last 3 mm free, and push the collar on with a slight twist.
4. Remove any epoxy from the inside and the thread at once. Let it cure upright for the time stated on the pack.

### 2. Fix the holders to the backpack

![CAD model of the tube, holders and bottom cap on a backpack](images/mount.png)

1. Fill the backpack so that the fabric is taut. Pick two strips in the same column, for example the first and the fourth.
2. Press two M4 nuts into each backing plate and hold them with a strip of tape. Keep the holes clear.
3. Put the M5 lock nut into each holder from behind and start the M5 screw a few turns. **You cannot reach this nut once the holder is mounted.**
4. Slide each backing plate behind its strip from above, tape facing the backpack. The webbing sits in the shallow recess.
5. Place the holder in front, insert the M4 screws through the round openings and tighten them alternately, hand-tight.

### 3. Insert the tube and close the bottom

1. Slide the tube through both holders from above, open end first. Leave its lower end about 1 cm above the bottom of the backpack so that the bottom cap does not hit the ground.
2. Tighten both M5 screws alternately until the tube no longer turns or slides by hand. The gap in the holder must stay open. If you overtighten, the tube turns oval and the whip jams.
3. Dry-fit the bottom cap, then sand and clean both surfaces as above.
4. Spread epoxy thinly on the **outside of the tube only**, leaving the last 3 mm free, and push the cap on up to its stop. Keep the drain hole and the grooves clear.
5. After curing, insert the whip and screw the cap on. Retighten all screws after the first trip.

To take the antenna out, unscrew the top cap and pull the whip straight up. Pulling it sideways made it jam in the simulation.

## Technical data

![Section through the closed screw cap](images/closure_section.png)

- **Thread:** 28 mm outside diameter, 3 mm pitch, 45 degree flanks, 0.5 mm clearance on the diameter. Not a standard thread.
- **Collar:** 34 mm flange, 22 mm high, 20.4 mm bore, 19 mm deep, 18 mm clear opening.
- **Screw cap:** 34 mm diameter, 22.2 mm high.
- **Bottom cap:** 26.4 mm diameter, 18 mm high, takes 15 mm of the tube. A 4 mm drain hole and a cross-shaped groove let water out from under the whip.

![Bottom cap with drain hole and grooves](images/bottom_cap.png)

### Strength of the mount

Calculated, not tested on a real part. The assumed load is a branch pulling on the lower tube end with 80 N (about 8 kg), which puts 201 N on the lower holder, at 40 °C.

| Part | Estimated safety factor | Target |
|---|---|---|
| MOLLE holder | 2.24 | 2 |
| Backing plate | 2.21 | 2 |

These figures assume that the printed layers bond well. **With poor layer adhesion the parts could break at this load** (factor about 0.7).

## Adapting it

| Parameter | File in `cad/` | Default | Change it when |
|---|---|---|---|
| `pipe_d` | `main.asm.txt` in both folders | 20 mm | you use a different tube |
| `glue_gap` | `threaded_closure/collar.part.txt`, `molle_mount/endcap.part.txt` | 0.4 mm | a glued part is too tight or too loose |
| `play` | `threaded_closure/cap.part.txt` | 0.5 mm | the thread jams or wobbles |
| `strip_h`, `strip_t` | `molle_mount/main.asm.txt` | 25 mm, 1.5 mm | your webbing is different |

Export the files in `print/` and `step/` again after any change.

## Limitations

- The caps are not waterproof. Dry a wet whip outside the tube after a trip.
- Only the clamping force stops the tube from sliding, and that force has not been calculated. The same goes for the glue joints.
- Screws, falls and the seams of the backpack have not been checked.
