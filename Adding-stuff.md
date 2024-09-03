# Adding a new character
## The .json file
First you need to create a new .json file in the "characters" folder. The name of this is file is going to be used to fetch the character's portrait image files and localization keys, so avoid putting uppercase, space and/or special characters. The name that will be displayed to users will be defined later in the "locales" folder.

For now your .json file should look like this:
```json
{
    "portraits": [""],
    "textbox": ""
}
```
The "portraits" property contains an array of string. Each string is the name of a portrait and just like the file name, it is used to fetch image file and key. The "textbox" property is just the file name of the textbox used by this character (without the .png extension)

Below here is an exemple of a character .json file named "Steve Craft":
```json5
//steve_craft.json
{
    "portraits": ["normal", "suspicious"],
    "textbox": "badeline"
}
```
## Portrait image files
Then you need to add your character's portrait image files. They must be in a .png format and for now in a 215x215 resolution (or 860x860 if you want your portrait to stick out of the dialog box like Badeline's Freak B portrait). They must be placed in `./assets/portraits/{character}` where `{character}` is the file name of your character's .json file. The name of your portrait must match the name you defined in that .json file.
## Localization keys
Finally you need to define the localization keys of your character. There are three keys that are required:
- `"character.{character}.name"`
- `"command.dialog.subcommand.{character}.name.strict"`
- `"command.dialog.subcommand.{character}.description"`

Where `{character}` is the file name of your character's .json file. The value of these keys are what will be shown to the user. These keys must be defined in "en-US.json" and they are optionnal in other locales, this is because "en-US" is the default locale that the bot will use when it encounters and unsupported locale.

Additionnal keys might be required if you defined entirely new portraits in your character: `"portrait.{portrait}.name"` where {portrait} is the name of one of your character's unique portrait.

Here's the keys that the "Steve Craft" example character from above needs to add:
```json5
{
//stuff...
"character.steve_craft.name": "Steve Craft",
"portrait.suspicous.name": "Suspicous",
"command.dialog.subcommand.steve_craft.name.strict": "steve_craft",
"command.dialog.subcommand.steve_craft.description": "Create a new Steve Craft dialog box",
//other stuff...
}
```
Notice how we didn't need to add a key for the "normal" portrait, this is because it is already defined.
# Adding a new textbox
It's as simple as placing the image file of the textbox in `./assets/textboxes/`. To use it, simply open a character's .json file and edit the "textbox" property with the file name of your textbox.