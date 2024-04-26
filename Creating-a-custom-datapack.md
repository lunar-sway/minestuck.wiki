There are a lot of general resources available for creating datapacks. The information learned through more general guides remains relevant to datapacks focusing on Minestuck. As a result, some details such as datapack structure will be glossed over. The mod JEI is recommended to help visualize recipes, which will make it obvious if recipes you create have been a success. Some of the JEI addons may be suitable for visualizing other aspects of the datapack.
To see all of the existing data driven content that can be modified with a datapack, you can use a program like WinRAR or 7Zip to open the archive of a compiled Java file or alternatively you can explore through Github in the generated directory.

# RECIPES
In Minecraft, creating items is not hard coded and can be edited by datapacks so long as the creation of the item is determined through a recipe. Recipes are what are being used with crafting tables, furnaces, smithing tables, and beyond. As of late, many Minecraft mods have their own kinds of recipe types which makes it simple to add compatibility between mods, change gameplay, or rebalance a modpack. 

## Grist Cost recipe
This recipe type determines what kind of grist(s) and how much of a grist it will cost in order to create an item through alchemy. 
There are several powerful mechanics to Grist Cost recipes that can simplify datapack creation.

Here is a simple example of a Grist Cost recipe for beetroot seeds. One json file is made for each item that is given a grist cost, with the name of the file usually being the registry name of the item (`beetroot_seeds.json` in this example). However it doesn't have to be the registry name, it will only be important that the name be the same if you want to override the default recipe in which case the file must also have the "minestuck" namespace (creating a file at the following filepath would replace the recipe below with your own version without making a competing recipe: `minestuck/recipes/grist_costs/beetroot_seeds.json`). In this example, we see a list of elements in the "grist_cost" section alongside a number. It indicates which grist types it will cost and how much (beetroot seeds being worth 2 iodine grist and 2 rust grist). Each grist type + amount is separated by a comma with the last entry not having one.
```json
{
   "type": "minestuck:grist_cost",
   "grist_cost": {
     "minestuck:iodine": 2,
     "minestuck:rust": 2
   },
   "ingredient": {
     "item": "minecraft:beetroot_seeds"
   }
}
```

**Automated Grist Costs:**
A Grist Cost recipe can automatically be constructed for items if there is a recipe type to create said item using only other items which themselves have an established grist cost. A simple example is with iron ingots, where iron ingots have a grist cost of 9 rust grist. Since 9 iron nuggets can be made from 1 iron ingot, iron nuggets are automatically given a grist cost of 1 rust grist each. Similarly, a block of iron will cost 81 rust grist because 1 instance can be crafted from 9 ingots. Crafting is not the only recipe type which is automated and it is possible to add support for recipe types from other mods by creating a copy of grist_cost_generation_recipes.json. That file must be placed inside a folder named minestuck that is itself placed inside whatever namespace folder you pick (for Minestucks own data, the path is `minestuck/minestuck/grist_cost_generation_recipes.json`)
* crafting_shaped - default interpreter (crafting recipe)
* crafting_shapeless - default interpreter (crafting recipe)
* non_mirrored - default interpreter (crafting recipe)
* stonecutting - default interpreter
* smithing_transform - smithing interpreter
* smelting - cooking interpreter (1 tar grist is added to recipe)
* irradiating - cooking interpreter (1 uranium grist is added to recipe)

**Support of item tags**


**Source Grist Cost**
Source Grist cost recipe types are an alternative version of Grist Cost recipes that additionally can take in a source item to base a grist cost off of. It includes a section for one or more sources as well as a multiplier value and a section for additive grist values. It is great for providing a grist cost for an item based on one or more ingredients where there is no recipe for the conversion, or its impractical to rely on the recipe. As some examples, the grist cost of ores is equivalent to the average amount of the raw material dropped when the block is mined with the maximum fortune enchantment rounded up plus 4 build grist to account for the cost of the stone tag grist cost. Below is the salmon bucket Source Grist Cost recipe file. It has no added grist, meaning its grist cost is exactly equivalent to that of the salmon item plus the water bucket. The water bucket in turn has a Source Grist Cost recipe of a bucket with the addition of 1 cobalt grist to account for the cost of the added water.
```json
{
  "type": "minestuck:source_grist_cost",
  "grist_cost": {},
  "ingredient": {
    "item": "minecraft:salmon_bucket"
  },
  "sources": [
    "minecraft:salmon",
    "minecraft:water_bucket"
  ]
}
```

