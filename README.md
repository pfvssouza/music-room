# Music Room

Interactive 3D preview of a home music studio (rehearsal and recording room), built with Three.js.

- `index.html` - the baked room: Cycles light maps, reflection probes and Filmic colour, all textures KTX2
- `room/` - its model (`room.ktx2.glb`), light maps (`*_lm.ktx2`), probes (`probe_*.hdr`), `room.json` and the colour LUT
- `blockout.html` - the earlier blockout viewer (orbit, camera views, day/evening light, blockout toggle)
- `music_room.json` - room layout: dimensions, openings, ceiling, wall treatments, gear and furniture positions
- `models/` - furniture and instrument models (GLB, Draco-compressed), exported from Blender

The models come from a Blender scene and are regenerated with `blender/export_web.py` and `build_site.py` in the working project, so edit those rather than the files here.
