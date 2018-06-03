Example below, more thorough explanation to follow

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