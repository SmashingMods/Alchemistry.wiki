Basic [CraftTweaker](https://minecraft.curseforge.com/projects/crafttweaker) support is available for all machines as of v0.8.0. If you are struggling you can either leave an issue or ask for assistance on my [discord server](https://discord.gg/UhWQB8a)

### Util

using `mods.alchemistry.Util.get(..)` is an convenient alternative to looking up the meta value for all elements and compounds, but the conventional way i.e. `<alchemistry:compound:17>` still works fine
```
//mods.alchemistry.Util.get(String name);
val strontiumCarbonate = mods.alchemistry.Util.get("strontium_carbonate");

val carbon = mods.alchemistry.Util.get("carbon");

```
### Evaporator
```
//mods.alchemistry.Evaporator.addRecipe(IItemStack output, ILiquidStack input);
mods.alchemistry.Evaporator.addRecipe(<minecraft:stone>,<liquid:lava>*250);

//mods.alchemistry.Evaporator.removeRecipe(ILiquidStack input); //Will work regardless of quantity
mods.alchemistry.Evaporator.removeRecipe(<liquid:milk>);
```

### Atomizer
```
//mods.alchemistry.Atomizer.addRecipe(IItemStack output, ILiquidStack input);
mods.alchemistry.Atomizer.addRecipe(<minecraft:redstone>,<liquid:beryllium>*500);

//mods.alchemistry.Atomizer.removeRecipe(ILiquidStack input); //Will work regardless of quantity
mods.alchemistry.Atomizer.removeRecipe(<liquid:iron>);
```

### Liquifier
```
//mods.alchemistry.Liquifier.addRecipe(ILiquidStack output, IItemStack input);
mods.alchemistry.Liquifier.addRecipe(<liquid:beryllium>*100,<alchemistry:element:5>);

//mods.alchemistry.Liquifier.removeRecipe(IItemStack input);
```

### Chemical Combiner
```
//mods.alchemistry.Combiner.addRecipe(IItemStack output, IItemstack[] input);
mods.alchemistry.Combiner.addRecipe(<minecraft:redstone>,
    [<alchemistry:element:5>,<alchemistry:element:5>,null,
     <alchemistry:element:5>]);

//mods.alchemistry.Combiner.removeRecipe(IItemStack output);
mods.alchemistry.Combiner.removeRecipe(<minecraft:gold_ingot>);
```
### Electrolyzer
```
//mods.alchemistry.Electrolyzer.addRecipe(ILiquidStack input, IItemStack electrolyte, int electrolyteConsumptionChance, IItemStack output1, IItemStack output2, @Nullable IItemStack output3, @Nullable int output3Chance, @Nullable IItemStack output4, @Nullable int output4Chance);
mods.alchemistry.Electrolyzer.addRecipe(<liquid:water>*400,<minecraft:stone>,10,<minecraft:ender_pearl>*2,<minecraft:sand>,null,0,null,0);

//mods.alchemistry.Electrolyzer.removeRecipe(ILiquidStack input, IItemStack electrolyte);
mods.alchemistry.Electrolyzer.removeRecipe(<liquid:water>*125,<alchemistry:compound:13>);
```

### Dissolver
```
//mods.alchemistry.Dissolver.addRecipe(IIngredient input, boolean relativeProbability, int rolls, Object[][] probabilityGroups);
mods.alchemistry.Dissolver.addRecipe(<minecraft:dye:9>, false, 5,
[[10, <minecraft:stone>], 
 [20, <minecraft:sand>,<minecraft:iron_ore>]]);

//mods.alchemistry.Dissolver.removeRecipe(IIngredient input);
mods.alchemistry.Dissolver.removeRecipe(<minecraft:ender_pearl>);
```

The probabilityGroups parameter refer to an array of arrays with an int followed by any # of itemstacks. The int refers to the probability for its group. Hopefully the example above makes this easier to understand

If relative probability is true, then each probability will be calculated based on the sum of all of the probabilities. In the example above that would mean there is a 33.3% chance of outputting stone each roll and a 66.6% chance of outputting a sand and an iron ore each roll. If relative probability is false, then these numbers are absolute percentages i.e. a 10% chance of outputting stone and a 20% chance of outputting sand and iron ore (regardless of whether or not stone was outputted).