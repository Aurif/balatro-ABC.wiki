<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCJokername" title="Starts definition of a new joker.&#10;Must be ended with :register() to have any effect. Sprites for the joker must be placed in assets/1x/j_<mod_prefix>_<name>.png and assets/2x/j_<mod_prefix>_<name>.png (so, if joker's name is &quot;Checkered Joker&quot; and mod's prefix is &quot;ari_rand&quot;, the path will be assets/1x/j_ari_rand_checkered_joker.png)."><code>ABC.Joker(name)</code></a></td> <td>Starts definition of a new joker.</td></tr>
<tr><td><a href="#variablesvariables" title="Defines joker's variable types and initial values."><code>:variables(variables)</code></a></td> <td>Defines joker's variable types and initial values.</td></tr>
<tr><td><a href="#descriptiondescription" title="Sets joker's in-game description."><code>:description(description)</code></a></td> <td>Sets joker's in-game description.</td></tr>
<tr><td><a href="#calculatecalculate" title="Defines the calculate function responsible for effects of the joker.&#10;See Steamodded API for more details on calculate functions."><code>:calculate(calculate)</code></a></td> <td>Defines the calculate function responsible for effects of the joker.</td></tr>
<tr><td><a href="#register" title="Actually creates the joker.&#10;Must be used at the end of very joker definition."><code>:register()</code></a></td> <td>Actually creates the joker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Rarities</h3></th></tr></thead>
<tbody>
<tr><td><a href="#rarity_common" title="Sets rarity of the joker to common.&#10;If no buy price was set, sets it randomly in range [3-5]."><code>:rarity_common()</code></a></td> <td>Sets rarity of the joker to <strong>common</strong>.</td></tr>
<tr><td><a href="#rarity_uncommon" title="Sets rarity of the joker to uncommon.&#10;If no buy price was set, sets it randomly in range [5-7]."><code>:rarity_uncommon()</code></a></td> <td>Sets rarity of the joker to <strong>uncommon</strong>.</td></tr>
<tr><td><a href="#rarity_rare" title="Sets rarity of the joker to rare.&#10;If no buy price was set, sets it randomly in range [8-10]."><code>:rarity_rare()</code></a></td> <td>Sets rarity of the joker to <strong>rare</strong>.</td></tr>
<tr><td><a href="#rarity_legendary" title="Sets rarity of the joker to legendary.&#10;Legendary jokers require a two-part sprite.&#10;Automatically sets the default buy price and unlock condition."><code>:rarity_legendary()</code></a></td> <td>Sets rarity of the joker to <strong>legendary</strong>.</td></tr>
<tr><td><a href="#rarity_epicdowngrade_to_rare" title="Sets rarity of the joker to epic.&#10;Automatically sets the default buy price."><code>:rarity_epic(downgrade_to_rare?)</code></a></td> <td>Sets rarity of the joker to <strong>epic</strong>.</td></tr>
<tr><td><a href="#rarity_exoticdowngrade_to_legendary" title="Sets rarity of the joker to exotic.&#10;Exotic jokers require a two-part sprite.&#10;Automatically sets the default buy price."><code>:rarity_exotic(downgrade_to_legendary?)</code></a></td> <td>Sets rarity of the joker to <strong>exotic</strong>.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Compatibility flags</h3></th></tr></thead>
<tbody>
<tr><td><a href="#incompat_blueprint" title="Marks this joker as incompatible with blueprint-like jokers.&#10;Will affect the behaviour of CalculateUtil triggers."><code>:incompat_blueprint()</code></a></td> <td>Marks this joker as incompatible with blueprint-like jokers.</td></tr>
<tr><td><a href="#incompat_eternal" title="Prevents this joker from getting the eternal sticker."><code>:incompat_eternal()</code></a></td> <td>Prevents this joker from getting the eternal sticker.</td></tr>
<tr><td><a href="#incompat_perishable" title="Prevents this joker from getting the perishable sticker."><code>:incompat_perishable()</code></a></td> <td>Prevents this joker from getting the perishable sticker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Customization</h3></th></tr></thead>
<tbody>
<tr><td><a href="#costcost" title="Sets the purchase cost of the joker.&#10;Overwrites the default cost from rarity."><code>:cost(cost)</code></a></td> <td>Sets the purchase cost of the joker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Advanced</h3></th></tr></thead>
<tbody>
<tr><td><a href="#unlock_conditiondescription-variables-check_for_unlock" title="Makes the Joker require unlocking and defines the unlock condition."><code>:unlock_condition(description, variables, check_for_unlock)</code></a></td> <td>Makes the Joker require unlocking and defines the unlock condition.</td></tr>
<tr><td><a href="#keynew_key" title="Overwrites joker key with a custom one.&#10;(Useful for avoiding conflicting keys.)"><code>:key(new_key)</code></a></td> <td>Overwrites joker key with a custom one.</td></tr>
<tr><td><a href="#depends_ondependencies" title="Adds other mods as dependency for this joker.&#10;(Joker won't be created if those mods aren't present.)"><code>:depends_on(dependencies)</code></a></td> <td>Adds other mods as dependency for this joker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Notes</h3></th></tr></thead>
<tbody>
<tr><td><a href="#credit_artartist" title="Adds a note crediting the artist of the joker's sprite."><code>:credit_art(artist)</code></a></td> <td>Adds a note crediting the artist of the joker's sprite.</td></tr>
<tr><td><a href="#credit_original_artartist" title="Adds a note crediting the artist of the joker's original sprite (in case of derived sprites)."><code>:credit_original_art(artist)</code></a></td> <td>Adds a note crediting the artist of the joker's original sprite (in case of derived sprites).</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Debug functions</h3></th></tr></thead>
<tbody>
<tr><td><a href="#debug_force_in_shop" title="Forces the card to always appear in the shop for the price of 0.&#10;For debugging purposes only."><code>:debug_force_in_shop()</code></a></td> <td>Forces the card to always appear in the shop for the price of 0.</td></tr>
<tr><td><a href="#debug_reset_unlock" title="Resets the unlock and discovery state whenever profile is loaded.&#10;For debugging purposes only."><code>:debug_reset_unlock()</code></a></td> <td>Resets the unlock and discovery state whenever profile is loaded.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Last resort functions</h3></th></tr></thead>
<tbody>
<tr><td><a href="#raw_setkey-value" title="Directly sets value of given property.&#10;Should only be used if given functionality is missing in ABC. When using, please report a feature request for the missing functionality."><code>:raw_set(key, value)</code></a></td> <td>Directly sets value of given property.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.Joker(name)`
Starts definition of a new joker.\
Must be ended with `:register()` to have any effect. Sprites for the joker must be placed in `assets/1x/j_<mod_prefix>_<name>.png` and `assets/2x/j_<mod_prefix>_<name>.png` (so, if joker's name is "Checkered Joker" and mod's prefix is "ari_rand", the path will be `assets/1x/j_ari_rand_checkered_joker.png`).
- `name: string` - In-game name of the joker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:variables(variables)`
Defines joker's variable types and initial values.
- `variables: {[string]: string|number|ABC.VAR}` - A dictionary, with keys being variable names, and values being their initial values. When dealing with variables that aren't numbers or strings it is <u>highly recommended</u> to use ABC's variable classes.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

