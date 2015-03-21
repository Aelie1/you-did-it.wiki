# General game structure#

## The minimal structure

A game is a set of file put in a directory that itself lays in the `games` directory of the engine.

A game is composed of at least 1 file and other optional files. To start a game create first a directory in the games folder. Let's call it my\_game.

Next you need to create in that directory a file named `game.js` with the following content:

    var title = "My game";
    var footer = "";
    var actions = [];
    var locations = [];
    var starting_inventory = {}
    var starting_objects = [];
    var states = [];
    var bad_ends = [];
    var good_ends = [];

And that's it! You are ready to start creating your game! Set the `title` of the game as you wish and follow the tutorial to make your first game.

You can set something in `footer` to display a message at the bottom of the screen. It's a good place to include author, copyright info or such things but be brief. HTML is allowed in footer.

`game.js` is a plain javascript file using JSON to describe data. If you are not confortable with the syntax you should first seek for informations about them.

Next you have to create a file named `language.js` with the following content:

    var default_language = {};

You should now have the following files and folders

    /games/my_game/game.js
    /games/my_game/language.js

Next step is [setting the initial data](/you-did-it/pages/GameStart).

## More files

A game can contain more files with a specified name for styling and translating.

Alternative styling for the game is put in the file named `game.css` and translations are set in a file named `language.js` for the default language and `language-xx.js` for localized ones, with xx standing for the language code.

For example a full game can have the following structure:

    /games/my_game/game.js
    /games/my_game/game.css
    /games/my_game/language.js
    /games/my_game/language-fr.js
    /games/my_game/language-de.js
    /games/my_game/language-es.js

Image resources can be put anywhere in the game folder and it's subdirectories.