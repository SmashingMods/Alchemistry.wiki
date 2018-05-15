To add or remove custom recipes please edit the custom.xml file that should be created in your config/alchemistry/ directory upon loading the mod for the first time. Support for arbitrary file names will likely be added in the future, but for now only custom.xml will work. **Currently there is only support for the Chemical Dissolver and Evaporator**

I would highly recommend using a more advanced text editor that properly validate the XML file.

I have tried to explain this clearly, but if you have any troubles with the recipes and would like help or think you have found a bug then don't be afraid to create an issue.

# Chemical Dissolver

## Add Recipes
    <?xml version="1.0" encoding="utf-8"?>
    <recipes>
    <recipe type="dissolver">
        <input>minecraft:stick</input>
        <output type="relative" rolls="3">
            <group probability="1">
                <item quantity="2">oxygen</item>
            </group>
            <group probability="1">
                <item>iron</item>
            </group>
        </output>
    </recipe>
    </recipes>

Results in a recipe like [this](https://imgur.com/a/LYtlEII)

### Output Groups
Each <group> tag signifies a unique group of outputs that will be outputted as one group. Often this will only contain one item, but the flexibility is there if you would like to bundle outputs.

### Rolls
This specifies the number of attempts at "rolling" the probability outputs per input. By default this number is 1, meaning that this parameter is **optional**. The default value which is sufficient for most cases, but once again the flexibility is there if you would like

### Output Items
Each <item> tag signifies the actual item that is being outputted when its outer group is selected. Currently only element names are allowed like in the above example, but this may change in the future.


### Output Type
If not specified, then the output type will be (type="relative") by default, thus it is an **optional** attribute. Relative probability in this case means that all the probabilities will be added up and then the probability of each output group will be determined by its probability divided by the total. In the example above, if the probabillity would have been 3 for oxygen and 2 for iron, then the group containing oxygen would have a 3/5, or 60% of outputting and the group containing iron would have a 2/5, or 40% chance of outputting.

The alternative is (type="absolute") meaning that the group probabilities are each an absolute percentage. In other words, if in this fragment below there is a 15% chance that two oxygen will be outputted and a 40% chance one iron will be outputted regardless of what happens with the oxygen

    <output type="absolute">
            <group probability="15">
                <item quantity="2">oxygen</item>
            </group>
            <group probability="40">
                <item>iron</item>
            </group>
        </output>

## Remove Recipes

Example:

    <?xml version="1.0" encoding="utf-8"?>
    <recipes>
    <recipe type="dissolver" action="remove">
        <input>minecraft:melon_block</input>
    </recipe>
    <recipe type="dissolver" action="remove">
        <input>logWood</input>
    </recipe>
</recipes>

Either item names like minecraft:melon_block or oreDict names like logWood will work fine as seen above


## Comprehensive Example

All of our additions and removals can go in the same file, so your finished file may look something like this

    <?xml version="1.0" encoding="utf-8"?>
    <recipes>
    <recipe type="dissolver" action="remove">
        <input>minecraft:melon_block</input>
    </recipe>
    <recipe type="dissolver" action="remove">
        <input>logWood</input>
    </recipe>
    <recipe type="dissolver">
        <input>minecraft:stick</input>
        <output type="relative" rolls="3">
            <group probability="1">
                <item quantity="2">oxygen</item>
            </group>
            <group probability="1">
                <item>iron</item>
            </group>
        </output>
    </recipe>
    </recipes>
