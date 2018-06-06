# Evaporator & Atomizer

The Evaporator and Atomizer use an identical custom recipe format. The examples below are for the evaporator, but they are exactly the same for the Atomizer except type="atomizer" instead

A more thorough explaination should be available in the future

    <recipes>

    <recipe type="evaporator">
        <input quantity="200">lava</input>
        <output quantity="2">hydrogen</output>
    </recipe>

    <recipe type="evaporator" action="remove">
        <input>water</input>
    </recipe>

    </recipes>