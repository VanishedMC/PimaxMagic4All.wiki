Pimax Foveated Rendering does not work in all applications.

Eligible applications must meet the following requirements:
- Use OpenVR (as opposed to Oculus mode or OpenXR);
- Application must be 64-bit;
- Run within SteamVR. OpenComposite is not supported;
- Use Direct3D 11;
- Allow 3rd party code injection (which is blocked by software such as Easy Anti-Cheat).

Then there are applications that meet all the requirements above, but still will not work. I suggest you try games yourself (see [Troubleshooting](Home#troubleshooting) for ways to check whether a game is working properly) and see...

# Known to work

Here are a few games my beta testers and I have run and that **appear to work** with PimaxMagic4All.

**IMPORTANT NOTES**

- Games bought from the Oculus store **do not use OpenVR**. The list below assumes the game was purchased on Steam.

- Game **must be started in SteamVR mode**. If you previously selected a specific start mode, go to Properties -> General -> Launch options to change that mode.

- There is a ["Pimax DFR compatibility"](https://docs.google.com/spreadsheets/d/16GNwXAVCjUF9vCW6ubiUPQT00hZ7hRT5K_sbO6P9nYc/edit?usp=sharing) list that some may find more accurate than the list below.

![image](https://github.com/mbucchia/PimaxMagic4All/assets/69611560/5f23c589-568a-410b-890b-310dc8e7fd98)

| Game | Note |
| --- | --- |
| Arizona Sunshine | |
| Assetto Corsa | |
| Assetto Corsa Competizione | |
| Boneworks | |
| Contractors VR | |
| Digital Combat Simulator | DCS Single-threaded<br>If using DCS Multi-threaded, use [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Elite Dangerous | |
| Fallout 4 VR | |
| Half-Life: Alyx | Must [disable MSAA](https://www.reddit.com/r/SteamVR/comments/mt2phl/any_way_to_disable_msaa_in_hla/) |
| In Death | |
| Into the Radius | |
| iRacing | OpenVR mode<br>If using OpenXR, use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) instead |
| Kayak VR | |
| Legendary Tales | |
| Skyrim VR | |
| Subnautica | |
| The Walking Dead: Saints & Sinners (1&2) | |
| Zero Caliber VR | |

According to Pimax users, there are many more games working with Pimax Foveated Rendering, though I have not tested them personally and cannot confirm they work with PimaxMagic4All.

# Do not work

Here are examples of applications that **do not work** with Pimax Foveated Rendering (and why).

| Why? | Games | Note |
| --- | --- | --- |
| Uses OpenXR | Microsoft Flight Simulator, Digital Combat Simulator (MT), Pavlov VR... | Use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) or [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Uses Vulkan | No Man's Sky, X-Plane 11 & 12... | |
| Uses Direct3D 12 | F1 2022... |
| Protected by Easy-Anti Cheat | VR Chat... | |
| Incompatible rendering method | Automobilista 2, Project Cars 2... |
