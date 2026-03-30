# Stack Blitz - Asset Manifest

## MinIO Location
```
s3://assets3d/games/stack-blitz/
```

## 3D Assets (GLB Format)

| # | Filename | Type | Animated | MinIO Path |
|---|----------|------|----------|------------|
| 1 | ball_red.glb | Sphere | No | s3://assets3d/games/stack-blitz/ball_red.glb |
| 2 | ball_blue.glb | Sphere | No | s3://assets3d/games/stack-blitz/ball_blue.glb |
| 3 | ball_yellow.glb | Sphere | No | s3://assets3d/games/stack-blitz/ball_yellow.glb |
| 4 | ball_purple.glb | Sphere | No | s3://assets3d/games/stack-blitz/ball_purple.glb |
| 5 | platform.glb | Box | Yes | s3://assets3d/games/stack-blitz/platform.glb |
| 6 | background_cube.glb | Cube | No | s3://assets3d/games/stack-blitz/background_cube.glb |

**Total GLB Assets: 6**

## Asset Details

### Balls (4x)
- Geometry: Sphere (radius: 0.5, segments: 32)
- Material: Glossy PBR with color tint
- Colors: Red (#FF6B6B), Blue (#4ECDC4), Yellow (#FFE66D), Purple (#A855F7)
- Size: ~50KB each

### Platform (1x)
- Geometry: Rounded Box (width: 3, height: 0.3, depth: 1)
- Animation: Horizontal oscillation (left-right movement)
- Material: Matte with subtle shadow
- Size: ~80KB

### Background Cube (1x)
- Geometry: Large cube for depth perception
- Material: Semi-transparent wireframe
- Purpose: 3D environment decoration
- Size: ~30KB

---

## Asset Library (Reference Only)

These assets should be downloaded from:
- **Primary Source:** Asset Factory (Meshy/synthesized)
- **Alternative:** Free GLB from Sketchfab/Poly Pizza

## Post-Download Checklist
- [ ] All 6 GLB files downloaded
- [ ] Files validated (openable in Three.js)
- [ ] Uploaded to MinIO s3://assets3d/games/stack-blitz/
- [ ] URLs verified accessible

---

*Last Updated: 2026-03-30*
