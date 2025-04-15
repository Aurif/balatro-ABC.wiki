<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSPokerHandvalue" title="A variable class representing a poker hand (like Two Pair or High Card)."><code>ABC.VARS.PokerHand(value)</code></a></td> <td>A variable class representing a poker hand (like <code>Two Pair</code> or <code>High Card</code>).</td></tr>
<tr><td><a href="#randomseed--poker_hand" title="Returns a random poker hand from visible ones."><code>:random(seed) : poker_hand</code></a></td> <td>Returns a random poker hand from visible ones.</td></tr>
<tr><td><a href="#cards_containcards--contains" title="Returns true if provided set of cards contains this poker hand.&#10;Example: Two Pair contains Two Pair, Pair, and High Card."><code>:cards_contain(cards) : contains</code></a></td> <td>Returns true if provided set of cards contains this poker hand.</td></tr>
<tr><td><a href="#cards_iscards--match" title="Returns true if provided set of cards scores as this poker hand."><code>:cards_is(cards) : match</code></a></td> <td>Returns true if provided set of cards scores as this poker hand.</td></tr>
<tr><td><a href="#played_hand_contains--contains" title="Returns true if played hand contains this poker hand.&#10;Example: Two Pair contains Two Pair, Pair, and High Card."><code>:played_hand_contains() : contains</code></a></td> <td>Returns true if played hand contains this poker hand.</td></tr>
<tr><td><a href="#played_hand_is--match" title="Returns true if played hand scores as this poker hand."><code>:played_hand_is() : match</code></a></td> <td>Returns true if played hand scores as this poker hand.</td></tr>
<tr><td><a href="#get_next_in_line--hand" title="Returns the poker hand that is &quot;one above&quot; this one."><code>:get_next_in_line() : hand</code></a></td> <td>Returns the poker hand that is &quot;one above&quot; this one.</td></tr>
<tr><td><a href="#get_previous_in_line--hand" title="Returns the poker hand that is &quot;one below&quot; this one."><code>:get_previous_in_line() : hand</code></a></td> <td>Returns the poker hand that is &quot;one below&quot; this one.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.PokerHand(value)`
A variable class representing a poker hand (like `Two Pair` or `High Card`).
- `value: string` - Key of the poker hand.
<br><br>

### `:random(seed) : poker_hand`
Returns a random poker hand from visible ones.
- `seed: number` - Seed to use for rng.
- returns `poker_hand: ABC.VARS.PokerHand` - Randomly picked poker hand.
<br><br>

### `:cards_contain(cards) : contains`
Returns true if provided set of cards contains this poker hand.\
Example: `Two Pair` contains `Two Pair`, `Pair`, and `High Card`.
- `cards: Card[]` - List of cards to check against.
- returns `contains: boolean` - True if cards contain this poker hand.
<br><br>

### `:cards_is(cards) : match`
Returns true if provided set of cards scores as this poker hand.
- `cards: Card[]` - List of cards to check against.
- returns `match: boolean` - True if cards are scored as this poker hand.
<br><br>

### `:played_hand_contains() : contains`
Returns true if played hand contains this poker hand.\
Example: `Two Pair` contains `Two Pair`, `Pair`, and `High Card`.
- returns `contains: boolean` - True if cards contain this poker hand.
<br><br>

### `:played_hand_is() : match`
Returns true if played hand scores as this poker hand.
- returns `match: boolean` - True if cards are scored as this poker hand.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/leveling_joker.lua)
<br><br>

### `:get_next_in_line() : hand`
Returns the poker hand that is "one above" this one.
- returns `hand: ABC.VARS.PokerHand|nil` - Poker hand that is "one above" this one, or nil if this is the last one.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/leveling_joker.lua)
<br><br>

### `:get_previous_in_line() : hand`
Returns the poker hand that is "one below" this one.
- returns `hand: ABC.VARS.PokerHand|nil` - Poker hand that is "one below" this one, or nil if this is the first one.
<br><br>

