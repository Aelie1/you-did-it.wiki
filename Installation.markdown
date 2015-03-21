# Install and run You DID it!

## Getting the engine and games

You DID it is broken into two parts. The engine and games. One engine can be installed to run multiple games.

Grab the source from the git repository unless you had and archive to unzip.

And that's it. There's no further configuration step. Just upload it to your website or use it locally.

For now no games are available to download.

## Adding games

Once the engine is installed you should have a directory named `games` in it. Put game directories in there.

## Linking to games

If you just link to index.html, you will get an error telling the game is not loaded. In fact you didn't specified which game to load.

### Telling which game to load (mandatory)

For this add the following code at the end of the url, after index.html or if you omit it after the last /

`?g=<a game directory>`

`<a game directory>` must match (with the same case to be compatible with most servers) a directory name that you put in `games`

### Use alternative languages (optional)

If the game has multiple languages available, you can tell which language to use by appending after everything

`&lang=<language code>`

You can see if the game has translations available in the game directory. If there are files named `language-XX.js` the game is available in language XX (i.e. fr, en, de, sp...)

### Full example

For example let's say you installed a game named `my_game` and you want to run it in French, your url will end by `index.html?g=my_game&lang=fr`

To run it on the default language just put `index.html?g=my_game`