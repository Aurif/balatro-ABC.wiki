<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSSealvalue" title="A variable class representing a seal."><code>ABC.VARS.Seal(value)</code></a></td> <td>A variable class representing a seal.</td></tr>
<tr><td><a href="#randomseed--seal" title="Returns a random seal from those present in the pool."><code>:random(seed) : seal</code></a></td> <td>Returns a random seal from those present in the pool.</td></tr>
<tr><td><a href="#card_is_exactlycard--matches" title="Checks if card has given seal."><code>:card_is_exactly(card) : matches</code></a></td> <td>Checks if card has given seal.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Seal(value)`
A variable class representing a seal.
- `value: string` - Key of the seal.
<br><br>

### `:random(seed) : seal`
Returns a random seal from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `seal: ABC.VARS.Seal` - Randomly picked seal.
<br><br>

### `:card_is_exactly(card) : matches`
Checks if card has given seal.
- `card: Card` - Card to check.
- returns `matches: boolean` - True if card has this seal, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/evil_red_seal.lua)
<br><br>

