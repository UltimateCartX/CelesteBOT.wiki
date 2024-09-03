# Description
The /dialog is the main command of the bot, allowing you to create a new dialog box.

The dialog box will be either send by the bot directly, or by a webhook depending on the configuration.
# Usage
| Option (\*Required) | Possible Values (*Default*) | Description | Example |
| ------------------- | ----------- | ----------- | --------- |
| Character\*         | badeline / ex / granny / madeline / madeline_mirror / madeline_phone / mom / mom_phone / oshiro / theo / theo_mirror | The character speaking in the dialog box. It also defines the style of the box. | ![](https://github.com/UltimateCartX/CelesteBOT/blob/main/wiki/character.png) |
| Portrait\*          | *depends on the chosen character* | A portrait is an emotion or an action the character performs in the dialog box. Each character has his own set of portraits. | ![](https://github.com/UltimateCartX/CelesteBOT/blob/main/wiki/portrait.png) |
| Text\*              | *\*your text here\** | The text that will be shown inside of the dialog box. |
| Direction           | *Left* / Right | The position of the portrait in the dialog box relative to the text. The character will always look towards the text, unless "Flipped" is set to true. |
| Flipped             | True / *False* | If the character should look *away* from the text. |
| Upside Down         | True / *False* | If the character portrait is upside down. |
## 