This are the game's main settings that are commonly part of people's autoexec.

This page is a WIP.

# Download Settings & Security
* `cl_disablehtmlmotd 1` - Disables the webpage HTML add-on for Server MOTD's as they can contain annoyances and are vulnerable to browser exploits (e.g. protocol links).
* `cl_playerspraydisable 1` - Disable viewing player sprays.
* `cl_downloadfilter mapsonly` - When this value is changed from "all", you'll skip over server downloads that can massively increase join times, but it may break some server features. Downloads in descending order: "all", "nosounds", "mapsonly", or "none"

# Gameplay Preferences
* `hud_fastswitch 1` - Removes the HUD element that opens a weapon category bind is pressed, causing a delay Def. 0
* `hud_quickinfo 1` - Removes health and ammo counter near the crosshair, which causes clutter, and also isn't centered Def. 0
* `cl_autowepswitch 0` - prevents picking up weapons from the ground, aside from the bug when you pick up ammo for an empty weapon Def. 1
* `cl_defaultweapon weapon_frag` - Spawn holding throwable frag grenades instead of the SMG, as it's usually the best starting weapon when comboed with the Gravity Gun Def. "weapon_smg1"
* `cl_playermodel models/humans/group03/female_01.mdl` - Your preferred player model choice, when available. Bug: The game does not respect this setting
* `cl_ejectbrass 1` - Bullet weapons eject cases after fired Def. 1 [Re-enabled]

# Major Graphical Settings
* `mat_setvideomode 1920 1080 0` - Game resolution (X, Y, Window Mode Off/On Boolean)
* `mat_antialias 8` - Anti Aliasing Level (MSAA). Higher levels have a higher performance impact.
* `mat_forceaniso 16` - Anisotropic Filtering. Prevents noticeable texture warping. Has a high performance impact
* `mat_vsync 0` - Vsync; prevents screen tearing but negatively affects game input (especially mouse). Highly recommended to be disabled!
* `fps_max 300` - Maximum frame rate the game will render, if possible. This can affect mouse input Def. 300
* `mat_hdr_enabled 1` - HDR improves model visibility. 1 or 2 recommended
* `*mat_monitorgamma 2.2` - Sets gamma (overall brightness) level. "1.6" is the brightest possible without cheats Def. 2.2 [Note: mat_monitorgamma_tv_* commands are more flexible]

# Misc.
* `con_enable 1` - Enables the use of the developer console, if it wasn't set as a launch option Def. 0
* `cl_logofile "materials/vgui/logos/spray_name_here.vtf"` - Spray File [I think this is here due to HL2:DM forgetting it? Can't remember.]
* `cl_showpluginmessages 1` - Enable a server's plugin text on your screen. They usually are helpful, but they're getting annoying, either disable it via server settings or turn this setting off. Recommended enabled otherwise.
* `snd_mute_losefocus 1` - Disable game sound if minimised (Stops odd sound behaviours in Windows 10)