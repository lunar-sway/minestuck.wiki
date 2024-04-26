# Condition
A Condition is used to check whether something should be picked, relying on context. There is DeferredRegister of "minestuck:dialogue_condition" which means that it is possible to add new Condition with an addon. There are several subsets of Conditions: the default variety (uses both the npc and player entity for context), Npc specific (a Condition relying on only the npc for context), and List Condition.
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

***

# Trigger
A Trigger is extra code that activates once a response has been picked.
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