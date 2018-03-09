# NOTE: the guide is currently being updated for KSP v1.4!

----

# Setup

We'll be using the following setup:

* Windows 10 64-bit
* Kerbal Space Program 64-bit (version 1.1.3)
* HTC Vive with SteamVR beta (version 1519061910)

If you're running 32-bit, your mileage may vary. I didn't bother testing with 32-bit. But give it a try.

# Installation Guide

Okay guys and gals let's do this with baby steps:

1. Download Kerbal Space Program version 1.1.3, for example from the KSP website (I don't know how to get v1.1.3 through Steam).

![KSP v1.1.3](https://imgur.com/SUNkfa6.png)

2. Download the latest KerbalVR version from the [releases page](https://github.com/Vivero/Kerbal-VR/releases).

![KerbalVR download](https://imgur.com/zrrmxGV.png)

3. Open up the zip file you just downloaded. I'm using [7-Zip](http://www.7-zip.org/) to open it up. Go into the `openvr` folder.

![KerbalVR openvr](https://imgur.com/Wa2kvvc.png)

4. Go into the `win64` folder.

![KerbalVR openvr-win64](https://imgur.com/zWEOh2z.png)

5. Select `openvr_api.dll` and hit **Extract**.

![KerbalVR openvr_api.dll](https://imgur.com/43FPq4L.png)

6. Type in or browse to the root directory of your KSP installation. In my case, it's `C:\KSP_113\`. If your KSP is installed through Steam, you might find this somewhere in `C:\Program Files (x86)\Steam\steamapps\common\`, I don't actually know. Hit **OK**.

![KerbalVR extract openvr_api.dll](https://imgur.com/jQKI3hz.png)

7. Go back to the zip file and select the `GameData` folder. Hit **Extract**.

![KerbalVR GameData](https://imgur.com/wghNWsO.png)

8. Type in or browse to the root directory of your KSP installation. In my case, it's `C:\KSP_113\`. If your KSP is installed through Steam, you might find this somewhere in `C:\Program Files (x86)\Steam\steamapps\common\`, I don't actually know. Hit **OK**.

![KerbalVR extract GameData](https://imgur.com/7dwA6Bz.png)

9. **Let's verify everything is correctly installed!** Open up a File Explorer window, and navigate to the root of your KSP installation. Check to make sure you see `openvr_api.dll` here.

![Verify openvr_api.dll](https://imgur.com/7f1wpiC.png)

10. Navigate to the `GameData` folder.

![GameData](https://imgur.com/BMIut0M.png)

11. Check to make sure you see a `KerbalVR` folder. Go into it.

![KerbalVR](https://imgur.com/WFXF51j.png)

12. Check to make sure you see a file `KerbalVR.dll` here.

![KerbalVR.dll](https://imgur.com/nKkVrOF.png)

13. Navigate to the root of your KSP installation. Find the `KSP_x64.exe` executable and right-click it. Select **Create shortcut**.

![Create KSP shortcut](https://imgur.com/W7Iz7L4.png)

14. Right-click the shortcut you just created, select **Properties**.

![Shortcut properties](https://imgur.com/0V4mEhX.png)

15. In the **Target** field, place your cursor to the very end of the text, press the spacebar on your keyboard, then type `-force-opengl`. In my case, it will now say `C:\KSP_113\KSP_x64.exe -force-opengl`. Hit **OK**.

![Edit shortcut Target](https://imgur.com/2qfWFew.png)

16. Start Steam, and run SteamVR.

![Steam](https://imgur.com/zKMesZm.png)

17. Make sure the little SteamVR window is open and everything looks normal. As of 2018-Feb-22 this mod is working with SteamVR beta version 1519061910. Your headset should be displaying the usual SteamVR home.

![SteamVR](https://imgur.com/tysvXWy.png)
![SteamVR version](https://imgur.com/E4cUd6D.png)

18. Navigate to the root of your KSP installation. Double-click the shortcut **we just created**, to run KSP.

![Run KSP](https://imgur.com/8dB6K6W.png)

19. On the KSP main menu, lower-right corner, check that the version of KSP you are running is in fact version 1.1.3.

![Main menu](https://imgur.com/eTJVbfi.png)

20. Load your game and start a flight. Enter IVA mode by pressing the **View** button on any of the kerbals on the lower-right of the interface.

![Enter IVA](https://imgur.com/8jEN6Vf.png)

21. On your keyboard, press `Y`. You may or may not notice the screen locks up for a hot second. Your headset should now be showing the IVA view.

![IVA mode](https://imgur.com/3tgJhO5.png)

That's it. If these steps didn't work for you, I don't know how to help you. Good luck!
