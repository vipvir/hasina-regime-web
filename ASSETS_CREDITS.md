# 3D Asset Credits

The rigged humanoid models and environment props below are reused from the
user's own `freefire-godot` project (Sketchfab sources). They are **not**
original work of this project.

## Characters

| File | Model | Author / license | Sketchfab ID |
|---|---|---|---|
| `assets/models/characters/widow.glb` | Black Widow – Animated 3D Character | Kmirp99 — CC Attribution | `da36a24d113f49908459bf33e00a1f1e` |
| `assets/models/characters/survivor.glb` | Female full-body Ninja avatar | Rigged PBR GLB | `490dfcc890694c3cb711869fd9f98e4b` |
| `assets/models/characters/ksk.glb` | German KSK operator - rigged | 42manako — CC Attribution | `110daf3d1884412989e41dc95866c579` |
| `assets/models/characters/winter.glb` | Winter Soldier (FREE) (Textured) (Rigged) | CC Attribution | `b9591dd5ac5645bebf28764c68f95326` |

> `jorina.glb` from the FreeFire project is **not** included here because it is
> under the Sketchfab Standard License, not a redistributable CC license.

## Environment props

| File | Model | Sketchfab ID |
|---|---|---|
| `assets/models/props/palm_tree.glb` | Palm tree | `45a74e13bdcb433fa77a24b7113c189d` |
| `assets/models/props/village_hut.glb` | Village hut | `6e8fe411056e47a48bd9cd7ebe2d458a` |
| `assets/models/props/tuktuk.glb` | CNG Tuk-Tuk | `2124df89548644278c6d4d1b1b0ad92a` |

All environment props are CC Attribution works credited in the original
`freefire-godot` repository.

## Animation

No baked animation clips are used. The skeletons are posed procedurally at
runtime (see `scripts/characters/CharacterRig.gd`), adapted from
`freefire-godot/scripts/humanoid_poser.gd`.
