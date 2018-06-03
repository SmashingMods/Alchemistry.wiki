Example below of both adding and removing the same recipe, more thorough example to come


    <recipes>
    <recipe type="electrolyzer">
        <input quantity="100">lava</input>
        <electrolyte probability="20">logWood</electrolyte>
        <output>
            <item>minecraft:stone</item>
            <item>minecraft:coal</item>
        </output>
    </recipe>
    <recipe type="electrolyzer" action="remove">
        <input quantity="100">lava</input>
        <electrolyte>logWood</electrolyte>
    </recipe>
    </recipes>

