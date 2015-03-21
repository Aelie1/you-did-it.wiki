# States reference

States are hold in `states` global game variable as an array of state objects. A state has the following attributes

## State object

* `big_picture` (`optional` `string`): path relative to the game folder to the big picture, viewed when clicked on the picture
* `picture`: (`optional`, `string`) path relative to the game folder to the picture
* `story`: (`array` of `string`) paragraphs displayed to describe the scene
* `map`: (`string`) path relative to the game folter to the map picture
* `map-items`: (`array` of map items) clickable items on the map with result (see below)
* `actions`: (`array` of state actions) list of actions with their result for this state (see below)
* `hints`: (`optional` `array` of `string`) hints available for this state in order of appearance

## Map item

A map item describes a clickable area on the map that triggers a result. A map item is described as follow:

* `shape`: (`string`) area shape, can be any of valid html shape attribute for a map tag that is `rect`, `circle` or `poly`.
* `area`: (`string`) area coordinates according to its shape. For a `rect` it is `x1, y1, x2, y2` with x1 and y1 the coordinates of the top left point and x2 and y2 the coordinates of the bottom right point. For a `circle` it is `x, y, radius` with x and y the center coordinates. For a polygon it is a succession of `x` and `y` for all the points.
* `result`: (result object) the result triggered when the item is clicked. See [result reference](/you-did-it/pages/RefResult)

## State action

A state action holds an action reference and the result triggered when the action is done. It can also hold conditions to trigger a result or an other.

* `action`: (`array` of `string`) the list of action and target codes that is catched by the state action. A `wildcard` (noted `*`) matches any code
* `result`: (result object) the result triggered when the action is proceeded
* `if`: (`optional` condition object) the condition required for the result to be triggered
* `else`: (`optional` result object) the result triggered instead of `result` when the action is proceeded but the `if` condition is not met
* `hint_count`: (`optional` `integer`) the number of useless action counted for displaying hints when the action is proceeded. Default is 1 if the result only displays text, 0 otherwise.

All actions are checked in the order they are declared when an action is done. If the action matches the `action` value checks are done in that order:

* If there is no `if` the `result` is triggered and parsing stops. That is only the first matching action is triggered, use wildcard in latest actions to prevent them blocking more precise actions.
* If there is a `if` the condition is checked. If met the `result` is triggered and parsing stops. If it is not met the `else` result is triggered if present and parsing stops. If absent the next action is checked.
* Otherwise the next action is checked until the last one

See also [result reference](/you-did-it/pages/RefResult) and [condition reference](/you-did-it/pages/RefCondition)