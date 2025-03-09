<!-- Order: 1 -->

> [!IMPORTANT]
> This section assumes you completed [How to create your first mod](https://github.com/Aurif/balatro-ABC/wiki/How-to-create-your-first-mod)

This guide describes how to create an example joker.\
We will create a "Checkered Joker", which changes the suit of all scored cards to a random one picked at the beginning of the round, and we will add an unlock condition for it.

## 1. Creating joker file

First, we need a place where the joker's code will be stored. To follow good coding practices, each joker's code will be stored in a separate file within the mod structure.

In `your_mod` folder, create new folder `jokers` and an empty file `checkered_joker.lua` inside of it.\
In `main.lua` add the following line:
```lua
SMODS.load_file("jokers/checkered_joker.lua")()
```

## 2. Creating joker base
Let's create an empty joker, that will have the proper name, description and rarity.\
To do that, fill `checkered_joker.lua` with the following code:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{C:attention}Spades{}, suit changes", "every round" })
    :rarity_common()
    :register()
```

## 3. Adding sprite
Joker's sprite has to be 71 x 95 pixels in size, preferably with 1px of transparent margin. This is the sprite that I'll be using (pls don't steal):\
![checkered joker sprite](https://raw.githubusercontent.com/Aurif/balatro-ABC/refs/heads/main/Aris-Random-Stuff/assets/1x/j_ari_rand_checkered_joker.png)

The path to the sprite is a bit more tricky, as we need to know two things: mod prefix and joker's key. Mod prefix is defined in the metadata file (`your_mod.json`), and in our case it's `your_mod`. The joker's key is just the joker's name, but all lowercase and with spaces replaced by `_`, so `checkered_joker`.

Knowing both those values, we need to put the sprite in `assets/1x/j_<mod_prefix>_<name>.png`, and a 2x enlarged version of it in `assets/2x/j_<mod_prefix>_<name>.png`. In the end, the mod file structure should look like this:
![mod file structure](.img/how_to__joker__file_structure.png)

Now we can launch Balatro and see our joker in the collection. Well, kinda, we still didn't discover it.
![undiscovered joker](.img/how_to__joker__undiscovered.png)

## 4. Spawning joker in-game
Let's make sure that everything so far went correctly by seeing the joker in-game. To do that just add `:debug_force_in_shop()` to the joker definition:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{C:attention}Spades{}, suit changes", "every round" })
    :rarity_common()
    :debug_force_in_shop()
    :register()
```
Now, after launching Balatro, starting a new run, getting to a shop we'll be able to see our creation:
![joker in-game](.img/how_to__joker__ingame.png)

## 5. Simple calculate implementation
Let's start with a slightly simpler effect for the joker. For now, let's make it turn all scored cards into spades.\
We will store the "spades" part of this effect as a variable (ABC.VARS.Suit). Let's also modify the description so that it displays the value of that variable instead:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :debug_force_in_shop()
    :register()
```

Now, for the effect itself, since we are modifying scored cards we want to use the `on_card_post_scored` trigger, like so:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :calculate(function(self, card, context, ABCU)
        ABCU:on_card_post_scored(function(scored_card)
            ABCU.vars.suit:card_set(scored_card)
        end)
    end)
    :debug_force_in_shop()
    :register()
```

We can now launch Balatro and check that the joker works! (since we modified the `variables` of the joker, you will need to start a new run, otherwise you'll likely get a crash).

## 6. Suit randomization
Now we can add the initially planned "changing suit every round" to the joker, like so:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :calculate(function(self, card, context, ABCU)
        ABCU:on_round_start(function()
            ABCU.vars.suit = ABC.VARS.Suit:random(pseudoseed('checkered'))
        end)
        ABCU:on_card_post_scored(function(scored_card)
            ABCU.vars.suit:card_set(scored_card)
        end)
    end)
    :debug_force_in_shop()
    :register()
```

## 7. Adding animation
Now, the joker works! We could end here, but... let's make it a bit more pretty.\
The way the suit just instantly changes isn't really Balatro-like. So let's add an animation:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :calculate(function(self, card, context, ABCU)
        ABCU:on_round_start(function()
            ABCU.vars.suit = ABC.VARS.Suit:random(pseudoseed('checkered'))
        end)
        ABCU:on_card_post_scored(function(scored_card)
            ABC.Animations.modify_card(
                function() ABCU.vars.suit:card_set(scored_card) end,
                scored_card, card
            )
        end)
    end)
    :debug_force_in_shop()
    :register()
```
Instead of calling `ABCU.vars.suit:card_set(scored_card)` directly, we wrapped it in `ABC.Animations.modify_card(...)` to get a flipping animation, and to display a "juice up" on the joker that caused this effect.

If you were to test it out now, you will see that the animation plays even if the card is already of a given suit. Let's add a check to prevent that:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :calculate(function(self, card, context, ABCU)
        ABCU:on_round_start(function()
            ABCU.vars.suit = ABC.VARS.Suit:random(pseudoseed('checkered'))
        end)
        ABCU:on_card_post_scored(function(scored_card)
            if not ABCU.vars.suit:card_is_exactly(scored_card) then
                ABC.Animations.modify_card(
                    function() ABCU.vars.suit:card_set(scored_card) end,
                    scored_card, card
                )
            end
        end)
    end)
    :debug_force_in_shop()
    :register()
```

## 8. Adding unlock condition
The last thing this joker needs (well, doesn't really "need", but would be nice to have) is an unlock condition, so let's add that.\
Since this is a "checkered" joker, our unlock condition can be "win at least once with the checkered deck". To do that, we will use `get_win_max_stake` from `ABC.VARS.Deck`, like so:
```lua
ABC.Joker("Checkered Joker")
    :description({ "All scored cards become", "{V:1}#suit#{}, suit changes", "every round" })
    :variables({
        suit = ABC.VARS.Suit('Spades'),
    })
    :rarity_common()
    :calculate(function(self, card, context, ABCU)
        ABCU:on_round_start(function()
            ABCU.vars.suit = ABC.VARS.Suit:random(pseudoseed('checkered' .. G.GAME.round_resets.ante))
        end)
        ABCU:on_card_post_scored(function(scored_card)
            if not ABCU.vars.suit:card_is_exactly(scored_card) then
                ABC.Animations.modify_card(
                    function() ABCU.vars.suit:card_set(scored_card) end,
                    scored_card, card
                )
            end
        end)
    end)
    :unlock_condition(
        {"Win a run with", "{C:attention}#deck#{}"},
        { deck = ABC.VARS.Deck("b_checkered") },
        function(self, args, ABCU)
            if args.type == 'discover_amount' or args.type == 'win_deck' then
                return ABCU.vars.deck:get_win_max_stake() > 0
            end
        end
    )
    :register()
```

---

And that's it! You've made a new joker with fancy animations and an unlock condition.\
Wasn't that bad, now was it? :p