### `:description(description)`
Sets joker's in-game description.
- `description: string[]` - In-game description, with each list element being a new line. Variable values can be inserted by using `#variable_name#`.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

### `:calculate(calculate)`
Defines the calculate function responsible for effects of the joker.\
See [Steamodded API](https://github.com/Steamodded/smods/wiki/calculate_functions) for more details on calculate functions.
- `calculate: fun(self, card, context, ABCU: ABC.CalculateUtilJoker): any` - The calculate function. First three parameters (`self`, `card`, `context`) correspond to the definitions from [Steamodded API](https://github.com/Steamodded/smods/wiki/calculate_functions). The fourth parameter is the [CalculateUtil class](https://github.com/Aurif/balatro-ABC/wiki/CalculateUtil) provided by ABC.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

### `:register()`
Actually creates the joker.\
Must be used at the end of very joker definition.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

<h1 align="middle">Rarities</h1>

### `:rarity_common()`
Sets rarity of the joker to **common**.\
If no buy price was set, sets it randomly in range [3-5].

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:rarity_uncommon()`
Sets rarity of the joker to **uncommon**.\
If no buy price was set, sets it randomly in range [5-7].

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/many_jokers.lua)
<br><br>

### `:rarity_rare()`
Sets rarity of the joker to **rare**.\
If no buy price was set, sets it randomly in range [8-10].

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

### `:rarity_legendary()`
Sets rarity of the joker to **legendary**.\
Legendary jokers require a two-part sprite.\
Automatically sets the default buy price and unlock condition.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/rainbow_joker.lua)
<br><br>

### `:rarity_epic(downgrade_to_rare?)`
Sets rarity of the joker to **epic**.\
Automatically sets the default buy price.
- `downgrade_to_rare?: boolean` - Determines behaviour when [Cryptid](https://github.com/MathIsFun0/Cryptid) is not installed. If true, will instead become a rare card, if false, won't be registered at all. True by default.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/protogen.lua)
<br><br>

### `:rarity_exotic(downgrade_to_legendary?)`
Sets rarity of the joker to **exotic**.\
Exotic jokers require a two-part sprite.\
Automatically sets the default buy price.
- `downgrade_to_legendary?: boolean` - Determines behaviour when [Cryptid](https://github.com/MathIsFun0/Cryptid) is not installed. If true, will instead become a legendary card, if false, won't be registered at all. False by default.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/emicare_camera.lua)
<br><br>

<h1 align="middle">Compatibility flags</h1>

### `:incompat_blueprint()`
Marks this joker as incompatible with blueprint-like jokers.\
Will affect the behaviour of [CalculateUtil](https://github.com/Aurif/balatro-ABC/wiki/CalculateUtil) triggers.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:incompat_eternal()`
Prevents this joker from getting the eternal sticker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/placeholder_joker.lua)
<br><br>

### `:incompat_perishable()`
Prevents this joker from getting the perishable sticker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/buffering_joker.lua)
<br><br>

