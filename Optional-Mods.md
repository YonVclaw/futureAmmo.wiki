# Optional Mods

FA needs only **CBA_A3** and **ACE3**. Everything on this page is optional: each compat addon ships inside `@ghostfa`, sets `skipWhenMissingDependencies = 1`, and loads only when its parent mod is running. Nothing to install or enable separately.

## Weapon mods

These put FA rounds on the parent mod's own magazine bodies (every tracer color) and register them in its magazine wells, so its weapons accept FA ammo.

| Parent mod | FA addon | Weapons covered | What you get |
| --- | --- | --- | --- |
| SPS weapons | `sps` | HK416 family, SPS LMGs, AI AXMC (.338 / .308 / .300 WM) | 5.56 (Mk327 / XM891 / Mk332) on SPS PMAGs and LMG boxes, 7.62 belts, .300 BLK, and AXMC mags for .338 Mk371, .308 M80A2 / XM751 and .300 WM Mk248 |
| JCA rifles | `jca` | M4A1, HK437, HK433, SR-10, AWM, M107 | 5.56 on JCA PMAG / EMAG bodies, 7.62 for the SR-10, .300 BLK for the HK437, .338 Mk371 for the AWM, .50 for the M107 |
| Expeditionary Forces | `ef` | EF 6.5 caseless rifles and LMG | 6.5 caseless loads on EF coyote 30 / 100 rnd mags |
| RHS: USAF | `rhs` | M4 / M16, M249, M240, AK family | 5.56 on RHS PMAGs and M249 belts, 7.62 M240 belts, 7.62x39 AK mags |
| Aegis | `aegis` | SR-25, SLR, SVD, Rahim, WF50, shotguns, AK-74 | 7.62x51, 7.62x54R Ball HV, .50 Mk258 / Mk211, 12 ga line, 5.45 |
| Atlas | `atlas` | AUG, FAMAS | 5.56 on AUG and FAMAS mags |
| LOT | `lot` | AAF M1014 | 12 ga Mk350-353, Mk360 AD, Mk363 PAB-S in 6 / 8 rnd tubes |
| E22: Russian Armed Forces | `e22raf` | AK-12, RPK-12, SVD-12, VS-121 | 5.45 7N44 / 7N48 / 7U5, 7.62x54R |
| MCC rifles | `mcc` | MCC AR and AK platforms | 5.45, 5.56, 7.62x39, .300 BLK, plus 6.8 SPC, 6 ARC and 6.5x43 (needs `extracal`) |
| MPP pistols | `mpp` | 2011, CR920, CZ, Glock, M9, MP9, P226, P320, TP9, VP9, FN 5.7 and more | 9x19 Mk422 AP, .45 Mk421 SUB-AP, 5.7x28 Mk430 / Mk431 |
| rearma | `rearma_us`, `rearma_rus`, `rearma_cn` | rearma's US, Russian and Chinese weapons | New 6.8x51, 6x38, 4.6x30, 8.6x39, 9x21, 23 mm families, C-UAS rounds and FA disposable launchers. See [rearma Compat](rearma-Compat). |

## Counter-UAS compat

PAB airburst rounds on the parent mod's mags. They hook the same proximity fuze as the core PAB rounds (see [Counter-UAS and 40mm](Counter-UAS-and-40mm)).

| Parent mod | FA addon | What you get |
| --- | --- | --- |
| Expeditionary Forces | `antidrone_ef` | Mk367 PAB on EF 30 / 100 rnd 6.5 caseless mags |
| JCA rifles | `antidrone_jca` | Mk361 PAB on JCA PMAG / EMAG, Mk362 PAB for M14-pattern 7.62, Mk363 PAB for .300 BLK |
| RHS: USAF | `antidrone_rhs` | Mk361 PAB on RHS 5.56 mags and M249 soft pouches |

## Launchers

| Parent mod | FA addon | What you get |
| --- | --- | --- |
| JCA Mk153 SMAW | `jca_mk153` | Seven 83 mm rounds: Mk6 Mod 2 HEAA-T, Mk3 Mod 2 HEDP-P, Mk80 Mod 1 NE, Mk7 CS, Mk85 FTG, Mk22 GS, Mk18 ADM. See [Shoulder Launchers](Shoulder-Launchers). |

## Vehicle mods

These add no new ammo. They append the matching FA vehicle magazines onto the parent mod's turret weapons, which redefine their magazine lists and would otherwise miss FA's shared-class appends.

| Parent mod | FA addon | Weapons covered | Notes |
| --- | --- | --- | --- |
| VVE (`vve_core`) | `vve` | 30 mm RCWS, 35 mm, both .50 HMGs, Titan launcher | Restores the full FA Titan family (Broadsword, Copperhead, Sentry, Roadrunner). 100 / 105 mm guns not wired: no FA nature fits. |
| QAV Abrams X | `qav_abramsx` | 30 mm M914 (incl. coax and twin), 120 mm M360, .338 / .50 coax, .50 RWS, 7.62 XM134 | FA 30 mm natures and MG belts |
| QAV EF Abrams X compat | `qav_ef_abramsx` | 30 mm M914 and twin | Loads after the EF compat so both its 30 mm HEAB and the FA 30 mm family survive |
| QAV Ripsaw | `qav_ripsaw` | 30 mm Mk44 (AP and HE muzzles), M2 RWS, 7.62 coax | Kinetic natures on the AP muzzle; HEI, ABM and PROX on the HE muzzle |

## Comms and EW mods

| Mod | Detected by | Status |
| --- | --- | --- |
| ACRE2 | `acre_main` | Detected; relay and jammer integration not yet wired |
| TFAR | `tfar_core` | Detected; relay and jammer integration not yet wired |
| Drongo EW | `DEW_main` | Detected; area-jam integration not yet wired |

Without these mods (and today, with them too) the 40 mm rounds run their built-in effects:

- **Mk380 NR-P relay:** places a relay object with a notification; no radio range change.
- **Mk388 JAM:** disables movement and targeting AI on enemy UAVs inside its bubble; radio jamming is not modeled.
- **Mk383 EMP-M, Mk384 M-SMK, Mk385 DCOY, Mk386 UGS:** fully built in; no extra mod needed.

## Load order and troubleshooting

- No load-order setup is needed: each compat addon lists its parent in `requiredAddons`, so it always loads after it.
- FA rounds missing from a weapon? Check the parent mod is loaded, then check the weapon uses one of the wells above. Weapons that redefine `magazines[]` with `=` instead of using wells need their own compat.
- A weapon mod not listed here still takes FA rounds if it uses the standard vanilla or CBA magazine wells for that caliber (STANAG, CBA 9x39, CBA 14.5x114, CBA 5.7x28 and so on).
