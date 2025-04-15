<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSRarityvalue" title="A variable class representing a rarity."><code>ABC.VARS.Rarity(value)</code></a></td> <td>A variable class representing a rarity.</td></tr>
<tr><td><a href="#randomseed--rarity" title="Returns a random joker rarity from those present in the shop pool.&#10;All rarities are equally likely to be chosen."><code>:random(seed) : rarity</code></a></td> <td>Returns a random joker rarity from those present in the shop pool.</td></tr>
<tr><td><a href="#random_jokerseed--joker" title="Returns a random joker from this rarity."><code>:random_joker(seed) : joker</code></a></td> <td>Returns a random joker from this rarity.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Rarity(value)`
A variable class representing a rarity.
- `value: string` - Key of the rarity.
<br><br>

### `:random(seed) : rarity`
Returns a random joker rarity from those present in the shop pool.
All rarities are equally likely to be chosen.
- `seed: number` - Seed to use for rng.
- returns `rarity: ABC.VARS.Rarity` - Randomly picked rarity.
<br><br>

### `:random_joker(seed) : joker`
Returns a random joker from this rarity.
- `seed: number` - Seed to use for rng.
- returns `joker: ABC.VARS.Joker` - Randomly picked joker.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/placeholder_joker.lua)
<br><br>

