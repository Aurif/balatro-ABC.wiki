<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSEditionvalue" title="A variable class representing card edition."><code>ABC.VARS.Edition(value)</code></a></td> <td>A variable class representing card edition.</td></tr>
<tr><td><a href="#randomseed--edition" title="Returns a random edition from those present in the pool."><code>:random(seed) : edition</code></a></td> <td>Returns a random edition from those present in the pool.</td></tr>
<tr><td><a href="#card_setcard" title="Sets edition of provided card to self."><code>:card_set(card)</code></a></td> <td>Sets edition of provided card to self.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Edition(value)`
A variable class representing card edition.
- `value: string` - Key of the edition.
<br><br>

### `:random(seed) : edition`
Returns a random edition from those present in the pool.
- `seed: number` - Seed to use for rng.
- returns `edition: ABC.VARS.Edition` - Randomly picked edition.
<br><br>

### `:card_set(card)`
Sets edition of provided card to self.
- `card: Card|SMODS.Joker` - Card which will be changed.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/emicare_camera.lua)
<br><br>

