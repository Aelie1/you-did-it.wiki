# Using default picture

If you don't set a `picture` attribute in a state, the image zone will be hidden which can result in inconsistent interface from one state to an other.

You can set a default picture to use whenever a state doesn't have one. This picture is held in `default_picture` in the game file.

As for `picture` it points to a file relative to the game folder.

    var default_picture = 'images/default.jpg';

