# Result reference

Results are triggered when a map item is clicked or an action is proceeded. They are commands that make the game progress and give feedback to the player.

An action is an object with commands as keys and command arguments as values.

## text

`string` or `array` of `string`

The text command displays a text feedback. For a single paragraph use a string value. For multiple paragraphs use an array of strings.

The text command is the only one not that makes an action count as useless for hints even if the action is proceeded.

## item

`string` or `array` of `string`

Add an item or multiple items to the available ones. Use the item code as value and put them in an array to discover multiple items at once.

## remove_item

`string` or `array` of `string`

Remove an item from available ones. As for `item` use an array of codes to remove multiple items. If an item is not available, it is ignored.

## inventory

`inventory object`

Set an item to one or multiple inventory locations. Use inventory locations as keys and item codes as values.

## remove_inventory

`inventory object`

Remove an item to one or multiple inventory locations. Use inventory locations as keys and item codes as values.

If the item is not in the given inventory location, it is ignored.

## set

`variable object`

Set one or more values to variables. Use variable names as keys and values as values.

## move_to

`integer` or `next`

Move to an other game state. If the value is an integer, the game goes to the given state, starting from 0. If the value is the string "next", it goes to the following state.

## congratulations

`integer`

End the game with an happy end. The value is the index in `good_ends`, starting from 0.

## game_over

End the game with a bad end. The value is the index in `bad_ends`, starting from 0.