<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#vars" title="Allows access to defined variables.&#10;This is a table-like property, variables can be read with ABCU.vars.suit and set with ABCU.vars.suit = ...."><code>.vars</code></a></td> <td>Allows access to defined variables.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - round stages</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_round_startcallback" title="Triggers at the beggining of a round."><code>:on_round_start(callback)</code></a></td> <td>Triggers at the beggining of a round.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_round_endcallback" title="Triggers at the end of a round."><code>:on_round_end(callback)</code></a></td> <td>Triggers at the end of a round.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_round_boss_defeatedcallback" title="Triggers after a boss blind is defeated."><code>:on_round_boss_defeated(callback)</code></a></td> <td>Triggers after a boss blind is defeated.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_dollar_bonuscallback" title="Triggers during dollar bonus calculation after a blind is defeated.&#10;Return value determines dollar bonus from this joker."><code>:on_dollar_bonus(callback)</code></a></td> <td>Triggers during dollar bonus calculation after a blind is defeated.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - cards</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_hand_scoredcallback" title="Triggers once during scoring.&#10;This is where joker-based chips and mult bonuses can be done."><code>:on_hand_scored(callback)</code></a></td> <td>Triggers once during scoring.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_card_scoredcallback" title="Triggers for each scored card during scoring.&#10;This is where card-based chips and mult bonuses can be done."><code>:on_card_scored(callback)</code></a></td> <td>Triggers for each scored card during scoring.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_card_post_scoredcallback" title="Triggers for each scored card after hand has been scored.&#10;This is where card modifications should be done."><code>:on_card_post_scored(callback)</code></a></td> <td>Triggers for each scored card after hand has been scored.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_card_should_retriggercallback" title="Triggers for each scored card to determine if it should be retriggered.&#10;Only retriggering should be done in this step."><code>:on_card_should_retrigger(callback)</code></a></td> <td>Triggers for each scored card to determine if it should be retriggered.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - joker</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_self_destroyedcallback" title="Triggers when this joker card is destroyed or sold."><code>:on_self_destroyed(callback)</code></a></td> <td>Triggers when this joker card is destroyed or sold.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Events - others</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_shop_exitcallback" title="Triggers after player exits shop and enters blind selection."><code>:on_shop_exit(callback)</code></a></td> <td>Triggers after player exits shop and enters blind selection.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#on_blind_skippedcallback" title="Triggers when player skips a blind."><code>:on_blind_skipped(callback)</code></a></td> <td>Triggers when player skips a blind.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Conditionals</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#is_hand_first--is_first_hand" title="Checks if this is the first hand of round."><code>:is_hand_first() : is_first_hand</code></a></td> <td>Checks if this is the first hand of round.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#is_hand_final--is_final_hand" title="Checks if this is the final hand of round."><code>:is_hand_final() : is_final_hand</code></a></td> <td>Checks if this is the final hand of round.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Effects</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#do_chips_addchips" title="Scores a given amount of chips."><code>:do_chips_add(chips)</code></a></td> <td>Scores a given amount of chips.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#do_mult_addmult" title="Scores a given amount of mult."><code>:do_mult_add(mult)</code></a></td> <td>Scores a given amount of mult.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#do_mult_multiplyx_mult" title="Applies a mult multiplier."><code>:do_mult_multiply(x_mult)</code></a></td> <td>Applies a mult multiplier.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#do_chips_multiplyx_chips" title="Applies a chip multiplier."><code>:do_chips_multiply(x_chips)</code></a></td> <td>Applies a chip multiplier.</td></tr>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#do_joker_destroyjoker-force-force--was_destroyed" title="Destroys a given joker."><code>:do_joker_destroy(joker, force, force?) : was_destroyed</code></a></td> <td>Destroys a given joker.</td></tr>
</tbody>

<thead><tr><th colspan="2"><h3>Getters</h3></th></tr></thead>
<tbody>
<tr><td><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_other_jokers--other_jokers" title="Returns other joker cards the player currently has."><code>:get_other_jokers() : other_jokers</code></a></td> <td>Returns other joker cards the player currently has.</td></tr>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_count_intarget-condition-condition--count" title="Returns number of elements in table that match provided criteria."><code>:get_count_in(target, condition, condition?) : count</code></a></td> <td>Returns number of elements in table that match provided criteria.</td></tr>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_count_in_undrawncondition-condition--count" title="Returns number of cards in the undrawn deck that match provided criteria."><code>:get_count_in_undrawn(condition, condition?) : count</code></a></td> <td>Returns number of cards in the undrawn deck that match provided criteria.</td></tr>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_count_in_handcondition-condition--count" title="Returns number of cards in player's hand that match provided criteria."><code>:get_count_in_hand(condition, condition?) : count</code></a></td> <td>Returns number of cards in player's hand that match provided criteria.</td></tr>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_count_in_discardcondition-condition--count" title="Returns number of cards from discarded cards that match provided criteria."><code>:get_count_in_discard(condition, condition?) : count</code></a></td> <td>Returns number of cards from discarded cards that match provided criteria.</td></tr>
<tr><td><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/>&nbsp;&nbsp;<a href="#get_count_in_deckcondition-condition--count" title="Returns number of cards in the whole deck that match provided criteria."><code>:get_count_in_deck(condition, condition?) : count</code></a></td> <td>Returns number of cards in the whole deck that match provided criteria.</td></tr>
</tbody>
</table>

