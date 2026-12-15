# Wind tunnel initial concept

## Goal
Build a desktop wind tunnel that lets me visualize airflow around a model
and measure airspeed in the test section.

## Proposed layout
Air inlet → cm straw flow straightener → 30–45 cm clear test section → fan

The fan will sit downstream and pull air through the test section.
I'm considering a removable black background to make the smoke easier to see, as well as a cheap scale/force sensing equipment to measure lift and potentially drag. 

# Desktop suction wind tunnel

I’m building an open-circuit wind tunnel to measure airspeed and visualize airflow around small models. The fan will pull air through a removable straw straightener, an 80 × 80 mm clear test section and a tapered diffuser.

## Materials

| Materials | Use/Purpose|
|---|---|
| 1 ARCTIC P12 Pro PST, 120 mm, 12 V (ACFAN00306A) | Fan |
| 1 regulated 12 V DC, 1 A adapter with fan connector | Fan power |
| 1 OPTIX acrylic sheet, 18 × 24 × 0.080 in | Viewing windows |
| 1 plywood panel, 24 × 24 × ¼ in | Base and fan mount |
| 1 small corrugated cardboard box | Inlet sleeve, diffuser and spare lid |
| About 50 straight straws, 6 mm nominal diameter | Flow straightener |
| 1 open mesh scrap, 100 × 100 mm | Retainer for loose straws only |
| 1 roll of clear packing tape | Seam seals |
| 1 small bottle of wood glue | Plywood joints |
| 4 M4 × 40 mm screws, 4 M4 locknuts and 8 washers | Fan mounting |
| 1 Modern Device Wind Sensor Rev. C | Airspeed |
| 1 thin dowel or skewer | Sensor holder |
| 1 four-wire PWM fan extension | Fan control cable |
| Arduino Uno and USB data cable | Data collection |
| Chromebook | Data logging |
| B10K potentiometer | Speed adjustment |
| I²C LCD | Airspeed display |
| Breadboard, jumper leads and 0.1 in header strip | Sensor connections |

### Later lift measurement

| Materials | Use/Purpose |
|---|---|
| 1 TAL221 load cell, 100 g capacity | Lift |
| 1 HX711 amplifie| Load-cell readout |
| Lightweight model support, plywood bracket, M3 hardware and spacers | Balance mount |
| Known small masses | Calibration |

## Cut list

All dimensions are in millimeters. The test section has an 80 × 80 clear opening.

| Part | Qty | Finished dimensions |
|---|---:|---|
| Acrylic side walls | 2 | 300 × 80 |
| Acrylic floor and removable lid | 2 | 300 × (80 + twice the sheet thickness), about 300 × 84.1 |
| Straw pieces | About 200 | 40 long for a measured inside diameter of 5–6 |
| Inlet sleeve | 1 | 80 × 80 inside, 40 deep |
| Cardboard diffuser walls | 4 | Trapezoids with 80 and 120 parallel edges, spaced 201 apart on the flat panel |
| Plywood base | 1 | 600 × 170 |
| Plywood fan plate | 1 | 150 × 150, with mounting holes on a 105 × 105 square |
| Fan-plate braces | 2 | Right triangles with 50 mm legs |
| Test-section supports | 2 | Cut to hold the tunnel centerline 75 above the base |

## Preparation and assembly

1. Mark the centerline on the base. Lay out the inlet, 300 mm test section, 200 mm diffuser and fan plate in that order.
2. Measure one straw’s inside diameter. For a 5–6 mm bore, cut 40 mm pieces and pack them in staggered rows. For a different bore, aim for a length of about seven inside diameters. If the straws are loose, secure one layer of open mesh across the downstream face. Omit it if every straw is secured in the frame.
3. Measure the acrylic thickness before cutting the floor and lid. Fit the side walls between them, using two 80 mm cardboard squares as spacers. Tape the outside seams and keep the lid removable.
4. Form the four diffuser panels into a taper. Trace the fan opening onto the plywood plate, drill the mounting holes and dry-fit the fan and exhaust guard. Point the airflow arrow toward the exhaust.
5. Brace the fan plate, support the test section and seal the joints. With power disconnected, check blade clearance and confirm that no straw can slide toward the fan.
6. Make a spare cardboard lid for the airspeed survey. At the midpoint of the test section, mark positions 20, 40 and 60 mm from one side wall. Use the same three heights above the floor for a nine-point grid.
7. Record the still-air reading, then take three readings at each grid point at one fan setting. Keep the probe orientation consistent and cover unused openings. Repeat the center reading at the end. Compare against a calibrated low-speed anemometer when available.
8. Save the readings and plot the velocity map. Then secure a small model and use thread tufts to observe surface flow. For later lift tests, calibrate the balance with known masses and record fan-off and support-only readings.

For explication on how to use a Load cell with Arduino: 
- https://www.bing.com/videos/riverview/relatedvideo?q=how+to+use+a+load+cell+weight+sensor&mid=3F1F6DA564DD20D515613F1F6DA564DD20D51561&churl=https%3a%2f%2fwww.youtube.com%2fchannel%2fUCNLbDs7ym7qMybMJVCOgZmw&FORM=VIRE 

## Supplier and design references

US prices below were checked on December 15, 2026, before shipping and tax.

| Item | Source |
|---|---|
| Fan | [Selected ARCTIC fan on Amazon][fan] · [Dimensions and fan curve][spec] |
| Fan adapter | [Adapter, $6.45][adapter] |
| Acrylic and plywood | [Lowe’s acrylic, $19.98][acrylic] · [Lowe’s plywood][wood] |
| Cardboard and tape | [Moving box, $2.48][box] · [Packing tape, $5.28][tape] |
| Straws | [Amazon 250-pack][amazon-straws] · [Gusto, $8.32][straws] · [Lowe’s bulk carton][bulk] |
| Mesh, glue and fasteners | [Window screen][mesh] · [Wood glue][glue] · [M4 screws][bolts] |
| Airspeed sensor and fan extension | [Modern Device, $21.95][sensor] · [Extension, $1.95][extension] |
| Lift instrumentation | [Load cell, $15.95][cell] · [HX711, $4.95][amp] |
| Acrylic cutting | [Acrylic scorer, $5.98][scorer] · [OPTIX cutting guide][cutting] |
| Honeycomb proportions and screen pressure loss | [Wind-tunnel design reference, printed pages 7–8][honeycomb] |
