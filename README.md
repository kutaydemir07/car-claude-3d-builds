# Modern Sports Coupe

A complete car as real CAD, designed by an AI: 3,906 separate solid parts in one assembly, from the unibody to the valve springs.

**[Watch the assembly film](modern-sports-coupe-assembly.mp4)** (MP4, 1920 x 1080)

![The finished car](images/front-three-quarter.png)

> **This is a concept study, not a production design.** Nothing here has been built. There is no strength, crash, thermal, vibration or road-safety analysis. Have a qualified engineer check any part before you make or use it.

## At a glance

| | |
|---|---|
| Parts | 3,906 bodies |
| Size | 4.50 m long, 1.74 m wide without mirrors, 1.33 m tall |
| Wheelbase | 2.60 m |
| Mass, calculated from the model | 1,339 kg |
| Layout | front engine, rear-wheel drive, two doors, 2+2 seats |
| Engine | four cylinders in line, single overhead camshaft, two valves per cylinder |
| Gearbox | five-speed manual with helical gears |
| Suspension | struts in front, trailing arms at the rear |

It is an original design and not a copy of an existing car.

## What is inside

| No. | Group | Bodies |
|---|---|---|
| 10-15 | Body structure, outer panels, doors, bonnet, boot lid, glazing, wipers | 334 |
| 20-31 | Engine, clutch, gearbox, propshaft, final drive, half shafts | 1,368 |
| 24 | Exhaust | 100 |
| 25 | Fuel system | 123 |
| 26 | Cooling | 103 |
| 40 | Front suspension | 323 |
| 41 | Rear suspension and rear brakes | 268 |
| 42 | Steering | 225 |
| 43 | Pedals, servo, ABS unit, brake lines, handbrake | 226 |
| 44 | Spare wheel, jack, wheel brace | 25 |
| 50 | Dashboard | 108 |
| 51 | Seats and belts | 277 |
| 52 | Interior trim | 93 |
| 53 | Heating and ventilation | 109 |
| 60 | Lamps | 107 |
| 61 | Electrics | 98 |
| 62 | Exterior trim | 17 |
| | Loose links between groups | 2 |

## Files

| Folder | What it holds |
|---|---|
| `step/00-complete-car.7z` | **The whole car in one STEP file** (AP242), compressed. Windows 11 opens 7z files directly, otherwise use 7-Zip or a similar tool. |
| `step/` | One STEP file per group, the large body as a ZIP. All groups share the same origin, so they fit together when you open several at once. |
| `source/` | The editable sources, one folder per group. |
| `images/` | Still pictures, 3840 x 2160. |

### Opening the STEP files

Any CAD program that reads STEP opens them, for example FreeCAD, Fusion, SolidWorks, Inventor, CATIA or Onshape. Start with a small one, such as `step/44-jack-and-tools.step`. The whole car (`step/00-complete-car.7z`) has almost 400 MB unpacked and can take many minutes to load.

The STEP files hold shapes, positions, part names and colours. They don't hold joints or parameters. Some parts consist of several loose pieces, so your program may count a few more solids than the table above.

### The sources

The files ending in `.part.txt` and `.asm.txt` are plain text in **Partdown**, the CAD language of 3D Builds in Claude. They hold the sketches, features, sizes, tolerances, joints and checks. You need that tool to build them. If you don't use it, take the STEP files.

To build the whole car from the sources, put the files of all folders into one folder first. In the sources the rear wheels turn on their own joint. The ratios that link them to the engine are in a comment in the main file.

## What was checked, and what was not

| Checked | Result |
|---|---|
| Overlaps between groups, whole car at rest, on display meshes | none found |
| Overlaps inside groups | 98 left, all screw threads and plugs in the engine and drivetrain, 0.9 mm at most |
| Crank to rear wheels in third gear | both wheels turn forwards at the exact ratio |
| Clutch pedal to release bearing | moves as designed |
| Throttle pedal to throttle | full pedal opens it 85 degrees |
| Engine: four cylinders, eight valves, camshaft, pumps | exact motion checks passed, some before the last small changes |
| Rack and pinion at full lock | no overlap at the angles checked |

| Not checked | |
|---|---|
| Strength, stiffness, fatigue, crash, heat, vibration, airflow, fluids | nothing calculated |
| Exact overlap check of the whole car | only the faster mesh check was run |
| Gears 1, 2, 4, 5 and reverse, turning in the finished car | not run on the final files |
| Steering together with the front suspension in the finished car | checked only outside the full assembly |
| Doors, bonnet, boot lid, windows and wipers in motion | quick check only |

## Known limits

- **Threads** are plain cylinders, except on the spark plugs. Real ones would make the model far too heavy.
- **Flexible parts** such as springs, hoses, bellows and belts are rigid pieces, some of them split so that they can follow a movement. The wiper blades don't lie on the curved windscreen over their whole sweep.
- **Timing chain and drive belt** stand still in the model.
- **Wiring** is drawn as bundles, not as single wires. Door looms are missing.
- **Steering** has no power assistance.
- **Rear headroom** is only about 720 to 740 mm, enough for children and short people.
- Small trim screws and clips are left out.
- Single parts may still have crude details. If you find one, please open an issue.

## How it was made

The parts were designed by Claude, an AI model by Anthropic, with several instances working in parallel on body, engine, drivetrain, chassis and interior. A shared list of interfaces said where the groups meet: bolt patterns, planes, axes and the space each group may use. A person set the goals, judged the pictures and sent back what was wrong, such as misplaced hinges, crude joints and a wheel brace with a blade that was only stuck on.

The hardest part was not drawing the parts. It was making them fit together.
