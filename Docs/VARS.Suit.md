<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSSuitvalue" title="A variable class representing card suit."><code>ABC.VARS.Suit(value)</code></a></td> <td>A variable class representing card suit.</td></tr>
<tr><td><a href="#randomseed--suit" title="Returns a random suit from those present in the pool."><code>:random(seed) : suit</code></a></td> <td>Returns a random suit from those present in the pool.</td></tr>
<tr><td><a href="#card_setcard" title="Sets suit of provided card to self."><code>:card_set(card)</code></a></td> <td>Sets suit of provided card to self.</td></tr>
<tr><td><a href="#card_iscard--matches" title="Checks if card's suit matches self (including effects like wildcard)."><code>:card_is(card) : matches</code></a></td> <td>Checks if card's suit matches self (including effects like wildcard).</td></tr>
<tr><td><a href="#card_is_exactlycard--matches" title="Checks if card's base suit matches self (without including effects like wildcard)."><code>:card_is_exactly(card) : matches</code></a></td> <td>Checks if card's base suit matches self (without including effects like wildcard).</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Suit(value)`
A variable class representing card suit.
- `value: string` - Key of the suit. For default suits it should be `Hearts`, `Clubs`, `Diamonds`, or `Spades`.
<br><br>

### `:random(seed) : suit`
Returns a random suit from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `suit: ABC.VARS.Suit` - Randomly picked suit.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:card_set(card)`
Sets suit of provided card to self.
- `card: Card` - Card which will be changed.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:card_is(card) : matches`
Checks if card's suit matches self (including effects like wildcard).
- `card: Card` - Card to check.
- returns `matches: boolean` - True if base card matches this suit, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/rainbow_joker.lua)
<br><br>

### `:card_is_exactly(card) : matches`
Checks if card's base suit matches self (without including effects like wildcard).
- `card: Card` - Card to check.
- returns `matches: boolean` - True if base card has this suit, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

