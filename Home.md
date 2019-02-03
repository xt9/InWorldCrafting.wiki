# Examples
Creates lava by dropping 4x of any logWood into cryotheum.  
`mods.inworldcrafting.FluidToFluid.transform(<liquid:lava>, <liquid:cryotheum>, <ore:logWood> * 4);`
***
Creates Treated Wood by dropping 4 pieces of Birch Planks in Creosote.
`mods.inworldcrafting.FluidToItem.transform(<immersiveengineering:treated_wood>, <liquid:creosote>, <minecraft:planks:2>);`
***
Creates a Water Bottle by dropping a Glass Bottle in Water, consumes the Water sourceblock.  
`mods.inworldcrafting.FluidToItem.transform(<minecraft:potion>.withTag({Potion: "minecraft:water"}), <liquid:water>, <minecraft:glass_bottle>, true);`
***
Create Steel 15% of the time when ingotIron dropped in the world is hit by an Explosion.  
`mods.inworldcrafting.ExplosionCrafting.explodeItemRecipe(<ore:ingotSteel>.firstItem, <ore:ingotIron>, 15);`
***
Create 8 sticks 75% of the time when Acacia Planks placed in the world is hit by an Explosion.
`mods.inworldcrafting.ExplosionCrafting.explodeBlockRecipe(<minecraft:stick> * 8, <minecraft:planks:4>, 75);`
***
Create a Block of Charcoal when 4 pieces of logWood has burned for 60 ticks.
`mods.inworldcrafting.FireCrafting.addRecipe(<thermalfoundation:storage_resource>, <ore:logWood> * 4, 60);`
## Behaviour overlap blacklist
[Current blacklist](https://github.com/xt9/InWorldCrafting/blob/master/src/main/java/xt9/inworldcrafting/common/util/ModClashInfo.java#L23)  

  
Some mods dont use a custom `EntityItem` to do their In-world crafting, for example Extra Utilities Demon Ingots can be crafted even if you have added a recipe that uses `Gold Ingots` to **InWorldCrafting**. However they are still added to the blacklist for awareness.  
### Ignoring the blacklist
Add a recipe that uses FireCrafting and ignores the modblacklist. If Deep Mob Learning was loaded this would normally fail since it uses `<deepmoblearning:glitch_fragment>` for crafting Glitch Infused Ingots, but adding the `false` parameter to the end of the method call ignores the blacklist check.  

`mods.inworldcrafting.FireCrafting.addRecipe(<minecraft:diamond>, <deepmoblearning:glitch_fragment>, 40, false);`  

Blacklists are not done for Explosion recipes since they are generally compatible with other mods.
*** 
# Documentation

The `inputItem` ingredient in all of these methods can be a `IItemStack` or an `OreDictEntry`, the recipe will not be added if the ingredient contains a `ILiquidStack`  

## Fluid to Item Transformation
import should be `mods.inworldcrafting.FluidToItem`

**Usage**  
`FluidToItem.transform(IItemStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume, @Optional boolean blacklistCheck);`    

The default consume value for this method is `true`, so if you don't want the `inputItem` to be consumed when transforming the liquid you have to pass `false` as the 4th paramater to the method.  

If you want to disable the blacklist check you pass `false` as the 5th paramater.

## Fluid to Fluid Transformation
import should be `mods.inworldcrafting.FluidToFluid`  

**Usage**  
`FluidToFluid.transform(ILiquidStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume, @Optional boolean blacklistCheck);`    

The default consume value for this method is `true`, so if you don't want the `inputItem` to be consumed when transforming the liquid you have to pass `false` as the 4th paramater to the method.  

If you want to disable the blacklist check you pass `false` as the 5th paramater.

## Burning Items
import should be `mods.inworldcrafting.FireCrafting`  

**Usage**  
`FireCrafting.addRecipe(IItemStack output, IIngredient inputItem, @Optional int ticks, @Optional boolean blacklistCheck);`  

The default number of ticks to create the output is `40` (2 seconds)  

If you want to disable the blacklist check you pass `false` as the 4rd paramater.

## Exploding Items/Blocks
import should be `mods.inworldcrafting.ExplosionCrafting`  

### Exploding items
**Usage**  
`ExplosionCrafting.explodeItemRecipe(IItemStack output, IIngredient inputItem, @Optional int survicechance);`

Survivechance sets the chance for how likely the recipe is to be successful. Default value is `100`%  

### Exploding Blocks
**Usage**  
`ExplosionCrafting.explodeBlockRecipe(IItemStack output, IItemStack blockStack, @Optional int itemSpawnChance);`

`blockStack` should be a `Block` in its stackform.  It will compare against metadata.
`itemSpawnChance` sets the chance for how likely the block is to spawn the output when the block is destroyed by an explosion. Default value is `100`%  
