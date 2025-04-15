<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSTarotvalue" title="A variable class representing a tarot card."><code>ABC.VARS.Tarot(value)</code></a></td> <td>A variable class representing a tarot card.</td></tr>
<tr><td><a href="#randomseed--tarot" title="Returns a random tarot card from those present in the pool."><code>:random(seed) : tarot</code></a></td> <td>Returns a random tarot card from those present in the pool.</td></tr>
<tr><td><a href="#spawnmodifiers--tarot" title="Spawns this tarot card, if there is space."><code>:spawn(modifiers?) : tarot</code></a></td> <td>Spawns this tarot card, if there is space.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Tarot(value)`
A variable class representing a tarot card.
- `value: string` - Key of the tarot card.
<br><br>

### `:random(seed) : tarot`
Returns a random tarot card from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `tarot: ABC.VARS.Tarot` - Randomly picked tarot card.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/protogen.lua)
<br><br>

### `:spawn(modifiers?) : tarot`
Spawns this tarot card, if there is space.
- `modifiers?: (ABC.VARS.Edition)[]` - A list of modifiers to aplly to the spawned tarot card, like edition.
- returns `tarot: SMODS.Consumable|nil` - The card that was created, nil if there was no space.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/protogen.lua)
<br><br>

