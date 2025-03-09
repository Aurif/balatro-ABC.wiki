<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="3"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#vars" title="Allows access to defined variables.&#10;This is a table-like property, variables can be read with ABCU.vars.suit and set with ABCU.vars.suit = ...."><code>.vars</code></a></td> <td>Allows access to defined variables.</td></tr>
</tbody>

<thead><tr><th colspan="3"><h3>Getters</h3></th></tr></thead>
<tbody>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_count_intarget-condition-condition--count" title="Returns number of elements in table that match provided criteria."><code>:get_count_in(target, condition, condition?) : count</code></a></td> <td>Returns number of elements in table that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_count_in_undrawncondition-condition--count" title="Returns number of cards in the undrawn deck that match provided criteria."><code>:get_count_in_undrawn(condition, condition?) : count</code></a></td> <td>Returns number of cards in the undrawn deck that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_count_in_handcondition-condition--count" title="Returns number of cards in player's hand that match provided criteria."><code>:get_count_in_hand(condition, condition?) : count</code></a></td> <td>Returns number of cards in player's hand that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_count_in_discardcondition-condition--count" title="Returns number of cards from discarded cards that match provided criteria."><code>:get_count_in_discard(condition, condition?) : count</code></a></td> <td>Returns number of cards from discarded cards that match provided criteria.</td></tr>
<tr><td align="middle" width="62px"><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="absmiddle"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="absmiddle"/></a></td><td><a href="#get_count_in_deckcondition-condition--count" title="Returns number of cards in the whole deck that match provided criteria."><code>:get_count_in_deck(condition, condition?) : count</code></a></td> <td>Returns number of cards in the whole deck that match provided criteria.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `.vars`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Allows access to defined variables.\
This is a table-like property, variables can be read with `ABCU.vars.suit` and set with `ABCU.vars.suit = ...`.
<br><br>

<h1 align="middle">Getters</h1>

### `:get_count_in(target, condition, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns number of elements in table that match provided criteria.
- `target: table` - Target table to count in.
- `condition: unknown`
- `condition?: fun(el): boolean` - Condition to use during counting. If not provided, will return size of the table.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_undrawn(condition, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns number of cards in the undrawn deck that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_hand(condition, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns number of cards in player's hand that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_discard(condition, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns number of cards from discarded cards that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

### `:get_count_in_deck(condition, condition?) : count`<span><table align="right"><td><a href="./CalculateUtil-(filter꞉-unlock)"><img src=".img/sticker__unlock.png" alt="U" title="In unlocks" align="top"/></a><a href="./CalculateUtil-(filter꞉-joker)"><img src=".img/sticker__joker.png" alt="J" title="In jokers" align="top"/></a></td></table></span>

Returns number of cards in the whole deck that match provided criteria.
- `condition: unknown`
- `condition?: fun(el: Card): boolean` - Condition to use during counting. If not provided, will return the number of cards.
- returns `count: integer` - Number of elements that match the criteria.
<br><br>

