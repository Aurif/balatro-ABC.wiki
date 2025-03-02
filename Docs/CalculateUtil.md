<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#vars" title="Allows access to joker's variables.&#10;This is a table-like property, variables can be read with ABCU.vars.suit and set with ABCU.vars.suit = ...."><code>.vars</code></a></td> <td>Allows access to joker's variables.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - round stages</h3></th></tr></thead>
<tbody>
<tr><td><a href="#on_round_startcallback" title="Triggers at the beggining of a round."><code>:on_round_start(callback)</code></a></td> <td>Triggers at the beggining of a round.</td></tr>
<tr><td><a href="#on_round_endcallback" title="Triggers at the end of a round."><code>:on_round_end(callback)</code></a></td> <td>Triggers at the end of a round.</td></tr>
<tr><td><a href="#on_round_boss_defeatedcallback" title="Triggers after a boss blind is defeated."><code>:on_round_boss_defeated(callback)</code></a></td> <td>Triggers after a boss blind is defeated.</td></tr>
<tr><td><a href="#on_dollar_bonuscallback" title="Triggers during dollar bonus calculation after a blind is defeated.&#10;Return value determines dollar bonus from this joker."><code>:on_dollar_bonus(callback)</code></a></td> <td>Triggers during dollar bonus calculation after a blind is defeated.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - cards</h3></th></tr></thead>
<tbody>
<tr><td><a href="#on_card_scoredcallback" title="Triggers for each scored card during scoring.&#10;This is where card-based chips and mult bonuses can be done."><code>:on_card_scored(callback)</code></a></td> <td>Triggers for each scored card during scoring.</td></tr>
<tr><td><a href="#on_card_post_scoredcallback" title="Triggers for each scored card after hand has been scored.&#10;This is where card modifications should be done."><code>:on_card_post_scored(callback)</code></a></td> <td>Triggers for each scored card after hand has been scored.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - others</h3></th></tr></thead>
<tbody>
<tr><td><a href="#on_shop_exitcallback" title="Triggers after player exits shop and enters blind selection."><code>:on_shop_exit(callback)</code></a></td> <td>Triggers after player exits shop and enters blind selection.</td></tr>
<tr><td><a href="#on_blind_skippedcallback" title="Triggers when player skips a blind."><code>:on_blind_skipped(callback)</code></a></td> <td>Triggers when player skips a blind.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Conditionals</h3></th></tr></thead>
<tbody>
<tr><td><a href="#is_hand_first--is_first_hand" title="Checks if this is the first hand of round."><code>:is_hand_first() : is_first_hand</code></a></td> <td>Checks if this is the first hand of round.</td></tr>
<tr><td><a href="#is_hand_final--is_final_hand" title="Checks if this is the final hand of round."><code>:is_hand_final() : is_final_hand</code></a></td> <td>Checks if this is the final hand of round.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Effects</h3></th></tr></thead>
<tbody>
<tr><td><a href="#do_chips_addchips" title="Scores a given amount of chips."><code>:do_chips_add(chips)</code></a></td> <td>Scores a given amount of chips.</td></tr>
<tr><td><a href="#do_mult_addmult" title="Scores a given amount of mult."><code>:do_mult_add(mult)</code></a></td> <td>Scores a given amount of mult.</td></tr>
</tbody>
</table>

# Base

### `.vars`
Allows access to joker's variables.\
This is a table-like property, variables can be read with `ABCU.vars.suit` and set with `ABCU.vars.suit = ...`.
<br><br>

# Events - round stages

### `:on_round_start(callback)`
Triggers at the beggining of a round.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:on_round_end(callback)`
Triggers at the end of a round.
- `callback: fun(): nil` - Callback to execute
<br><br>

### `:on_round_boss_defeated(callback)`
Triggers after a boss blind is defeated.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/voucher_joker.lua)
<br><br>

### `:on_dollar_bonus(callback)`
Triggers during dollar bonus calculation after a blind is defeated.\
Return value determines dollar bonus from this joker.
- `callback: fun(): integer` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/many_jokers.lua)
<br><br>

# Events - cards

### `:on_card_scored(callback)`
Triggers for each scored card during scoring.\
This is where card-based chips and mult bonuses can be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:on_card_post_scored(callback)`
Triggers for each scored card after hand has been scored.\
This is where card modifications should be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

# Events - others

### `:on_shop_exit(callback)`
Triggers after player exits shop and enters blind selection.
- `callback: fun(): nil` - Callback to execute
<br><br>

### `:on_blind_skipped(callback)`
Triggers when player skips a blind.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/anaglyph_joker.lua)
<br><br>

# Conditionals

### `:is_hand_first() : is_first_hand`
Checks if this is the first hand of round.
- returns `is_first_hand: boolean` - True if this is the first hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

### `:is_hand_final() : is_final_hand`
Checks if this is the final hand of round.
- returns `is_final_hand: boolean` - True if this is the final hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

# Effects

### `:do_chips_add(chips)`
Scores a given amount of chips.
- `chips: integer` - Amount of chips to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

### `:do_mult_add(mult)`
Scores a given amount of mult.
- `mult: integer` - Amount of mult to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

