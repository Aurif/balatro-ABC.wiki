<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Filter:&nbsp;&nbsp;<a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="bottom"/></a>&nbsp;&nbsp;<a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="bottom"/></a>&nbsp;&nbsp;

# Table of contents
<table role="table">
<thead><tr><th colspan="3"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#vars" title="Allows access to defined variables.&#10;This is a table-like property, variables can be read with ABCU.vars.suit and set with ABCU.vars.suit = ...."><code>.vars</code></a></td> <td>Allows access to defined variables.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Events - round stages</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_round_startcallback" title="Triggers at the beggining of a round."><code>:on_round_start(callback)</code></a></td> <td>Triggers at the beggining of a round.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_round_endcallback" title="Triggers at the end of a round."><code>:on_round_end(callback)</code></a></td> <td>Triggers at the end of a round.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_round_boss_defeatedcallback" title="Triggers after a boss blind is defeated."><code>:on_round_boss_defeated(callback)</code></a></td> <td>Triggers after a boss blind is defeated.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_dollar_bonuscallback" title="Triggers during dollar bonus calculation after a blind is defeated.&#10;Return value determines dollar bonus from this joker."><code>:on_dollar_bonus(callback)</code></a></td> <td>Triggers during dollar bonus calculation after a blind is defeated.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Events - cards</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_hand_playedcallback" title="Triggers when a hand is played."><code>:on_hand_played(callback)</code></a></td> <td>Triggers when a hand is played.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_hand_scoredcallback" title="Triggers once during scoring.&#10;This is where joker-based chips and mult bonuses can be done."><code>:on_hand_scored(callback)</code></a></td> <td>Triggers once during scoring.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_card_scoredcallback" title="Triggers for each scored card during scoring.&#10;This is where card-based chips and mult bonuses can be done."><code>:on_card_scored(callback)</code></a></td> <td>Triggers for each scored card during scoring.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_card_post_scoredcallback" title="Triggers for each scored card after hand has been scored.&#10;This is where card modifications should be done."><code>:on_card_post_scored(callback)</code></a></td> <td>Triggers for each scored card after hand has been scored.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_card_should_retriggercallback" title="Triggers for each scored card to determine if it should be retriggered.&#10;Only retriggering should be done in this step."><code>:on_card_should_retrigger(callback)</code></a></td> <td>Triggers for each scored card to determine if it should be retriggered.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_hand_discardedcallback" title="Triggers when a hand is discarded."><code>:on_hand_discarded(callback)</code></a></td> <td>Triggers when a hand is discarded.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_card_discardedcallback" title="Triggers for each discarded card."><code>:on_card_discarded(callback)</code></a></td> <td>Triggers for each discarded card.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_hand_drawncallback" title="Triggers once per each draw."><code>:on_hand_drawn(callback)</code></a></td> <td>Triggers once per each draw.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_card_drawncallback" title="Triggers for each drawn card."><code>:on_card_drawn(callback)</code></a></td> <td>Triggers for each drawn card.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Events - joker</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_self_setupcallback" title="Triggers before this card is spawned.&#10;If you want to add persistent randomly-initialized variables, this is the place."><code>:on_self_setup(callback)</code></a></td> <td>Triggers before this card is spawned.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_self_sprite_initcallback" title="Triggers when this card is first rendered.&#10;Can be used for dynamic variable-based sprite modifications."><code>:on_self_sprite_init(callback)</code></a></td> <td>Triggers when this card is first rendered.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_self_destroyedcallback" title="Triggers when this joker card is destroyed or sold."><code>:on_self_destroyed(callback)</code></a></td> <td>Triggers when this joker card is destroyed or sold.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Events - others</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_shop_exitcallback" title="Triggers after player exits shop and enters blind selection."><code>:on_shop_exit(callback)</code></a></td> <td>Triggers after player exits shop and enters blind selection.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#on_blind_skippedcallback" title="Triggers when player skips a blind."><code>:on_blind_skipped(callback)</code></a></td> <td>Triggers when player skips a blind.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Conditionals</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#is_hand_first--is_first_hand" title="Checks if this is the first hand of round."><code>:is_hand_first() : is_first_hand</code></a></td> <td>Checks if this is the first hand of round.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#is_hand_final--is_final_hand" title="Checks if this is the final hand of round."><code>:is_hand_final() : is_final_hand</code></a></td> <td>Checks if this is the final hand of round.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Effects</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_chips_addchips" title="Scores a given amount of chips."><code>:do_chips_add(chips)</code></a></td> <td>Scores a given amount of chips.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_mult_addmult" title="Scores a given amount of mult."><code>:do_mult_add(mult)</code></a></td> <td>Scores a given amount of mult.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_mult_multiplyx_mult" title="Applies a mult multiplier."><code>:do_mult_multiply(x_mult)</code></a></td> <td>Applies a mult multiplier.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_chips_multiplyx_chips" title="Applies a chip multiplier."><code>:do_chips_multiply(x_chips)</code></a></td> <td>Applies a chip multiplier.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_joker_sell_value_addjoker-amount" title="Increases the sell value of the given joker."><code>:do_joker_sell_value_add(joker, amount)</code></a></td> <td>Increases the sell value of the given joker.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_joker_destroyjoker-force--was_destroyed" title="Destroys a given joker."><code>:do_joker_destroy(joker, force?) : was_destroyed</code></a></td> <td>Destroys a given joker.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_self_destroy--was_destroyed" title="Self-destructs this joker."><code>:do_self_destroy() : was_destroyed</code></a></td> <td>Self-destructs this joker.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_self_sprite_changepos" title="Changes the sprite of this joker.&#10;This is temporary! Use in combination with on_self_sprite_init for permanent changes."><code>:do_self_sprite_change(pos)</code></a></td> <td>Changes the sprite of this joker.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_probability_addprob" title="Adds a given value to all probabilities."><code>:do_probability_add(prob)</code></a></td> <td>Adds a given value to all probabilities.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_probability_multiplyx_prob" title="Multiplies all probabilities by a given value."><code>:do_probability_multiply(x_prob)</code></a></td> <td>Multiplies all probabilities by a given value.</td></tr>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#do_card_bonus_permanent_addcard-bonus-value" title="Adds a permanent bonus to a given card."><code>:do_card_bonus_permanent_add(card, bonus, value)</code></a></td> <td>Adds a permanent bonus to a given card.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Getters</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="44px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_other_jokers--other_jokers" title="Returns other joker cards the player currently has."><code>:get_other_jokers() : other_jokers</code></a></td> <td>Returns other joker cards the player currently has.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#get_count_intarget-condition--count" title="Returns number of elements in table that match provided criteria."><code>:get_count_in(target, condition?) : count</code></a></td> <td>Returns number of elements in table that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#get_count_in_undrawncondition--count" title="Returns number of cards in the undrawn deck that match provided criteria."><code>:get_count_in_undrawn(condition?) : count</code></a></td> <td>Returns number of cards in the undrawn deck that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#get_count_in_handcondition--count" title="Returns number of cards in player's hand that match provided criteria."><code>:get_count_in_hand(condition?) : count</code></a></td> <td>Returns number of cards in player's hand that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#get_count_in_discardcondition--count" title="Returns number of cards from discarded cards that match provided criteria."><code>:get_count_in_discard(condition?) : count</code></a></td> <td>Returns number of cards from discarded cards that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a></td><td><a href="#get_count_in_deckcondition--count" title="Returns number of cards in the whole deck that match provided criteria."><code>:get_count_in_deck(condition?) : count</code></a></td> <td>Returns number of cards in the whole deck that match provided criteria.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `.vars`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Allows access to defined variables.\
This is a table-like property, variables can be read with `ABCU.vars.suit` and set with `ABCU.vars.suit = ...`.
<br><br>

