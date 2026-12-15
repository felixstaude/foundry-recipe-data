# Änderungen v0.6.0.29069 → v0.6.0.29665

| | alt | neu |
|---|---|---|
| Export-Version | v0.6.0.29069 | v0.6.0.29665 |
| Spielversion | 0.6.0.29069 | 0.6.0.29665 |
| Steam-Build | 26414549 | 27308550 |
| Kanal | beta | beta |
| Unity | 2022.3.51f1 | 2022.3.51f1 |
| Datum (generatedAt) | 2026-11-04T18:18:46+00:00 | 2026-12-15T19:27:39+00:00 |
| Generator | foundry-export 1.0.0 | foundry-export 1.0.0 |
| Schema-Version | 1.3 | 1.4 |
| Template-Quelle | StreamingAssets/Templates | StreamingAssets/Templates |

## Übersicht

| Bereich | alt | neu | + | − | ~ |
|---|---:|---:|---:|---:|---:|
| Items | 517 | 518 | 2 | 1 | 16 |
| Rezepte | 348 | 349 | 2 | 1 | 0 |
| Maschinen und Gebäude | 583 | 598 | 16 | 1 | 2 |
| Forschungen | 174 | 177 | 3 | 0 | 2 |
| Erkundungs-Freischaltungen | 59 | 59 | 0 | 0 | 0 |
| Assembly-Line-Roboter | 27 | 27 | 0 | 0 | 27 |
| Assembly-Line-Stufen | 95 | 95 | 0 | 0 | 0 |
| Assembly-Line-Aktionen | 178 | 178 | 0 | 0 | 0 |
| Assembly-Line-Maschinen | 14 | 14 | 0 | 0 | 0 |
| Elemente | 28 | 28 | 0 | 0 | 0 |
| Crafting-Tags | 17 | 18 | 1 | 0 | 2 |
| Item-Kategorien | 5 | 5 | 0 | 0 | 0 |
| Creative-Mode-Kategorien | 19 | 19 | 0 | 0 | 0 |

- Warnungen: 6 neu, 99 entfallen
- Lokalisierung: 19 Sprache(n) mit geänderten Strings
- Template-Felder: 5 neu / 11 entfernt in 2 Typ(en) (siehe unten)
- Export-Format: 16 neue / 0 entfernte Felder (siehe unten)

## Items

alt 517 → neu 518 · neu 2 · entfernt 1 · geändert 16

### Neu (2)

- `_base_loader_1st_i` – Loader: Stack 100; Flags `BUILDABLE_OBJECT`
- `_base_loader_1st_i_filter` – Filter Loader: Stack 100; Flags `BUILDABLE_OBJECT`

### Entfernt (1)

- `_base_loader` – Loader

### Geändert (16)

- `_base_admin_robot_01_torso` – Operator Robot Torso
  - assemblyLineStarter: null → {object: `_base_admin_robot_i`, sellItem: `_base_admin_robot_i`}
- `_base_agriculture_robot_01_torso` – Farmer Robot Torso
  - assemblyLineStarter: null → {object: `_base_agriculture_robot_i`, sellItem: `_base_agriculture_robot_i`}
- `_base_decor_window_modular_wedge` – Decor (Windows Modular Wedge)
  - description: `_base_decor_window_wedge_corner_iii` → null
- `_base_firmarlite_sheet` – Firmarlite Sheet
  - assemblyLineStarter: null → {object: `_base_maintenance_drone_i`, sellItem: `_base_maintenance_drone_i`}
- `_base_hover_engine` – Hover Engine
  - assemblyLineStarter: null → {object: `_base_agriculture_bot_i`, sellItem: `_base_agriculture_bot_i`}
- `_base_military_robot_01_torso` – Combat Robot Torso
  - assemblyLineStarter: null → {object: `_base_military_robot_i`, sellItem: `_base_military_robot_i`}
