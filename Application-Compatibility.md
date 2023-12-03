Pimax Foveated Rendering does not work in all applications.

Eligible applications must meet the following requirements:
- Use OpenVR (as opposed to Oculus mode or OpenXR);
- Application must be 64-bit;
- Run within SteamVR. OpenComposite is not supported;
- Use Direct3D 11;
- Allow 3rd party code injection (which is blocked by software such as Easy Anti-Cheat).

Then there are applications that meet all the requirements above, but still will not work. I suggest you try games yourself (see [Troubleshooting](#troubleshooting) for ways to check whether a game is working properly) and see...

# Known to work

Here are a few games my beta testes and I have run and that **appear to work** with PimaxMagic4All:

| Game | Note |
| --- | --- |
| Assetto Corsa | |
| Assetto Corsa Competizione | |
| Contractors VR | Steam edition only<br>
Start in SteamVR mode, not Oculus mode! |
| Digital Combat Simulator | DCS Single-threaded<br>If using DCS Multi-threaded, use [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Elite Dangerous | Start in SteamVR mode, not Oculus mode! |
| Half-Life: Alyx | Requires command line parameters: `-console -vconsole +vr_msaa 2` |
| In Death | |
| iRacing | OpenVR mode<br>If using OpenXR, use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) instead |
| Kayak VR | |
| Legendary Tales | |
| Skyrim VR | |
| Zero Caliber VR | |

According to Pimax users, there are many more games working with Pimax Foveated Rendering (Skyrim VR, rFactor 2, Half-Life: Alyx, Boneworks, Elite Dangerous...), though I have not tested them personally and cannot confirm they work with PimaxMagic4All.

# Do not work

Here are examples of applications that **do not work** with Pimax Foveated Rendering (and why).

| Why? | Games | Note |
| --- | --- | --- |
| Uses OpenXR | Microsoft Flight Simulator, Digital Combat Simulator (MT), Pavlov VR... | Use [OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/) or [Quad-Views-Foveated](https://github.com/mbucchia/Quad-Views-Foveated/wiki) instead |
| Uses Vulkan | No Man's Sky, X-Plane 11 & 12... | |
| Uses Direct3D 12 | F1 2022... |
| Protected by Easy-Anti Cheat | VR Chat... | |
| Incompatible rendering method | Automobilista 2, Project Cars 2... |