<h1 align="middle">Events - round stages</h1>

### `:on_round_start(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers at the beggining of a round.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:on_round_end(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers at the end of a round.
- `callback: fun(): nil` - Callback to execute
<br><br>

### `:on_round_boss_defeated(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers after a boss blind is defeated.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/voucher_joker.lua)
<br><br>

### `:on_dollar_bonus(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers during dollar bonus calculation after a blind is defeated.\
Return value determines dollar bonus from this joker.
- `callback: fun(): integer` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/many_jokers.lua)
<br><br>

<h1 align="middle">Events - cards</h1>

### `:on_hand_played(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers when a hand is played.
- `callback: fun(played_hand: Card[]): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house.lua)
<br><br>

### `:on_hand_scored(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers once during scoring.\
This is where joker-based chips and mult bonuses can be done.
- `callback: fun(scored_hand: Card[]): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

### `:on_card_scored(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers for each scored card during scoring.\
This is where card-based chips and mult bonuses can be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/checkered_joker.lua)
<br><br>

### `:on_card_post_scored(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers for each scored card after hand has been scored.\
This is where card modifications should be done.
- `callback: fun(scored_card: Card): nil` - Callback to execute for each card

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

### `:on_card_should_retrigger(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers for each scored card to determine if it should be retriggered.\
Only retriggering should be done in this step.
- `callback: fun(card: Card): integer` - Callback to execute for each card, the returned value determines the number of additional triggers

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/evil_red_seal.lua)
<br><br>

