# Compatibility and Known Issues

FA ships 4,090 magazines. They feed weapons through magazine wells, and each compat addon loads only when its parent mod is present (`skipWhenMissingDependencies = 1`). The full class list is in `docs/mag_index.md` in the repo.

## Compat addons

Full detail per mod is on [Optional Mods](Optional-Mods).

| Addon | Parent mod | What it adds |
| --- | --- | --- |
| `sps` | SPS weapons (HK416 and others) | FA small-arms mags in SPS wells, incl. AXMC .308 / .338 |
| `jca` | JCA rifles | FA 5.56 / 7.62 on JCA mag bodies |
| `ef` | Expeditionary Forces | FA 6.5 caseless on EF mags |
| `rhs` | RHS USAF | FA mags for RHS weapons, incl. M240 belts |
| `aegis` / `atlas` | Aegis / Atlas | FA mags in their wells |
| `lot` | LOT (AAF M1014 and others) | 12 ga and rifle mags |
| `e22raf` | E22: Russian Armed Forces | AK-12, RPK-12, SVD-12, VS-121 mags |
| `mcc` | MCC rifles | 6.8 SPC, 6 ARC and 6.5x43 rounds in MCC mags |
| `mpp` | MPP pistols | Pistol rounds (extracal, rf) on MPP mags |
| `antidrone_ef` / `_jca` / `_rhs` | EF / JCA / RHS | PAB rounds in those wells |
| `qav_abramsx`, `qav_ef_abramsx`, `qav_ripsaw`, `vve` | QAV Abrams X, Ripsaw, VVE vehicles | FA 30 / 35 mm natures and MG belts on their turrets |
| `jca_mk153` | JCA Mk153 SMAW | Seven 83 mm rounds |
| `rearma_us` / `_rus` / `_cn` | rearma | Rounds on rearma bodies plus FA disposable launchers ([rearma Compat](rearma-Compat)) |

## Feeding rules

- 5.56 and .300 BLK feed from STANAG.
- 7.62 uses standard 7.62 mags.
- .338 LM uses the MAR-10 mag; .338 NM uses the SPMG belt.
- 6.5 caseless needs a caseless-capable rifle (MX family), by design.
- There are no FA weapon classes, so high-pressure rounds feed any compatible rifle. Use loadout discipline or an arsenal whitelist to restrict them.

## Known issues

- **35 mm AHEAD bursting at the muzzle** (reported on the Bardelas): vehicle airburst rounds burst right outside the barrel when infantry or turned-out crew were within ~17 m of the gun. Fixed with a 50 m arming distance and crew exclusion; pending release.
- The PAB fuze is a per-frame approximation; small, fast drones can slip past. Raise the trigger radius multiplier if needed.
- Launcher IR seekers use the Titan lock system and cannot filter manned aircraft; tiny drones may not lock.
- Some 40 mm support rounds use stock props as models. ACRE2, TFAR and Drongo EW are detected but not yet integrated: the relay places an object only, and the jammer affects enemy drone AI only.
- 50 mm HEAB / APFSDS are built but dormant: no 50 mm platform exists in the modset.
- Autocannon and tank values marked CALIBRATE in config are interim anchors, not final.
- Naming clash: Mk331 is both the 6.5 caseless AP and the 6.5x43 EPR.

## Realism disclaimer

Historical rounds (M193 through M855A1+, M80 / M80A1, the 6.8 Fury reference) use real, public figures. Everything dated past 2026 is fiction tuned for game balance. ACE values are illustrative starting points; playtest and tune.