# Base

<tr>
    <td align="left" width="100%"><h3><code>.vars</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Allows access to defined variables.\
This is a table-like property, variables can be read with `ABCU.vars.suit` and set with `ABCU.vars.suit = ...`.
<br><br>

# Events - round stages

<tr>
    <td align="left" width="100%"><h3><code>:on_round_start(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers at the beggining of a round.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_round_end(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers at the end of a round.
- `callback: fun(): nil` - Callback to execute
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_round_boss_defeated(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers after a boss blind is defeated.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/voucher_joker.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_dollar_bonus(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers during dollar bonus calculation after a blind is defeated.\
Return value determines dollar bonus from this joker.
- `callback: fun(): integer` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/many_jokers.lua)
<br><br>

# Events - cards

<tr>
    <td align="left" width="100%"><h3><code>:on_hand_scored(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers once during scoring.\
This is where joker-based chips and mult bonuses can be done.
- `callback: fun(scored_hand: Card[]): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_card_scored(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers for each scored card during scoring.\
This is where card-based chips and mult bonuses can be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_card_post_scored(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers for each scored card after hand has been scored.\
This is where card modifications should be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_card_should_retrigger(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers for each scored card to determine if it should be retriggered.\
Only retriggering should be done in this step.
- `callback: fun(card: Card): integer` - Callback to execute for each card, the returned value determines the number of additional triggers

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/evil_red_seal.lua)
<br><br>

# Events - joker

<tr>
    <td align="left" width="100%"><h3><code>:on_self_destroyed(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers when this joker card is destroyed or sold.
- `callback: fun(is_sold: boolean): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

# Events - others

<tr>
    <td align="left" width="100%"><h3><code>:on_shop_exit(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers after player exits shop and enters blind selection.
- `callback: fun(): nil` - Callback to execute
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:on_blind_skipped(callback)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Triggers when player skips a blind.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/anaglyph_joker.lua)
<br><br>

# Conditionals

<tr>
    <td align="left" width="100%"><h3><code>:is_hand_first() : is_first_hand</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Checks if this is the first hand of round.
- returns `is_first_hand: boolean` - True if this is the first hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:is_hand_final() : is_final_hand</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Checks if this is the final hand of round.
- returns `is_final_hand: boolean` - True if this is the final hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

# Effects

<tr>
    <td align="left" width="100%"><h3><code>:do_chips_add(chips)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Scores a given amount of chips.
- `chips: integer` - Amount of chips to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:do_mult_add(mult)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Scores a given amount of mult.
- `mult: integer` - Amount of mult to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:do_mult_multiply(x_mult)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Applies a mult multiplier.
- `x_mult: number` - Amount to multiply mult by.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:do_chips_multiply(x_chips)</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Applies a chip multiplier.
- `x_chips: number` - Amount to multiply chips by.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/high_contrast_joker.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:do_joker_destroy(joker, force, force?) : was_destroyed</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Destroys a given joker.
- `joker: SMODS.Joker` - Joker to destroy.
- `force: unknown`
- `force?: boolean` - If true, will destroy the joker even if it's eternal.
- returns `was_destroyed: boolean` - True if the joker was succesfully destroyed, false otherwise (for example, it was eternal or it was already being destroyed)

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

# Getters

<tr>
    <td align="left" width="100%"><h3><code>:get_other_jokers() : other_jokers</code></h3></td>
    <td align="right"><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns other joker cards the player currently has.
- returns `other_jokers: SMODS.Joker[]` - List of other jo,kers

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:get_count_in(target, condition, condition?) : count</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns number of elements in table that match provided criteria.
- `target: table` - Target table to count in.
- `condition: unknown`
- `condition?: fun(el): boolean` - Condition to use during counting. If not provided, will return size of the table.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:get_count_in_undrawn(condition, condition?) : count</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns number of cards in the undrawn deck that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:get_count_in_hand(condition, condition?) : count</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns number of cards in player's hand that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:get_count_in_discard(condition, condition?) : count</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns number of cards from discarded cards that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

<tr>
    <td align="left" width="100%"><h3><code>:get_count_in_deck(condition, condition?) : count</code></h3></td>
    <td align="right"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks"/><img src=".img/sticker__joker.png" alt="J" title="In jokers"/></td>
</tr>
Returns number of cards in the whole deck that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

