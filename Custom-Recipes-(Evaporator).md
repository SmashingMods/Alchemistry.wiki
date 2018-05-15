To add or remove custom recipes please edit the custom.xml file that should be created in your config/alchemistry/ directory upon loading the mod for the first time. Support for arbitrary file names will likely be added in the future, but for now only custom.xml will work. **Currently there is only support for the Chemical Dissolver and Evaporator**

I would highly recommend using a more advanced text editor that properly validate the XML file.

I have tried to explain this clearly, but if you have any troubles with the recipes and would like help or think you have found a bug then don't be afraid to create an issue.

# Evaporator

Examples below. A more thorough explaination should be available in the future

    <?xml version="1.0" encoding="utf-8"?>
    <recipes>

    <recipe type="evaporator">
        <input quantity="200">lava</input>
        <output>
            <item quantity="2">hydrogen</item>
        </output>
    </recipe>

    <recipe type="evaporator" action="remove">
        <input>water</input>
    </recipe>

    </recipes>