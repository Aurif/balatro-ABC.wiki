<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#variablesvariables-string-stringnumberABCVAR" title="Defines joker's variable types and initial values."><code>:variables(variables: {[string]: string|number|ABC.VAR})</code></a></td> <td>Defines joker's variable types and initial values.</td></tr>
<tr><td><a href="#descriptiondescription-string" title="Sets joker's in-game description."><code>:description(description: string[])</code></a></td> <td>Sets joker's in-game description.</td></tr>
<tr><td><a href="#calculatecalculate-function" title="Defines the calculate function responsible for effects of the joker.&#10;See [Steamodded API](https://github.com/Steamodded/smods/wiki/calculate_functions) for more details on calculate functions."><code>:calculate(calculate: function)</code></a></td> <td>Defines the calculate function responsible for effects of the joker.</td></tr>
<tr><td><a href="#register" title="Actually creates the joker.&#10;Must be used at the end of very joker definition."><code>:register()</code></a></td> <td>Actually creates the joker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Rarities</h3></th></tr></thead>
<tbody>
<tr><td><a href="#rarity_common" title="Sets rarity of the joker to common.&#10;If no buy price was set, sets it randomly in range [3-5]."><code>:rarity_common()</code></a></td> <td>Sets rarity of the joker to <strong>common</strong>.</td></tr>
<tr><td><a href="#rarity_uncommon" title="Sets rarity of the joker to uncommon.&#10;If no buy price was set, sets it randomly in range [5-7]."><code>:rarity_uncommon()</code></a></td> <td>Sets rarity of the joker to <strong>uncommon</strong>.</td></tr>
<tr><td><a href="#rarity_rare" title="Sets rarity of the joker to rare.&#10;If no buy price was set, sets it randomly in range [8-10]."><code>:rarity_rare()</code></a></td> <td>Sets rarity of the joker to <strong>rare</strong>.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Notes</h3></th></tr></thead>
<tbody>
<tr><td><a href="#credit_original_artartist-string" title="Adds a note crediting the artist of the joker's original sprite."><code>:credit_original_art(artist: string)</code></a></td> <td>Adds a note crediting the artist of the joker's original sprite.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Debug functions</h3></th></tr></thead>
<tbody>
<tr><td><a href="#debug_force_in_shop" title="Forces the card to always appear in the shop for the price of 0.&#10;For debugging purposes only."><code>:debug_force_in_shop()</code></a></td> <td>Forces the card to always appear in the shop for the price of 0.</td></tr>
</tbody>
</table>

# Base

### `:variables(variables: {[string]: string|number|ABC.VAR})`
Defines joker's variable types and initial values.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
- `variables: {[string]: string|number|ABC.VAR}` - A dictionary, with keys being variable names, and values being their initial values. When dealing with variables that aren't numbers or strings it is <u>highly recommended</u> to use ABC's variable classes.
<br><br>

### `:description(description: string[])`
Sets joker's in-game description.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
- `description: string[]` - In-game description, with each list element being a new line. Variable values can be inserted by using `#variable_name#`.
<br><br>

### `:calculate(calculate: function)`
Defines the calculate function responsible for effects of the joker.\
See [Steamodded API](https://github.com/Steamodded/smods/wiki/calculate_functions) for more details on calculate functions.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
- `calculate: function` - The calculate function. First three parameters (`self`, `card`, `context`) correspond to the definitions from [Steamodded API](https://github.com/Steamodded/smods/wiki/calculate_functions). The fourth parameter is the CalculateUtil class provided by ABC.
<br><br>

### `:register()`
Actually creates the joker.\
Must be used at the end of very joker definition.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

# Rarities

### `:rarity_common()`
Sets rarity of the joker to **common**.\
If no buy price was set, sets it randomly in range [3-5].

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:rarity_uncommon()`
Sets rarity of the joker to **uncommon**.\
If no buy price was set, sets it randomly in range [5-7].
<br><br>

### `:rarity_rare()`
Sets rarity of the joker to **rare**.\
If no buy price was set, sets it randomly in range [8-10].

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

# Notes

### `:credit_original_art(artist: string)`
Adds a note crediting the artist of the joker's original sprite.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Evolutions/jokers/j_chart.lua)
- `artist: string` - Name of the artist to credit
<br><br>

# Debug functions

### `:debug_force_in_shop()`
Forces the card to always appear in the shop for the price of 0.\
For debugging purposes only.
<br><br>

