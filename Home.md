The `inputItem` ingredient in all of these methods can be a `IItemStack` or an `OreDictEntry`, the recipe will not be added if the ingredient contains a `ILiquidStack`  

## Fluid to Item Transformation
import should be `mods.inworldcrafting.FluidToItem`

**Usage**  
`FluidToItem.transform(IItemStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume);`    

The default consume value for this method is `false`, so if you want the `inputItem` to be consumed when transforming the liquid you have to pass `true` to the method.

## Fluid to Fluid Transformation
import should be `mods.inworldcrafting.FluidToFluid`  

**Usage**  
`FluidToFluid.transform(ILiquidStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume);`    

The default consume value for this method is `true`, so if you don't want the `inputItem` to be consumed when transforming the liquid you have to pass `false` to the method.

## Burning Items
import should be `mods.inworldcrafting.FireCrafting`  

**Usage**  
`FireCrafting.addRecipe(IItemStack output, IIngredient inputItem, @Optional int ticks);`  

The default number of ticks to create the output is `40` (2 seconds)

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