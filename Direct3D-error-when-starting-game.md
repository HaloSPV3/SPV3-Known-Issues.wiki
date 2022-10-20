```
A problem occurred initializing DirectDraw/Direct3D. Hardware acceleration maybe disabled...
```

# Windows' Display Scaling is set to something other than 100%
See [Fix classic Halo PC Direct3D crash without changing Display Scale](https://www.youtube.com/watch?v=hr5rhFdIS_k)
Note: some PCs' "compatibility" tab in EXEs' and shortcuts' "Properties" windows is disabled/missing. [In this case, you might be able to re-add it](https://www.tenforums.com/tutorials/106509-add-remove-compatibility-tab-properties-page-windows.html).

#### If the solution above doesn't work, try the following instructions
Set Windows' Display Scaling to 100% before playing SPV3. You can change it back when not playing SPV3.
Go to [Change your screen resolution in Windows](https://support.microsoft.com/en-us/windows/change-your-screen-resolution-in-windows-5effefe3-2eac-e306-0b5d-2073b765876b) and scroll down to _Change the size of what's on the screen_.

# The game resolution is either too small or too large
In the launcher, change the Width and Height values to match your desktop resolution.
If you need different values, please try changing them after issues have been resolved.

# Your GPU configuration app is enforcing SSAA, MSAA, or CSAA either globally (all apps) or for just "haloce.exe".
If so, set the anti-aliasing for "haloce.exe" to something else or turn it off. The instructions for this solution depend on your GPU/iGPU and the version of your GPU driver.
The game engine extension "OpenSauce" is incompatible with GPU-accelerated anti-aliasing.

Note: modern anti-aliasing solutions (e.g. SMAA, MLAA, FXAA, TAA, et cetera) are fine because they do not affect the game's rendering pipeline the same way. All ReShade effects are fine, too. NVIDIA FreeStyle has not been tested, but is *probably* fine.

# Hardware acceleration have been disabled _-or-_ SPV3's haloce.exe was told to run on a graphics device that lacks basic capabilities
This can be caused by accidental toggle of a system setting, failing to install your GPU driver(s), or by preferring a "GPU"  for haloce.exe that is incapable of Custom Edition's very old and very basic GPU requirements. 
In *very* rare cases, it may have been disabled due to a hardware malfunction and you're SOL...

## Windows 10
1. [Enable Hardware Accelerated GPU Scheduling](https://www.tenforums.com/tutorials/150440-turn-off-hardware-accelerated-gpu-scheduling-windows-10-a.html)
2. [Set your preferred GPU for SPV3's haloce.exe](https://www.tenforums.com/tutorials/103965-set-preferred-gpu-apps-windows-10-a.html). We're unsure if this affects *only* SPV3's haloce.exe or *any* haloce.exe.

## Windows 11
1. [Enable Hardware Accelerated GPU Scheduling](https://www.elevenforum.com/t/turn-on-or-off-hardware-accelerated-gpu-scheduling-in-windows-11.852/)
2. [Change Graphics Performance Preference](https://www.elevenforum.com/t/change-graphics-performance-preference-for-apps-in-windows-11.5675/)

## Windows 8.1, 8, 7, and older
There are no known tutorials for toggling GPU hardware acceleration on these older operating systems. Sorry :(

<br/>

```
```

<br/>

If all else fails, follow the troubleshooting outlined in Issue [#14](https://github.com/HaloSPV3/SPV3-Known-Issues/issues/14)

<br/>