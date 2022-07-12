This are the game's main settings that are commonly part of people's autoexec.

This page is a WIP.

# Download Settings & Security
* **cl_disablehtmlmotd 1 -** Disables the webpage HTML add-on for Server MOTD's as they contain annoyances and are vulnerable to browser exploits. Def. 0
* **cl_playerspraydisable 1 -** Disable viewing player sprays Def. 0
* **cl_downloadfilter mapsonly -** Skips over server stuff that can massively increase join times Def. "all" [Choices: all/nosounds/mapsonly/none]

# Gameplay Preferences
* **hud_fastswitch 1 -** Removes the HUD element that opens a weapon category bind is pressed, causing a delay Def. 0
* **hud_quickinfo 1 -** Removes health and ammo counter near the crosshair, which causes clutter, and also isn't centered Def. 0
* **cl_autowepswitch 0 -** revents picking up weapons from the ground, aside from the bug when you pick up ammo for an empty weapon Def. 1
* **cl_defaultweapon weapon_frag -** Spawn holding grenades instead of the SMG Def. "weapon_smg1"
* **cl_playermodel models/humans/group03/female_01.mdl -** Your preferred player model choice, when available. Bug: The game does not respect this setting
* **cl_ejectbrass 1 -** Bullet weapons eject cases after fired Def. 1 [Re-enabled]

# Major Graphical Settings
* **mat_setvideomode 1920 1080 0 -** Game resolution (X, Y, Window Mode Off/On Boolean)
* **mat_antialias 8 -** Anti Aliasing (MSAA)
* **mat_forceaniso 16 -** Anisotropic Filtering
* **mat_vsync 0 -** Vsync; disabled due to affecting game (i.e. mouse) input
* **fps_max 300 -** Max game framerate; affects input Def. 300
* **mat_hdr_enabled -** HDR improves model visibility. 1 or 2 recommended
* **mat_monitorgamma 1.6** - Sets gamma to CRT value, the lowest (brightest) possible without cheats Def. 2.2 [mat_monitorgamma_tv_* commands are more flexible]

# Misc.
* **con_enable 1** - Enables console if it wasn't set as a launch option Def. 0
* **cl_logofile "materials/vgui/logos/spray_name_here.vtf" -** Spray File [I think this is here due to HL2:DM forgetting it? Can't remember.]
* **snd_mute_losefocus 1** - Disable game sound if minimalised (Stops odd sound behaviours in Windows 10)