**Multiple grist costs and priority**
For a given item, multiple independent grist costs can be assigned. In an extreme theoretical example, an item could simultaneously have a grist cost given by default within Minestuck, a cost from a datapack, a cost from smelting, and a cost from a tag. In circumstances where there are multiple costs, Minestuck will only pick one as the version for use in game. It does this through a priority system and via cost. A recipe file will be prioritized over another if the priority value written down is higher. After that, it will try to choose the recipe with the most expensive cost as it has the best chance of remaining balanced (otherwise it could be repeatedly broken down and realchemized/recrafted for a net gain in grist). Below is a version of the stone tag grist cost recipe modified to include priority.

```json
{
  "type": "minestuck:grist_cost",
  "grist_cost": {
    "minestuck:build": 2
  },
  "ingredient": {
    "tag": "forge:stone"
  },
  "priority": 5
}
```

If priority is left unassigned in the recipe file, it is automatically given a priority value. The priority per recipe follows the idea that "Fewer matching items -> higher priority". It uses the following formula:
```
100 - (ingredient.getItems().length - 1) * 10
```
JEI will show all available grist costs.



## Combination recipe
This recipe type is used to create punched captchalogue cards that represent a specific item. The recipe file requires two items, which are combined together in an OR(||) operation or an AND(&&) operation. In game, the actual items are not used and instead the player has to deal with other objects that represent the item instead. Why? Homestuck reasons.
```json
{
  "type": "minestuck:combination",
  "input1": {
    "item": "minecraft:rail"
  },
  "input2": {
    "item": "minecraft:redstone_torch"
  },
  "mode": "and",
  "output": {
    "item": "minecraft:activator_rail"
  }
}
```

**OR (||) Combination recipe**
In-game, OR recipes work via Punch Designix. The Punch Designix takes a card, and punches it to result in a pattern that is representative of a registered item by typing in the items Captcha Code. If the card being punched was not yet punched, it just makes the item as expected but where the actual OR recipe occurs is when a punched card is punched again with a new Captcha Code. One item ingredient is represented for the recipe by the item encoded in the already punched card and the other item is represented by the present Captcha Code entered into the Punch Designix. If their combination does not result in a valid output, the recipe does not go through and the punched card preserves its existing item, otherwise the value is changed to represent the output item.

**AND (&&) Combination recipe**
In-game, AND recipes work via Totem Lathe. The Totem Lathe takes 1-2 punched cards and carves an uncarved dowel into a totem which can go on to represent an item for use in the Alchemiter. If there is just 1 punched card it encodes 1:1, but if there are 2 cards then an AND recipe occurs. Each punched card represents one of the item ingredients and the resulting totem represents the output. If their combination does not result in a valid output, the recipe does not go through and the dowel remains uncarved. An already carved dowel cannot be used.

**Intellibeam Laserstation Tag - Unreadable**
The item tag with id `minestuck:unreadable` determines which items need to be read by the Intellibeam in order for the Captcha Code to be readable. Adding this to a datapack allows for additional gating of items and is useful for modpack balancing.



## Grist Cost recipe interpreter



***

# LOOT TABLES

There's a number of loot tables that Minestuck introduces which can be modified with datapacks, including lotus flower drops and stock for consort stores. You can find the ids for various loot tables introduced by Minestuck [here](https://github.com/lunar-sway/minestuck/blob/1.20.1/src/main/java/com/mraof/minestuck/item/loot/MSLootTables.java).

## Land loot chest
The loot that shows up on any given Land is dynamic, and is essentially 3 loot tables combined together. All 3 loot tables share certain named loot pools and contribute in an additive fashion. As of writing this, there is only one Land loot table combo used, called "medium_basic". If more types are added, the associated filepath may change. Because they are each done independently, it makes it easy to create loot for newly made Lands or finetune. As an example they all have the pool called "weapons". If the General table only has an entry in the pool for an iron sword, the relevant Title table only has one for a katana, and the relevant Terrain table only has one for a chainsaw, then if the weapon pool is rolled once then one of those three weapons will end up getting picked. They all essentially are entries into the same pool! The relative chance of any of them getting picked will depend on weight and rarity same as it does for vanilla loot tables.

1. General: The loot table whose contents show up in all Lands. Its the only table to date (as of writing) that makes use of the "rare" or "supplies" pools. Can be found in the namespace for Minestuck in the filepath `loot_tables/chests/medium_basic.json`
2. Title Land Type: Loot table specific to the Title Land Type. Title Land Types include Land Types such as Frogs, Clockwork, or Towers. Can be found in the namespace for Minestuck in the filepath `loot_tables/chests/medium_basic/title/minestuck/`
3. Terrain Land Type: Loot table specific to the Terrain Land Type. Terrain Land Types include Land Types such as Frost, Heat, or Rainbow. Can be found in the namespace for Minestuck in the filepath `loot_tables/chests/medium_basic/terrain/minestuck/`



