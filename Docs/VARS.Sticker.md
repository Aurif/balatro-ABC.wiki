<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSStickervalue" title="A variable class representing card sticker."><code>ABC.VARS.Sticker(value)</code></a></td> <td>A variable class representing card sticker.</td></tr>
<tr><td><a href="#randomseed--sticker" title="Returns a random sticker."><code>:random(seed) : sticker</code></a></td> <td>Returns a random sticker.</td></tr>
<tr><td><a href="#card_setcard--applied" title="Sets sticker of provided card to self, only if the card is compatible with it."><code>:card_set(card) : applied</code></a></td> <td>Sets sticker of provided card to self, only if the card is compatible with it.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Sticker(value)`
A variable class representing card sticker.
- `value: string` - Key of the sticker.
<br><br>

### `:random(seed) : sticker`
Returns a random sticker.
- `seed: number` - Seed to use for rng.
- returns `sticker: ABC.VARS.Sticker` - Randomly picked sticker.
<br><br>

### `:card_set(card) : applied`
Sets sticker of provided card to self, only if the card is compatible with it.
- `card: SMODS.Joker` - Card which will be changed.
- returns `applied: boolean` - Returns true if the sticker was actually applied, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/emicare_camera.lua)
<br><br>

