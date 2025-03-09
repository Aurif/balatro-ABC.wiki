<!-- -->
<!-- Generated automatically based on lua files, DO NOT EDIT MANUALLY -->
<!-- -->

# Table of contents
<table role="table">
<thead><tr><th colspan="2"><h3>Base</h3></th></tr></thead>
<tbody>
<tr><td><a href="#ABCVARSProbabilityvalue" title="A variable class representing a chance of an event occuring."><code>ABC.VARS.Probability(value)</code></a></td> <td>A variable class representing a chance of an event occuring.</td></tr>
<tr><td><a href="#triggers--occurs" title="Check if the random event should occur.&#10;This should be the preffered way of handling probability-based events."><code>:triggers() : occurs</code></a></td> <td>Check if the random event should occur.</td></tr>
</tbody>
</table>

<h1 align="middle">Base</h1>

### `ABC.VARS.Probability(value)`
A variable class representing a chance of an event occuring.
- `value: number` - Chance for event to occur. For example, value of 20 means "1 in 20" probability of happening.
<br><br>

### `:triggers() : occurs`
Check if the random event should occur.\
This should be the preffered way of handling probability-based events.
- returns `occurs: boolean` - True if probability check passed, false otherwise.

[Example usage](https://github.com/Aurif/balatro-ABC/blob/main/Aris-Random-Stuff/jokers/electrician.lua)
<br><br>

