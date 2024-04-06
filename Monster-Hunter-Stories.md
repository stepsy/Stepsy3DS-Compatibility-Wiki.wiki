## Summary
Most battles and cutscenes are completely blurry due to gas rendering issue. Since the game renders in stereoscopic 3D, the game runs slow even on powerful hardware and you will experience another kind of blurriness in all 3D scenes, which is like ghosting but these can be fixed using cheat codes below. Another reason why the game runs slow is the internal fps cap set by Capcom to 200, this can be changed using a cheat code below.
## Performance Tweaks(EUR/USA)
Credits to `blizzardy` `Depth needs to be set to 0%` in the `Graphics` tab in Citra configuration.

1. (Disable Stereoscopic 3D)
```
60B9F564 00000000
B0B9F564 00000000
00006B20 089F036A
D2000000 00000000
```
2. (60 FPS Cap)
```
60B9F410 00000000
B0B9F410 00000000
00000030 42700000
D2000000 00000000
```
3. (30 FPS Cap)
```
60B9F410 00000000
B0B9F410 00000000
00000030 41F00000
D2000000 00000000
```
## Performance Tweaks(JAP)
Credits to `blizzardy`). The game must be updated to `v1.3.0` and `Depth set to 0%` in the `Graphics` tab in Citra configuration.

1. (Disable Stereoscopic 3D)
```
60BBA2E4 00000000
B0BBA2E4 00000000
00006B20 089F036A
D2000000 00000000
```
2. (60 FPS Cap)
```
60BBA194 00000000
B0BBA194 00000000
00000030 42700000
D2000000 00000000
```
3. (30 FPS Cap)
```
60BBA194 00000000
B0BBA194 00000000
00000030 41F00000
D2000000 00000000
```