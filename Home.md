## Fluid to Item Transformation
import should be `mods.fluidtransformtweaker.FluidToItem`

**Usage**  
`FluidToItem.transform(IItemStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume);`    

The `inputItem` ingredient can be a `IItemStack` or an `OreDictEntry`, the recipe will not be added if the ingredient
contains a `ILiquidStack`  

The default consume value for this method is `false`, so if you want the `inputItem` to be consumed when transforming the liquid you have to pass `true` to the method.

## Fluid to Fluid Transformation
import should be `mods.fluidtransformtweaker.FluidToFluid`  

**Usage**  
`FluidToFluid.transform(ILiquidStack output, ILiquidStack inputFluid, IIngredient inputItem, @Optional boolean consume);`    

The `inputItem` ingredient can be a `IItemStack` or an `OreDictEntry`, the recipe will not be added if the ingredient
contains a `ILiquidStack`  

The default consume value for this method is `true`, so if you don't want the `inputItem` to be consumed when transforming the liquid you have to pass `false` to the method.