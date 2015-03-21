# Translating games

Almost everything in You DID it! can be translated in your language.

Translations are stored in objects with code (generally the default language) and translated string as value.

For example if you set an action pick in your game file, you can translate it by putting this in the French translation file:

    var language = {
    "pick": "Prendre",
    };

## Language files

Language data are stored in files named `language.js` for the default language. Alternate language files matches `language-<code>.js`. For example the French language file will be `language-fr.js`. You can use anything as language code, `fr_FR`, `fr_CA`, `en`, `de` and so on.

### Core language files

Some texts are displayed directly from the engine and not the game. For example hint buttons or or the default message displayed when an action is useless.

The core language files are store in the `core` directory. They are shipped along the engine. You shouldn't edit these files to adapt a game but only to contribute to the engine.

Core codes always start by an underscore (for example `_pick_action`) not to be unexpectedly overriden an a game language file.

That is if you want to change some core texts in a game you can redefine the translations of the underscored codes in your game language files.

Core translations are stored in the variable named `core_language`. The default one uses the special variable `default_core_language`. That is, `language.js` should define `default_core_language` and other language files should define `core_language`.

### Game language files

All game language files are stored directly in the game folder. They uses the same syntax as core translations with an object with codes as keys and translations as values.

The default game language file should define the variable `default_language` and alternate language files should define the one named `language`.

You can redefine core translations in your game files by just defining the same code as in core language file. In that way when upgrading the engine your custom translation is not lost.

## Loading alternate language

If you don't specify an alternate language, the default one defined in `language.js` is picked. To load an alternate language file add `&lang=<code>` to the game url. The code matches the one at the end of the name of the file.

If a code is not translated in the alternate language file, the default one will be used and if it is not present the code will be displayed instead.

