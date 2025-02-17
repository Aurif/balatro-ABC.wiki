<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSSuitvalue" title="A variable class representing card suit."><code>ABC.VARS.Suit(value)</code></a></td> <td>A variable class representing card suit.</td></tr>
<tr><td><a href="#randomseed" title="Returns a random suit from those present in the pool.\"><code>:random(seed)</code></a></td> <td>Returns a random suit from those present in the pool.\</td></tr>
<tr><td><a href="#card_setcard" title="Sets suit of provided card to self."><code>:card_set(card)</code></a></td> <td>Sets suit of provided card to self.</td></tr>
<tr><td><a href="#card_is_exactlycard" title="Checks if card's base suit matches self (without including effects like wildcard)."><code>:card_is_exactly(card)</code></a></td> <td>Checks if card's base suit matches self (without including effects like wildcard).</td></tr>
</tbody>
</table>

# Base

### `ABC.VARS.Suit(value)`
A variable class representing card suit.
- `value: string` - Key of the suit. For default suits it should be `Hearts`, `Clubs`, `Diamonds`, or `Spades`.
<br><br>

### `:random(seed)`
Returns a random suit from those present in the pool.\
- `seed: string` - Seed to use for rng.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:card_set(card)`
Sets suit of provided card to self.
- `card: Card` - Card which will be changed.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:card_is_exactly(card)`
Checks if card's base suit matches self (without including effects like wildcard).
- `card: Card` - Card to check.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

