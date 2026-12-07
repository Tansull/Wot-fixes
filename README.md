# Wot-fixes
Wot fix
Seasonal Holidays 2026
To fix blurry graphics in World of Tanks, disable Dynamic Adjustment and lock your 3D render resolution to 100%. Because you are running the game on Linux via Lutris at 1920x1080—and the blur also affects your UI text—you will also need to check Wayland/desktop fractional scaling and Wine DPI settings.
1. In-Game Graphics Settings
Open Settings > Graphics and adjust these core options to eliminate rendering blur:

3D Render Resolution & Dynamic Adjustment. Uncheck Dynamic Adjustment and manually drag the 3D render resolution slider all the way up to 100%. When Dynamic Adjustment is active, the game dynamically lowers your internal resolution to maintain framerates, making everything look smeared.

Screen Resolution & Window Mode. Verify the resolution matches your monitor's native 1920x1080. Test switching between Fullscreen and Windowed (Borderless), as borderless mode on Linux compositors can sometimes stretch a lower-resolution buffer.

Interface Scaling. Under the Screen tab, set Interface Scaling to 1x instead of Auto, which can sometimes misread monitor DPI under Wine/Proton and blur UI text.
Anti-Aliasing & Motion Blur. Under the Details tab, turn Motion Blur Effect completely OFF. If tank edges still look soft, test changing Anti-Aliasing from TSSAA-HQ (which can cause temporal ghosting/softness at 1080p) to FXAA or Off.
You can review the official Wargaming Player Support Guide for exact menu locations.


Wargaming
2. Linux, Lutris & Display Fixes (For Blurry UI Text)
If the garage text and HUD icons are blurry alongside the 3D battle view, the issue is usually how your desktop environment or Wine handles scaling:
Check Desktop Fractional Scaling (KDE/GNOME). On Nobara Linux, if you have display scaling set above 100% (e.g., 125% or 150%) on Wayland, older X11/Wine windows are rendered at a lower resolution and upscaled by the compositor, making text fuzzy. In your desktop Display Configuration, ensure scaling is set to 100% (or set legacy X11 apps to "Apply scaling themselves" if using KDE Plasma).
Enable Gamescope in Lutris. Right-click World of Tanks in Lutris, open Configure > System options, and toggle on Enable Gamescope. Set both the Game Resolution and Output Resolution to 1920x1080 to force the game into a crisp, native-resolution container.
Adjust Wine DPI. Open Wine Configuration (winecfg) from the Lutris runner menu for the game, go to the Graphics tab, and confirm Screen resolution is set to 96
dpi.
