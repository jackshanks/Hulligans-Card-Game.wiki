# Text
all text used in the godot client for the game must be within the "Localisation/Hulligan - Localisation.csv" file, this file is easiest to edit through any spreadsheet program. [The CSV files must be saved with UTF-8 encoding without a byte order mark](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html#translation-format)

# [Usage](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html#converting-keys-to-text)
Some controls, such as [Button](https://docs.godotengine.org/en/stable/classes/class_button.html#class-button) and [Label](https://docs.godotengine.org/en/stable/classes/class_label.html#class-label), will automatically fetch a translation if their text matches a translation key. For example, if a label's text is "MAIN_SCREEN_GREETING1" and that key exists in the current translation, then the text will automatically be translated.

This automatic translation behavior may be undesirable in certain cases. For instance, when using a Label to display a player's name, you most likely don't want the player's name to be translated if it matches a translation key. To disable automatic translation on a specific node, disable Localization > Auto Translate in the inspector.

## If a node does not auto translate
If a node does not auto-translate the contained text it must have the text value set in code through the localisation server. This is done through the Object.Tr function

[More Information](https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html#converting-keys-to-text)

C# example - 

`level.Text = Tr("LEVEL_5_NAME");`

`status.Text = Tr($"GAME_STATUS_{statusIndex}");`

GdScript Example - 

`level.text = tr("LEVEL_5_NAME")`

`status.text = tr("GAME_STATUS_%d" % status_index)`


# References
https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html

https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_translations.html

https://docs.godotengine.org/en/stable/tutorials/i18n/locales.html