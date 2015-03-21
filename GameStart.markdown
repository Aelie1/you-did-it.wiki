# Setting initial data

Before editing the game itself you have to set a couple of things to run through the whole game. This page will describe `actions`, `locations`, `starting_inventory` and `starting_objects` from the game file.

## Setting actions

Actions are generaly verbs like take, unlock, move etc that allow to do something with other things. The game lists all actions on the screen and the player has to pick on of them, pick one or more targets do to thing.

All actions are set in the array variable named `actions`. An action must have a `code` and `targets` count. It may have `linker` to change the word used to link the action to a target.

`code` will be used later to identify the action and translate it (even in default language to have short keywords). By default it is also displayed on screen if it is not set in any translation file.

`targets` indicate the number of targets to pick to complete the action. For example take requires one target (take what). Unlock may have two targets (unlock what with what)

The optional `linker` allows to change the word used between targets. If we want 'move something to somewhere' we have 2 targets but it will display 'move x with y'. Setting the linker to 'to' will display 'move x to y'.

If there are more than 2 targets, linker is an array for each linker word.

To continue with my_game set the actions as follow:

    var actions = [
        { 'code': 'take', 'targets': 1},
        { 'code': 'unlock', 'targets': 2},
        { 'code': 'push', 'targets': 2, 'linker': 'to'},
    ];

## Setting inventory locations

The `locations` variable holds emplacements for the player's inventory, or anything that the player is holding or wearing. Set all emplacements in the array, they will appear on screen in the inventory part.

Locations are pickable for targets, as well as the item in it if any. The code you put in `locations` will be used later in actions.

As for actions, the code can also be used in translation files to change the display.

Let's define locations for my_game as follow:

    var locations = [
        'hand',
        'body',
        'arms',
        'legs',
    ];

## Add items in inventory

`starting_inventory`, as it name says, defines which items are already in inventory right at the start of the game. Set items with key/value pairs for location and item code. The key is one of those set in `locations`, the value can be anything, it will create an object.

For my_game, set the `starting_inventory` like this:

    var starting_inventory = {
        'hand': 'key',
    };

## Setting objects

Objects lay around the scene and can be discovered by examining them. They are also used as target for actions. If you want some objects to be available without inspection, add their code to `starting_objects`.

Continuing with my_game, set as follow:

    var starting_objects = [
        'chest',
    ];

Now if we run the game again, we have some data in panel, but still nothing to do. Let's continue by setting a context to play with by defining a [game state](/you-did-it/pages/GameState).