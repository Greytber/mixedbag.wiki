Mixedbag strives to be compatibile with other datapacks by following [Smithed's datapack conventions](https://docs.smithed.dev/conventions/).
Certain system in the datapack are designed to be able to handle additional compatibility on the side of other packs, such as:
- [[Mortar and Pestle]] recipes, which can be made following the [template](https://github.com/Greytber/mixedbag/blob/main/datapack/data/mixedbag/function/item/mortar/recipe/_template.mcfunction) and then added to the ``#mixedbag:item/mortar/recipe`` function tag.
- [[Pet Carrier]] entity handling - function can be added to the ``#mixedbag:item/pet_carrier/fix_entity`` function tag in order to fix custom entity's data/
<br>
Additionally, there is extra compatibility addes with certain other datapacks

# [Jake Build Tools](https://modrinth.com/datapack/jakes-build-tools)
---
The "Hammer" item is supported and works seamlessly with the [[Siphoning]] enchantment.

## [KS Enchantments](https://modrinth.com/datapack/ks-enchantments)
---
Both "Vein miner" and "Lumberjacks" are compatibility with and works seamlessly with the [[Siphoning]] enchantment.

## [Myriad](https://modrinth.com/datapack/myriad)
When Myriad is present, there are additional recipes for [[Mortar and Pestle]].

## [Survivor's Elegy](https://modrinth.com/datapack/survivors-elegy)
Copper Sickles are compatibile with SE's copper equipment oxidization, having proper textures and names.

## [SPiNDLE](https://modrinth.com/datapack/spindle)
Copper Cats and Wolves have their data fixed upon deploying (why would you store them in Pet Carrier though?)

## [Dungeons and Taverns](https://modrinth.com/datapack/dungeons-and-taverns)
Newly added enchantments are added to some structure's enchantment tag, allowing them to be a part of the loot!

### And... more? In the future?