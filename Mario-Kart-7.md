Mario Kart 7 works great. But creating a room in Local Multiplayer freezes the game when **Download Play** is disabled.

## Guide to enable Download play
### Instructions on Using DLP LLE
Since this is **LLE**, keep in mind that you need to dump quite a few system files for it to work. In the past, this would mean manually looking through `GodMode9` trying to find a bunch of different files. However, thanks to `threeSD`, a new dumping tool which we will cover later, the hassle is no more!

Follow these steps to dump the necessary system files and enable DLP LLE:
1. Follow [ThreeSD](https://github.com/zhaowenlan1779/threeSD/wiki/Quickstart-Guide) Quickstart Guide.
Remember to manually select `System Data > Config savegame` in the contents list!
![Dumping system files - remember to select this!](https://web.archive.org/web/20240304201512/https://citra-emu.org/entry/citra-progress-report-2020-q2/dlp_threeSD.png) **_Dumping system files - remember to select this!_**

2. Open Citra and click on `View > Debugging > Toggle LLE Service Modules` in the menu.
3. In the widget that appeared, find and check DLP
![Enabling DLP LLE in Citra.](https://web.archive.org/web/20240304201512/https://citra-emu.org/entry/citra-progress-report-2020-q2/dlp_citra.png) _**Enabling DLP LLE in Citra.**_