***

# GENERATION

## Adding to biome


## Land Type Extensions

Land type extensions can be used to add certain worldgen features, carvers and mob spawns to lands based on land types and biomes.
Extensions to a land type goes into one datapack file based on the land type that they are for, being `<land-type-namespace>/minestuck/land_type_extension/terrain/<land-type-path>.json` for terrain land types, or `<land-type-namespace>/minestuck/land_type_extension/title/<land-type-path>.json` for title land types.

For example, any extensions for the frost land type goes into `minestuck/minestuck/land_type_extension/terrain/frost.json`.

In the data file, each extension is represented by a json object. The extensions goes into lists under different names depending on the type of extension:
```json
{
  "features": [
    ...
  ],
  "carvers": [
    ...
  ],
  "mob_spawns": [
    ...
  ]
}
```

Common among all types of extensions is a list of land biome types which the extension will apply to. At the time of writing, the possible biome types are `"normal"`, `"rough"` and `"ocean"`, however more types are expected to be added in the future.

An example of an extension file with a feature extension:
```json
{
  "features": [
    {
      "step": "surface_structures",
      "feature": "minecraft:delta",
      "biome_types": [ "rough" ]
    }
  ]
}
```
The `"feature"` data can either refer to a placed feature by name or contain a placed feature directly.

An example of an extension file with a carver extension:
```json
{
  "carvers": [
    {
      "step": "air",
      "carver": "minecraft:canyon",
      "biome_types": [ "normal", "rough", "ocean" ]
    }
  ]
}
```
Here too, the `"carver"` data can either reference a configured carver or contain a configured carver directly.

An example of an extension file with a mob spawn extension:
```json
{
  "mob_spawns": [
    {
      "category": "monster",
      "spawner_data": {
        "type": "minecraft:zombie_piglin",
        "weight": 5,
        "minCount": 1,
        "maxCount": 3
      },
      "biome_types": [ "normal" ]
    }
  ]
}
```

***

# MISCELLANEOUS

## Custom Dialogue

As of version 1.20.1-1.12.0.0, dialogue is data driven. This means that the words and functionality of existing dialogue can be changed and new dialogues can be created. As of last updating this, consorts and carapacians have dialogue. Npcs which support dialogue will store their current dialogue option in their nbt as the resource path to a corresponding json file. The easiest way to manipulate this is with the /set_dialogue command which will list all available json files. The resource path mentioned to  and data/[datapack_namespace]/minestuck/selectable_dialogue/. Minestuck's consort dialogue is stored at data/minestuck/minestuck/dialogue/consort/.

### Dialogue

A dialogue json file contains the messages that the npc will say alongside any possible responses the player can make. The path to dialogue follows this format: `data/[datapack_namespace]/minestuck/dialogue/`. Minestuck's consort dialogue for example is at `data/minestuck/minestuck/dialogue/consort/`.

This is the contents of a dialogue file
- Node
    - Message: A DialogueMessage object
    - Responses: An optional member containing a list of Response objects
        - Message: A DialogueMessage object
        - Triggers: An optional member containing a list of Trigger objects
        - Condition: An optional member containing a Condition object
        - Next Dialogue Path: An optional member containing the resource path of the dialogue that should show up once the response is picked
        - Hide If Failed: An optional boolean that determines whether the response should show up in the dialogue if the Condition is failed. By default it is true. When false the button with the response message will still show up but it will be grayed out and non-selectable
        - Fail Tooltip: An optional member containing translatable text describing why a Response cannot be picked while its button is hovered over and hide_if_failed is set to false
    - Description: An optional member containing translatable text
    - Animation: An optional member containing the resource path for the animation of the npc
    - GUI: An optional member containing the resource path for the texture of the GUI background image, the default value is minestuck:textures/gui/generic_extra_large.png


