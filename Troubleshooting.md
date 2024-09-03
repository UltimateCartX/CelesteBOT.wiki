# Errors
## Error: Invalid locale, not parseable by Discord
Discord only accepts some locales, make sure the locale you're adding is supported by Discord by checking the [Discord API Reference](https://discord.com/developers/docs/reference#locales)
## Error: Could not create character: File is not valid JSON
Make sure your character's .json is in a valid JSON format. You can copy an existing character's .json file as a template or use an online JSON validator if you have trouble.
## Error: Could not create character: error(s) have occurred while creating character
One or multiple different errors occurred when the bot attempted to created a character from a .json file. These errors can be troubleshooted below:
### Error: Character/Portrait is missing required localization key in "./locales/en-US.json"
Make sure you correctly typed the localization key in the right file. You can copy-paste the given key and ctrl-click the path to open the right file if you have trouble.
### Error: Value of localization key in locale exceeds character limit
Certain keys have a character limit to comply with Discord limitations. Make sure the value of those keys doesn't exceed this character limit.
### Error: Value of localization key in locale contains capital letters, spaces or unsupported symbols
Certains keys are appended with ".strict" and their value can only contain lowercase characters, underscores `_` and dashes `-` to comply with Discord limitations. Make sure the value of those keys does not contain capital letters, spaces or unsupported symbols.
### Error: Character is missing required "portraits" property
Make sure your character's .json file contains a "portraits" property like this `"portraits": ["normal"]`. You can copy an existing character's .json file as a template if you have trouble.
### Error: "portraits" property of character is not an array
Make sure your character's "portraits" property is an array.  
Valid: `"portraits": ["normal"]`  
Invalid: `"portraits": "normal"` / `"portraits": {"normal": "suspicious"}`  
You can copy an existing character's .json file as a template if you have trouble.
### Error: Character doesn't have a portrait
Make sure your character's "portraits" property is not an empty array.  
Valid: `"portraits": ["normal"]`  
Invalid: `"portraits": []`  
You can copy an existing character's .json file as a template if you have trouble.
### Error: Character exceeded limit of 25 portraits
Due to Discord limitations, a character can't have more than 25 portraits. Make sure your character's "portraits" property array size is less than 25.
### Error: "portraits" property of character is not an array of strings
Make sure your character's "portraits" property is an array containing only strings.  
Valid: `"portraits": ["normal"]`  
Invalid: `"portraits": [{"normal": "suspicious"}]` / `"portraits": [["normal"]]`  
You can copy an existing character's .json file as a template if you have trouble.
### Error: Character is missing portrait/textbox image file
Make sure you put the image file in the correct path.
# Warnings
## Warning: Character doesn't have "textbox" property
Make sure your character's .json file contains a "textbox" property like this `"textbox": "default`. If a character doesn't have a "textbox" property, it'll use the "default" textbox.
## Warning: Missing key in locale
This means a locale doesn't contain a key that is present on the "en-US" locale. Make sure to add it. If the bot can't find a key in your locale, it'll default to "en-US".