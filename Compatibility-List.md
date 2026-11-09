This list is intended to give players a general overview of how well they should expect Qrusty Quake to perform with various mods.

To be added to this table with performance and visual ratings higher than zero, the map/mod has to be completed without any major sequence skips, but not necessarily to 100% kills/secrets.
If a mod includes secret levels or additional maps, they need to be considered in the rating too.

The ratings are as follows:

### Type
Is it a mod or a single custom map?
Mods get a single rating with the worst-performing map defining the scores. If a mod is rated 1/3 in performance or visuals but includes many different maps it might still be playable for the most part.

### Title
Full map/mod title.

### Performance
Evaluated on a modern x86_64 machine at 640x480 resolution.

3/3: Perfectly smooth 60+ FPS throughout

2/3: Smooth enough, with some sections dropping below 60, but no lower than 20-30 FPS on average

1/3: Playable, but very laggy at times (10-20 FPS)

0/3: Unplayable: single-digit FPS

### Visuals
Assuming the settings for liquid alpha, mipmap rebuilding, and others are tuned appropriately.
Separate from "crustiness", see below.

3/3: No visual bugs or glitches of any kind

2/3: Barely noticeable visual glitches that don't impact gameplay

1/3: Moderate visual glitches that degrade gameplay experience

0/3: Major visual glitches that make the map/mod unplayable
### Crustiness
Since Qrusty Quake is based on the original 1996 rendering engine, a lot of the visuals might not match the look modern map/mod developers intended when testing on a hardware-accelerated port.
Visual artifacts that contribute to this score include:
- Banding in textures/lighting
- Fog graininess
- Unfiltered textures resulting in excessive pixelation
- Alias model warping
- Low color-depth skyboxes
- Limited palette leading to further graininess

A high rating here does not necessarily imply a bad experience, just a very "qrusty" one.

### Comment
If only a single map or section of a mod is causing issues, it will be mentioned here.

### Version
Only engine version itself for major releases, or version and last 7 characters of the commit hash for development versions.

### Reporter
Name of the tester.

# Qrusty Quake Mod Compatibility List

