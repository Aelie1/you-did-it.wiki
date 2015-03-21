# Defining states

States defines game levels. Each state has an illustration picture, a scene picture (the map), a story text and available actions. Each states are defined in the `states` variable which is an array, the first one will be the starting point.

The screen will be broken in three parts, one for the picture, one for the story and one for the map.

* `big_picture`: url from your game folder to the full sized illustration picture (viewed by clicking on the illustration picture)
* `picture`: url from your game folder to the illustration picture shown on game screen
* `map`: url from your game folder to the map picture
* `map-items`: an array of map actions (discussed below)
* `story`: an array of strings, each one is a paragraph
* `actions`: an array of possible actions (discussed below)

## The picture

The picture of the state is handled by two variables: `picture` and `big_picture`.

`picture` is a link to an image in the game directory that is shown directly on the screen, while `big_picture` is the image shown fullscreen when clicking on the picture.

Both are relative to the game directory, that is for my_game if you have the following files

    my_game/game.js
    my_game/pictures/state1.png
    my_game/pictures/state1big.png

your state should be defined this way

    var states [
        {
            'picture': 'pictures/state1.png',
            'big_picture': 'pictures/state1big.png',
            ...
        }
    ];

## The story

The story is a text that will describe the situation. While the picture does it in a visual way, the story can be more detailed and provide non visual clues.

The story is an array of text set in `story`. Each text is one paragraph.

For example your story could be like this:

    var states [
        {
            'story': [
                "You have now reached the top of the tower.",
                "It's rather cold and the cells should be near",
            ]
            …
        }
    ];

## The map

The map will bring the first interaction between the player and the scene. It will allow to examine elements in the scene and discover items

The map is defined by two elements, `map`and `map-items`.

`map` points to the picture shown on screen to let the player click on it. As for picture it is relative to the game directory.

`map-items` is an array defining which zones are clickable and what happens when clicking on it. The area is defined like a map html tag with a shape and area elements.

`shape` sets the area shape, like for the html tag. It can be for example `rect`, `circle`, everything accepted by the shape html element.

`area` completes the shape element to describe the clickable area. Depending on the shape it will have it's own syntax, but it is the same as the html element. For a circle for example it is `x, y, radius`. For a rectangle it is `x, width, y, height`.

Finally a map item has a `result` attribute. This one will be discussed later but it describes what happens when clicking on the area.

For example:

    var states [
        {
            'map': 'images/state1map.png',
            'map-items': [
                {'shape': 'rect', 'area': '263,44,298,108', 'result': {'text': "You clicked on the rectangle"}},
                {'shape': 'circle', 'area': '276,162,18', 'result': {'text': "You clicked on the circle"}},
            ]
            …
        }
    ];

## Putting all together

Your first state should look like this once all elements are defined:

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
                {'shape': 'rect', 'area': '263,44,298,108', 'result': {'text': "You clicked on the rectangle"}},
                {'shape': 'circle', 'area': '276,162,18', 'result': {'text': "You clicked on the circle"}},
            ]
        }
    ];

Once our first state is defined, running the game should show it but you can't really do anything for now. The next part will talk about [actions](/you-did-it/pages/GameResults), for the map and for using items.