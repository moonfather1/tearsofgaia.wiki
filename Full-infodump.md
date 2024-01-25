asd aas as ad
asdasd
Obtaining gems
asdasdsd

| Item         | Price     | # In stock |
|--------------|-----------|------------|
| Juicy Apples | 1.99      | *7*        |
| Bananas      | **1.89**  | 5234       |

Not good enough for you?
Well then there are level 2 gems. Unless you turn them off in config file (they are allowed by default).
If you didn't turn them off, they are craftable (common crafting table).
Here's a list of what they do:

| gem:        | ![](https://raw.githubusercontent.com/moonfather1/tearsofgaia/forge1165/src/main/resources/assets/tearsofgaia/textures/items/earth.png)  Earth gem, level 2 |
|:------------|:----------|
| effect:     | increases the level of Soulbound enchantment (see next paragraph for details) |
| conditions: | item already has earth gem imbued; it can be level 2 as long as level of enchantment is less than three.      |
| notes:      | this gem can be applied multiple times increasing enchantment level up to a maximum of three. it can "refill" enchantment after its level drops. |

| gem          | ![](https://raw.githubusercontent.com/moonfather1/tearsofgaia/forge1165/src/main/resources/assets/tearsofgaia/textures/items/earth.png)  Earth gem, level 2     |
|:------------|:----------|
| effect:     | increases the level of Soulbound enchantment (see next paragraph for details) |
| conditions: | item already has earth gem imbued; it can be level 2 as long as level of enchantment is less than three.      |
| notes:      | this gem can be applied multiple times increasing enchantment level up to a maximum of three. it can "refill" enchantment after its level drops. |

| gem:             | ![](https://raw.githubusercontent.com/moonfather1/tearsofgaia/forge1165/src/main/resources/assets/tearsofgaia/textures/items/water.png)  Water gem, level 2     |
|:-----------------|:----------|
| effect:          | * increases level of all enchantments (including one granted by level 1 gem)
* removes all curses and repairs for half the damage |
| conditions:      | elemental item, water element, level 1 |
| developer's tip: | apply this after you have all the enchantments you can fit onto a tool - with a boost to enchantment levels plus permanently limited repair cost, you get a powerful tool that will last forever. |

| gem:             | ![](https://raw.githubusercontent.com/moonfather1/tearsofgaia/forge1165/src/main/resources/assets/tearsofgaia/textures/items/air.png)  Air gem, level 2     |
|:-----------------|:----------|
| effect:          | acts as totem of undying in case of player's demise. upon activation, item reverts to being a level 1 elemental item (meaning that another gem may be added. |
| conditions:      | elemental item, air element, level 1 |
| developer's tip: | totem effect works from many slots (armor slots, curios slots, hotbar, offhand), so if you have a bunch of totems, put a few of these gems onto belt, jewelry, shovel. you're risking extra totems if you find yourself in peril that ToU doesn't work in, that's up to you. |

| gem:             | ![](https://raw.githubusercontent.com/moonfather1/tearsofgaia/forge1165/src/main/resources/assets/tearsofgaia/textures/items/fire.png)  Fire gem, level 2     |
|:-----------------|:----------|
| effect:          | protects wearer from fire and lava damage, but item durability will drop noticeably every second. |
| conditions:      | elemental item, fire element, level 1 |
| note: | works as long as the item has more than 16 hp. so, for example, if the player has two armor pieces with fire element of level 2 and jumps 
into lava, durability of first armor piece will drop until it falls below 16hp. then, the second armor piece starts taking damage. once it drops below 16 durability points, player starts taking damage normally. |
| developer's tip: | you should have at least one armor piece with this gem's essence. while it will save you from short dips into lava, it doesn't grant permanent immunity - you have several seconds and then you're toast. if you fall into the lava sea and shores are far away, dive down and make a pillar upwards. |



## Enchantments
#### Soulbound
Makes an item stay with the player in case of demise. Upon revival, enchantment level is reduced by 1. Item can be anywhere in main inventory, armor slots or curios slots.

Normally obtained via earth gems. It can also be bought from librarians or looted or fished out; there is an option in config file to forbid book's appearance outside of gem mechanics.

#### Smith's triumph
Limits repair penalty on an anvil to 12 xp levels on enchantment level I, 4 levels on II and just one xp level on level III. That affects repairing and renaming but not adding new books.

Example:
Say you have an iron pickaxe (material doesn't matter, we'll just say "ingot" for the main material; substitute actual material). Put it into enchanting table or obtain enchantments in any other way (maybe it came with a few). Now, on an anvil, add a water gem. That adds a *Smith's Triumph I* and removes any curses. Now all repairs, even if you repair it a hundred times will cost no more than 12 xp levels if using one ingot (13 for two ingots, 14 for three). We can do better - add a level 2 water gem! That increases levels of all enchantments (fortune III->IV, unbreaking II->III) including Smith's triumph which is now level 2 and limits repairs to 4 xp levels. Forever. Not bad, you still need ingots and a bit of xp, but you can repair your pickaxe forever.

Smith's triumph III is available through trading with librarians or loot (can be forbidden in config). 

