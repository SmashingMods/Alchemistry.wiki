Basic [CraftTweaker](https://minecraft.curseforge.com/projects/crafttweaker) support is available for all machines as of v0.8.0. If you are struggling you can either leave an issue or ask for assistance on my [discord server](https://discord.gg/UhWQB8a)

***

### createElement

```
#loader alchemistry //This line is required when using createElement!

//mods.alchemistry.Util.createElement(int atomicNumber, String name, String abbreviation, int red, int green, int blue);
mods.alchemistry.Util.createElement(150,"vibranium","Vrb", 70, 90, 250);
mods.alchemistry.Util.createElement(151,"unobtanium","Uno",30,54,69);
```
* Please use lowercase names
* Pre-existing atomic numbers cannot be overwritten
* The '#loader alchemistry' line is required at the top of the file. This file can only be used to create elements and compounds, other recipes must be put in other files.
* NOTE: As of v1.0.2, The mod [Resource Loader](https://minecraft.curseforge.com/projects/resource-loader) must be used to include the image and model json for custom compounds (elements do not need this). If you would like to auto-generate these resources I have created a command-line JAR program [here](https://github.com/al132mc/alchemistry-resource-creator/releases) to do so.

***

### createCompound
```
#loader alchemistry //This line is required when using createCompound!

//mods.alchemistry.Util.createCompound(int meta, String name, int red, int green, int blue, Object[][] components);
mods.alchemistry.Util.createCompound(1000, "vibranium sufide", 20, 69, 185,
[["vibranium", 1],
 ["sulfur", 3]]);

mods.alchemistry.Util.createCompound(1001, "vibranium oxide",35, 140, 215,
[["vibranium", 
```
* Please use lowercase names
* The '#loader alchemistry' line is required at the top of the file. This file can only be used to create elements and compounds, other recipes must be put in other files.
* The components field requires each entry to be an array like so ["cellulose", 5], indicating the element/compound and it's quantity. String arguments are used here rather than itemstacks as a way to ensure that only elements/compounds are used.
* The meta field is required to ensure that your new compounds have an unchangeable identifier even when other compounds are created or removed. Each compound must have a unique meta value. At the time of this writing, the mod only uses the meta values from about 0 to 35, but I would start numbering your meta at 1000 (like seen above) or higher to ensure that your custom compounds never clash with Alchemistry's internal recipes


***

### get

Using `mods.alchemistry.Util.get(..)` is an convenient alternative to looking up the meta value for all elements and compounds, but the conventional way i.e. `<alchemistry:compound:17>` still works fine
```
//mods.alchemistry.Util.get(String name);
val strontiumCarbonate = mods.alchemistry.Util.get("strontium_carbonate");

val carbon = mods.alchemistry.Util.get("carbon");

```

***

### Evaporator
```
//mods.alchemistry.Evaporator.addRecipe(IItemStack output, ILiquidStack input);
mods.alchemistry.Evaporator.addRecipe(<minecraft:stone>,<liquid:lava>*250);

//mods.alchemistry.Evaporator.removeRecipe(ILiquidStack input); //Will work regardless of quantity
mods.alchemistry.Evaporator.removeRecipe(<liquid:milk>);

mods.alchemistry.Evaporator.removeAllRecipes();
```

***

### Atomizer
```
//mods.alchemistry.Atomizer.addRecipe(IItemStack output, ILiquidStack input);
mods.alchemistry.Atomizer.addRecipe(<minecraft:redstone>,<liquid:beryllium>*500);

//mods.alchemistry.Atomizer.removeRecipe(ILiquidStack input); //Will work regardless of quantity
mods.alchemistry.Atomizer.removeRecipe(<liquid:iron>);

mods.alchemistry.Atomizer.removeAllRecipes();
```

***

### Liquifier
```
//mods.alchemistry.Liquifier.addRecipe(ILiquidStack output, IItemStack input);
mods.alchemistry.Liquifier.addRecipe(<liquid:beryllium>*100,<alchemistry:element:5>);

//mods.alchemistry.Liquifier.removeRecipe(IItemStack input);

mods.alchemistry.Liquifier.removeAllRecipes();
```

***

### Chemical Combiner
(Supports [Game Stages](https://minecraft.curseforge.com/projects/game-stages))
```
//mods.alchemistry.Combiner.addRecipe(IItemStack output, IItemstack[] input);
mods.alchemistry.Combiner.addRecipe(<minecraft:redstone>,
    [<alchemistry:element:5>,<alchemistry:element:5>,null,
     <alchemistry:element:5>]);

//mods.alchemistry.Combiner.removeRecipe(IItemStack output);
mods.alchemistry.Combiner.removeRecipe(<minecraft:gold_ingot>);

mods.alchemistry.Combiner.removeAllRecipes();

//These 2 methods are available when game stages is present
mods.alchemistry.Combiner.addStagedRecipe(IItemStack output, IItemstack[] input, String stage);

//For existing recipes
mods.alchemistry.Combiner.setAsStaged(IItemStack output, String stage);

```

***

### Electrolyzer
```
//mods.alchemistry.Electrolyzer.addRecipe(ILiquidStack input, IItemStack electrolyte, int electrolyteConsumptionChance, IItemStack output1, IItemStack output2, @Nullable IItemStack output3, @Nullable int output3Chance, @Nullable IItemStack output4, @Nullable int output4Chance);
mods.alchemistry.Electrolyzer.addRecipe(<liquid:water>*400,<minecraft:stone>,10,<minecraft:ender_pearl>*2,<minecraft:sand>,null,0,null,0);

//mods.alchemistry.Electrolyzer.removeRecipe(ILiquidStack input, IItemStack electrolyte);
mods.alchemistry.Electrolyzer.removeRecipe(<liquid:water>*125,<alchemistry:compound:13>);

mods.alchemistry.Electrolyzer.removeAllRecipes();
```
***

### Dissolver
```
//mods.alchemistry.Dissolver.addRecipe(IIngredient input, boolean relativeProbability, int rolls, Object[][] probabilityGroups);
mods.alchemistry.Dissolver.addRecipe(<minecraft:dye:9>, false, 5,
[[10, <minecraft:stone>], 
 [20, <minecraft:sand>,<minecraft:iron_ore>]]);

//mods.alchemistry.Dissolver.removeRecipe(IIngredient input);
mods.alchemistry.Dissolver.removeRecipe(<minecraft:ender_pearl>);

mods.alchemistry.Dissolver.removeAllRecipes();
```

**To ease in the development of modifying existing dissolver recipes there is a command, simply _/dissolver_ that will fetch the crafttweaker recipe for the item that you are holding and copy it into your clipboard**

The probabilityGroups parameter refer to an array of arrays with an double followed by any # of itemstacks. The double refers to the probability for its group. Hopefully the example above makes this easier to understand

**If relative probability is true**, then each probability will be calculated based on the sum of all of the probabilities. In the example above that would mean there is a 33.3% chance of outputting stone each roll and a 66.6% chance of outputting a sand and an iron ore each roll. 

**If relative probability is false**, then these numbers are absolute percentages i.e. a 10% chance of outputting stone and a 20% chance of outputting sand and iron ore (regardless of whether or not stone was outputted). Floating-point probabilities are supported, so 4.5 would mean 4.5%