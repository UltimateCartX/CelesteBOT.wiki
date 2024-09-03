## Assets
Contains image files for portraits and textboxes as well as the webhook logo and the Renogare font. Each folder in "portraits" corresponds to a character, and each image file to a portrait of that character. Each image file in "textboxes" corresponds to a text box a character can use in their dialog.
## Characters
Contains a .json file for each character. The .json file defines what portraits this character has and what textbox it should use. The name of the .json *is* the name of that character that will be used when fetching its portrait files and localization keys. The "portraits" property is an array of string containing the names of the portraits that will be used when fetching its image file and localization key. The "textbox" property is the file name of the textbox that the character will use in their dialog. More information on [Adding stuff](https://github.com/UltimateCartX/CelesteBOT/wiki/Adding-stuff#adding-a-new-character)
## Locales
Contains a .json file for each locale. The .json file holds a list of keys and their value. When the bot needs a localized string, it uses a localization key, this key is then translated according to these files. More information on [Adding stuff](https://github.com/UltimateCartX/CelesteBOT/wiki/Adding-stuff#adding-a-new-locale)
## config.json
Holds the bot's token and application id.
## Commands, Events and Utils
Contains various .js file. Do not modify these files unless you know what your doing.