- `_base_military_robot_02_torso` – Assault Robot Torso
  - assemblyLineStarter: null → {object: `_base_military_robot_ii`, sellItem: `_base_military_robot_ii`}
- `_base_mining_robot_01_torso` – Miner Robot Torso
  - assemblyLineStarter: null → {object: `_base_mining_robot_i`, sellItem: `_base_mining_robot_i`}
- `_base_polymer_board` – Polymer Board
  - assemblyLineStarter: null → {object: `_base_admin_bot_i`, sellItem: `_base_admin_bot_i`}
- `_base_robot01_torso` – Personal Assistant Robot Torso
  - assemblyLineStarter: null → {object: `_base_droid01`, sellItem: `_base_robot_01`}
- `_base_robot_hazard_01_torso` – Hazard Robot Torso
  - assemblyLineStarter: null → {object: `_base_hazard_robot_i`, sellItem: `_base_hazard_robot_i`}
- `_base_robot_science_01_torso` – Science Robot Torso
  - assemblyLineStarter: null → {object: `_base_science_robot_i`, sellItem: `_base_science_robot_i`}
- `_base_robot_scout_01_torso` – Scout Robot Torso
  - assemblyLineStarter: null → {object: `_base_scout_robot_i`, sellItem: `_base_scout_robot_i`}
- `_base_underwater_chassis_i` – Nautical Chassis
  - assemblyLineStarter: null → {object: `_base_agriculture_bot_ii`, sellItem: `_base_agriculture_bot_ii`}
- `_base_xenoferrite_plates` – Xenoferrite Plates
  - assemblyLineStarter: null → {object: `_base_cleaning_bot_i`, sellItem: `_base_cleaning_bot_i`}
- `_base_xf_steel_beams` – Steel Beams
  - assemblyLineStarter: null → {object: `_base_light_bot_i`, sellItem: `_base_light_bot_i`}

_30 weitere Einträge haben nur Änderungen in abgeleiteten Feldern (`derived`; folgt aus Rezepten und Assembly Line); sie werden hier nicht einzeln aufgeführt._

## Rezepte

alt 348 → neu 349 · neu 2 · entfernt 1 · geändert 0

### Neu (2)

- `_base_loader_1st_i` – Loader: 3 s, 3× `_base_xenoferrite_plates` + 3× `_base_mic_i` + 1× `_base_eic_i` → 1× `_base_loader_1st_i`; Tags `character`, `assembler`
- `_base_loader_1st_i_filter` – Filter Loader: 3 s, 4× `_base_xenoferrite_plates` + 4× `_base_mic_ii` + 2× `_base_eic_i` → 1× `_base_loader_1st_i_filter`; Tags `character`, `assembler`; freigeschaltet durch `_base_loader_1st_i_filter`

### Entfernt (1)

- `_base_loader` – Loader

## Maschinen und Gebäude

alt 583 → neu 598 · neu 16 · entfernt 1 · geändert 2

### Neu (16)

