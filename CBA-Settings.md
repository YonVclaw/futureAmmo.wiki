# CBA Settings

All FA settings are **global**: the server's value applies to every player, and a client's own value is ignored in multiplayer.

## All settings

| Setting | Category | Default | Range | Effect |
| --- | --- | --- | --- | --- |
| `ghostfa_antidrone_triggerRadiusMultiplier` | Anti-Drone | 1 | 0.25-2 | Scales PAB trigger radius |
| `ghostfa_antidrone_lethalRadiusMultiplier` | Anti-Drone | 1 | 0.25-2 | Scales PAB lethal radius |
| `ghostfa_antidrone_damageMultiplier` | Anti-Drone | 1 | 0.25-2 | Scales PAB damage to UAVs |
| `ghostfa_mediumcaliber_enableAirburst` | Medium Caliber 2040 | On | | Master switch for vehicle airburst rounds |
| `ghostfa_mediumcaliber_cuasCeiling` | Medium Caliber 2040 | 1.40 | 0.75-1.50 | Scales vehicle fuze radii and damage |
| `ghostfa_mediumcaliber_factionScaling` | Medium Caliber 2040 | On | | West / Green / Red performance gradient |
| `ghostfa_mediumcaliber_greenFraction` | Medium Caliber 2040 | 0.85 | 0.50-1.00 | Independent share of West performance |
| `ghostfa_mediumcaliber_redFraction` | Medium Caliber 2040 | 0.75 | 0.50-1.00 | OPFOR share of West performance |
| `ghostfa_ammo_enableBreaching` | Future Ammunition | On | | Mk353 door breaching script |
| `ghostfa_ammo_debugBreaching` | Future Ammunition | Off | | Prints breach steps to chat |

## Changing the settings

1. **Singleplayer or local host:** press Esc → Options → Addon Options. Pick the **Server** tab (or **Mission** to save the values into the mission file).
2. Open the FA category you need:
    - **Ghosts of Battle - Future Ammunition**: Mk353 breaching.
    - **Ghosts of Battle - Future Ammunition - Anti-Drone**: PAB radius and damage multipliers.
    - **[Ghost] Medium Caliber 2040**: vehicle airburst switch, C-UAS ceiling, faction scaling.
3. Change the value and press OK. Changes apply to the next round fired; no restart needed.
4. **Dedicated server:** log in as admin (`#login`), then use the Server tab as above. Or ship the values in a `cba_settings.sqf` in the mission folder (the Addon Options **Export** button writes this for you):

```sqf
force ghostfa_antidrone_triggerRadiusMultiplier = 1.25;
force ghostfa_mediumcaliber_cuasCeiling = 1.2;
force ghostfa_mediumcaliber_redFraction = 0.9;
```

5. **Airburst keybind:** Options → Controls → Configure Addons → Ghosts of Battle → **Mk364: Cycle Airburst Range**. It is unbound by default.

## Common tweaks

| Goal | Setting | Try |
| --- | --- | --- |
| Drones slip past PAB rounds | `ghostfa_antidrone_triggerRadiusMultiplier` | 1.25-1.5 |
| PAB rounds kill drones too easily | `ghostfa_antidrone_damageMultiplier` | 0.5-0.75 |
| Vehicle airburst too strong vs infantry | `ghostfa_mediumcaliber_cuasCeiling` | 1.0 |
| Same performance for every side | `ghostfa_mediumcaliber_factionScaling` | Off |
| Plain point-detonate vehicle rounds | `ghostfa_mediumcaliber_enableAirburst` | Off |
| Another mod already handles breaching | `ghostfa_ammo_enableBreaching` | Off |
| A door won't open with Mk353 | `ghostfa_ammo_debugBreaching` | On, then check chat |

## Faction-mod overrides

A faction mod can pin any FA setting from its own `config.cpp`. Players not running that mod keep full CBA control; when it is loaded, its values win.

```cpp
class GhostFA_SettingOverrides {
    class MyFactionPack {
        priority = 10;   // optional, highest wins a clash
        lock     = 1;    // optional, default 1
        ghostfa_mediumcaliber_redFraction  = 0.95;
        ghostfa_antidrone_damageMultiplier = 1.40;
    };
};
```

Full reference: `docs/faction_setting_overrides.md` in the repo.
