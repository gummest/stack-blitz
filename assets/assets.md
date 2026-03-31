# Stack Blitz - Asset Manifest

## MinIO Location
` s3://assets3d/games/stack-blitz/ `

## Durum Özeti — 2026-03-31
- Manifestteki **6/6 GLB path** MinIO üzerinde doğrulandı.
- Bu sprintte yeni dış indirme yapılmadı; mevcut internal asset-library / stack-tower kaynakları placeholder olarak yeniden kullanıldı.
- Ball mesh'leri şimdilik blok tabanlı placeholder'dır. Final art pass'te küre geometri ile değiştirilmesi önerilir.

## 3D Assets (GLB Format)

| Filename | Intended Role | MinIO Path | Status | Reused Source |
|---|---|---|---|---|
| ball_red.glb | Red ball placeholder | `s3://assets3d/games/stack-blitz/ball_red.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_block_red_01.glb` |
| ball_blue.glb | Blue ball placeholder | `s3://assets3d/games/stack-blitz/ball_blue.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_block_blue_02.glb` |
| ball_yellow.glb | Yellow ball placeholder | `s3://assets3d/games/stack-blitz/ball_yellow.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_block_yellow_04.glb` |
| ball_purple.glb | Purple ball placeholder | `s3://assets3d/games/stack-blitz/ball_purple.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_block_purple_05.glb` |
| platform.glb | Main moving platform | `s3://assets3d/games/stack-blitz/platform.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_platform_base.glb` |
| background_cube.glb | Background volume placeholder | `s3://assets3d/games/stack-blitz/background_cube.glb` | uploaded | `/data/workspace/asset-library/new/stack-tower/stack_platform_base.glb` |

## Follow-up
- Runtime collision / scale check yapılmalı.
- `background_cube.glb` için sonraki pass'te gerçek wireframe/cage mesh üretilmeli.
- İstenirse bir sonraki sprintte Meshy ile gerçek sphere + oscillating platform varyantı üretilebilir.