<h1 align="middle">Customization</h1>

### `:cost(cost)`
Sets the purchase cost of the joker.\
Overwrites the default cost from rarity.
- `cost: number` - Cost of the joker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/free_joker.lua)
<br><br>

<h1 align="middle">Advanced</h1>

### `:unlock_condition(description, variables, check_for_unlock)`
Makes the Joker require unlocking and defines the unlock condition.
- `description: string[]` - In-game description of the unlock condition, with each list element being a new line. Has analogical structure to [joker description](https://github.com/Aurif/balatro-ABC/wiki/Joker#descriptiondescription).
- `variables: {[string]: string|number|ABC.VAR}` - Variables to use for the unlock condition, mostly useful for localization. Has analogical structure to [joker variables](https://github.com/Aurif/balatro-ABC/wiki/Joker#variablesvariables).
- `check_for_unlock: fun(self, args, ABCU: ABC.CalculateUtilUnlock): nil|boolean` - The check_for_unlock function. If this function returns `true`, the card will become unlocked. The second parameter (`args`) is the context of the check, the third (`ABCU`) is the [CalculateUtil](https://github.com/Aurif/balatro-ABC/wiki/CalculateUtil) with variables provided earlier.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:key(new_key)`
Overwrites joker key with a custom one.\
(Useful for avoiding conflicting keys.)
- `new_key: string` - Key to use for the joker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house_alternative.lua)
<br><br>

### `:depends_on(dependencies)`
Adds other mods as dependency for this joker.\
(Joker won't be created if those mods aren't present.)
- `dependencies: string[]` - List of mod ids to set as dependencies.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

<h1 align="middle">Notes</h1>

### `:credit_art(artist)`
Adds a note crediting the artist of the joker's sprite.
- `artist: string` - Name of the artist to credit

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/protogen.lua)
<br><br>

### `:credit_original_art(artist)`
Adds a note crediting the artist of the joker's original sprite (in case of derived sprites).
- `artist: string` - Name of the artist to credit

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Evolutions/jokers/j_chart.lua)
<br><br>

<h1 align="middle">Debug functions</h1>

### `:debug_force_in_shop()`
Forces the card to always appear in the shop for the price of 0.\
For debugging purposes only.
<br><br>

### `:debug_reset_unlock()`
Resets the unlock and discovery state whenever profile is loaded.\
For debugging purposes only.
<br><br>

<h1 align="middle">Last resort functions</h1>

### `:raw_set(key, value)`
Directly sets value of given property.\
Should only be used if given functionality is missing in ABC. When using, please [report a feature request for the missing functionality](https://github.com/Aurif/balatro-ABC/issues).
- `key: string` - Key of the property to set.
- `value: any` - Value to set the property to.
<br><br>