- `_base_loader_1st_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_1st_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_2nd_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_2nd_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_3rd_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_3rd_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_4th_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_4th_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_1st_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_1st_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_2nd_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_2nd_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_3rd_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_3rd_i_filter` – Filter Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_4th_i` – Loader: Typ `Loader`, 1×2×1
- `_base_loader_machine_4th_i_filter` – Filter Loader: Typ `Loader`, 1×2×1

### Entfernt (1)

- `_base_loader` – Loader

### Geändert (2)

- `_base_boreal_forest_grouprock_small` – Boreal Forest Rock
  - size.x: 1 → 2
  - size.z: 1 → 2
- `_base_lifter` – Conveyor Lift
  - type: `Lifter` → `ConveyorLift`
  - power.consumptionKW: 0 → null

_3 weitere Einträge haben nur Änderungen in abgeleiteten Feldern (`crafting.derived`; folgt aus den Rezept-Tags, siehe Rezepte → Hersteller-Änderungen); sie werden hier nicht einzeln aufgeführt._

## Forschungen

alt 174 → neu 177 · neu 3 · entfernt 0 · geändert 2

### Neu (3)

- `_base_loader_1st_i_filter` – Filter Loader: Kosten 50× `_base_science_pack_i` + 50× `_base_science_pack_ii` + 50× `_base_science_pack_iii`; benötigt `_base_science_pack_iii`; schaltet frei: recipes `_base_loader_1st_i_filter`
- `_loader_extension_iii` – Loader Length Extension III
- `_machine_to_machine_loading` – Machine-to-Machine Loading: Kosten 30× `_base_science_pack_i` + 30× `_base_science_pack_ii`; benötigt `_base_science_pack_ii`, `_loader_extension_i`

### Geändert (2)

- `_loader_extension_i` – Loader Length Extension I
  - iconIdentifier: `loader_three_i` → `loader_two_i`
  - secondsPerScienceItem: 45 → 15
  - cost: `_base_science_pack_i` 75 → 10
  - cost: − `_base_science_pack_ii` 75
  - cost: − `_base_science_pack_iii` 75
  - dependencies: + `_base_infrastructure_i`; − `_base_science_pack_iii`
  - derived.timeSecOneServer: 3375 → 150
- `_loader_extension_ii` – Loader Length Extension II
  - iconIdentifier: `loader_four_i` → `loader_three_i`
  - secondsPerScienceItem: 45 → 30
  - cost: − `_base_science_pack_iv` 75
  - cost: − `_base_science_pack_v` 75
  - dependencies: + `_base_science_pack_iii`; − `_base_science_pack_v`
  - derived.timeSecOneServer: 3375 → 2250

## Erkundungs-Freischaltungen

keine Änderungen (59 Einträge)

## Assembly-Line-Roboter

alt 27 → neu 27 · neu 0 · entfernt 0 · geändert 27

### Geändert (27)

- `_base_admin_bot_i` – Operator Bot
  - name: null → `Operator Bot`
  - starterItem: null → `_base_polymer_board`
  - sellItem: null → `_base_admin_bot_i`
  - derived.inputs: `_base_polymer_board` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1250 → 1200
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_admin_robot_i` – Operator Robot
  - name: null → `Operator Robot`
  - starterItem: null → `_base_admin_robot_01_torso`
  - sellItem: null → `_base_admin_robot_i`
  - derived.inputs: + `_base_admin_robot_01_torso` 1
- `_base_agriculture_bot_i` – Planter Drone
  - name: null → `Planter Drone`
  - starterItem: null → `_base_hover_engine`
  - sellItem: null → `_base_agriculture_bot_i`
  - derived.inputs: + `_base_hover_engine` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_agriculture_bot_ii` – Hydro-Farming Bot
  - name: null → `Hydro-Farming Bot`
  - starterItem: null → `_base_underwater_chassis_i`
  - sellItem: null → `_base_agriculture_bot_ii`
  - derived.inputs: + `_base_underwater_chassis_i` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1450 → 1400
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_agriculture_robot_i` – Farmer Robot
  - name: null → `Farmer Robot`
  - starterItem: null → `_base_agriculture_robot_01_torso`
  - sellItem: null → `_base_agriculture_robot_i`
  - derived.inputs: + `_base_agriculture_robot_01_torso` 1
- `_base_cleaning_bot_i` – Vacuum Bot
  - name: null → `Vacuum Bot`
  - starterItem: null → `_base_xenoferrite_plates`
  - sellItem: null → `_base_cleaning_bot_i`
  - derived.inputs: `_base_xenoferrite_plates` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 650 → 600
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_cleaning_bot_ii` – Cleaning Bot
  - name: null → `Cleaning Bot`
  - starterItem: null → `_base_polymer_board`
  - sellItem: null → `_base_cleaning_bot_ii`
  - derived.inputs: `_base_polymer_board` 2 → 3
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1450 → 1400
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_droid01` – Personal Assistant Robot
  - name: null → `Personal Assistant Robot`
  - starterItem: null → `_base_robot01_torso`
  - sellItem: null → `_base_robot_01`
  - derived.inputs: + `_base_robot01_torso` 1