DialogueMessage: A DialogueMessage object contains a key and arguments, or alternatively just the resource path of the translatable text the npc says
- Key: Resource path of the translatable text the npc says
- Arguments: A list of Arguments. These are context specific components that replace a "%s" usage in the translated text. Arguments are ordered and sequential, so if there are several "%s" in the message, it will read through the arguments starting from the top in order to replace each one
    - player_name_land: Player username associated with the Land dimension the npc originated from. If that information cannot be found, it is replaced with "Player name"
    - land_name: The name of the Land the npc originated from. If that information cannot be found, it is replaced with "Land name"
    - land_title: The Class and Aspect of the player associated with the Land dimension the npc originated from. If that information cannot be found, it is replaced with "Player title"
    - land_class: The Class of the player associated with the Land dimension the npc originated from. If that information cannot be found, it is replaced with "Player class"
    - land_aspect: The Aspect of the player associated with the Land dimension the npc originated from. If that information cannot be found, it is replaced with "Player aspect"
    - land_denizen: The Denizen associated with the Land dimension the npc originated from. If that information cannot be found, it is replaced with "Denizen"
    - entity_sound: An onomatopoeia associated with the npc. If that information cannot be found, it is replaced with the translatable text of "[entity].sound"
    - entity_sound: An alternative onomatopoeia associated with the npc. If that information cannot be found, it is replaced with the translatable text of "[entity].sound.2"
    - entity_type: The name of the npc's entity type.
    - entity_types: The plural form of entity_type. If that information cannot be found, it is replaced with the translatable path of "[entity].plural"
    - player_title: The Class and Aspect of the player in the conversation. If that information cannot be found, it is replaced with just the name of the player.

Condition: A Condition is used to check whether something should be picked, relying on context. There is DeferredRegister of "minestuck:dialogue_condition" which means that it is possible to add new Condition with an addon. There are several subsets of Conditions: the default variety (uses both the npc and player entity for context), Npc specific (a Condition relying on only the npc for context), and List Condition.
- always_true: Always true when tested
- first_time_generating: Npc specific condition which checks the "has_generated" boolean within the npc's "dialogue" data
- is_consort: Npc specific condition which is true if the npc is a consort
- is_carapacian: Npc specific condition which is true if the npc is a carapacian
- is_entity_type: Npc specific condition which is true if the npc matches the specified entity type registry name
    - entity_type: entity type registry name
- is_any_land: Npc specific condition which is true if the npc is in a Land dimension
- in_terrain_land_type: Npc specific condition which is true if the npc is in a Land of the specified Terrain Land Type
    - land_type: terrain land type registry name
- in_terrain_land_type_tag: Npc specific condition which is true if the npc is in a Land contained in a specified Tag of Terrain Land Type
    - land_type_tag: terrain land type tag
- in_title_land_type: Title variant of in_terrain_land_type
    - land_type: title land type registry name
- in_terrain_land_type_tag: Title variant of in_terrain_land_type_tag
    - land_type_tag: title land type tag
- at_or_above_y: Npc specific condition which is true if the npc is at or above a specified y value
    - y: double value for minimum height

Trigger: A Trigger is extra code that activates once a response has been picked.
- set_dialogue: Gives the npc the new base dialogue it was provided. The next time the npc is interacted with, they will use the new dialogue
    - new_path: resource location of the new path
- set_dialogue_from_list: Same as set_dialogue but allows multiple options which can be picked from at random
    - new_paths: list of resource locations
- set_random_dialogue: Similar to set_dialogue, but provides a random dialogue from selectable dialogue
- open_consort_merchant_gui: Opens up a consort merchant gui
    - loot_table: resource location of the loot table the consort should generate stock using
    - merchant_type: enum of the consort merchant type, important for displaying the correct textures
- command: Executes a minecraft command with the player as the source
    - command: string of the command to run. does not need to start with "/" but can
- take_item: Takes 1 or more of a specific item from the players inventory if an item stack with a minimum size of the specific amount can be found
    - item: registry name of item
    - amount: optional integer determining how many to take
- give_item: basically the inverse of take_item
- give_from_loot_table: Generates items from a loot table and drops them at the players location
    - loot_table: resource location of the loot table
- add_consort_reputation: Increases or decreases the consort reputation for the consorts home dimension by the specified amount
    - reputation: integer of the specified amount (can be a negative)
- add_boondollars: Adds or deducts boondollars from the players porkhollow. Will do nothing if the player has not Entered or doesn't have enough to deduct
    - boondollars: integer of the specified amount (can be a negative)
- explode: if the npc is a consort, a 1 second timer will commence at the end of which the consort will explode

### Selectable Dialogue

This is a separate file from the dialogues. While a dialogue compatible npc can be manually coded to have any dialogue, some (consorts) will pick what they will use at random from a list of selectable dialogue. The path to selectable dialogue follows this format: `data/[datapack_namespace]/minestuck/selectable_dialogue/`.


## Boondollar prices