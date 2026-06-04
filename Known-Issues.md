## Fixed in development version:

Dimension of the Past (2021) seems broken on aarch64 - the first door in e5m1 doesn't open (ended up being a much bigger issue on non-x86 architectures) (5d7d97a)

## Will attempt to fix:

Some case-sensitivity "file not found" can be actually be avoided tying most likely variations of the file name

## Will NOT fix, probably:

Low performance on some modern maps (impossible to fix without a major engine redesign)

Multiple translucent surfaces on top of each other only display the closest one

Two very close surfaces might get drawn in a wrong order at a distance if one is a brush entity

Case-sensitivity in file systems causes files like Pak0.pak not to be found