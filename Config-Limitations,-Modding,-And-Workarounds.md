# Moddable
These settings can be tweaked with mods by being installed into the "custom" (`steamapps\common\Half-Life 2 Deathmatch\hl2mp\custom`) folder.

Please note that the more complicated client tweaks may be disabled by the server's `sv_pure` settings.
## HUDS
Lets you tweak your HUD to your liking, and to get crosshairs that are more visible than the default!

A program called HPH (by Pred) can be used to build, and customise your HUD using a GUI easily, even offline! [Download (GameBanana)](https://gamebanana.com/mods/345189)

Anyway, custom HUDs are very rarely disabled, so mod away!

### Common Full HUDs

* SMod - [Link Goes Here]

### Common HUD Crosshairs

### Nate's Crosshairs - [Download (HL2DM University Archive)](https://university.hl2dm.community/Nates%20xhairs.zip)
Replaces the default crosshair for all weapons; follow the instructions in the archive to install.

![nate_crosshair_preview](https://user-images.githubusercontent.com/20581038/180844769-0016249e-36e1-4748-b521-ae36c972da84.png)

### HPH HUD Crosshairs - [Download (Discord File, Direct Link)](https://cdn.discordapp.com/attachments/655918333371088897/1001182702516580372/HPH_HUD_Crosshairs.ttf)
Has a large variety of crosshairs, but must be set per weapon (setting crosshairs per weapon and/or outlines will cause a minor flicking glitch - see if it bothers you).

![image](https://user-images.githubusercontent.com/20581038/180839836-94673ae8-ff7f-4f83-b044-7225fb8d1202.png)

### TF2 HUD Crosshairs - [GitHub Page](https://github.com/Hypnootize/TF2-HUD-Crosshairs)

Combines a bunch of common Team Fortress 2 HUD crosshairs into one font file. While intended for TF2, these will work in HL2:DM as well.

![image](https://raw.githubusercontent.com/Hypnootize/TF2-Hud-Crosshairs/master/crosshairs/TF2Crosshairs.png)

#### Weapon Scripts Folder

Pre-compiled vanilla weapon scripts folder, with a font fix for the SLAM, Stunstick, and weapon_cubemap scripts (cheat; impulse 81). [Download (Discord, Direct Link)](https://cdn.discordapp.com/attachments/655918333371088897/1001195645484400680/HL2DM_Vanilla_Fixed_Weapon_Scripts.7z)

In the case the link goes down, do the following. The default weapon scripts folder is found grouped in `Half-Life 2 Deathmatch\hl2mp\hl2mp_pak_dir.vpk`; you'll need to create a `scripts` folder in `Half-Life 2 Deathmatch\hl2mp\custom\hud_file_name_here`, and copy all weapon_*.txt files into it.

## Brightskins
Makes players and common player items highlighted in a single, always bright colour. Does not currently support team modes.

[Download (GameBanana)](https://gamebanana.com/mods/383819)

## Viewmodel Size

Weapon models can be tweaked client-side with mods. For example, [removing them entirely (GameBanana)](https://gamebanana.com/mods/375037).

I don't know of any good weapon model packs yet, but I'll link them here when I find them.

# Tweakable With Server Plugins
Some of these are technically accessible in game, but require the server to allow the console commands to use them (as they've been labelled as a cheat by Valve).
## Field of View (FOV)

Can _technically_ be forced by [setting a custom resolution in your graphic's vendors' control panel](https://www.pcgamingwiki.com/wiki/Team_Fortress_2#Field_of_view_.28FOV.29), but can be used to see through walls, so most of the community considers it a cheat.

High FOVs start to cause issues around 110 FOV @ 16:9 Aspect Ratio.

## Misc.

* Autohop - Can _technically_ be macroed with AutoHotKey (or peripheral-specific software), but may be a ban issue for server admins (I don't believe VAC will trigger on this, but I wouldn't risk it).
* Hitsounds and/or Killsounds - This game was released 5 years after Quake 3; it should have been in the game in the first place!