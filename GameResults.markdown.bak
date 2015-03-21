# Actions and results

Actions and results are the core of interactivity for your game. Users will try anything and most likely stupid actions by combining an action with some targets.

Each defined action has a result. Clicking on a map item will also trigger a result as seen previously in [defining maps](/you-did-it/pages/GameStates).

## Actions

An action is broken into two parts. The actual `action` and it's associated `result`.

Each `state` has an `actions` attribute that is an array of actions.

The `action` part is an array holding an action code as defined in [initial data](/you-did-it/pages/GameStart) followed by the targets. A target may be an object, an item in inventory or even an inventory location.

For example an action can be defined this way:

    'action': ['take', 'key']

or for multiple targets:

    'action': ['unlock', 'chest', 'key']

## Results

Results define what happens when an action is triggered or a map-item is clicked. There can be only one result or multiple ones.

Results are defined by codes, each one having it's own syntax.

For exemple the `text` result shows a text. The `item` adds an available item to pick for action targets.

The most usefull results are explained here, see the full reference for all results.

### Text

`text` action can be a single string to display one paragraph or an array of strings for multiple paragraphs. As we have seen before:

    'text': "You clicked on the rectangle"

    'text': ["The door is facing you, closed.", "It is a strong wooden door with a metal lock on it."]

### Item

`item` action adds an item to target for actions. It is like discovering something.

    'item': 'lock'

### Inventory

Almost like `item`, `inventory` adds an item somewhere in the invertory to use. `inventory` uses a json object with locations as keys and values as items.

    'inventory': {'body': 'leather armor', 'legs': 'boots'}

### Move to

`move_to` is used to progress in the game. The special `move_to` `next` makes the game progress to the next defined state. Use it when the player is doing the right action to advance.

    'move_to': 'next'

### Ending the game

`congratulations` and `game_over` allow to move to a good end or bad end screen that will be defined just after.

They both use the number of ending, starting from 0

    'congratulations': 0
    'game_over': 0

Defining endings will be discussed just after.

## Putting things together

Lets extends a bit the previous state example to add some actions and results.

In this state the player has to inspect the door to find the lock and use the key to open it and go through the next state.

    var states [
        {
            'picture': 'pictures/state1.png',
            'big_picture': 'pictures/state1big.png',
            'story': [
                "You have now reached the top of the tower.",
                "It's rather cold and the cells should be near",
            ],
            'map': 'images/state1map.png',
            'map-items': [
                {'shape': 'rect', 'area': '263,44,298,108', 'result': {'text': ["The door is facing you, closed.", "It is a strong wooden door with a metal lock on it."], 'item': 'lock'}},
            ],
            'actions': [
                {'action': ['unlock', 'lock', 'key'], 'result': {'text': 'The key turns in the lock and the door opens', 'move_to': 'next'}
            ],
        }
    ];

Now the only missing parts is [defining endings](/you-did-it/pages/GameEndings)