| Type | Title | Prf | Vis | Crs | Comment | Version | Reporter |
|:--|:--|:--|:--|:--|:--|:--|:--|
| Mod | Quake (id1) | 3/3 | 3/3 | 0/3 | | 0.8.2 | CyanBun96 |
| Mod | Quake (2021) | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Scourge of Armagon (2021) | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Dissolution of Eternity (2021) | 3/3 | 3/3 | 0/3 | The maps are identical to the 1997 version, calling "resurrect" with new weapons causes an error (fixed in 2e81932) | 0.8.1 | CyanBun96 |
| Mod | Dimension of the Past (2021) | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Dimension of the Machine | 2/3 | 2/3 | 1/3 | Launch horde maps manually | 0.8.1 | CyanBun96 |
| Mod | Dawn of the Machine | 1/3 | 2/3 | 1/3 | Keep r_coarseocclusion on to help with performance in some bigger areas | 0.9.0 | CyanBun96 |
| Mod | Ter Shibboleth: Drake Redux | 0/3 | 0/3 | 3/3 | Unplayable | 0.8.1 | CyanBun96 |
| Mod | Quake64 | 3/3 | 3/3 | 2/3 | Support added in e7fe031, though it doesn't really look right | 0.9.0 e7fe031 | CyanBun96 |
| Map | Slip Tripping (markiesm1) | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Arcane Dimensions (1.81) | 2/3 | 2/3 | 1/3 | Custom HUDs switching (bound to 'h' by default) is sometimes broken after a level change (AD bug, type "cmd csqcping" in console to fix) | 0.8.1 | CyanBun96 |
| Mod | Underdark Overbright (1.1) | 3/3 | 2/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Solid Colors Jam | 2/3 | 2/3 | 3/3 | Rocket ammo box texture is broken (fixed in d3a84c0) | 0.8.1 | CyanBun96 |
| Mod | Meat Jam | 0/3 | 1/3 | 2/3 | meat_comfybythefire and meat_zbidou72 are unplayable, the other maps are laggy but playable to various degrees | 0.8.1 | CyanBun96 |
| Mod | Honey | 3/3 | 3/3 | 1/3 | | 0.8.1 | CyanBun96 |
| Mod | The Altar of Storms | 3/3 | 2/3 | 1/3 | Some of the "fog" commands seem to be broken | 0.8.1 | CyanBun96 |
| Map | Beyond Belief (in one map) | 3/3 | 3/3 | 0/3 | The original episode is also assumed to work fine | 0.8.1 | CyanBun96 |
| Mod | Rubicon 2 | 3/3 | 2/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | The Punishment Due | 3/3 | 3/3 | 1/3 | | 0.8.1 | CyanBun96 |
| Mod | The Marcher Fortress | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Func Map Jam 9 - Contract Revoked / Knave theme | 3/3 | 2/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Coffee Quake | 3/3 | 0/3 | 0/3 | e3m12_ww2 straight up doesn't render on WinQuake forks. All other maps work fine | 0.8.1 | CyanBun96 |
| Mod | Xmas Jam 2018 | 0/3 | 2/3 | 1/3 | xmasjam2018_spipper is unplayable. All other maps work fine | 0.8.1 | CyanBun96 |
| Map | Corrosive Eternity | 0/3 | --- | --- | Unplayable | 0.8.1 | CyanBun96 |
| Map | Solomon's Tower (The Pentagonal Seal) | 3/3 | 3/3 | 1/3 | | 0.8.1 | CyanBun96 |
| Map | November-Schlacht (vanisch013) | 3/3 | 3/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Map | Dimension of the Fused | 3/3 | 2/3 | 0/3 | | 0.8.1 | CyanBun96 |
| Mod | Ritual | 3/3 | 3/3 | 0/3 | | 0.8.2 d2071e3 | CyanBun96 |
| Mod | Coppertone Summer Jam 2 v1.2 | 0/3 | 1/3 | 2/3 | ctsj2_radiatoryang is unplayable, other maps are mostly fine | 0.8.1 | CyanBun96 |
| Mod | In Name Only Jam | 0/3 | 0/3 | 2/3 | parts of ino_naitelveni stop rendering randomly, other maps are playable | 0.8.1 | CyanBun96 |
| Mod | Quake 30th Anniversary "Quickie #2" Speedmapping Jam! | 3/3 | 3/3 | 0/3 | 64u_tango has a sky that can only be loaded since a541e14 | 0.8.1 3db8475 | CyanBun96 |
| Mod | Quake Brutalist Jam III | 0/3 | 0/3 | 2/3 | qbj3_radiatoryang is totally unplayable, qbj3_zbidou72 is almost unplayable too, qbj3_cyn only loads from the start map on case-sensitive systems since 146e20f | 0.8.1 | CyanBun96 |
| Mod | Raven Keep | 0/3 | 0/3 | 3/3 | | 0.8.1 | CyanBun96 |
| Map | Azure Anesthetics | 3/3 | 3/3 | 0/3 | Both maps work without issues | 0.8.2 | CyanBun96 |
| Mod | Liminal Spaces Jam | 3/3 | 3/3 | 2/3 | | 0.8.2 f17f4a6 | CyanBun96 |
| Mod | Quake From Memory | 3/3 | 3/3 | 0/3 | | 0.8.2 c09c797 | CyanBun96 |
| Mod | Re:Paint (season1) | 3/3 | 3/3 | 0/3 | | 0.8.2 c09c797 | CyanBun96 |
| Mod | Map-Center's Quake 30th Anniversary Jam | 2/3 | 2/3 | 1/3 | | 0.8.2 c09c797 | CyanBun96 |
| Map | The Scorched City | 2/3 | 3/3 | 0/3 | | 0.8.2 c09c797 | CyanBun96 |
| Mod | The Scrapped Dimension | 3/3 | 3/3 | 0/3 | | 0.8.2 2b78057 | CyanBun96 |
| Mod | Quake 30th Anniversary Limits Jam | 3/3 | 3/3 | 0/3 | | 0.8.3 | CyanBun96 |
| Mod | Quake 30th Anniversary 1024 Jam | 1/3 | 2/3 | 1/3 | | 0.8.3 | CyanBun96 |
| Mod | Bestiary Jam | 3/3 | 3/3 | 1/3 | Requires "sv_protocol 999", which is default since 12eb9fe | 0.8.3 | CyanBun96 |
| Mod | Tremor | 3/3 | 3/3 | 0/3 | | 0.8.3 | CyanBun96 |
| Mod | SM229 - Six Textures #3 | 3/3 | 3/3 | 2/3 | | 0.9.0 | CyanBun96 |
| Mod | Realm of Dissonance | 3/3 | 3/3 | 0/3 | | 0.9.0 | CyanBun96 |
| Mod | The Circulation of Shadows | 3/3 | 2/3 | 1/3 | | 0.9.0 15ab457 | CyanBun96 |
| Mod | Explore Jam 2 | 3/3 | 2/3 | 1/3 | | 0.9.0 741b385 | CyanBun96 |
| Mod | Retro Jam 6 - Egyptian theme | 3/3 | 3/3 | 1/3 | retrojam6_danzadan works since 0fd6581. Set "rebuild mipmaps" to ON to avoid some broken fullbright textures | 0.9.0 0fd6581 | CyanBun96 |
| Mod | Rooftops Jam | 0/3 | --- | --- | Some maps are playable, a sizeable portion is not, with <10 FPS being common | 0.9.0 | CyanBun96 |
| Map | Imhotep's Legacy | 2/3 | 2/3 | 1/3 | | 0.9.0 f472153 | CyanBun96 |
| Map | 37th Relic Retrieval | 3/3 | 3/3 | 0/3 | | 0.9.0 f472153 | CyanBun96 |
| Map | Sanguine Sanctum | 3/3 | 3/3 | 0/3 | | 0.9.0 f472153 | CyanBun96 |
| Map | A Verdant Dawn | 2/3 | 3/3 | 0/3 | | 0.9.0 f472153 | CyanBun96 |
| Map | The Purifier | 3/3 | 3/3 | 0/3 | The Vore model included in pak0.pak appears to be corrupt, causing crashes with r_lerpmodels 1. Replacing it with shalrath.mdl from id1's pak1.pak fixes the crash (fixed in-engine in 12049dc) | 0.9.0 f472153 | CyanBun96 |
| Mod | Alkaline 1.2 | 0/3 | --- | --- | alk_corrupt is practically unplayable due to performance, plenty of other maps are fine | 0.9.0 f472153 | CyanBun96 |
| Map | Day of the Lords | 3/3 | 3/3 | 0/3 | | 0.9.0 f472153 | CyanBun96 |
| Map | Dead Memories | 3/3 | 3/3 | 0/3 | | 0.9.0 5ae5d5e | CyanBun96 |
| Map | Oozing Blasphemy | 2/3 | 3/3 | 1/3 | | 0.9.0 5ae5d5e | CyanBun96 |
| Mod | LibreQuake (v0.09-beta) | 3/3 | 2/3 | 1/3 | Full version not out at the time of review | 0.9.0 8383539 | CyanBun96 |
| Mod | Immortal | 1/3 | 2/3 | 2/3 | | 0.9.0 06f6fbc | CyanBun96 |