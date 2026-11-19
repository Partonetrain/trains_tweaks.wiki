# About the SpawnsWith feature

If the SpawnsWith feature and "Generic Mob Tables" option are enabled, mobs in the [`trains_tweaks:rolls_generic_equipment` tag](https://github.com/Partonetrain/trains_tweaks/blob/1.21.1/common/src/main/resources/data/trains_tweaks/tags/entity_type/rolls_generic_equipment.json) will roll the [`trains_tweaks:equipment/generic` loot table](https://github.com/Partonetrain/trains_tweaks/blob/1.21.1/common/src/main/resources/data/trains_tweaks/loot_table/equipment/generic.json) after spawning.
From here, equipment that is rolled will be equipped on the mob. The loot table is rolled with the [local difficulty](https://minecraft.wiki/w/Difficulty#Regional_difficulty) where the mob is spawning as the luck value, making it possible for different rates on different difficulties (using "bonus_rolls" and "quality" fields).

Additionally, you can define equipment tables for a specific mob by placing an equipment loot table at `trains_tweaks:equipment/namespace/entityid_*`, where `*` is either `main_hand`, `off_hand`, or `armor`.
Mainhand and offhand tables should only ever roll up to one item each, while armor tables should only ever roll up to 4.
Some examples can be found [here](https://github.com/Partonetrain/trains_tweaks/tree/1.21.1/common/src/main/resources/data/trains_tweaks/loot_table/equipment/minecraft). These too are rolled with local difficulty passed as luck.
I tried to make the default ones 1:1 with vanilla, but with loot tables inherently not being as flexible as code, they may end up giving different results.

## Caveats
- The drop chance of **all** items generated when any SpawnsWith equipment table is not defined in the table, but rather the config file.
- The Carved Pumpkin/Jack-o-Lantern helmet spawns on Halloween happen before equipment tables are rolled, and as such could be overwritten.
- Enchantments can be defined in generic or specific loot tables, but by default the vanilla code that uses the `minecraft:on_mob_spawn_equipment` enchantment tag runs. This can be disabled with the "Populate Enchantments" option in SpawnsWith config, though.
- Mobs that pick up items will still drop picked up items 100% of the time.