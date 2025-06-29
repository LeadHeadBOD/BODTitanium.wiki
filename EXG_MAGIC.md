`EXG_MAGIC` is currently defined as 1337. This is bad and should be changed, since 1337 in binary also contains the first bit, which corresponds to the total exclusion group.

`EXG_MAGIC` is applied to all dead characters, all potions and weapons when dropped by characters, to prevent issues with `TestHit` and disappearing items.