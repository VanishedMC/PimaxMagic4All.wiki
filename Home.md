# Pimax Foveated Rendering for All

## What does it do?

This utility lets you use the Pimax Foveated Rendering feature with headsets other than Pimax. It re-implements a few parts of the Pimax PVR API (publicly available [from Pimax's website](https://developer.pimax.com/document/sdk/native/native-pc-xr-sdk.html)) to allow the Pimax Foveated Rendering code to run without the rest of the Pimax software. It uses the `MagicAttach` tool available from the Pimax Play software to initiate Foveated Rendering into the currently running SteamVR OpenVR application.

Pimax is a Virtual Reality headset vendor who most recently released the [Pimax Crystal](https://pimax.com/crystal/), a high-end headset with support for eye tracking and therefore Dynamic Foveated Rendering (DFR) through their software suite.

## Compatibility

### Headset Compatibility

**!!! IF YOU USE A PIMAX HEADSET YOU DO NOT NEED THIS UTILITY !!!**

| Headset | Dynamic Foveated Rendering | Fixed Foveated Rendering |
| --- | --- | --- |
| [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition) | Yes | Yes |
| [Meta Quest Pro](../wiki/Meta-Quest-Pro) | Yes<br>Virtual Desktop only (1.29.0 & up)<br>Link Cable/AirLink not supported | Yes |
| [Varjo Aero / VR-3 / XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903) | Yes | Yes |
| _Everything else_ | No | Yes [1] |

[1] Compatibility in Fixed Foveated Rendering mode on all headsets is only indicative. I do not own every single headset in existence to try it out!

### GPU Compatibility

Pimax Foveated Rendering uses Variable Rate Shading (VRS) with Direct3D 11, therefore only some GPUs are capable of using it.

| Graphics card | Supported |
| --- | --- |
| Nvidia RTX 4000 series | Yes |
| Nvidia RTX 3000 series | Yes |
| Nvidia RTX 2000 series | Yes |
| Nvidia GTX 1600 series | Yes |
| _Everything else_ | No |

Older Nvidia GPU architectures (such as Nvidia GTX 1000 series) **do not work**. AMD GPUs (including RX 7900 XTX) **do not work**. Intel ARC GPUs **do not work**.

### Application Compatibility

Pimax Foveated Rendering does not work in all applications.

Eligible applications must meet the following requirements:
- Use OpenVR (as opposed to Oculus mode or OpenXR);
- Application must be 64-bit;
- Run within SteamVR. OpenComposite is not supported;
- Use Direct3D 11;
- Allow 3rd party code injection (which is blocked by software such as Easy Anti-Cheat).

Then there are applications that meet all the requirements above, but still will not work. I suggest you try games yourself (see [Troubleshooting](#troubleshooting) for ways to check whether a game is working properly) and see...

#### Known to work

Here are a few games my beta testes and I have run and that **appear to work** with PimaxMagic4All:

| Game | Note |
| --- | --- |
| Assetto Corsa | |
| Assetto Corsa Competizione | |
| Boneworks | |
| Contractors VR | |
| Digital Combat Simulator | DCS Single-threaded<br>If using DCS Multi-threaded, use [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Elite Dangerous | |
| Half-Life: Alyx | Requires command line parameters: `-console -vconsole +vr_msaa 2` |
| IL2 Sturmovik | |
| iRacing | OpenVR mode<br>If using OpenXR, use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) instead |
| Skyrim VR | |

According to Pimax users, there are many more games working with Pimax Foveated Rendering (Skyrim VR, rFactor 2, Half-Life: Alyx, Boneworks, Elite Dangerous...), though I have not tested them personally and cannot confirm they work with PimaxMagic4All.

#### Do not work

Here are examples of applications that **do not work** with Pimax Foveated Rendering (and why).

| Why? | Games | Note |
| --- | --- | --- |
| Uses OpenXR | Microsoft Flight Simulator, Digital Combat Simulator (MT), Pavlov VR... | Use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) or [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Uses Vulkan | No Man's Sky, X-Plane 11 & 12... | |
| Uses Direct3D 12 | F1 2022... |
| Protected by Easy-Anti Cheat | VR Chat... | |
| Incompatible rendering method | Automobilista 2, Project Cars 2... |

## Installing

**PLEASE READ ALL THE INSTRUCTIONS BELOW CAREFULLY.**

1) Install [Pimax Play](https://pimax.com/pimax-pc) from the Pimax website. This is temporary, you can uninstall it after we grab the necessary files.
**At time of writing, Pimax Play 1.16 was successfully tested.**

2) Download the Foveated Rendering Utility from the [Releases](https://github.com/mbucchia/PimaxMagic4All/releases) page. Unzip the Foveated Rendering Utility in the folder of your choice.

3) Go to `%ProgramFiles%\Pimax\Runtime` and copy the `LibMagicD3D1164.dll` and `MagicAttach_x64.exe` files into the folder created in step 2). 
The `LibMagicD3D1164.dll` and `MagicAttach_x64.exe` shall be next to the `DFR-UI.exe` file.

4) You can now uninstall Pimax Play.

5) Copy the `libpvrclient64.dll`, `jsoncpp.dll`, `libzmq-mt-4_3_3.dll` and `VarjoLib.dll` files from the folder created in step 3) into the `%SystemRoot%\System32` folder (aka: `C:\Windows\System32`).

