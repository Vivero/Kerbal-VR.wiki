_Instructions for KerbalVR v3.2.5 and above._

# Setup

We'll be using the following setup:

* Windows 10 64-bit
* Kerbal Space Program 64-bit (version 1.9.1)
* SteamVR beta (version 1.11.11 1587177915)

If you're running KSP 1.8, this mod might not work at all! Good luck!

If you're running KSP 1.7 or below, use KerbalVR **v3.2.4** and skip down to the KerbalVR **v3.2.4** instructions.

If you're running 32-bit, the instructions are similar, folder paths might differ. Use your imagination and creativity.


# Installation Guide

Okay guys and gals let's do this with baby steps:

1. Download the latest KerbalVR version from the [releases page](https://github.com/Vivero/Kerbal-VR/releases).

![KerbalVR download](https://imgur.com/RDgwzdI.png)

2. Open up the zip file you just downloaded. I'm using [7-Zip](http://www.7-zip.org/) to open it up. Select `GameData` and hit **Extract**.

![KerbalVR GameData](https://imgur.com/79O1Wkc.png)

3. Type in or browse to the root directory of your KSP installation. In my case, it's `C:\KSP_win64\`. If your KSP is installed through Steam, you might find this somewhere in `C:\Program Files (x86)\Steam\steamapps\common\Kerbal Space Program`, I don't actually know. Hit **OK**.

![KerbalVR extract GameData](https://imgur.com/DyfmTxQ.png)

4. **Let's verify everything is correctly installed!** Open up a File Explorer window, and navigate to the root of your KSP installation. Navigate to the `GameData` folder.

![Verify GameData](https://imgur.com/b3xnT3M.png)

5. Check to make sure you see a `KerbalVR` folder. Go into it.

![Verify KerbalVR](https://imgur.com/qdbANqD.png)

6. Check to make sure you see a file `KerbalVR.dll` here. Go into the `openvr` folder.

![Verify KerbalVR.dll](https://imgur.com/SAm5qQf.png)

7. Check to make sure you see a `win32` folder and a `win64` folder. Go into the `win64` folder.

![Verify openvr/win32/win64](https://imgur.com/LoRFezC.png)

8. Check to make sure you see a file `openvr_api.dll`.

![Verify openvr.dll](https://imgur.com/mkPVuxc.png)

9. Start Steam, and run SteamVR.

![Steam](https://imgur.com/zKMesZm.png)

10. Make sure the little SteamVR window is open and everything looks normal. As of 2020-Apr-18 this mod is working with SteamVR beta version 1587177915. Your headset should be displaying the usual SteamVR home.

![SteamVR](https://imgur.com/LMY5MKu.png)
![SteamVR version](https://imgur.com/uKRdAR3.png)

11. Start KSP as you normally would. On the KSP main menu, lower-right corner, check that the version of KSP you are running is in fact version 1.9.1.

![Main menu](https://imgur.com/3avJwzI.png)

12. Load your game and start a flight. Enter IVA mode by pressing the **View** button on any of the kerbals on the lower-right of the interface.

![Enter IVA](https://imgur.com/8jEN6Vf.png)

13. Press the Kerbal VR application launcher button on the top-right of the screen. The button with the HTC Vive logo.

![Launch app](https://imgur.com/QSkFg27.png)

14. On the KerbalVR GUI, press the `Enable VR` button. Your headset should now be showing the IVA view.

![IVA mode](https://imgur.com/wSDeWjE.png)

That's it. If these steps didn't work for you, I don't know how to help you. Good luck!


-------------------


## Old Installation Guide for KerbalVR Versions v2.2.2 - v3.2.4

These instructions are meant to work with KSP 1.7 and below.

1. Download KerbalVR version 3.2.4 from the [releases page](https://github.com/Vivero/Kerbal-VR/releases/tag/v3.2.4).

![KerbalVR download](https://imgur.com/RDgwzdI.png)

2. Open up the zip file you just downloaded. I'm using [7-Zip](http://www.7-zip.org/) to open it up. Select `GameData` and hit **Extract**.

![KerbalVR GameData](https://imgur.com/79O1Wkc.png)

3. Type in or browse to the root directory of your KSP installation. In my case, it's `C:\KSP_win64\`. If your KSP is installed through Steam, you might find this somewhere in `C:\Program Files (x86)\Steam\steamapps\common\Kerbal Space Program`, I don't actually know. Hit **OK**.

![KerbalVR extract GameData](https://imgur.com/DyfmTxQ.png)

4. **Let's verify everything is correctly installed!** Open up a File Explorer window, and navigate to the root of your KSP installation. Navigate to the `GameData` folder.

![Verify GameData](https://imgur.com/b3xnT3M.png)

5. Check to make sure you see a `KerbalVR` folder. Go into it.

![Verify KerbalVR](https://imgur.com/qdbANqD.png)

6. Check to make sure you see a file `KerbalVR.dll` here. Go into the `openvr` folder.

![Verify KerbalVR.dll](https://imgur.com/SAm5qQf.png)

7. Check to make sure you see a `win32` folder and a `win64` folder. Go into the `win64` folder.

![Verify openvr/win32/win64](https://imgur.com/LoRFezC.png)

8. Check to make sure you see a file `openvr_api.dll`.

![Verify openvr.dll](https://imgur.com/mkPVuxc.png)

9. Navigate to the root of your KSP installation. Find the `KSP_x64.exe` executable and right-click it. Select **Create shortcut**.

![Create KSP shortcut](https://imgur.com/klFGSJN.png)

10. Right-click the shortcut you just created, select **Properties**.

![Shortcut properties](https://imgur.com/M0J4gVp.png)

11. In the **Target** field, place your cursor to the very end of the text, press the spacebar on your keyboard, then type `-force-d3d12`. In my case, it will now say `C:\KSP_win64\KSP_x64.exe -force-d3d12`. Hit **OK**.

![Edit shortcut Target](https://imgur.com/2CuGWKW.png)

12. Start Steam, and run SteamVR.

![Steam](https://imgur.com/zKMesZm.png)

13. Make sure the little SteamVR window is open and everything looks normal. As of 2018-Mar-31 this mod is working with SteamVR beta version 1522375663. Your headset should be displaying the usual SteamVR home.

![SteamVR](https://imgur.com/tysvXWy.png)
![SteamVR version](https://imgur.com/dWZqXU3.png)

14. Navigate to the root of your KSP installation. Double-click the shortcut **we just created**, to run KSP.

![Run KSP](https://imgur.com/LlNQtca.png)

15. On the KSP main menu, lower-right corner, check that the version of KSP you are running is in fact version 1.4.2.

![Main menu](https://imgur.com/3avJwzI.png)

16. Load your game and start a flight. Enter IVA mode by pressing the **View** button on any of the kerbals on the lower-right of the interface.

![Enter IVA](https://imgur.com/8jEN6Vf.png)

17. Press the Kerbal VR application launcher button on the top-right of the screen. The button with the HTC Vive logo.

![Launch app](https://imgur.com/QSkFg27.png)

18. On the KerbalVR GUI, press the `Enable VR` button. Your headset should now be showing the IVA view.

![IVA mode](https://imgur.com/wSDeWjE.png)

That's it. If these steps didn't work for you, I don't know how to help you. Good luck!
