## Fixed in development version:

demo2 from LibreQuake (v0.09-beta) crashes the game (fixed in d09442b)

Multiple translucent surfaces on top of each other only display the closest one (fixed in 951e9b7)

Two very close surfaces might get drawn in a wrong order at a distance if one is a brush entity (fixed in 4c2b873)

Case-sensitivity in file systems causes files like Pak0.pak not to be found (fixed in 8bb1bbc)

## Will attempt to fix:

## Will NOT fix, probably:

Low performance on some modern maps (impossible to fix without a major engine redesign) (can be somewhat alleviated with "coarse occlusion" since 8607712)