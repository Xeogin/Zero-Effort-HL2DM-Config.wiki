This are the game's main settings that are commonly part of people's autoexec.

# Download Settings & Security
* `cl_disablehtmlmotd 1` - Disables the webpage HTML add-on for Server MOTD's as they can contain annoyances and are vulnerable to browser exploits (e.g. protocol links).
* `cl_playerspraydisable 1` - Disable viewing player sprays.
* `cl_downloadfilter mapsonly` - When this value is changed from "all", you'll skip over server downloads that can massively increase join times, but it may break some server features. Downloads in descending order: "all", "nosounds", "mapsonly", or "none"

# Major Graphical Settings

## Base Settings
* `mat_setvideomode 1920 1080 0` - Game resolution (X, Y, Window Mode Off/On Boolean)
* `mat_antialias 8` - Anti Aliasing Level (MSAA). Higher levels have a higher performance impact.
* `mat_forceaniso 16` - Anisotropic Filtering. Prevents noticeable texture warping. Has a high performance impact

## Framerate Related
* `mat_vsync 0` - Vsync; prevents screen tearing but negatively affects game input (especially mouse). Disabling vsync is highly recommended!
* `fps_max 300` - Maximum frame rate the game will render, if possible. This can affect mouse input Def. 300

## HDR/Bloom
* `mat_hdr_enabled 1` - Enabling HDR generally improves model visibility
* `mat_hdr_level 2` - HDR can improve model in certain situations, but also introduces bloom
* `mat_bloom_scalefactor_scalar 0.2` - Adjusts bloom's strength (the post-processing effect that can make things appear overly bright); default is 1

## Gamma
Gamma is how bright the game is. Note that these commands only work when the game is in exclusive fullscreen mode; windowed, and [borderless fullscreen windowed](https://www.pcgamingwiki.com/wiki/Glossary:Borderless_fullscreen_windowed) mode will ignore these settings.

* `mat_monitorgamma 2.2` - Sets gamma (overall brightness) level. "1.6" is the brightest possible without cheats. Def. 2.2 [Note: mat_monitorgamma_tv_* is the same thing, but more flexible]

# Major Sound Settings
* `cl_ejectbrass 1` - Bullet weapons eject cases after fired. Disabled in the Community Patch to improve performance, but I find it improves weapon feedback
* `snd_mute_losefocus 1` - Disable game sound if minimised (Stops odd sound behaviours in Windows 10)

# Misc.
* `con_enable 1` - Enables the use of the developer console, if it wasn't set as a launch option Def. 0
* `cl_logofile "materials/vgui/logos/spray_name_here.vtf"` - Spray File; HL2:DM possibly forgets it between sessions?
* `cl_showpluginmessages 1` - Enable a server's plugin text on your screen. They usually are helpful, but they're getting annoying, either disable it via server settings or turn this setting off. Recommended enabled otherwise.