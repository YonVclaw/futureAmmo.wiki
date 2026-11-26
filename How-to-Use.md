# How to Use the Rounds

Pick the load for the target, then employ it the way its family expects: rifle rounds need a zero and holds, PAB rounds just need to pass near a drone, and airburst and guided rounds need their cue.

## Picking a load

| Situation | Use | Why |
| --- | --- | --- |
| General infantry fight | HV (Mk327, M80A2, Mk330, 7N43, DBP-25) | Flattest, cheapest-feeling standard load |
| Body armor and light cover | AP or CTEP (Mk332, XM891, XM751, Mk331, DBP-26) | Highest pen factor in each caliber |
| Past 600 m with a rifle | CTEP or LR (XM751, XM892, Mk329, XM894/895) | Higher BC, stays supersonic longer |
| Precision past 1,000 m | Mk371 285 / 300 gr, Mk240-242, Mk258 | Best BC; ATragMX presets included |
| Light vehicles, materiel | Mk243 AP, Mk211 Mod 0/2, 7N60, 7N61 | Pen 6-12 |
| Quiet work | Mk341 SUB-AP, XM345, 7U4, 7U15, Mk431, 7U13 | Under Mach 1, no supersonic crack |
| Small drones, close | AD shot (Mk368K, Mk369K, Mk360) | Pellet spread, no script needed |
| Small drones, rifle range | PAB (Mk361, Mk362, Mk367, Mk373) | Bursts near the drone |
| Drones from a UGL | Mk364 PAB, or Mk383 EMP-M soft kill | Big envelope / area effect |
| Locked doors | Mk353 BRC | Forces the door at impact |
| Troops behind cover | Mk364 dialled, HE 448 AB, Oskol, 30 mm ABM | Airburst over the cover |

## Rifles and machine guns

1. Zero at 100 m (or your expected range for subsonic). Use the [Ballistics](Ballistics) hold tables as starting holds; ACE varies them with temperature and altitude.
2. Barrel length matters with Advanced Ballistics: a short carbine loses 50–60 m/s against the long-barrel figure (see each round's MV list on [ACE Settings](ACE-Settings)).
3. Precision rounds have **ATragMX gun profiles**. Open ACE ATragMX, load a profile and enter the range. Profiles: .300WM Mk248-2, .300WM Mk248LV, .338 Mk371-250 / 285 / 300, 9.3x64 Type40, .408 Mk240 LRP / Mk241 ELR / Mk242 HV / Mk243 AP, 12.7R Mk250 / Mk211-2, .50 Mk258 LRP / Mk211-0. ATragMX solves G1 only, so those BCs are the G7 values x2.02.
4. Subsonic loads drop about 2.5 mil per 50 m past the zero. Keep them inside 200 m.
5. Caseless 6.5 / 6.2 rifles run hotter: expect earlier overheating on sustained fire.

## Counter-drone

- **PAB rounds:** point and shoot at the drone. The fuze bursts as the round passes within the trigger radius; near-misses still kill. Lead a moving drone as normal. Only UAVs trigger it.
- **AD shot:** use K (short) patterns inside 100–150 m and L (long) patterns out to 200–250 m.
- **Mk364 40 mm:** set the airburst range first (ACE self-interaction or the "Mk364: Cycle Airburst Range" key), or leave it at 0 for proximity plus HE on impact.
- **Layer it:** Mk383 EMP-M or Mk388 JAM to suppress a swarm, PAB to finish single drones, Mk385 DCOY to pull loitering munitions off a position.

## 40 mm support rounds

Fire from any UGL like a normal grenade; set range with ACE UGL zeroing or PageUp / PageDown. Lob them past the tree line: each pops a chute at apex and works where it lands. Mk386 UGS gives a persistent contact picket; Mk380 NR-P extends the data-link.

## Shoulder launchers

- **MAAWS:** lase through the FCS optic to auto-zero, then fire unguided rounds on the aimpoint. GM 841 needs a laser spot on target. HEAT 758, ADM 487 and AAM 517 need a lock tone before firing.
- **Mk153 SMAW:** use the PWS sight where fitted. Steer the Mk22 GS onto the target with the crosshair. Use Mk85 FTG on walls to put the grenade inside the room.
- **Vorona:** Grom and Oskol are SACLOS; keep the crosshair on target for the whole flight. Osa needs an IR lock tone.
- **RPG-32 / RPG-7:** unguided; use the sight range steps and lead movers. Thermobaric rounds are for rooms and bunkers, not armor.
- Confined-space rounds (HEAT 665 CS, Mk7 CS) are safe to fire from enclosures.

## Vehicles, artillery and missiles

- **Autocannon and tank airburst** (ABM, PROX, AHEAD, AMP, HE-AB): select from the turret ammo menu and fire. The fuze arms after 50 m and bursts on its own near drones and infantry; there is no range to dial. Fire APFSDS at armor and HEAT-MP at structures.
- **Mortars and artillery:** use the artillery computer. APMI / XM1113-P / Excalibur go to a grid; LGM, Krasnopol and CLGP need a laser spot; STRIX, SADARM and M-AW self-target armor under the apex.
- **Missiles:** lock, then fire (Broadsword, Wraith, Sentry, Roadrunner, Warhammer). Keep a designator on target for Hydra-P. Launch Copperhead without a lock to loiter and hunt, or lock first for a direct run.
