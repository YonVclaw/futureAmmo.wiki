# ACE Settings and Per-Round Data

FA needs ACE Advanced Ballistics switched on; without it the per-barrel velocity, drag and MV-spread data below is ignored and rounds fly on vanilla `airFriction`. FA's own CBA settings are on [CBA Settings](CBA-Settings).

Rounds marked **[needs …]** only work when that optional mod or CDLC is loaded; see [Optional Mods](Optional-Mods).

## ACE options FA relies on

Set these in Addon Options → ACE (Server tab), or force them in `cba_settings.sqf`.

| ACE setting | Needed value | What it does for FA |
| --- | --- | --- |
| `ace_advanced_ballistics_enabled` | **On** (ACE default is off) | Turns on every table below. Required. |
| `ace_advanced_ballistics_barrelLengthInfluenceEnabled` | On | Picks MV from the round's barrel-length table |
| `ace_advanced_ballistics_muzzleVelocityVariationEnabled` | On | Applies each round's MV SD shot to shot |
| `ace_advanced_ballistics_ammoTemperatureEnabled` | On | Cold or hot ammo changes MV |
| `ace_advanced_ballistics_bulletTraceEnabled` | On (optional) | Shows the trace through optics |
| `ace_advanced_ballistics_simulationInterval` | Default | Lower = more accurate flight, more CPU |
| `ace_frag_enabled` | On | Fragmentation for HEI, ABM, AHEAD, AMP and HE-AB warheads (FA sets `ace_frag_*` values on them) |
| `ace_overheating_enabled` | On (recommended) | Caseless and high-pressure rounds heat barrels faster |

```sqf
force ace_advanced_ballistics_enabled = true;
force ace_advanced_ballistics_barrelLengthInfluenceEnabled = true;
force ace_advanced_ballistics_muzzleVelocityVariationEnabled = true;
force ace_advanced_ballistics_ammoTemperatureEnabled = true;
force ace_frag_enabled = true;
```

**Overheating guidance for weapon mods.** FA ships no weapon classes, so it does not change `ace_overheating_barrelMass`. Weapons built for FA rounds should raise it in line with the muzzle-energy gain: 6.5 / 6.2 caseless about +18% (no case to carry heat away), 7.62x51 about +24%, 5.45 about +20%, 5.56 about +15%, 7.62x39 about +13%; .300 BLK, .338 NM and .50 unchanged.

## Per-round ACE data

ACE units are metric: caliber and length in mm, mass in g. MV and barrel lists pair up in order (first MV = first barrel length). "—" means no MV SD is set and ACE uses its default. Tracer variants inherit these values; PAB rounds inherit from their parent caliber. Vehicle, launcher and artillery ammo carries no ACE ballistic data.

