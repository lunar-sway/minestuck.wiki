As of Minestuck#128 (for 1.7.10), this mod got support for MineTweaker3. This page is only for describing the things added by this mod and how to use it, and not on how to use MineTweaker3 itself. The wiki for MineTweaker3 can be found [here](http://minetweaker3.powerofbytes.com/wiki/Main_Page).

## Alchemy
The alchemy class, found at `minestuck.Alchemy`, is used to register or remove grist recipes. There are a total of four methods to use.

`Alchemy.setCost(ItemStack item, String cost);`

`Alchemy.setOreDictCost(String name, String cost);`

`Alchemy.removeCost(ItemStack item);`

`Alchemy.removeOreDictCost(String name);`

Parameters used:

*item: An item stack that the cost is registered to. Only the item and metadata is used.

*name: An ore dictionary name that the cost is registered to.

*cost: A String with information about the cost of the item. The format is explained just below this.

### Grist cost format
The grist cost is made out of a string where each ammount of a certain grist type is separated by a ','. Each amount is written with the grist name first and then the amount.

For example, to make a grist set that represents 3 build grist and 5 amber grist, you need to type `"Build 3, Amber 5"`.

### Examples
To make a diamond cost 10 diamond and 8 zillium:

`minestuck.Alchemy.setCost(<minecraft:diamond>, "Diamond 10, Zillium 8");`

To make all types of stairs (included those added by other mods) cost 2 build and 3 artifact:

`minestuck.Alchemy.setOreDictCost("stairWood", "Build 2, Artifact 3");`

To make the colored dirt unalchemizeable:

`minestuck.Alchemy.removeCost(<Minestuck:coloredDirt:*>);`

## Combinations
Not yet written, expect it to be finished soon.