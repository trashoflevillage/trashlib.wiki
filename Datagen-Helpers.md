# Datagen Helpers
Below are methods that Trashlib adds that may help with the use of datagen.

## Loot Tables
If you wish to use these, extend `TrashlibBlockLootTableProvider` rather than `FabricBlockLootTableProvider`.

| Method    | Explanation |
| -------- | ------- |
| `addSlabDrops(block)`  | Generates a loot table for a slab block.    |
| `addOreDrops(block, item, min, max)` | Generates a loot table for an ore block. The ore will drop `item` unless mined with silk touch. Automatically adds fortune bonuses.     |
| `addOreDrops(block, item)`    | Shorthand for `addOreDrops(block, item, 1, 1)`    |

## Recipes
If you wish to use these, instantiate `TrashlibRecipeGenerator` instead of `RecipeGenerator.`

| Method    | Explanation |
| -------- | ------- |
| `offerSwordRecipe(output, material)` | Creates a sword recipe. |
| `offerPickaxeRecipe(output, material)` | Creates a pickaxe recipe. |
| `offerAxeRecipe(output, material)` | Creates an axe recipe. |
| `offerShovelRecipe(output, material)` | Creates a shovel recipe. |
| `offerHoeRecipe(output, material)` | Creates a hoe recipe. |
| `offerRecipesForToolset(output, sword, pickaxe, axe, shovel, hoe)` | Creates a recipe for a whole toolset. |
| `offerSmeltingAndBlasting(inputs, category, output, experience, cookingTime, group)` | Creates both a smelting and a blasting recipe. The blasting recipe will halve the cooking time. |
| `offerSmeltingAndSmoking(inputs, category, output, experience, cookingTime, group)` | Creates both a smelting and a smoking recipe. The blasting recipe will halve the cooking time. |