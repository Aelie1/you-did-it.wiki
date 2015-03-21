# Giving hints

Sometime your player will be stuck not knowing what to do. You can provide some hints once a given amount of actions has been tried unsuccessfully.

## Defining hints

Each state has it's own `hints` array. The first string will be displayed once the first tries threshold has been reached, the second when the second threshold is reached and so on.

    var states = [
        {
            'story': …,
            'actions': …,
            'hints': [
                "I'm pretty sure I can open this door",
                "Hey, what about this key I've found previously?",
            ],
    ];

By default, the first hints appears every 5 useless actions.

## Controlling hints appearance

If you want not to ease the work of your player, you can make hints appear later or set some actions not to count as useless ones.

### Number of tries

The thresholds are stored the global variable `hintThresholds` defined in the engine. This variable can be overriden in your game script to make it tougher or easier.

Say if you want the first hint appear after 10 tries, then other ones after 20 tries:

    var hintThresholds = [10, 30, 50, 70, 90];

### Ponderate actions

Some actions may not trigger hints, while other can make them appear faster.

By default every action that doesn't make the game progress (just displaying a text is not progressing) count as one useless action.

You can change this count on every action by adding the attribute `hint_count` on them. The following action will count as 3 useless ones when done instead of one (note: you can also set it to 0):

    {'action': ['do', 'stupid_thing'], result: {'text': "What do you have in mind?"}, 'hint_count': 3}

You can also define some game over to count as multiple useless actions. By default once a `game_over` is triggered, it counts as 1 useless action (even if the game progressed in a way).

Set `hint_count` on the game over definition to add more action count.

    var bad_ends = [
        {
            'hint_count': 10,
            'story': […],
        }
    ];