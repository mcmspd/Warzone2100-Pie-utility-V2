# UV Cycle Button — Short Design

Date: 2026-11-22. Small change.

## Intent / Why
Mapper wants to reassign a face's UV corners without moving them on the texture: Blue←Red, Green←Blue, Red←Green. Fixes twisted/mirrored faces where the triangle shape is right but attached to the wrong vertices.

## Goals
- One new toolbar button `Cycle UVs` in `#uv-edit-toolbar`, next to existing `Rotate 90°`.
- Cycles active (pinned else hovered) polygon: `new[0]=old[2], new[1]=old[0], new[2]=old[1]` for both `normUVs` and `rawUVs`.
- Reuses `applyUvTransformation()`: syncs Three.js UV buffer (p0,p2,p1 order), PIE text via `PieParser.updatePolygonUVs`, tileset redraw, HUD, toast.

## Non-goals
- No CCW / reverse button (3 clicks cycles back).
- No change to Flip H/V, geometric Rotate 90°, Reset, drag editing, saved presets.

## Anti-goals
- Must not move UV positions on texture, clamp, or round beyond existing PIE2 (×256 int) / PIE3 (float) conversion.
- Must not touch vertex indices or winding — UV reassignment only.

## Constraints
- Requires active polygon + loaded texture; else existing toast "select a polygon first".
- Colors fixed: idx0=Blue `#3b82f6`, idx1=Green `#22c55e`, idx2=Red `#ef4444` (tileset + 3D match).

## Approaches
1. Replace geometric Rotate with Cycle→ + ←Cycle. Rejected: removes existing function user didn't ask to remove.
2. Keep spin + add two cycle buttons. Rejected: toolbar crowding, user picked minimal.
3. Single `Cycle UVs` button, direction above. Picked: smallest, exact request, lossless, 2 extra clicks = inverse.

## Builder notes
- `index.html`: add `<button id="btn-uv-cycle">` with title "Cycle UVs Blue←Red, Green←Blue, Red←Green".
- `app.js`: `el.btnUvCycle`, listener permutes copies of `normUVs`/`rawUVs`, no centroid math.
- Verify: cycle 3× returns to start; PIE text line + viewport + tileset + HUD update; toast fires.
