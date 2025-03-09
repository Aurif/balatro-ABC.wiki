<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSTagvalue" title="A variable class representing a tag."><code>ABC.VARS.Tag(value)</code></a></td> <td>A variable class representing a tag.</td></tr>
<tr><td><a href="#randomseed--tag" title="Returns a random tag from those present in the pool."><code>:random(seed) : tag</code></a></td> <td>Returns a random tag from those present in the pool.</td></tr>
<tr><td><a href="#spawn" title="Gives this tag to the player."><code>:spawn()</code></a></td> <td>Gives this tag to the player.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Tag(value)`
A variable class representing a tag.
- `value: string` - Key of the tag.
<br><br>

### `:random(seed) : tag`
Returns a random tag from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `tag: ABC.VARS.Tag` - Randomly picked tag.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/anaglyph_joker.lua)
<br><br>

### `:spawn()`
Gives this tag to the player.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/voucher_joker.lua)
<br><br>

