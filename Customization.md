# Tags

A significant amount of Create: Soul Harvest's behavior is tag-driven and may be customized by a pack developer.

## Block Tags

`midas_can_convert` - Controls which blocks the Midas Core may convert into Gold Foam.

`flatten_can_crush` - Blocks terraforming spell effects are permitted to delete.
`flatten_can_generate` - Blocks terraforming spell effects are permitted to create.
`flatten_can_displace` - Blocks terraforming spell effects are permitted to move.

`consider_replaceable` - Blocks not strictly marked as replaceable that should, nonetheless, be considered so for various systems.
Contains blocks such as grass, ferns, small flowers, etc. by default.

`soul_bud_growth_blocks` - Soul Buds may grow on any block with this tag.

## Item Tags

`book_cover_ingredients` - Can be used as the 'book cover' item in Soul Book crafting.

`enhances_soul_yield` - When wielded as a weapon, increases soul accumulation in Soul Books by 50%.

#### Mob Drop Control
`grind_drop_forbidden` - May not be produced as mob loot by Create: Soul Harvest
`loot_token_only` - May only be acquired via Soul Token.
`enhanced_grind_drop_forbidden` - May not be acquired by standard or enhanced polyclay.
`standard_grind_drop_forbidden` - May not be acquired by standard polyclay.

## Fluid Tags

`bioslurry_like` - May be used in place of Bioslurry in recipes.

## Entity Type Tags
#### Mob Scan Override Tags
Arguably the most useful tags, these control generated mob drop data & override the automatic heuristics of the scan.

`t1_mob` - Marks an entity as being Tier 1.
`t2_mob` - Marks an entity as being Tier 2.
`t3_mob` - Marks an entity as being Tier 3.

`requires_low_kills` - Marks an entity as needing only 1 kill to attune a Soul Book.
`requires_medium_kills` - Marks an entity as needing 10 kills to attune a Soul Book.
`requires_high_kills` - Marks an entity as needing 25 kills to attune a Soul Book.

`soul_capture_forbidden` - Marks an entity as not capturable.
`soul_sampling_forbidden` - Excludes an entity from the normal mob drop sampling system.
Note that inclusion in this tag does not prevent the entity from being captured if there is another source for drop data.