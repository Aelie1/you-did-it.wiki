# Adding an introduction

If you feel the story of your first state is a bit too long to set up the place, you should add an introduction to have more space.

An introduction allows you to put a lot more text and images before starting the game.

The syntax is almost the same as for states but can hold multiple objects. The introduction is held in `intro` in the game file which is an array of story objects, each one holding a picture and a text.

    var intro = [
        {
            'big_picture': 'images/intro1_big.jpg',
            'picture': 'images/intro1.jpg',
            'story': [
                "…",
                "…",
             ]
        }
    ];

The picture appears below the text. If you want to put a picture first don't put story in the object.

You can add as much story objects in `intro`.