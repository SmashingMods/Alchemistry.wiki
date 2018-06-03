Example below of adding a recipe and removing a recipe, more thorough explanation to come

    <recipes>
    <recipe type="combiner">
        <input>
            <item key="A" quantity="5">iron</item>
            <item key="B" quantity="5">rubidium</item>
            <row>ABA</row>
            <row>BAB</row>
            <row>A A</row>
        </input>
        <output>
            <item>minecraft:stick</item>
        </output>
    </recipe>
    <recipe type="combiner" action="remove">
        <input>
            <item key="A" quantity="5">iron</item>
            <item key="B" quantity="5">rubidium</item>
            <row>ABA</row>
            <row>BAB</row>
            <row>A A</row>
        </input>
    </recipe>
    </recipes>