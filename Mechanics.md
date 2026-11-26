# Mechanics

Four scripted systems sit on top of plain config ammo: the PAB fuze, the vehicle airburst fuze, the shared airburst dial and the 40 mm deploy framework. Everything else is ACE Advanced Ballistics data.

## Ballistics

Every small-arms round carries ACE drag model, ballistic coefficient, mass, length and per-barrel muzzle velocities. Without Advanced Ballistics enabled, these tables do nothing and the rounds fall back to vanilla flight.

## PAB proximity fuze (infantry weapons)

A per-frame script follows each PAB round fired by a soldier and bursts it when a UAV enters the trigger radius.

- Only `unitIsUAV` targets count; manned aircraft are ignored.
- Damage is applied locally, or sent to the drone's owner via `remoteExec`, so it is multiplayer-safe.
- Very small, fast drones can occasionally slip past between frames. Raise the trigger radius multiplier if needed ([CBA Settings](CBA-Settings)).
- If the script is not loaded, PAB rounds fly as normal ball.

## Vehicle airburst fuze

Turret rounds (30 mm ABM / PROX, 35 mm AHEAD, 105 / 120 / 125 mm AMP and HE-AB natures) use a swept proximity test against UAVs and infantry, so fast shells cannot step over a target between frames. The round bursts at the closest point of approach.

- Trigger / lethal radius: 30 mm 10 / 7 m, 35 mm 12 / 8 m, 105 mm 12 / 8 m, 120 / 125 mm 15 / 10 m.
- Radii and damage are multiplied by the C-UAS ceiling (default 1.40) and the firing side's faction fraction.
- The fuze arms after 50 m and ignores the firing vehicle and its crew, so rounds no longer burst at the muzzle when people stand near the gun. (Change pending release.)
- `ghostfa_mediumcaliber_enableAirburst` off turns these into plain point-detonate rounds.

## Programmable airburst dial

The 40 mm Mk364, MAAWS HE 448 AB, Mk153 Mk3 HEDP-P and Vorona Oskol share one slant-range setting.

- Steps: 0 / 100 / 150 / 200 / 250 / 300 / 400 m. 0 means off: proximity plus HE on impact.
- Set it from the ACE self-interaction menu, or the CBA keybind **Mk364: Cycle Airburst Range** (unbound by default; see [CBA Settings](CBA-Settings)).

## 40 mm deploy framework

Mk380-block shells are inert. A registry matches the fired round, pops a chute at apex and deploys the payload on landing. Lifetime, radius and effect live in one registry row per round.

## Mk353 breaching

The round is tracked to its real impact point; the nearest door there is forced open, even if locked. If the door's memory point cannot be resolved, all doors near the impact open. Turn on `ghostfa_ammo_debugBreaching` to see each step in chat.

## Faction scaling

Vehicle rounds scale by side: West 1.00, Independent 0.85, OPFOR 0.75 of the West performance ceiling by default. The 30 mm and 120 mm APFSDS also ship a baked Red-faction variant.

## Tracers

Seven colors: red (NATO), green (East / CSAT), yellow and orange (HMG and autocannon), white, blue, and IR (visible only under NVG).