6) Follow the additional steps **specific to your headset** in order to enable eye tracking (when applicable):

- [HP Reverb G2 Omnicept Edition](../wiki/HP-Reverb-G2-Omnicept-Edition)
- [Meta Quest Pro](../wiki/Meta-Quest-Pro)
- [Varjo Aero/VR-3/XR-3](../wiki/Varjo-Aero-VR%E2%80%903-XR%E2%80%903)

## Running

Double-click `DFR-UI.exe`.

**This app must be running in order to initiate Foveated Rendering.**

**If you want to run a game WITHOUT Foveated Rendering, you can simply make sure that `DFR-UI` is NOT OPEN when you start your game!**

![image](https://github.com/mbucchia/PimaxMagic4All/assets/69611560/ac7b2268-5d72-45b4-b297-395492a7501c)

Start SteamVR and the game of your choice. Enable Foveated Rendering in the user interface through the setting of your choice (Maximum means best performance but possibly more noticeable degradation in quality).

If all went well, you will now have foveated rendering in your app. In case of doubt, see [Troubleshooting](#troubleshooting) for ways to check whether a game is working properly.

![image](https://github.com/mbucchia/PimaxMagic4All/assets/69611560/df9d8eb5-eb59-4480-b76b-42bcdfe5f837)

## Frequently Asked Questions (FAQ)

**Q:** Is game XYZ compatible?

**A:** I don't know. I suggest you try games yourself (see [Troubleshooting](#troubleshooting) for ways to check whether a game is working properly) or ask the Pimax users community.

---

**Q:** I am having an issue with foveated rendering in game XYZ, can you fix it?

**A:** No, I have no control over the foveated rendering part, it is all done by Pimax's software.

---

**Q:** Foveated Rendering seems to be working in the game, but I am not seeing any performance improvements.

**A:** Foveated Rendering can only help if your game runs into performance bottlenecks through certain parts of your GPU pipeline. If your performance bottlenecks are elsewhere (eg: limited by CPU performance), then Foveated Rendering will not help you.

---

**Q:** I own a Pimax headset and also a second headset. How do I handle copying the `libpvrclient64.dll` file in my System folder?

**A:** You have no choice but to restore the original `libpvrclient64.dll` from Pimax before using your Pimax headset and copy back the PimaxMagic4All copy of it into your System folder when switching to your other headset.

## Troubleshooting

### First things to try

- Restart the `DFR-UI.exe` utility.

- Try pressing the "Try Re-Attach" button.

### Via log file

You can inspect the log file at the bottom of the `DFR-UI` tool (which is loaded from `%LocalAppData%\PvrEmu\PvrEmu.log`).

```
2023-07-11 23:43:33 -0700: Hello World from 'F:\SteamLibrary\steamapps\common\assettocorsa\acs.exe'!
2023-07-11 23:43:33 -0700: Requested PVR SDK: 1.24
2023-07-11 23:43:33 -0700: Using eye tracking: Virtual Desktop
```

If you see the lines above, it's a good start, the loading into the game process succeeded, and eye tracking was initialized (if applicable to your headset). The key line you want to look for next is:

```
2023-07-11 23:43:33 -0700: Foveation is active
```

That line means that the process was successfully hooked and foveated rendering is possible. If you don't see that, then the app cannot support foveated rendering.

### Via debug mode

In _certain applications_ (not all), the "Debug Mode" option can be used to visualize the eye gaze. This can both show that eye tracking is working, and also that variable rate shading is being injected into the application.

![image](https://github.com/mbucchia/PimaxMagic4All/assets/69611560/8e482be7-e9f6-4fb6-8636-3faeedc0e0cf)
