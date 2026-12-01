# Contribution evidence

The following selected commits in the original team repository share the same recorded Git author identity and correspond to the contribution described by the portfolio owner. They provide local attribution evidence. The association between that historical identity and the current GitHub profile has not been independently verified.

| Area | Commit | Evidence |
| --- | --- | --- |
| Enemy Blueprint | `204004a` | Enemy Blueprint prototype |
| Spawn prototype | `df35863` | Initial enemy spawning Blueprint (`Wave_Spawner.uasset`) |
| Path spawning | `da00337` | Enemy generation along a line, with intended integration into the main project; changes to `Enemy_on_line_spawner.uasset`, `Przeciwnik.uasset`, `Wave_Spawner.uasset` and `Whole_Wave_spawner.uasset` |
| Enemy hierarchy | `f6600ff` | Shared enemy parent class and enemy asset changes |
| Enemy variety | `e2d6197` | Addition of six enemies |
| Enemy attributes | `467e74d` | Initial enemy stats across six variants and their shared parent |
| Wave progression | `00b0fe1` | All waves, according to commit title; changes to `Whole_Wave_spawner.uasset` |
| Initial level progression | `d03caa9` | Initial three levels, according to commit title; wave spawner changes |
| Game-over rule | `4c085ad` | Game ends when enemy reaches the end; changes include `Enemy_Parent.uasset` |
| Iteration and integration | `feba100`, `e7afb98` | Further enemy parent and wave-spawner updates; final selected local revision updates `Enemy_Parent.uasset` |

At the later local commit `e7afb981657f7d3688d89bcd0e4a6bd44192dbc1`, the project descriptor specifies Unreal Engine 5.6. Local packages for the enemy parent, whole-wave spawner and level counter have Unreal package headers and contain `BlueprintGeneratedClass` identifiers. The enemy parent contains `SplineComponent` and `GetSplineLength` identifiers; the wave spawner contains `SpawnActor`. This is static corroboration, not inspection or execution of the complete Blueprint graphs. The historical line-spawner files do not appear in the final top-level asset listing, so their early prototype is not represented as a separate final component.

The original repository is a team project. Local history has no detected project license file in either inspected Git revision, and the original archive has no detected standard license filename. No redistribution rights for original code or assets were established. Documentation therefore contains only descriptions and references; it does not license or reproduce the team's work.
