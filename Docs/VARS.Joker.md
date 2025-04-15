<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSJokervalue" title="A variable class representing a joker.&#10;If you want to create your own joker, use ABC.Joker instead."><code>ABC.VARS.Joker(value)</code></a></td> <td>A variable class representing a joker.</td></tr>
<tr><td><a href="#randomseed--joker" title="Returns a random joker from those present in the pool."><code>:random(seed) : joker</code></a></td> <td>Returns a random joker from those present in the pool.</td></tr>
<tr><td><a href="#spawnmodifiers--joker" title="Spawns this joker, if there is space."><code>:spawn(modifiers?) : joker</code></a></td> <td>Spawns this joker, if there is space.</td></tr>
<tr><td><a href="#is_discovered--is_discovered" title="Checks if joker has been discovered."><code>:is_discovered() : is_discovered</code></a></td> <td>Checks if joker has been discovered.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Joker(value)`
A variable class representing a joker.\
If you want to create your own joker, use [ABC.Joker](https://github.com/Aurif/balatro-ABC/wiki/Joker) instead.
- `value: string|SMODS.Joker` - Key of the joker.
<br><br>

### `:random(seed) : joker`
Returns a random joker from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `joker: ABC.VARS.Joker` - Randomly picked joker.
<br><br>

### `:spawn(modifiers?) : joker`
Spawns this joker, if there is space.
- `modifiers?: (ABC.VARS.Edition|ABC.VARS.Sticker)[]` - A list of modifiers to aplly to the spawned joker, like edition or sticker.
- returns `joker: SMODS.Joker|nil` - The joker that was created, nil if there was no space.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/emicare_camera.lua)
<br><br>

### `:is_discovered() : is_discovered`
Checks if joker has been discovered.
- returns `is_discovered: boolean` - True if joker has been discovered.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/yang.lua)
<br><br>

