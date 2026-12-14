<img width="1484" height="912" alt="msedge_RskjIckbxR" src="https://github.com/user-attachments/assets/60b6d0a0-ea2e-4c51-8230-ad904e40dbb2" />
PE2 ANIMATION STUDIO - QUICK README
===================================

View and export Parasite Eve 2 (PS1) character models and animations.
Runs offline. Your files never leave your computer.


START
-----
1. Double-click PE2_Animation_Studio.exe.
   If Windows says "Windows protected your PC", click More info, then Run anyway.
   (The exe isn't code-signed.)
2. Click "Open files..." or drag files into the window:
     STAGE0.CDF        - all the character models and most animations
     STAGE1-5.CDF      - cutscene animations (load STAGE0 too, for Aya's model)
     *.pkg / *.pe2pkg  - packages already dumped by Parasite2_cdf or PE2Ex04
3. Close the window when you're done. The program closes with it.


TABS
----
BROWSE
  Click a package to see its animations.
  Model dropdown - pick which model the animations play on (Aya's outfits, etc.).
  Export GLB      - model + all animations in one file.
  Export checked  - only the animations you ticked.
  JSON            - raw keyframe dump.
  Double-click any row to preview it.

PREVIEW
  Mouse: drag = orbit, right-drag = pan, wheel = zoom
  Keys:  Space = play/pause, Left/Right = step a frame,
         Up/Down = previous/next animation, F = frame the model
  Options: speed, loop cycle only, Textured / Shaded / Wire, bones, grid
  Buttons: Export this anim, Export group, PNG snapshot

BATCH EXPORT
  1. Tick the sources to use.
  2. Choose what to export: all animated packages, models only, both,
     or a block list such as 135-246, 1317.
  3. Set the options: GLB / JSON, textures, loop clips, one file per animation,
     FPS (default 30), scale (default 0.001 = metres), Aya outfit.
  4. Click "Export to folder..." or "Download ZIP".
  All of STAGE0 takes about 15 seconds and makes 260 files.


USING THE FILES
---------------
.glb  - Opens in Blender (File > Import > glTF 2.0), Noesis, three.js, etc.
        You get a textured, skinned mesh. Each animation is a clip named animNNN.
        Clips named animNNN_loop hold just the repeating cycle.
.json - Every keyframe per bone (frame, translation, rotation), plus the raw key words.


HANDY BLOCKS IN STAGE0
----------------------
128, 131, 249, 252, 255   Aya's models (outfits)
135 - 246                 Aya's move sets (one per weapon)
1317 and up               enemies and NPCs (model + animations together)


KNOWN LIMITS
------------
- The 30 fps playback rate is assumed, not confirmed. Change it in Batch if
  motion looks too fast or too slow.
- Blending between moves (when the game cuts one move into another) isn't
  reproduced. Each clip plays on its own.
- A few effect polygons and the body-seam data are skipped, so some monsters
  may show small gaps.

For full usage and the reverse-engineered file formats, see README.md.
