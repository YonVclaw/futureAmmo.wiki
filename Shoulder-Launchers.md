# Shoulder Launchers

Launchers are tiered **RPG-7 < RPG-32 < Vorona < MAAWS**; the JCA Mk153 sits at MAAWS tier with an anti-structure focus. Vanilla rounds stay untouched; FA rounds sit beside them.

Rounds marked **[needs …]** only work when that optional mod or CDLC is loaded; see [Optional Mods](Optional-Mods).

| Round | Launcher | Role | Guidance | Penetration (RHA) | Range |
| --- | --- | --- | --- | --- | --- |
| HEAT 758 TT | MAAWS Mk4 (84 mm) | Primary AT, top-attack, tandem | Fire-and-forget (Direct / TopDown), needs lock | ~850 mm | 1200 m |
| HEAT 665 CS | MAAWS | Heavy tandem AT, confined-space | Unguided | ~650 mm | 500 m |
| HE 448 AB | MAAWS | Prefragmented HE vs trenches, rooftops | Programmable airburst (Mk364 dial) | | 1500 m |
| GM 841 | MAAWS | Precision vs movers / bunkers | Semi-active laser | | 2000 m |
| ADM 484 PROX | MAAWS | C-UAS, single drone | Proximity fuze (PAB script) | | 600 m |
| ADM 486 CAN | MAAWS | C-UAS, close swarm | Tungsten flechette canister | | 150 m |
| ADM 487 SEEK | MAAWS | C-UAS fire-and-forget | IR seeker, needs lock | | 1000 m |
| AAM 517 SR | MAAWS | VSHORAD vs helos, low/slow air | IR lock-on | | 1750 m |
| Mk6 Mod 2 HEAA-T [needs JCA Mk153] | Mk153 SMAW (83 mm) | Tandem anti-armor, defeats ERA | Unguided | ~720 mm | 500 m |
| Mk3 Mod 2 HEDP-P [needs JCA Mk153] | Mk153 | HE + shaped, dual purpose | Programmable airburst (Mk364 dial) | ~270 mm | 500 m |
| Mk80 Mod 1 NE [needs JCA Mk153] | Mk153 | Thermobaric bunker / room clearer | Unguided | | 400 m |
| Mk7 CS [needs JCA Mk153] | Mk153 | Tandem HEAT, confined-space | Unguided | ~600 mm | 300 m |
| Mk85 FTG [needs JCA Mk153] | Mk153 | Follow-through grenade: breaches, then detonates inside | Unguided | | 250 m |
| Mk22 GS [needs JCA Mk153] | Mk153 | Guided tandem dual purpose | Manual / SACLOS to the PWS crosshair | ~675 mm | 800 m |
| Mk18 ADM [needs JCA Mk153] | Mk153 | C-UAS prefragmented proximity | Proximity fuze | | 500 m |
| 9M135M Grom | Vorona | Tandem AT | SACLOS | ~800 mm | 1800 m |
| 9M135F-2 Oskol | Vorona | Thermobaric + prefrag | SACLOS, programmable airburst | | 1600 m |
| 9M135PVO Osa | Vorona | Helos, low/slow air, drones | IR lock-on with lock tone | | 1200 m |
| PG-32V-2 | RPG-32 | Tandem HEAT | Unguided | ~700 mm | 500 m |
| TBG-32V-2 | RPG-32 | Thermobaric | Unguided | | 400 m |
| AB-32 PROX | RPG-32 | C-UAS airburst | Proximity fuze (PAB script) | | 300 m |
| PG-7VR-2 | RPG-7 | Tandem HEAT, cheapest tandem | Unguided | ~550 mm | 330 m |
| TBG-7V-2 | RPG-7 | Thermobaric room clearer | Unguided | | 200 m |
| AB-7 PROX | RPG-7 | C-UAS airburst | Proximity fuze (PAB script) | | 200 m |

## How to use

- **MAAWS:** aim through the FCS optic and lase the target to auto-zero. Unguided rounds (HEAT 665, HE 448) hit on the aimpoint. GM 841 homes on a laser spot, so keep a designator on target. HEAT 758, ADM 487 and AAM 517 need a lock tone before firing.
- **Mk153 SMAW:** use the PWS fire-control sight where fitted; the plain model is iron-sight direct fire. Steer the Mk22 GS onto the target with the crosshair.
- **Vorona:** Grom and Oskol are SACLOS; hold the crosshair on the target for the whole flight. Osa needs an IR lock tone first.
- **RPGs:** unguided iron-sight rockets; use the sight range steps and lead movers.
- Airburst rounds (HE 448, Mk3 HEDP-P, Oskol) use the shared airburst dial (see [Mechanics](Mechanics)).

## Notes

- The MAAWS is patched to `canLock = 2`, but only seeker rounds carry lock data, so vanilla rounds behave as before.
- IR seekers use the Titan lock system and cannot tell drones from manned aircraft; very small drones may not lock at all.
- The Mk153 rounds load only with the JCA launcher (`jca_mk153`).
- Both RPGs feed straight from the vanilla `RPG32` / `RPG7` magazine wells with no launcher changes.
