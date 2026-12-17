# Crypt performance brief (for Astra)

Sunstone Legends: Wrath runs on Babylon.js and must stay smooth on a phone (target: a steady 30 fps on a Galaxy S22 at the Balanced setting). A crypt is judged on that, not on how it looks on a desktop. These rules come from the performance passes we already did on the crypts, Phamsa and Warlord Path.

## Hard rules
1. **No new real-time lights.** Light with emissive materials and baked glow. PBR and Standard materials cap at **8 lights**, and the engine restores that cap before each draw. Only the player's own room is lit: its braziers, two fire lights and one theme light. Other rooms stay dark, and braziers are on in alternate rooms only.
2. **Light shadows.** Follow Phamsa. Only a few key objects cast shadows. Small props, rubble and anything far away do not.
3. **Share geometry and materials.** Use instances and a small set of materials. Do not build many unique meshes. Texture maps are **1024 px or smaller**.
4. **Everything animated is pooled and capped.** Particles, effects and gates use fixed-size pools. Nothing grows over time and everything is disposed when the zone ends.
5. **Rooms can sleep.** Build each room so its props and mobs can be hidden or switched off when the player is elsewhere.
6. **Colliders are simple.** Use boxes and planes, never the full render mesh.
7. **Keep the lanes clear.** The arrival, branch, boss and portal lanes stay open. Never put props in them, and move any mob spawn that lands inside a wall.
8. **Do not change approved geometry.** Warlord Path and Phamsa walls stay as approved. Dress them; do not move or cull their walls.

## Budget to aim for
- Draw calls: as few as possible. Merge static props and instance the repeated ones.
- Triangles: keep the visible set low, and use level-of-detail for big props.
- Materials: reuse the supplied set before inventing a new one.

## Before handing it back
- Run the Performance Lab (Developer Suite) in the crypt before and after, and report both.
- Check it on the phone, not only on a desktop.
- Keep the crypt a data-driven layout (rooms, themes, lanes), as the existing crypts are.

## Assets
See `docs/asset-catalog.md` for every model, texture and sound in the prezona `Assets-v1` release (names and ids). Reuse these before inventing new ones.
