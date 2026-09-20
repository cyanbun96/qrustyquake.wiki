## Fixed in development version:

## Will attempt to fix:

Custom palettes for UI and world seem to be misbehaving

## Will NOT fix, probably:

Low performance on some modern maps (impossible to fix without a major engine redesign) (can be somewhat alleviated with "coarse occlusion" since 8607712) 

Multiple translucent surfaces on top of each other only display the closest one

Two very close surfaces might get drawn in a wrong order at a distance if one is a brush entity

Case-sensitivity in file systems causes files like Pak0.pak not to be found