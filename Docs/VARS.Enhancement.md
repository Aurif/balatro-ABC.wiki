<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSEnhancementvalue" title="A variable class representing card enchancement."><code>ABC.VARS.Enhancement(value)</code></a></td> <td>A variable class representing card enchancement.</td></tr>
<tr><td><a href="#randomseed--enhancement" title="Returns a random enhancement from those present in the pool."><code>:random(seed) : enhancement</code></a></td> <td>Returns a random enhancement from those present in the pool.</td></tr>
<tr><td><a href="#card_setcard" title="Sets enhancement of provided card to self."><code>:card_set(card)</code></a></td> <td>Sets enhancement of provided card to self.</td></tr>
<tr><td><a href="#card_is_exactlycard--matches" title="Checks if card's enhancement matches self (without including joker effects)."><code>:card_is_exactly(card) : matches</code></a></td> <td>Checks if card's enhancement matches self (without including joker effects).</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Enhancement(value)`
A variable class representing card enchancement.
- `value: string` - Key of the enhancement.
<br><br>

### `:random(seed) : enhancement`
Returns a random enhancement from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `enhancement: ABC.VARS.Enhancement` - Randomly picked enhancement.
<br><br>

### `:card_set(card)`
Sets enhancement of provided card to self.
- `card: Card` - Card which will be changed.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

### `:card_is_exactly(card) : matches`
Checks if card's enhancement matches self (without including joker effects).
- `card: Card` - Card to check.
- returns `matches: boolean` - True if card has this enhancement, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