### `:on_hand_discarded(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers when a hand is discarded.
- `callback: fun(discarded_hand: Card[]): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house.lua)
<br><br>

### `:on_card_discarded(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers for each discarded card.
- `callback: fun(discarded_card: Card): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house_alternative.lua)
<br><br>

### `:on_hand_drawn(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers once per each draw.
- `callback: fun(drawn_hand: Card[]): nil` - Callback to execute
<br><br>

### `:on_card_drawn(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers for each drawn card.
- `callback: fun(drawn_card: Card): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house_alternative.lua)
<br><br>

<h1 align="middle">Events - joker</h1>

### `:on_self_setup(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers before this card is spawned.\
If you want to add persistent randomly-initialized variables, this is the place.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/buffering_joker.lua)
<br><br>

### `:on_self_sprite_init(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers when this card is first rendered.\
Can be used for dynamic variable-based sprite modifications.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/buffering_joker.lua)
<br><br>

### `:on_self_destroyed(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers when this joker card is destroyed or sold.
- `callback: fun(is_sold: boolean): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

<h1 align="middle">Events - others</h1>

### `:on_shop_exit(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers after player exits shop and enters blind selection.
- `callback: fun(): nil` - Callback to execute
<br><br>

### `:on_blind_skipped(callback)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Triggers when player skips a blind.
- `callback: fun(): nil` - Callback to execute

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/anaglyph_joker.lua)
<br><br>

<h1 align="middle">Conditionals</h1>

### `:is_hand_first() : is_first_hand`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Checks if this is the first hand of round.
- returns `is_first_hand: boolean` - True if this is the first hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

### `:is_hand_final() : is_final_hand`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Checks if this is the final hand of round.
- returns `is_final_hand: boolean` - True if this is the final hand of round.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

<h1 align="middle">Effects</h1>

### `:do_chips_add(chips)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Scores a given amount of chips.
- `chips: integer` - Amount of chips to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yin.lua)
<br><br>

### `:do_mult_add(mult)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Scores a given amount of mult.
- `mult: integer` - Amount of mult to score.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

### `:do_mult_multiply(x_mult)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Applies a mult multiplier.
- `x_mult: number` - Amount to multiply mult by.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

### `:do_chips_multiply(x_chips)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Applies a chip multiplier.
- `x_chips: number` - Amount to multiply chips by.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/high_contrast_joker.lua)
<br><br>

### `:do_joker_sell_value_add(joker, amount)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Increases the sell value of the given joker.
- `joker: SMODS.Joker` - Joker to increase the sell value of.
- `amount: integer` - Amount by which to increase the sell value.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/egg_ascended.lua)
<br><br>

### `:do_joker_destroy(joker, force?) : was_destroyed`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Destroys a given joker.
- `joker: SMODS.Joker` - Joker to destroy.
- `force?: boolean` - If true, will destroy the joker even if it's eternal.
- returns `was_destroyed: boolean` - True if the joker was succesfully destroyed, false otherwise (for example, it was eternal or it was already being destroyed)

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

### `:do_self_destroy() : was_destroyed`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Self-destructs this joker.
- returns `was_destroyed: boolean` - True if the joker was succesfully destroyed, false otherwise (for example, it was eternal or it was already being destroyed)

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/buffering_joker.lua)
<br><br>

### `:do_self_sprite_change(pos)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Changes the sprite of this joker.\
This is temporary! Use in combination with [`on_self_sprite_init`](https://github.com/Aurif/balatro-ABC/wiki/CalculateUtil#on_self_sprite_initcallback) for permanent changes.
- `pos: table` - Position in atlas to change the sprite to, in the format of `{x: 0, y: 0}`.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/buffering_joker.lua)
<br><br>

### `:do_probability_add(prob)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Adds a given value to all probabilities.
- `prob: number` - Value to add to the probabilities.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house_alternative.lua)
<br><br>

### `:do_probability_multiply(x_prob)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Multiplies all probabilities by a given value.
- `x_prob: number` - Value to multiply the probabilities by.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/the_house.lua)
<br><br>

### `:do_card_bonus_permanent_add(card, bonus, value)`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Adds a permanent bonus to a given card.
- `card: Card` - Card to apply the bonus to.
- `bonus: EnumPermaBonus` - Type of bonus to add, possible values are: `chips_add`, `mult_add`, `chips_multiply`, `mult_multiply`, `chips_add_when_held`, `mult_add_when_held`, `chips_multiply_when_held`, `mult_multiply_when_held`.
- `value: number` - Value to add to the specified permanent bonus.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/rainbow_joker.lua)
<br><br>

<h1 align="middle">Getters</h1>

### `:get_other_jokers() : other_jokers`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns other joker cards the player currently has.
- returns `other_jokers: SMODS.Joker[]` - List of other jo,kers

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/mutually_assured_destruction.lua)
<br><br>

### `:get_count_in(target, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Returns number of elements in table that match provided criteria.
- `target: table` - Target table to count in.
- `condition?: fun(el): boolean` - Condition to use during counting. If not provided, will return size of the table.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_undrawn(condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Returns number of cards in the undrawn deck that match provided criteria.
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_hand(condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Returns number of cards in player's hand that match provided criteria.
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_discard(condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Returns number of cards from discarded cards that match provided criteria.
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_deck(condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a></td></table></span>

Returns number of cards in the whole deck that match provided criteria.
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

