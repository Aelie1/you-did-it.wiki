# Conditions and variables

Complex games may require to track things done by the player across states.

Variables store a value that can be set in a `result` then checked against some condition to trigger a result or an other.

## Setting values

Values are set in results by using `set` in a `result`. It references variables as key and values as values. The sample below will set var1 to value1 and var2 to value2 once the result is triggered.

    'result': {'set': {'var1': 'value1', 'var2': 'value2'}}

## Checking conditions

An action can trigger multiple results according to conditions.

A condition is set in an `action` object of the state. When adding an `if` element in it the `result` is applied only if the conditions are met. An optional `else` element contains the result that is triggered instead of the one in `result` when the condition is not met.

If the condition is not met and there is no `else` the action is ignored and the next is checked.

So an `action` object is defined this way:

    {'action': ['take', 'key'], 'if': [ ... ], 'result': { ... }, 'else': { ... }}

### Condition object

The object defined in `if` is an array of keywords of checks to be done and boolean operators. Arrays in `if` are considered like parenthesis. The syntax is near to natural.

Be carefull that conditions are proceeded by order of appearance if you don't group them in arrays. There is no order defined by operators unlike logical arithmetic.

#### Is in

`is in` (or `in` for more code style) checks if the argument before is in the argument after. The second argument may be 'items', an inventory location or 'inventory'. The negative form is `is not in` or `not in`.

The example belows shows a different text the first time while the lock is being discovered.

    'if': ['lock', 'is in', 'items'], 'result': {'text': "It's locked"}, 'else': {'text': "A lock is preventing from opening the emplacement", 'item': 'lock'}

#### Is

`is` checks that the variable named before (previously set by `set`) has it's value equal to the argument after. `is not` is the contrary.

    'if': ['light', 'is', 'on'], 'result': {'text': "Wow, what a painting!"}, 'else': {'text': "It's too dark here"}

#### Combining conditions

Conditions can be combined either by `and` or `or`. When using a combinaison operator, the operations before and after are checked against this operator. Again use arrays to group conditions.

For a full example:

    'if': ['lock', 'is in', 'items', 'and', ['light', 'is', 'on', 'or', 'window', 'is', 'opened']

It will trigger the result when the lock is discovered and either the light is on or the window is opened.

If you don't put arrays it will trigger the result when the lock is discovered and the light is on but also if the window is opened no matter the lock and light states.