| Class | Caliber (mm) | Length (mm) | Mass (g) | BC | Drag | MV SD (m/s) | MV (m/s) | Barrel (mm) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `FA_b_556_Mk327_HV` | 5.69 | 23.0 | 4.0 | 0.151 | G7 | 0.18 | 900 / 960 / 1000 | 254 / 368 / 508 |
| `FA_b_556_XM891_CTEP` | 5.69 | 24.0 | 4.0 | 0.162 | G7 | 0.16 | 915 / 980 / 1020 | 254 / 368 / 508 |
| `FA_b_556_Mk332_AP` | 5.69 | 24.5 | 4.2 | 0.170 | G7 | 0.15 | 880 / 940 / 980 | 254 / 368 / 508 |
| `FA_b_762_M80A2_HV` | 7.82 | 29.21 | 8.75 | 0.228 | G7 | — | 885 / 920 / 940 / 955 | 406 / 508 / 610 / 660 |
| `FA_b_762_XM751_CTEP` | 7.82 | 30.48 | 9.07 | 0.245 | G7 | — | 905 / 945 / 960 / 975 | 406 / 508 / 610 / 660 |
| `FA_b_762x67_Mk248Mod2` [needs SPS] | 7.82 | 38.1 | 14.26 | 0.330 | G7 | — | 850 / 890 / 900 | 508 / 609.6 / 660.4 |
| `FA_b_762x67_Mk248LV` [needs SPS] | 7.82 | 33.02 | 12.31 | 0.275 | G7 | — | 910 / 950 / 965 | 508 / 609.6 / 660.4 |
| `FA_b_300_Mk341_SubAP` | 7.82 | 34.54 | 13.61 | 0.290 | G7 | — | 300 / 310 / 315 | 229 / 305 / 406 |
| `FA_b_300_XM345_SubAP2` | 7.82 | 35.56 | 14.26 | 0.310 | G7 | — | 298 / 308 / 312 | 229 / 305 / 406 |
| `FA_b_338_Mk371_250gr` | 8.59 | 37.01 | 16.2 | 0.322 | G7 | — | 875 / 895 / 905 | 610 / 660 / 686 |
| `FA_b_338_Mk371_285gr` | 8.59 | 41.66 | 18.47 | 0.380 | G7 | — | 840 / 862 / 870 | 610 / 660 / 686 |
| `FA_b_338_Mk371_300gr` | 8.59 | 43.69 | 19.44 | 0.400 | G7 | — | 805 / 825 / 830 | 610 / 660 / 686 |
| `FA_b_300_Mk335` | 7.82 | 24.89 | 7.13 | 0.130 | G7 | — | 640 / 690 / 725 | 229 / 305 / 406 |
| `FA_b_300_Mk336` | 7.82 | 26.67 | 8.1 | 0.160 | G7 | — | 600 / 650 / 675 | 229 / 305 / 406 |
| `FA_b_300_Mk337` | 7.82 | 27.94 | 9.72 | 0.180 | G7 | — | 560 / 600 / 620 | 229 / 305 / 406 |
| `FA_b_300_Mk342_Sub` | 7.82 | 32.51 | 12.31 | 0.250 | G7 | — | 300 / 312 / 318 | 229 / 305 / 406 |
| `FA_b_300_Mk343_Sub` | 7.82 | 34.54 | 14.26 | 0.300 | G7 | — | 295 / 303 / 305 | 229 / 305 / 406 |
| `FA_b_338_Mk372` | 8.59 | 43.69 | 19.44 | 0.400 | G7 | — | 780 / 800 / 810 | 600 / 640 / 680 |
| `FA_o_580_Ball_HV` | 5.79 | 22.61 | 4.15 | 0.200 | G7 | — | 895 / 925 / 940 / 960 | 368 / 406 / 463 / 508 |
| `FA_o_762x54R_Ball_HV` | 7.92 | 30.99 | 9.4 | 0.231 | G7 | — | 820 / 845 / 855 / 865 | 525 / 590 / 658 / 720 |
| `FA_b_65_EPR` | 6.71 | 26.1 | 6.4 | 0.190 | G7 | 0.16 | 910 / 950 / 985 | 330 / 407 / 508 |
| `FA_b_65_Mk331_AP` | 6.71 | 27.0 | 6.6 | 0.201 | G7 | 0.14 | 905 / 945 / 980 | 330 / 407 / 508 |
| `FA_b_ammo_65g_Mk328` | 6.71 | 26.5 | 6.4 | 0.196 | G7 | 0.16 | 925 / 965 / 1000 | 330 / 407 / 508 |
| `FA_b_ammo_65g_XM892` | 6.71 | 27.2 | 6.5 | 0.204 | G7 | 0.14 | 930 / 970 / 1005 | 330 / 407 / 508 |
| `FA_b_ammo_65cm_Mk329` | 6.71 | 28.0 | 6.8 | 0.212 | G7 | 0.12 | 925 / 945 / 960 | 406 / 508 / 610 |
| `FA_b_ammo_65cm_XM893` | 6.71 | 28.6 | 6.9 | 0.219 | G7 | 0.12 | 945 / 965 / 980 | 406 / 508 / 610 |
| `FA_o_762x39_7N43` | 7.9 | 25.91 | 7.52 | 0.150 | G7 | — | 750 / 795 / 820 | 255 / 415 / 590 |
| `FA_o_762x39_7N47_CT` | 7.9 | 26.92 | 7.65 | 0.165 | G7 | — | 775 / 820 / 845 | 255 / 415 / 590 |
| `FA_o_762x39_7U4_Sub` | 7.9 | 34.04 | 13.61 | 0.180 | G7 | — | 290 / 298 / 302 | 255 / 415 / 590 |
| `FA_o_545x39_7N44_HP` [needs Aegis, E22, MCC or rearma] | 5.6 | 25.4 | 3.63 | 0.130 | G7 | — | 850 / 905 / 925 | 206 / 415 / 590 |
| `FA_o_545x39_7N48_CT` [needs Aegis, E22, MCC or rearma] | 5.6 | 26.42 | 3.69 | 0.150 | G7 | — | 875 / 930 / 950 | 206 / 415 / 590 |
| `FA_o_545x39_7U5_SubAP` [needs Aegis, E22, MCC or rearma] | 5.6 | 33.02 | 5.51 | 0.120 | G7 | — | 295 / 300 / 303 | 206 / 415 / 590 |
| `FA_o_93x64_Type40` | 9.27 | 38.1 | 17.5 | 0.300 | G7 | — | 850 / 872 / 882 | 508 / 609.6 / 660.4 |
| `FA_b_408_Mk240` | 10.36 | 50.04 | 22.03 | 0.420 | G7 | — | 930 / 955 / 965 | 660.4 / 711.2 / 762 |
| `FA_b_408_Mk241_ELR` | 10.36 | 53.34 | 27.15 | 0.460 | G7 | — | 870 / 895 / 905 | 660.4 / 711.2 / 762 |
| `FA_b_408_Mk242_HV` | 10.36 | 45.21 | 19.76 | 0.350 | G7 | — | 975 / 1005 / 1015 | 660.4 / 711.2 / 762 |
| `FA_b_408_Mk243_AP` | 10.36 | 48.26 | 20.99 | 0.400 | G7 | — | 945 / 970 / 980 | 660.4 / 711.2 / 762 |
| `FA_b_127x108_Mk250` | 12.95 | 57.91 | 47.95 | 0.370 | G7 | — | 840 / 860 / 870 | 660.4 / 711.2 / 737 |
| `FA_b_127x108_Mk211Mod2` | 12.95 | 59.94 | 44.06 | 0.330 | G7 | — | 870 / 890 / 900 | 660.4 / 711.2 / 737 |
| `FA_b_127x99_Mk258_LRP` [needs Aegis or JCA for rifle mags] | 12.95 | 58.42 | 48.6 | 0.380 | G7 | — | 820 / 850 / 860 | 736.6 / 736.6 / 736.6 |
| `FA_b_127x99_Mk211Mod0_AP` [needs Aegis or JCA for rifle mags] | 12.95 | 58.67 | 43.48 | 0.330 | G7 | — | 850 / 880 / 890 | 736.6 / 736.6 / 736.6 |
| `FA_b_45ACP_Mk421_SubAP` | 11.48 | 17.3 | 15.03 | 0.195 | G1 | — | 255 / 280 / 290 | 127 / 200 / 254 |
| `FA_i_556_AF556_HV` | 5.69 | 23 | 4 | 0.151 | G7 | 0.18 | 855 / 910 / 950 | 254 / 368 / 508 |
| `FA_i_556_AF556C_CT` | 5.69 | 24 | 4 | 0.162 | G7 | 0.16 | 870 / 930 / 970 | 254 / 368 / 508 |
| `FA_i_556_AF556P_AP` | 5.69 | 24.5 | 4.2 | 0.170 | G7 | 0.15 | 835 / 895 / 930 | 254 / 368 / 508 |
| `FA_i_762_AF762_HV` | 7.82 | 29.21 | 8.75 | 0.228 | G7 | — | 840 / 875 / 895 / 905 | 406 / 508 / 610 / 660 |
| `FA_i_762_AF762C_CT` | 7.82 | 30.48 | 9.07 | 0.245 | G7 | — | 860 / 900 / 910 / 925 | 406 / 508 / 610 / 660 |
| `FA_i_762_AF762P_AP` | 7.82 | 30.9 | 9.5 | 0.245 | G7 | — | 850 / 885 / 895 / 910 | 406 / 508 / 610 / 660 |
| `FA_o_65_Type41_EPR` | 6.71 | 26.1 | 6.4 | 0.190 | G7 | 0.16 | 820 / 855 / 887 | 330 / 407 / 508 |
| `FA_o_65_Type42_CT` | 6.71 | 27.2 | 6.5 | 0.204 | G7 | 0.14 | 837 / 873 / 905 | 330 / 407 / 508 |
| `FA_o_65_Type43_AP` | 6.71 | 27.0 | 6.6 | 0.201 | G7 | 0.14 | 815 / 851 / 882 | 330 / 407 / 508 |
| `FA_o_580_DBP39_CT` | 5.79 | 23.5 | 4.2 | 0.210 | G7 | — | 905 / 935 / 950 / 970 | 368 / 406 / 463 / 508 |
| `FA_o_580_DBP40_AP` | 5.79 | 23.8 | 4.4 | 0.215 | G7 | — | 870 / 900 / 915 / 935 | 368 / 406 / 463 / 508 |
| `FA_o_ammo_9x39_7U15` [needs a 9x39 weapon mod] | 9.25 | 27.0 | 16.2 | 0.22 | G1 | — | 295 | 200 |
| `FA_o_ammo_9x39_7U16` [needs a 9x39 weapon mod] | 9.25 | 25.0 | 16.0 | 0.20 | G1 | — | 295 | 200 |
| `FA_o_ammo_145_7N60` [needs a 14.5x114 weapon mod] | 14.9 | 51.0 | 60.0 | 0.40 | G7 | — | 1005 | 1346 |
| `FA_o_ammo_145_7N61` [needs a 14.5x114 weapon mod] | 14.9 | 53.0 | 59.0 | 0.38 | G7 | — | 1000 | 1346 |
| `FA_o_ammo_145_7N62` [needs a 14.5x114 weapon mod] | 14.9 | 52.0 | 58.0 | 0.36 | G7 | — | 1000 | 1346 |
| `FA_b_ammo_57_Mk430` [needs a 5.7x28 weapon mod, e.g. MPP] | 5.7 | 21.0 | 2.02 | 0.08 | G7 | — | 715 | 263 |
| `FA_b_ammo_57_Mk431` [needs a 5.7x28 weapon mod, e.g. MPP] | 5.7 | 22.0 | 3.6 | 0.10 | G1 | — | 305 | 263 |
| `FA_b_68_Mk334_TC` [needs MCC] | 7.04 | 26.5 | 7.1 | 0.19 | G7 | 0.15 | 755 / 800 / 815 | 318 / 406 / 457 |
| `FA_b_6ARC_Mk333_LR` [needs MCC] | 6.18 | 31.0 | 7.0 | 0.28 | G7 | 0.15 | 770 / 805 / 825 | 305 / 406 / 457 |
| `FA_b_6ARC_XM895_CTEP` [needs MCC] | 6.18 | 31.5 | 7.1 | 0.285 | G7 | 0.15 | 830 / 870 / 890 | 305 / 406 / 457 |
| `FA_b_65x43_Mk331_EPR` [needs MCC] | 6.71 | 32.5 | 7.5 | 0.27 | G7 | 0.15 | 835 / 860 / 895 | 318 / 368 / 508 |
| `FA_b_65x43_XM894_CTEP` [needs MCC] | 6.71 | 33.5 | 7.8 | 0.29 | G7 | 0.15 | 870 / 900 / 935 | 318 / 368 / 508 |
| `FA_o_ammo_62_DBP25` | 6.30 | 26.0 | 5.2 | 0.195 | G7 | 0.16 | 880 / 930 / 965 | 267 / 393 / 508 |
| `FA_o_ammo_62_DBP26_AP` | 6.30 | 27.0 | 5.5 | 0.205 | G7 | 0.15 | 850 / 900 / 935 | 267 / 393 / 508 |
| `FA_o_ammo_62_DBP88B` | 6.30 | 30.0 | 6.3 | 0.240 | G7 | 0.14 | 820 / 860 / 900 | 480 / 600 / 660 |
| `FA_o_ammo_62_DBJ25_PAB` | 6.30 | 26.5 | 5.1 | 0.190 | G7 | 0.18 | 860 / 910 / 945 | 267 / 393 / 508 |
| `FA_rf_ammo_127x55_7N52` [needs Reaction Forces CDLC] | 12.95 | 35.0 | 20.0 | 0.15 | G7 | — | 430 | 230 |
| `FA_rf_ammo_127x55_7U13` [needs Reaction Forces CDLC] | 12.95 | 33.0 | 22.0 | 0.20 | G1 | — | 290 | 230 |
| `FA_rf_ammo_127x55_7U14` [needs Reaction Forces CDLC] | 12.95 | 40.0 | 33.0 | 0.25 | G1 | — | 290 | 230 |
| `FA_rf_9x19_Mk422_AP` [needs Reaction Forces, MPP or rearma] | 9.02 | 15.2 | 5.4 | 0.140 | G1 | — | 400 | 119 |
