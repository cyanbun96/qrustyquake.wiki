## Fixed in development version:

Dimension of the Past (2021) seems broken on aarch64 - the first door in e5m1 doesn't open (ended up being a much bigger issue on non-x86 architectures) (fixed in 5d7d97a)

Lit water is broken in Ritual (fixed in d2071e3)

Quake From Memory's e2m1 has broken lit water (fixed in e2542c5)

Emscripten build hangs when a modal message should appear (fixed in c576122)

## Will attempt to fix:

Emscripten build crashes with "SV_Physics: bad movetype 3" when trying to save

Centerprint messages sometimes don't get printed entirely when they could've due to their length

## Will NOT fix, probably:

Low performance on some modern maps (impossible to fix without a major engine redesign)

Multiple translucent surfaces on top of each other only display the closest one

Two very close surfaces might get drawn in a wrong order at a distance if one is a brush entity

Case-sensitivity in file systems causes files like Pak0.pak not to be found