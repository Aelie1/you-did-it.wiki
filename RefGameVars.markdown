# Global game variables

These variables are put directly in `game.js`

## Meta data

### title

`string`

 Holds the title of the game.

### footer

`string`

A small footer note for credits or such things

## Initial game data

### locations

`array` of `string`

Location codes for inventory.

### starting_inventory

`object` with inventory codes as keys and item codes as values.

Defines items codes in inventory at start.

### starting_objects

`array` of `string`

List of items codes discovered at start.

### intro

`array` of intro objects.

Each one is displayed below the other.

#### Intro object

* `big_picture`: (`optional`, `string`) path relative to the game folder to the big picture, viewed when clicked on the picture
* `picture`: (`optional`, `string`) path relative to the game folder to the picture
* `story`: (`array` of `string`) paragraphs displayed above the picture if any

## Game data

### actions

`array` of action definitions.

#### Action object

* `code`: (`string`) identifier used for translation and action parsing
* `targets`: (`integer`) number of targets expected for the action
* `linker`: (`optional`, `string`) alternative translation code to use between two targets

### states

`array` of state objects.

See [state reference](/you-did-it/wiki/RefState)

### bad\_ends, good\_ends

`array` of ending object.

Each one is referenced by its index in the array.

#### Ending object

* `big_picture`: (`optional`, `string`) path relative to the game folder to the big picture, viewed when clicked on the picture
* `picture`: (`optional`, `string`) path relative to the game folder to the picture
* `story`: (`array` of `string`) paragraphs displayed above the picture if any
* `hint_count`: (`optional`, `integer`) only for bad endings, number of useless actions added to the counter for hint displaying

### hintThresholds

`optional` `array` of `integer`

Cumulative number of useless actions to do before showing hints.

Default is [5, 10, 15, 20, 25]
