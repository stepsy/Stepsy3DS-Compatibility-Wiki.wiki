## Summary 
Some cutscenes are completely blurry due to gas rendering issue. Since the game renders in stereoscopic 3D, the game runs slow even on powerful hardware and you will experience another kind of blurriness in all 3D scenes, which is like ghosting but these can be fixed on game version v1.1 using cheat codes below.
## Performance Tweaks
Credits to `mikewii7`

Version of the game must be `1.1` and `Depth set to 0%` in the `Graphics` tab in Citra configuration.
 1. (**Disable Stereoscopic 3D**)

  610572CC 00000000

  B10572CC 00000000

  00006BA8 011F036E

  D2000000 00000000

 2. (Disable Stereoscopic 3D + No Dithering) – Activate this OR the one above

  610572CC 00000000

  B10572CC 00000000

  00006BA8 010F036E

  D2000000 00000000

 3. (30 FPS Cap)

  61057194 00000000

  B1057194 00000000

  00000030 41F00000

  D2000000 00000000

 4. (Disable Bloom)

  002BC238 E12FFF1E