# 3D Asset Credits

The rigged humanoid models and environment props below are reused from the
user's own `freefire-godot` project (Sketchfab sources). They are **not**
original work of this project.

The world/prop/vehicle GLBs were re-optimized (weld, prune, texture resize)
for this project. No mesh-compression extension is used, so Godot 4.4 imports
them directly.

## Characters

| File | Model | Author / license | Sketchfab ID |
|---|---|---|---|
| `assets/models/characters/widow.glb` | Black Widow – Animated 3D Character | Kmirp99 — CC Attribution | `da36a24d113f49908459bf33e00a1f1e` |
| `assets/models/characters/survivor.glb` | Female full-body Ninja avatar | Rigged PBR GLB | `490dfcc890694c3cb711869fd9f98e4b` |
| `assets/models/characters/ksk.glb` | German KSK operator - rigged | 42manako — CC Attribution | `110daf3d1884412989e41dc95866c579` |
| `assets/models/characters/winter.glb` | Winter Soldier (FREE) (Textured) (Rigged) | CC Attribution | `b9591dd5ac5645bebf28764c68f95326` |

> `jorina.glb` from the FreeFire project is **not** included here because it is
> under the Sketchfab Standard License, not a redistributable CC license.

## World / landmarks

| File | Model | Sketchfab ID |
|---|---|---|
| `assets/models/world/school.glb` | Teghoria High School | `d8Qd4Kl6xueBnrUw3F8r6jdO8WC` |
| `assets/models/world/temple.glb` | Arakul Long Temple | `45e1699679434d7894ef18019a90c498` |
| `assets/models/world/town_bldg.glb` | Town Building | `fa55d25ef06e414c942828c3031ff279` |
| `assets/models/world/town_corner.glb` | Town Cornerhouse | `c4e720f194ee4c00b00deb31144cbc1c` |
| `assets/models/world/house_modern.glb` | Modern City Villa | `fc32a61113be40c89f2c65015e03e93c` |
| `assets/models/world/village_hut.glb` | Village Hut | `6e8fe411056e47a48bd9cd7ebe2d458a` |
| `assets/models/world/palm_tree.glb` | Palm Tree | `45a74e13bdcb433fa77a24b7113c189d` |
| `assets/models/world/leafy_tree.glb` | Leafy Tree | `cb8a6c38594d4d8fac64b691b79e4329` |

## Props

| File | Model | Author / license | Sketchfab ID |
|---|---|---|---|
| `assets/models/props/container.glb` | Classic Shipping Container (Free/Gameready) | Sebastian Webster — CC Attribution | `772f4be391a245f699c54e6cf157c58d` |
| `assets/models/props/crate.glb` | Weapon Crate | MaX3Dd — CC Attribution | `5826e3dd67e64586a9990cbdf0519fc7` |
| `assets/models/props/sandbag.glb` | Sandbags | usedm — CC Attribution | `b917a79cdc884eee9d44018c38b4df5e` |

## Vehicles

| File | Model | Sketchfab ID |
|---|---|---|
| `assets/models/vehicles/sedan.glb` | Sedan Car | `aeb2699532b4402e8b75ec8888b800b9` |

All assets above are CC Attribution works credited in the original
`freefire-godot` repository.

## Animation

No baked animation clips are used. The skeletons are posed procedurally at
runtime (see `scripts/characters/CharacterRig.gd`), adapted from
`freefire-godot/scripts/humanoid_poser.gd`.
