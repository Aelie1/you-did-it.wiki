# Endings

There are two kinds of ending in You DID it! Good ending and bad endings.

Good endings are ways to complete the game, like happy-ends. Once a good end is reached, the game is completed and over.

Bad endings are more like game over. Once a bad ending is reached, the player has lost but can continue to try other things to progress.

Both ends share the same structure. Good endings are stored in `good_ends`, bad ones in `bad_ends`. Both are an array to provide one or more of each.

## Ending syntax

An ending has only one mandatory variable: `story`. Other are optional, `picture`, `big_picture` and for bad ending only `hint_count`.

`story` is an array of texts for each paragraph, describing the ending.

`picture` and `big_picture` links to an image from the game directory to display below the story. Clicking on the picture shows the big picture if it has any.

`hint_count` is used only on bad endings and defines how many points it gives toward showing hints. If not present, it is considered as 1.

For example your endings could be like that:

    var bad_ends = [
        {
            'big_picture': 'images/bad1.png',
            'picture': 'image/bad1_small.png',
            'story': [
                "Sorry, but your princess is in an other castle.",
                "But now that the door is locked there's little hope for you to save her.",
        },
    }
    var good_ends = [
        {
            'big_picture': 'images/good1.png',
            'picture': 'image/good1_small.png',
            'story': [
                "You open the cell and see the princess waiting for you.",
                "She's so happy that she falls in love and the kingdom can leave in peace.",
        }
    ]