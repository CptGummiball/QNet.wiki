# Food Fabricator

<p align="center"></p>

The Food Fabricator presses food into nutrition bars. A bar keeps nearly all the food value of its ingredients and their effects, it is eaten faster, and up to 16 fit in one slot.

| Property | Value |
|---|---|
| Tier | 1 |
| Energy buffer | 20,000 E |
| Max. input | 400 E/t |
| Input slots | 5 |
| Output slots | 2 |
| Upgrade slots | 3 |
| Recipe type | qnet:food_pressing |

## What it does

- **Ingredients:** the four ingredient slots take any food, other mods' too, but no bars.
- **Binder:** the fifth slot takes plant fibre or sugar.
- **One run** takes one piece from every filled ingredient slot and one binder. It lasts 8 seconds at 40 E/t, which is 6,400 E per bar.

## The bar

| Value | How it comes about |
|---|---|
| Hunger | sum of the ingredients × 90 %, rounded down, at least 1, at most 20 |
| Saturation | sum of the ingredients × 90 %, at most 20 |
| Eating time | 1.2 seconds instead of 1.6 |
| Always edible | when one ingredient is, such as a golden apple |
| Effects | every effect of the ingredients, with its chance |

The same effect counts once, with the stronger level and the longer time. Bad effects come along too: rotten flesh in a bar brings hunger. A bar with at least one good effect shimmers like an enchanted item: that is the power bar. Its tooltip names the ingredients.

Bars with the same contents stack. Containers left over from eating, such as a stew's bowl or the honey bottle, go to the second output slot.

| | | | | |
|---|---|---|---|---|
| <img src="images/items/steel_plate.png" width="32" alt=""> | Smoker | <img src="images/items/steel_plate.png" width="32" alt=""> |  |
| <img src="images/items/steel_gear.png" width="32" alt=""> | <img src="images/items/machine_frame.png" width="32" alt=""> | <img src="images/items/steel_gear.png" width="32" alt=""> | →  Food Fabricator |
| <img src="images/items/steel_plate.png" width="32" alt=""> | <img src="images/items/copper_coil.png" width="32" alt=""> | <img src="images/items/steel_plate.png" width="32" alt=""> |  |

## Energy and upgrades

The Food Fabricator takes energy on every side and has the three upgrade slots of all single machines. With parallel upgrades it presses several identical bars at once, as long as there is enough of every ingredient.
