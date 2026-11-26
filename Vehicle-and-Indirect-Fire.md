# Vehicle and Indirect Fire

Crewed-platform ammo, picked from the turret ammo menu. Airburst natures use the scripted vehicle fuze (see [Mechanics](Mechanics)); point rounds just fire. Values marked CALIBRATE in config are interim anchors.

Rounds marked **[needs …]** only work when that optional mod or CDLC is loaded; see [Optional Mods](Optional-Mods).

## Autocannon (30 / 35 / 50 mm)

| Round | Type | Hit | Pen | Splash (dmg / m) | Speed (m/s) | Fuze trigger / lethal (m) | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 30mm APFSDS-T | Tungsten long rod | 350 | 11.7 | | 1814 | | 2033; Red-faction variant pen 11.03 |
| 30mm API-T | AP incendiary | 260 | 8.45 | | 1120 | | |
| 30mm HEI-T | HE incendiary | 60 | | 50 / 3.75 | 1050 | | Point detonate |
| 30mm ABM | Programmable airburst, defilade defeat | 60 | | 50 / 3.75 | 1050 | 10 / 7 | 2036, 2000 m |
| 30mm PROX | C-UAS proximity airburst | 60 | | 50 / 3.75 | 1050 | 10 / 7 | 2036, 2000 m |
| 35mm AHEAD | Tungsten sub-projectile airburst | 45 | 3.0 | 43.75 / 5 | 1176 | 12 / 8 | 2033, 2500 m; 680 rnd |
| 50mm HEAB | XM913-class airburst | 75 | | 68.75 / 6.25 | 1120 | | Dormant: no platform |
| 50mm APFSDS | Long rod | 420 | 15.6 | | 1680 | | Dormant: no platform |

Fuze radii are scaled by the C-UAS ceiling (default 1.40) and the faction fraction (see [CBA Settings](CBA-Settings)).

## Tank main gun (105 / 120 / 125 mm)

| Round | Type | Hit | Pen | Splash (dmg / m) | Speed (m/s) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| XM1155 APFSDS-T [needs VVE] | 105 mm long rod | 700 | 22 | 8 / 2 | 1600 | Light tank / MGS |
| XM1160 HEAT-MP-T [needs VVE] | 105 mm multipurpose | 500 | 14 | 45 / 12 | 1000 | Scripted airburst |
| XM1162 HE-OB [needs VVE] | 105 mm HE airburst | 260 | 6 | 55 / 20 | 1000 | Scripted airburst |
| 120mm APFSDS-T | Tungsten long rod | 1600 | 19.5 | | 1870 | 2033; Red variant 18.4 |
| 120mm AMP | Programmable multipurpose: point / delay / airburst | 400 | | 100 / 10 | 1288 | Headline round |
| 120mm HEAT-MP | Shaped charge, point / delay | 380 | | 87.5 / 7.5 | 1288 | No airburst |
| 120mm HE-AB | Programmable airburst | 350 | | 93.75 / 8.75 | 1120 | 2036 |
| 125mm APFSDS | 3BM-class long rod | 1650 | 20.15 | | 1960 | |
| 125mm Type AMP | Airburst multipurpose | 420 | | 97.5 / 9.4 | 1064 | |
| 3BM70 Vacuum-2 | 125 mm APFSDS-T | 640 | | | | 2033, ~700 mm at 2 km |
| 3BK-31 Breza | 125 mm tandem HEAT-MP | 470 | | 45 / 12 | | ~550 mm |
| 3OF-82 | 125 mm HE, programmable airburst | | | 90 / 22 | | 2036 |
| 9M119M2 Refleks-M | Gun-launched SACLOS ATGM | 130 | | | | 5 km |

Airburst tank rounds share the autocannon fuze: 105 mm 12 / 8 m, 120 and 125 mm 15 / 10 m trigger / lethal.

## Vehicle HMG (12.7x108)

| Round | Type | Mass (g) | Notes |
| --- | --- | --- | --- |
| 7N40 AP-T | Tungsten AP-tracer | 48.0 | |
| 7N41 HEIAP | HE incendiary AP | 44.0 | |
| 7N42 HEAB | Proximity airburst, C-UAS | 43.0 | Turns the NSVT-class HMG into a drone killer |

## Mortars, artillery and naval gun

Natures carry a per-side name for the same round: NATO / CSAT / AAF. Use the artillery computer or a fire mission. Guided natures need their cue.

| Round (NATO / CSAT / AAF) | Platform | Type | Splash (dmg / m) | Cue |
| --- | --- | --- | --- | --- |
| XM395-2 APMI / Type 82-GN / AF-82P | 82 mm mortar | GPS precision | 90 / 18 | Grid |
| M-LGM / Type 82G Gran / AF-82L | 82 mm | Laser homing | 90 / 18 | Laser spot |
| M-STRIX AT / Type 82K Kitolov / AF-82K | 82 mm | Top-attack AT sensor bomb | 30 / 5 + penetrator | Armor under apex |
| M821E1 HE-ER / Type 82-1 / AF-82E | 82 mm | Extended-range prefrag HE | 100 / 20 | Ballistic |
| M-TB / Type 82TB / AF-82T | 82 mm | Thermobaric | 130 / 30 | Ballistic |
| M-SMK MS / Type 82D / AF-82S | 82 mm | Multispectral smoke | | Ballistic |
| M853 IR | 82 mm | IR illumination (NVG) | | Ballistic |
| XM1113-P / Type 120-GN / AF-120P [needs Reaction Forces CDLC] | 120 mm mortar (rf) | GPS precision | | Grid |
| M-LGM120 / Type 120G Gran / AF-120L [needs Reaction Forces CDLC] | 120 mm | Laser homing | | Laser spot |
| M-STRIX 120 / Type 120K / AF-120K [needs Reaction Forces CDLC] | 120 mm | Top-attack AT | 30 / 6 + penetrator | Armor under apex |
| M934E1 HE-ER / Type 120-1 / AF-120E [needs Reaction Forces CDLC] | 120 mm | Extended-range HE | 130 / 30 | Ballistic |
| M-TB 120 / Type 120TB / AF-120T [needs Reaction Forces CDLC] | 120 mm | Thermobaric | 150 / 40 | Ballistic |
| M-SMK 120, RAAM-P, RAAM-AT, M-SFM [needs Reaction Forces CDLC] | 120 mm | Smoke, AP / AT mines, sensor-fuzed | | Ballistic |
| M795E1 HE-ER | 155 mm SPG | Extended-range prefrag HE | 200 / 40 | Ballistic |
| M982E1 Excalibur | 155 mm | GPS precision | | Grid |
| M-CLGP / Krasnopol | 155 mm | Laser-guided | | Laser spot |
| M898 SADARM-2 | 155 mm | Sensor-fuzed top-attack AT | | Self-targeting |
| M692 ADAM / M718 RAAMS | 155 mm | Scatterable AP / AT mines | | Ballistic |
| M31E2 GMLRS-U | 230 mm MLRS | Guided unitary | 260 / 45 | Grid |
| M403 GMLRS-ER | 230 mm | Extended-range HE | 220 / 45 | Ballistic |
| M-AW | 230 mm | Sensor-fuzed AT submunitions | | Self-targeting |
| Vulcano-120 GLR | 120 mm naval | Guided extended range, ~40 km | 150 / 25 | GPS / IIR |
| Mk-HE / LG / SFM / SMK 120N | 120 mm naval | HE, laser-guided, sensor-fuzed, smoke | | Mixed |
