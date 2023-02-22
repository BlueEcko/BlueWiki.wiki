Below you'll find my current settings or links to guides about how I have configured my VR equipment and settings.

# My Hardware

 - CPU - Ryzen 9 5900X (URL)
 - GPU - Nvidia RTX 4090
 - RAM - 64Gb DDR4-4000 GSkill (URL)
 - Headset - HP Reverb G2

## NVIDIA CARD SETTINGS
I have followed Thrud's recommendations on Nvidia Control Panel Settings from the link below.  Some options in my control panel are not on his page, but those were left at default if they are not specified to change by his document.
[How To Tune Your NVIDIA Control Panel Settings In The Reverb G1 / G2-VR4DCS](https://vr4dcs.com/2020/10/19/fix-nvidia-g2-control-panel-settings/)
**NEW 01/07/2022 SETTINGS
[![Image from Gyazo](https://i.gyazo.com/6f98d2af00a86f75519820c9b8e4a516.png)](https://gyazo.com/6f98d2af00a86f75519820c9b8e4a516)
[![Image from Gyazo](https://i.gyazo.com/c0fb749ef4f623cb1eab659e6406e86c.png)](https://gyazo.com/c0fb749ef4f623cb1eab659e6406e86c)
[![Image from Gyazo](https://i.gyazo.com/d517ac52e0c5c2c191527d1405f87d1e.png)](https://gyazo.com/d517ac52e0c5c2c191527d1405f87d1e)

## OPEN COMPOSITE
I recommend the use of Open Composite.  I've found it works better with my hardware and seems to be more optimized.  Open Composite will bypass the need for running SteamVR between your Oculus or WMR headset and DCS.  The latest versions will install system wide and running the tool will allow you to globally switch to SteamVR or back to OpenXR for the rendering, or settings can be configured per application.
[OpenComposite Link and Install Instructions](https://gitlab.com/znixian/OpenOVR#downloading-and-installation)
## OPENXR TOOL KIT
In addition to OpenComposite, I have been running OPENXR Toolkit and have found some good performance or visual gains from the use of this tool.  Some of the settings I use are visually tweaking the contrast or color vibrance in headset.  Play around with Turbo Mode to see if it gives you an increase.  I've also been testing some of the motion smoothing to see if that translates into a smoother picture for viewers of the stream
[OpenXR Toolkit](https://mbucchia.github.io/OpenXR-Toolkit/)
##OTHER SYSTEM SETTINGS
[![Image from Gyazo](https://i.gyazo.com/eb720b04e43d648b1ce11a6b633d4c42.png)](https://gyazo.com/eb720b04e43d648b1ce11a6b633d4c42)
[![Image from Gyazo](https://i.gyazo.com/715ee3153f6a3c8103faf0dfba97ad54.png)](https://gyazo.com/715ee3153f6a3c8103faf0dfba97ad54)

## DCS GAME SETTINGS
Current Graphics Settings
![https://i.gyazo.com/4933e9d958bf5cdfeca5ea2f6d81ed90.jpg](https://i.gyazo.com/4933e9d958bf5cdfeca5ea2f6d81ed90.jpg)
Current VR Tab Settings
![https://i.gyazo.com/3d86397c3f69771b6e84cc333c2825b5.png](https://i.gyazo.com/3d86397c3f69771b6e84cc333c2825b5.png)

## CURRENT MSFS SETTINGS

[![Image from Gyazo](https://i.gyazo.com/f2ffdc9c6e69dd65218269e226c85bca.jpg)](https://gyazo.com/f2ffdc9c6e69dd65218269e226c85bca)
[![Image from Gyazo](https://i.gyazo.com/56761ca9cbb234484acff74ac9eb37e5.jpg)](https://gyazo.com/56761ca9cbb234484acff74ac9eb37e5)
[![Image from Gyazo](https://i.gyazo.com/830cfb96fe3665efa764d1a4cb7df285.jpg)](https://gyazo.com/830cfb96fe3665efa764d1a4cb7df285)


## Current OBS Capture Solution
Currently I am using a plugin for OBS that ties into Open Composite and captures it directly from the OpenXR stream.

[https://github.com/Jabbah/OpenXR-Layer-OBSMirror/releases](https://github.com/Jabbah/OpenXR-Layer-OBSMirror/releases)

I have two different inputs using the plugin that are sized differently for DCS and MSFS.  It's important to make sure that you are using Open Composite to set MSFS to use that library instead of SteamVR. You can do that by launching the opencomposite EXE file and making sure either the system default is open composite or you do it on an app by app setting with the tool.  

DCS now allows a launch flag in the shortcut to launch in VR and use open composite vs Steam VR.
(Example to be provided later of launch parameters.)

## Other places to find info and useful discord server links.
[VR4DCS Discord](https://discord.gg/a2HuGsA)

[OpenXR Toolkit Discord](https://discord.gg/WXFshwMnke)

[OpenComposite Discord](https://discord.gg/zYA6Tzs)