# Adding a new locale
The easiest way to create a new locale is to copy the "en-US.json", rename it to your locale and then replace every value with the correct translation. You can also copy the empty template below:
```json
{
    "character.badeline.name": "",
    "character.ex.name": "",
    "character.granny.name": "",
    "character.madeline.name": "",
    "character.madeline_mirror.name": "",
    "character.madeline_phone.name": "",
    "character.mom.name": "",
    "character.mom_phone.name": "",
    "character.oshiro.name": "",
    "character.theo.name": "",
    "character.theo_mirror.name": "",

    "portrait.angry.name": "",
    "portrait.angryAlt.name": "",
    "portrait.concerned.name": "",
    "portrait.creepA.name": "",
    "portrait.creepB.name": "",
    "portrait.deadpan.name": "",
    "portrait.determined.name": "",
    "portrait.distracted.name": "",
    "portrait.drama.name": "",
    "portrait.excited.name": "",
    "portrait.freakA.name": "",
    "portrait.freakB.name": "",
    "portrait.freakC.name": "",
    "portrait.laugh.name": "",
    "portrait.lostcontrol.name": "",
    "portrait.mock.name": "",
    "portrait.nailedit.name": "",
    "portrait.nervous.name": "",
    "portrait.normal.name": "",
    "portrait.panic.name": "",
    "portrait.peaceful.name": "",
    "portrait.sad.name": "",
    "portrait.sadder.name": "",
    "portrait.scoff.name": "",
    "portrait.serious.name": "",
    "portrait.sidehappy.name": "",
    "portrait.sidesuspicious.name": "",
    "portrait.sideworried.name": "",
    "portrait.sigh.name": "",
    "portrait.surprised.name": "",
    "portrait.thinking.name": "",
    "portrait.together.name": "",
    "portrait.togetherZoom.name": "",
    "portrait.upset.name": "",
    "portrait.worried.name": "",
    "portrait.worriedAlt.name": "",
    "portrait.wtf.name": "",
    "portrait.yell.name": "",
    "portrait.yolo.name": "",

    "interaction.command.failed.reply": "",
    "interaction.command.cooldown.reply": "",

    "command.dialog.name.strict": "",
    "command.dialog.description": "",
    "command.dialog.option.text.name.strict": "",
    "command.dialog.option.text.description": "",
    "command.dialog.option.portrait.name.strict": "",
    "command.dialog.option.portrait.description": "",
    "command.dialog.option.direction.name.strict": "",
    "command.dialog.option.direction.description": "",
    "command.dialog.option.direction.choices.left": "",
    "command.dialog.option.direction.choices.right": "",
    "command.dialog.option.flipped.name.strict": "",
    "command.dialog.option.flipped.description": "",
    "command.dialog.option.upside_down.name.strict": "",
    "command.dialog.option.upside_down.description": "",
    "command.dialog.subcommand.badeline.name.strict": "",
    "command.dialog.subcommand.badeline.description": "",
    "command.dialog.subcommand.ex.name.strict": "",
    "command.dialog.subcommand.ex.description": "",
    "command.dialog.subcommand.granny.name.strict": "",
    "command.dialog.subcommand.granny.description": "",
    "command.dialog.subcommand.madeline.name.strict": "",
    "command.dialog.subcommand.madeline.description": "",
    "command.dialog.subcommand.madeline_mirror.name.strict": "",
    "command.dialog.subcommand.madeline_mirror.description": "",
    "command.dialog.subcommand.madeline_phone.name.strict": "",
    "command.dialog.subcommand.madeline_phone.description": "",
    "command.dialog.subcommand.mom.name.strict": "",
    "command.dialog.subcommand.mom.description": "",
    "command.dialog.subcommand.mom_phone.name.strict": "",
    "command.dialog.subcommand.mom_phone.description": "",
    "command.dialog.subcommand.oshiro.name.strict": "",
    "command.dialog.subcommand.oshiro.description": "",
    "command.dialog.subcommand.theo.name.strict": "",
    "command.dialog.subcommand.theo.description": "",
    "command.dialog.subcommand.theo_mirror.name.strict": "",
    "command.dialog.subcommand.theo_mirror.description": "",
    "command.dialog.reply": "",

    "command.postcard.name.strict": "postcard",
    "command.postcard.description": "Create a new postcard",
    "command.postcard.option.to.name.strict": "to",
    "command.postcard.option.to.description": "The name of the recipient",
    "command.postcard.option.content.name.strict": "content",
    "command.postcard.option.content.description": "The content of the postcard",

    "command.list.name.strict": "",
    "command.list.description": "",
    "command.list.option.name.strict": "",
    "command.list.option.description": "",
    "command.list.embed.title": "",

    "command.config.name.strict": "",
    "command.config.description": "",
    "command.config.option.webhook.name.strict": "",
    "command.config.option.webhook.description": "",
    "command.config.reply.webhook.isEnabled": "",
    "command.config.reply.webhook.hasEnabled": "",
    "command.config.reply.webhook.isDisabled": "",
    "command.config.reply.webhook.hasDisabled": "",
    "command.config.reply.webhook.permission": ""
}
```
# Adding a new character
## The .json file
First you need to create a new .json file in the `./data/characters/` folder. The name of this is file is going to be used to fetch the character's portrait image files and localization keys, so avoid putting uppercase, space and/or special characters. The name that will be displayed to users will be defined later in the "locales" folder.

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
Then you need to add your character's portrait image files. They must be in a .png format, and must be placed in `./assets/portraits/{character}` where `{character}` is the file name of your character's .json file. The name of your portrait has to match the name you defined in that .json file.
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