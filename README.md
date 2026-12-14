<img width="1484" height="912" alt="msedge_RskjIckbxR" src="https://github.com/user-attachments/assets/60b6d0a0-ea2e-4c51-8230-ad904e40dbb2" />


1. **Open files…** (or drag and drop) `STAGE0.CDF`, any other `STAGEx.CDF`, or dumped
   `.pkg` / `.pe2pkg` files. You can load several at once. Load STAGE0 as well, so that
   cutscene animations from STAGE1–5 can find Aya's model.
   
2. **Browse:** lists every package with skinned models or animations. Click a package to
   see its animation groups. Each group has a model-pairing dropdown (Auto, or any loaded
   model with the same bone count). Use the checkboxes to export single animations as
   GLB, or export a JSON keyframe dump. Double-click a row to preview it.
   
3. **Preview:** a textured WebGL player.
   - Mouse: drag to orbit, right-drag (or Shift-drag) to pan, scroll to zoom.
   - Keys: Space plays or pauses, ← → step one frame, ↑ ↓ change animation, F frames
     the model.
   - Display: scrub bar, speed, "loop cycle only", Textured / Shaded / Wire, bones
     overlay, grid.
   - Saving: "Export this anim", "Export group", and a PNG snapshot button.
   
4. **Batch export:**
   - Pick sources and a scope: all packages with animations, models only, both, or a
     block list such as `135-246, 1317`.
   - Options: GLB and/or JSON, textures, extra `_loop` clips, one GLB per animation,
     FPS, scale, and which Aya outfit to use for her move sets.
   - **Export to folder…** writes files straight to disk (Chrome/Edge). **Download ZIP**
     works in any browser.
   - Exporting all of STAGE0 takes about 15 s and produces 260 files.

The CLI (`pe2anim.py`) produces the same files and is handy for scripting.
