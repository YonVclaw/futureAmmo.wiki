# Counter-UAS and 40mm

FA gives a layered counter-drone doctrine: hard-kill PAB airburst rounds and anti-drone shot, plus soft-kill EW from the 40 mm Mk380 block.

Rounds marked **[needs …]** only work when that optional mod or CDLC is loaded; see [Optional Mods](Optional-Mods).

## PAB and anti-drone shot

PAB rounds burst near drones by script (see [Mechanics](Mechanics)); they ignore manned aircraft and fly as ball if the script is not loaded. AD shot rounds are config-only pellet spreads. Radii are before the [CBA multipliers](CBA-Settings).

| Round | Caliber | Mechanism | Trigger / lethal radius (m) | Max damage | Fuze range (m) |
| --- | --- | --- | --- | --- | --- |
| Mk361 PAB | 5.56 | Proximity airburst | 0.875 / 0.625 | 0.25 | 500 |
| Mk362 PAB | 7.62 | Proximity airburst | 1.0 / 0.75 | 0.25 | 800 |
| Mk363 PAB | .300 BLK | Proximity airburst, supersonic | 1.75 / 1.25 | 0.25 | 300 |
| Mk367 PAB | 6.5 caseless | Proximity airburst | 1.75 / 1.25 | 0.25 | 600 |
| Mk373 PAB | .338 LM | Precision proximity airburst | 2.25 / 1.5 | 0.25 | 1500 |
| Mk366 PAB | 12.7x99 | Heavy proximity airburst | 2.5 / 1.75 | 0.25 | 1500 |
| Mk363 PAB-S [needs LOT or rearma] | 12 ga | Proximity airburst slug | 2.25 / 1.5 | 0.25 | 150 |
| Mk364 PAB | 40 mm UGL | Programmable airburst + HE on impact | 6 / 4.5 | 0.5 | 400 |
| DBJ-25 PAB | 6.2x40 | Proximity airburst | PAB script | | |
| 7N62 / 7N42 HEAB [7N62 needs a 14.5x114 weapon mod] | 14.5x114 / 12.7x108 | Proximity airburst | PAB script | | |
| Mk368K AD | 5.56 | 8 pellets, 100 m pattern | Config only | 4.5 per pellet | |
| Mk368L AD | 5.56 | 5 pellets, 200 m pattern | Config only | 6 per pellet | |
| Mk369K AD | 7.62 | 12 pellets, 150 m pattern | Config only | 4.5 per pellet | |
| Mk369L AD | 7.62 | 10 pellets, 250 m pattern | Config only | 5.5 per pellet | |
| Mk360 AD [needs LOT or rearma] | 12 ga | Dense spread | Config only | 6 per pellet | |
| Mk389 TBK | 40 mm | 18 tungsten pellets | Config only | 11 per pellet | |

Rifle PAB radii were halved twice in 2026-08 so a bullet-sized frag sleeve reaches about half a metre. The Mk364 keeps the large envelope as the dedicated C-UAS payload.

**How to use:** point and shoot at the drone; the fuze bursts on its own as the round passes close. No lock, no dialing. Lead a moving drone like any target. The Mk364 is the exception: it bursts at the dialled airburst range (see [Mechanics](Mechanics)).

Launcher C-UAS rounds (ADM 484/486/487, Mk18 ADM, AB-32, AB-7) are on [Shoulder Launchers](Shoulder-Launchers).

## 40 mm ISR / EW (Mk380 block)

All six are inert carriers fired from any UGL. Each pops a HuntIR-style chute at apex and deploys its payload where it lands.

| Round | Effect | Notes |
| --- | --- | --- |
| Mk380 NR-P | Network relay; extends the squad data-link | Radio integration not yet wired ([Optional Mods](Optional-Mods)) |
| Mk383 EMP-M | Soft-kill EW burst: downs drones, whites out optics, jams comms | Pairs with PAB hard-kill |
| Mk384 M-SMK | Multispectral (visual + thermal) smoke | |
| Mk385 DCOY | IR / RF decoy that baits loitering munitions | |
| Mk386 UGS | Unattended ground sensor; persistent contact picket | |
| Mk388 JAM | Area jammer; disables enemy drone AI in a bubble | Radio / EW integration not yet wired ([Optional Mods](Optional-Mods)) |

**How to use:** set range with ACE UGL zeroing (or vanilla PageUp / PageDown) and lob the round past the tree line rather than at a point target. Some rounds use stock props as placeholder models. The rearma QLU-11 fires 35 mm DFZ-13x copies at about 0.75x effect.
