## Fixed in development version:

Centerprint messages sometimes don't get printed entirely when they could've due to their length (fixed in e4601af)

Windows build crashes on resolutions with width >= 2048 (f3f9a25)

Mouse cursor doesn't show up after mg3 true ending when entering the menu, even if uimouse is on (5710ee2)

Emscripten build sometimes crashes with "SV_Physics: bad movetype 3" when trying to save (c29f0fb)

## Will attempt to fix:

## Will NOT fix, probably:

Low performance on some modern maps (impossible to fix without a major engine redesign) (can be somewhat alleviated with "coarse occlusion" since 8607712) 

Multiple translucent surfaces on top of each other only display the closest one

Two very close surfaces might get drawn in a wrong order at a distance if one is a brush entity

Case-sensitivity in file systems causes files like Pak0.pak not to be found