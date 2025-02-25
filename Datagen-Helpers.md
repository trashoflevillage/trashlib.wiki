# Loot Tables
Below are methods that Trashlib adds that may help with the use of datagen.
If you wish to use these, extend `TrashsBlockLootTableProvider` rather than `FabricBlockLootTableProvider`.

| Method    | Explanation |
| -------- | ------- |
| addSlabDrops(block)  | Generates a loot table for a slab block.    |
| addOreDrops(block, item, min, max) | Generates a loot table for an ore block. The ore will drop `item` unless mined with silk touch. Automatically adds fortune bonuses.     |
| addOreDrops(block, item)    | Shorthand for `addOreDrops(block, item, 1, 1)`    |