- `_base_hazard_robot_i` – Hazard Robot
  - name: null → `Hazard Robot`
  - starterItem: null → `_base_robot_hazard_01_torso`
  - sellItem: null → `_base_hazard_robot_i`
  - derived.inputs: + `_base_robot_hazard_01_torso` 1
- `_base_light_bot_i` – Light Bot
  - name: null → `Light Bot`
  - starterItem: null → `_base_xf_steel_beams`
  - sellItem: null → `_base_light_bot_i`
  - derived.inputs: + `_base_xf_steel_beams` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 850 → 800
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_maintenance_drone_i` – Maintenance Drone
  - name: null → `Maintenance Drone`
  - starterItem: null → `_base_firmarlite_sheet`
  - sellItem: null → `_base_maintenance_drone_i`
  - derived.inputs: `_base_firmarlite_sheet` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_military_bot_i` – Combat Drone
  - name: null → `Combat Drone`
  - starterItem: null → `_base_firmarlite_sheet`
  - sellItem: null → `_base_military_bot_i`
  - derived.inputs: `_base_firmarlite_sheet` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_military_robot_i` – Combat Robot
  - name: null → `Combat Robot`
  - starterItem: null → `_base_military_robot_01_torso`
  - sellItem: null → `_base_military_robot_i`
  - derived.inputs: + `_base_military_robot_01_torso` 1
- `_base_military_robot_ii` – Assault Robot
  - name: null → `Assault Robot`
  - starterItem: null → `_base_military_robot_02_torso`
  - sellItem: null → `_base_military_robot_ii`
  - derived.inputs: + `_base_military_robot_02_torso` 1
- `_base_mining_bot_i` – Mining Drone
  - name: null → `Mining Drone`
  - starterItem: null → `_base_xf_steel_beams`
  - sellItem: null → `_base_mining_bot_i`
  - derived.inputs: `_base_xf_steel_beams` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 850 → 800
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_mining_bot_ii` – Hydro-Mining Bot
  - name: null → `Hydro-Mining Bot`
  - starterItem: null → `_base_underwater_chassis_i`
  - sellItem: null → `_base_mining_bot_ii`
  - derived.inputs: + `_base_underwater_chassis_i` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_mining_robot_i` – Miner Robot
  - name: null → `Miner Robot`
  - starterItem: null → `_base_mining_robot_01_torso`
  - sellItem: null → `_base_mining_robot_i`
  - derived.inputs: + `_base_mining_robot_01_torso` 1
- `_base_science_bot_i` – Science Assistant Drone
  - name: null → `Science Assistant Drone`
  - starterItem: null → `_base_polymer_board`
  - sellItem: null → `_base_science_bot_i`
  - derived.inputs: + `_base_polymer_board` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_science_bot_ii` – Marine Exploration Bot
  - name: null → `Marine Exploration Bot`
  - starterItem: null → `_base_underwater_chassis_i`
  - sellItem: null → `_base_science_bot_ii`
  - derived.inputs: + `_base_underwater_chassis_i` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1250 → 1200
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_science_robot_i` – Science Robot
  - name: null → `Science Robot`
  - starterItem: null → `_base_robot_science_01_torso`
  - sellItem: null → `_base_science_robot_i`
  - derived.inputs: + `_base_robot_science_01_torso` 1
- `_base_scout_robot_i` – Scout Robot
  - name: null → `Scout Robot`
  - starterItem: null → `_base_robot_scout_01_torso`
  - sellItem: null → `_base_scout_robot_i`
  - derived.inputs: + `_base_robot_scout_01_torso` 1
- `_base_screen_bot_i` – Screen Bot
  - name: null → `Screen Bot`
  - starterItem: null → `_base_polymer_board`
  - sellItem: null → `_base_screen_bot_i`
  - derived.inputs: `_base_polymer_board` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 850 → 800
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_snack_bot_i` – Snack Bot
  - name: null → `Snack Bot`
  - starterItem: null → `_base_xenoferrite_plates`
  - sellItem: null → `_base_snack_bot_i`
  - derived.inputs: `_base_xenoferrite_plates` 2 → 3
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_transport_bot_i` – Transport Bot
  - name: null → `Transport Bot`
  - starterItem: null → `_base_xenoferrite_plates`
  - sellItem: null → `_base_transport_bot_i`
  - derived.inputs: `_base_xenoferrite_plates` 1 → 2
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 650 → 600
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_transport_bot_ii` – Heavy Duty Transport Bot
  - name: null → `Heavy Duty Transport Bot`
  - starterItem: null → `_base_xf_steel_beams`
  - sellItem: null → `_base_transport_bot_ii`
  - derived.inputs: + `_base_xf_steel_beams` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 850 → 800
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_transport_bot_iii` – Aquatic Hauling Bot
  - name: null → `Aquatic Hauling Bot`
  - starterItem: null → `_base_underwater_chassis_i`
  - sellItem: null → `_base_transport_bot_iii`
  - derived.inputs: + `_base_underwater_chassis_i` 1
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null
- `_base_transport_drone_i` – Transport Drone
  - name: null → `Transport Drone`
  - starterItem: null → `_base_firmarlite_sheet`
  - sellItem: null → `_base_transport_drone_i`
  - derived.inputs: `_base_firmarlite_sheet` 2 → 3
  - derived.startPowerKJ: 50 → null
  - derived.totalPowerKJ: 1050 → 1000
  - derived.maxObjectsPerMinute: 32 → null
  - derived.singleStartObjectsPerMinute: 31.8584 → null

## Assembly-Line-Stufen

keine Änderungen (95 Einträge)

## Assembly-Line-Aktionen

keine Änderungen (178 Einträge)

## Assembly-Line-Maschinen

keine Änderungen (14 Einträge)

## Elemente

keine Änderungen (28 Einträge)

## Crafting-Tags

alt 17 → neu 18 · neu 1 · entfernt 0 · geändert 2

### Neu (1)

- `base_station` – Drop Pods: Maschinen `_base_baseStation01`

### Geändert (2)

- `assembler` – Assembler
  - derived.recipeCount: 270 → 271
- `character` – Character
  - derived.recipeCount: 211 → 212

## Item-Kategorien

keine Änderungen (5 Einträge)

## Creative-Mode-Kategorien

keine Änderungen (19 Einträge)

## Neue Template-Typen

keine neuen Template-Typen

### Geänderte Template-Anzahlen (5)

- `BuildableObjectTemplate`: 583 → 598
- `CraftingRecipe`: 348 → 349
- `InfoDatabaseTemplate`: 77 → 79
- `ItemTemplate`: 517 → 518
- `ResearchTemplate`: 174 → 177

## Template-Felder

Feldpfade der Spiel-Templates laut `template_fields.json` (alle Felder, nicht nur exportierte; inkl. `AssemblyLineStages` = dekodierte Assembly-Line-Stufen). Bei einer neuen Liste bzw. einem neuen Objekt steht nur der oberste Pfad.

- `BuildableObjectTemplate`
  - neu (3): `loader_isMachineToMachine`, `loader_localBeltOffset`, `loader_prefabOutputDummy`
  - entfernt (11): `lifter_containerMesh`, `lifter_prefabAutoDummy`, `lifter_showPlaceholderInputArrow`, `loader_beltSpeedScaling_str`, `loader_endPart`, `loader_endPart_prototype`, `loader_meshArrow`, `loader_meshMachine`, `loader_meshMiddle`, `loader_middlePart`, `loader_middlePart_prototype`
- `ItemTemplate`
  - neu (2): `tooltipWithoutMachineLinks`, `usesLoaderConnectionTool`

## Warnungen

### Neu in dieser Version (6)

- assembly line type _base_al_small: no building has this type - 18 objects without throughput
- code-changed: Assembly-CSharp.dll differs from v0.6.0.29069 - decompile and run extractor/tools/check_code_constants.py
- code-changed: Channel3.dll differs from v0.6.0.29069 - decompile and run extractor/tools/check_code_constants.py
- code-changed: FoundryNative.dll differs from v0.6.0.29069 - native simulation - run extractor/tools/check_native_constants.py (UPDATE.md step g)
- code-changed: Main.dll differs from v0.6.0.29069 - decompile and run extractor/tools/check_code_constants.py
- recipes use undefined crafting tag base_station (listed with definedInGame false)

### Nicht mehr vorhanden (99)

<details>
<summary>99 Warnungen anzeigen</summary>

- ALOT _base_admin_bot_i: no AL_STARTER item references it
- ALOT _base_admin_robot_i: no AL_STARTER item references it
- ALOT _base_agriculture_bot_i: no AL_STARTER item references it
- ALOT _base_agriculture_bot_ii: no AL_STARTER item references it
- ALOT _base_agriculture_robot_i: no AL_STARTER item references it
- ALOT _base_cleaning_bot_i: no AL_STARTER item references it
- ALOT _base_cleaning_bot_ii: no AL_STARTER item references it
- ALOT _base_droid01: no AL_STARTER item references it
- ALOT _base_hazard_robot_i: no AL_STARTER item references it
- ALOT _base_light_bot_i: no AL_STARTER item references it
- ALOT _base_maintenance_drone_i: no AL_STARTER item references it
- ALOT _base_military_bot_i: no AL_STARTER item references it
- ALOT _base_military_robot_i: no AL_STARTER item references it
- ALOT _base_military_robot_ii: no AL_STARTER item references it
- ALOT _base_mining_bot_i: no AL_STARTER item references it
- ALOT _base_mining_bot_ii: no AL_STARTER item references it
- ALOT _base_mining_robot_i: no AL_STARTER item references it
- ALOT _base_science_bot_i: no AL_STARTER item references it
- ALOT _base_science_bot_ii: no AL_STARTER item references it
- ALOT _base_science_robot_i: no AL_STARTER item references it
- ALOT _base_scout_robot_i: no AL_STARTER item references it
- ALOT _base_screen_bot_i: no AL_STARTER item references it
- ALOT _base_snack_bot_i: no AL_STARTER item references it
- ALOT _base_transport_bot_i: no AL_STARTER item references it
- ALOT _base_transport_bot_ii: no AL_STARTER item references it
- ALOT _base_transport_bot_iii: no AL_STARTER item references it
- ALOT _base_transport_drone_i: no AL_STARTER item references it
- code-changed: Assembly-CSharp.dll differs from v0.6.0.26518 - decompile and run extractor/tools/check_code_constants.py
- code-changed: Channel3.dll differs from v0.6.0.26518 - decompile and run extractor/tools/check_code_constants.py
- code-changed: FoundryNative.dll differs from v0.6.0.26518 - native simulation - run extractor/tools/check_native_constants.py (UPDATE.md step g)
- code-changed: Main.dll differs from v0.6.0.26518 - decompile and run extractor/tools/check_code_constants.py
- count-change: AssemblyLineObjectTemplate 9 -> 27 (+200.0 %) vs v0.6.0.26518
- count-change: AssemblyLineProducerActionTemplate 90 -> 178 (+97.8 %) vs v0.6.0.26518
- count-change: TrainTrackAutomaticTemplateSet 4 -> 6 (+50.0 %) vs v0.6.0.26518
- count-change: TrainTrackVoxelDataContainer 10 -> 14 (+40.0 %) vs v0.6.0.26518
- count-change: assembly_line.json 9 -> 27 (+200.0 %) vs v0.6.0.26518
- dll-types: Main +258 / -5 types, 1 base changes vs baseline 0.6.0.26518 (new FoundryTemplate subclasses: AssemblyLineTypeTemplate)
- new-enum-value: BuildableObjectTemplate.type = Lifter (1 templates)
- new-enum-value: BuildableObjectTemplate.type = TrainTrackPowerConnector (1 templates)
- new-enum-value: ExplorationUnlockTemplate.unlockFlags = PersonalDroneRangeIncrease (3 templates)
- new-enum-value: ExplorationUnlockTemplate.unlockFlags = UnlocksMapLayer (3 templates)
- new-enum-value: ItemTemplate.flags = BLUEPRINT_CONTROLS (4 templates)
- new-enum-value: ItemTemplate.toggleableModeType = BlueprintControls (4 templates)
- new-enum-value: ResearchTemplate.flags = LOADER_LENGTH (2 templates)
- new-enum-value: ResearchTemplate.flags = UNLOCKS_MAP_LAYER (5 templates)
- new-template-type: AssemblyLineTypeTemplate (2 templates, not exported)
- recipes use undefined crafting tag base_station
- removed-enum-value: ItemTemplate.flags = AL_STARTER
- removed-field: AssemblyLineObjectTemplate.description
- removed-field: AssemblyLineObjectTemplate.name
- removed-field: AssemblyLineStages.stages[].description
- removed-field: AssemblyLineStages.stages[].stageSubActions.$items[].description
- removed-field: AssemblyLineStages.stages[].stageSubActions.$items[].subActions.$items[].description
- removed-field: AssemblyLineStages.stages[].title
- removed-field: BuildableObjectTemplate.loader_localBeltOffset
- removed-field: BuildableObjectTemplate.loader_prefabOutputDummy
- removed-field: BuildableObjectTemplate.loader_ticksPerAction
- removed-field: ItemTemplate.alStarter_alotIdentifier
- removed-field: ItemTemplate.alStarter_sellItemTemplateIdentifier
- unknown-field: AssemblyLineObjectTemplate.alType_identifier (27 templates), not read by the extractor
- unknown-field: AssemblyLineObjectTemplate.sellItemTemplate_identifier (27 templates), not read by the extractor
- unknown-field: AssemblyLineObjectTemplate.starterItemTemplate_amount (27 templates), not read by the extractor
- unknown-field: AssemblyLineObjectTemplate.starterItemTemplate_identifier (27 templates), not read by the extractor
- unknown-field: AssemblyLineObjectTemplate.supportsPainting (27 templates), not read by the extractor
- unknown-field: AssemblyLineProducerActionTemplate.al_producer_tags (178 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.al_producer_delayedPartVisibilityInSlots (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.al_producer_tag (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.al_typeIdentifier (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.canBeCopiedByBlueprintController (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.doesNotPreventChunkRegeneration (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.droneTransport_compatibilityGroupIdentifier (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.droneTransport_useStrictMovement (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.hasPowerGridNameOverride (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.lifter_containerMesh (1 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.lifter_prefabAutoDummy (1 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.lifter_showPlaceholderInputArrow (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_beltSpeedScaling_str (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_endPart (2 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_endPart_prototype (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_meshArrow (1 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_meshMachine (2 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_meshMiddle (2 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_middlePart (2 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_middlePart_prototype (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.loader_ticksPerAction_str (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.outlineUsesAABBs (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.powerGridIconOverride_str (583 templates), not read by the extractor
- unknown-field: BuildableObjectTemplate.powerGridNameOverride (583 templates), not read by the extractor
- unknown-field: ExplorationUnlockTemplate.list_mapLayerIdsToUnlock_str (59 templates), not read by the extractor
- unknown-field: ExplorationUnlockTemplate.personalDrones_additionalRange (59 templates), not read by the extractor
- unknown-field: ItemTemplate.lastUsedCameraPositionY (517 templates), not read by the extractor
- unknown-field: ItemTemplate.lastUsedCameraSize (517 templates), not read by the extractor
- unknown-field: ItemTemplate.toggleableModeIsHidden (517 templates), not read by the extractor
- unknown-field: ResearchTemplate.list_mapLayerIdsToUnlock_str (174 templates), not read by the extractor
- unknown-field: ResearchTemplate.loaderLength_additionalLength (174 templates), not read by the extractor
- unknown-field: SessionSettingsTemplate: settings_file_identifier
- unknown-field: SpecialWorldObjectTemplate: mapScanner_unlockId
- unknown-field: TrainVehicleTemplate: energyConsumptionKW_str
- unknown-field: UIPresetTemplate: mapChunksPerTile, mapMaxEffectiveZoom, mapMinEffectiveZoom

</details>

Unverändert: 4 Warnung(en).

## Lokalisierung

| Sprache | alt | neu | + | − | ~ |
|---|---:|---:|---:|---:|---:|
| af | 2848 | 2891 | 43 | 0 | 0 |
| cs | 2848 | 2891 | 43 | 0 | 0 |
| de | 2848 | 3241 | 394 | 1 | 38 |
| en | 3187 | 3241 | 58 | 4 | 0 |
| es-419 | 2848 | 3241 | 394 | 1 | 63 |
| es-ES | 2848 | 3241 | 394 | 1 | 30 |
| fr | 2848 | 3241 | 394 | 1 | 40 |
| hu | 2848 | 2891 | 43 | 0 | 0 |
| it | 2848 | 2891 | 43 | 0 | 0 |
| ja | 2848 | 3241 | 394 | 1 | 28 |
| ko | 2848 | 2891 | 43 | 0 | 0 |
| pl | 2848 | 3241 | 394 | 1 | 27 |
| pt-BR | 2848 | 2891 | 43 | 0 | 0 |
| pt-PT | 2848 | 2891 | 43 | 0 | 0 |
| ro | 2848 | 2891 | 43 | 0 | 0 |
| ru | 2848 | 3241 | 394 | 1 | 28 |
| tr | 2848 | 2891 | 43 | 0 | 0 |
| uk | 2848 | 2891 | 43 | 0 | 0 |
| zh-CN | 2848 | 3241 | 394 | 1 | 33 |

Alle 24 neuen Einträge haben `name`/`title` in de.json und en.json.

## Neue Felder im Export (Extractor erweitert)

Diese Felder gibt es erst in der neuen Export-Version; sie werden nicht pro Eintrag als Änderung aufgeführt.

- Items: `assemblyLineStarts`
- Maschinen und Gebäude: `assemblyLine.assemblyLineType`
- Maschinen und Gebäude: `assemblyLine.producerTag`
- Forschungen: `unlocks.loaderLengthIncrease`
- Forschungen: `unlocks.mapLayers`
- Erkundungs-Freischaltungen: `mapLayers`
- Erkundungs-Freischaltungen: `personalDronesAdditionalRange`
- Assembly-Line-Roboter: `assemblyLineType`
- Assembly-Line-Roboter: `derived.lineHasMachines`
- Assembly-Line-Roboter: `starterItemAmount`
- Assembly-Line-Roboter: `supportsPainting`
- Assembly-Line-Aktionen: `producerAction.producerTags`
- Assembly-Line-Maschinen: `assemblyLineType`
- Assembly-Line-Maschinen: `producerTag`
- Crafting-Tags: `definedInGame`
- assembly_line.json: `types`

### Neue Dateien im Export

- `logistics.json`
