# Future Ammunition (FA)

**Ghosts of Battle — Future Ammunition** (`@ghostfa`) adds next-generation rounds for Arma 3 + ACE3, from 4.6 mm PDW up to 230 mm rockets and aircraft missiles. Rounds are projected forward from real curves (M193 → M855A1+, M80 → M80A1, 6.8 Fury) to about 2040, so they sit beside vanilla and RHS ammo instead of out-classing it. Anything dated after 2026 is fiction tuned for gameplay.

Rounds marked **[needs …]** only work when that optional mod or CDLC is loaded; see [Optional Mods](Optional-Mods).

## Requirements

- **CBA_A3**
- **ACE3** with **Advanced Ballistics enabled** — otherwise the per-barrel velocity, drag and penetration tables do not apply.
- Arma 3 2.14+
- Optional: weapon, vehicle and comms mods that FA supports. See [Optional Mods](Optional-Mods).

**Start here:** [How to Use](How-to-Use) for picking and employing rounds, [Ballistics](Ballistics) for charts and hold tables, [ACE Settings](ACE-Settings) and [CBA Settings](CBA-Settings) for setup.

In-game, every family is also listed in the map **Notes** tab under "Future Ammunition". Every arsenal magazine is tagged **[Ghost]**.

## Naming

NATO uses Mk / XM / M; Russia uses GRAU 7N (ball/AP) and 7U (subsonic); CSAT uses Type ##; AAF uses AF-##; China (rearma) uses DBP / DBJ / DFx.

**Design rules:** cased rounds top out around 80–85 kpsi; gains come from hybrid cases and tungsten cores, not pressure. Subsonic loads stay under Mach 1 and improve only through mass and core material.

## At a glance

| Family | Calibers / platforms | Key rounds | Addon | Page |
| --- | --- | --- | --- | --- |
| NATO rifle | 5.56x45, 7.62x51, 6.5x39 caseless, .300 BLK, .300 WM, .338 LM/NM, .408, 12.7x99, .45 ACP | Mk327 HV, XM891 CTEP, Mk332 AP, M80A2, XM751, Mk330, Mk371, Mk240 | `ammo` | [Small Arms](Small-Arms) |
| East / CSAT / AAF rifle | 5.45x39, 5.8x42, 7.62x39, 7.62x54R, 9.3x64, 12.7x108, 6.5 caseless (Type 4x), 6.2x40 caseless | 7N43, 7N47 CT, 7U4, DBP-39/40, Type 40, AF-556/762, DBP-25 | `ammo`, `csat62` | [Small Arms](Small-Arms) |
| Extra calibers [needs MCC or a weapon mod for the caliber] | 9x39, 5.7x28, 14.5x114, 6.8 SPC, 6 ARC, 6.5x43 | 7U15/16, Mk430/431, 7N60-62, Mk333/334, XM894/895 | `extracal` | [Small Arms](Small-Arms) |
| Reaction Forces [needs Reaction Forces CDLC] | 12.7x55, 9x19, RC40 40 mm, 120 mm mortar | 7N52 Molot, 7U13/14, Mk422, RC40 | `rf` | [Small Arms](Small-Arms) |
| Shotgun [Mk350-363 need LOT or rearma] | 12 ga | Mk350-353, Mk360 AD, Mk363 PAB-S, buck / bird | `ammo`, `antidrone` | [Small Arms](Small-Arms) |
| Counter-UAS | 5.56 to 40 mm | Mk361-373 PAB, Mk368/369 AD shot, Mk389 | `antidrone` | [Counter-UAS and 40mm](Counter-UAS-and-40mm) |
| 40 mm ISR / EW | Any UGL | Mk380 NR-P, Mk383 EMP-M, Mk384-388 | `grenade_40mm` | [Counter-UAS and 40mm](Counter-UAS-and-40mm) |
| Launchers | MAAWS, Mk153 SMAW, Vorona, RPG-32, RPG-7 | HEAT 758 TT, Mk6 Mod 2, 9M135M Grom, PG-32V-2, PG-7VR-2 | `maaws`, `jca_mk153`, `vorona`, `rpg` | [Shoulder Launchers](Shoulder-Launchers) |
| Autocannon | 30, 35, 50 mm | APFSDS-T, ABM, PROX, AHEAD | `mediumcaliber` | [Vehicle and Indirect Fire](Vehicle-and-Indirect-Fire) |
| Tank gun | 105, 120, 125 mm | APFSDS-T, AMP, 3BM70, Refleks-M | `maincaliber` | [Vehicle and Indirect Fire](Vehicle-and-Indirect-Fire) |
| Indirect fire | 82/120 mm mortar, 155 mm, 230 mm MLRS, 120 mm naval | Excalibur, SADARM-2, GMLRS-U, Vulcano GLR | `vehicles`, `rf` | [Vehicle and Indirect Fire](Vehicle-and-Indirect-Fire) |
| Vehicle HMG | 12.7x108 belts | 7N40, 7N41, 7N42 HEAB | `vehicles` | [Vehicle and Indirect Fire](Vehicle-and-Indirect-Fire) |
| Missiles | Vehicle, helo, fixed wing, Titan | Broadsword, Wraith, Copperhead, Sentry, AIM-260 | `missiles` | [Missiles](Missiles) |
| rearma compat [needs rearma] | US / Russian / Chinese rearma weapons | Mk400 6.8x51, 7N55 HEAB, DBJ-41 PAB, QN-205 | `rearma_us/rus/cn` | [rearma Compat](rearma-Compat) |

**Reading the stat tables:** *Hit* is Arma direct damage, *Pen* is the config `caliber` penetration factor, *MV* is ACE muzzle velocity by barrel length (short / standard / long). Values come straight from the CfgAmmo configs.

## Building from source

This is a [HEMTT](https://hemtt.dev) project: `hemtt build` for a dev build, `hemtt release` for a packed, signed release.
