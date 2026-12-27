# LanguageAdder

[![latest_release](https://img.shields.io/badge/download-latest_release-blue?logo=github)](https://github.com/ModLaboratory/LanguageAdder/releases/latest)

[简体中文自述文件](README_SChinese.md)

A plugin for adding your custom languages in Among Us.

## Disclaimer

This mod is not affiliated with Among Us or Innersloth LLC, and the content contained therein is not endorsed or otherwise sponsored by Innersloth LLC. Portions of the materials contained herein are property of Innersloth LLC. © Innersloth LLC.

## Demonstrations

![option_menu](/images/english/option_menu.png)

![lang_list](/images/english/lang_list.png)

![example](/images/english/example.png)

An example for replacing hard-coded texts:

![keyboard_binding](/images/keyboard_binding.png)

## Installation

Get the latest version of the mod from [release page](https://github.com/ModLaboratory/LanguageAdder/releases/latest) and download the file you need.

> [!WARNING]
> When downloading, please download the mod archive file with the corresponding bitness for your game platform, otherwise the mod will fail to start. The Epic version is 64-bit, while the Steam version is still 32-bit. However, this is not absolute because the possible change of the future game versions. You can determine the bitness of the game by checking the end of the `UnityCrashHandler*.exe` file name in the game root directory. In the future, Innersloth may make the Steam version of the game 64-bit, so if you encounter a situation where the mod is not loaded after an update to the Steam version of the game, please check whether the file modification date of `\BepInEx\LogOutput.log` is within the last few minutes to confirm whether BepInEx has started successfully. If it has started successfully, then it is an adaptation issue with the new version of the mod itself, so please wait patiently for adaptation; if it has not started successfully, then it is a BepInEx issue. In this case, you need to download the 64-bit version from the [release page](https://github.com/ModLaboratory/LanguageAdder/releases/latest). If you confirm that BepInEx has started successfully and the mod files have been correctly placed in `\BepInEx\plugins\`, but the mod is still not loaded, you can open an Issue and attach `\BepInEx\LogOutput.log` to give me feedback.

If you have already installed BepInEx for your Among Us, you can directly download the `dll` file and place it under `[GAME_ROOT_DIRECTORY]\BepInEx\plugins\`. If the mod does not work, please try updating the version of BepInEx.

## Usage

1. Open Among Us.
2. When the game shows you main menu, press `F1` and then open your Among Us game root directory. Normally, you can see a `Language_Data` folder in your game root directory.
3. In this folder, you can find an example language folder (e.g., `@English_Example`) that is automatically generated based on your current game language. You can also press `F1` to generate an example language file at any time.
4. To create a custom language:
   - Create a new folder inside `Language_Data` with the name of your custom language (e.g., `My English`).
   - Copy the example `TranslationData.json` file into this folder.
   - Edit the `TranslationData.json` file with your translations.
   - (Optional) Create a `ReplacementConfigs.json` file in the same folder for hard-coded text replacements.
5. Press `F2` to reload custom language configurations without restarting the game.

### Folder Structure Example

```
D:\Games\Among Us\
├── Among Us_Data\
├── BepInEx\
├── Among Us.exe
├── ...
│
└── Language_Data\
	├── @English_Example\             # Mod-generated example folder
	│   └── TranslationData.json
	├── My English\                   # Your custom language folder
	│   ├── TranslationData.json      # Your translations
	│   └── ReplacementConfigs.json # Optional: force text replacements
	└── Another Custom Language\
		└── TranslationData.json
```

--------

### `TranslationData.json`

The translation file for your custom language. This file should contain key-value pairs where keys are `StringNames` enum values and values are the translated text.

#### Example

```json
{
  "Base Language": "English",
  "None": "STRMISS",
  "BackButton": "Back",
  "AvailableGamesLabel": "Available Games",
  "CreateGameButton": "Create Game",
  "FindGameButton": "Find Game",
  "EnterCode": "Enter Code",
  "GhostIgnoreTasks": "You're dead. Enjoy the chaos.",
  "GhostDoTasks": "You're dead. Finish your tasks to win.",
  "GhostImpostor": "You're dead. You can still sabotage.",
  "ImpostorTask": "Sabotage and kill everyone.",
  "FakeTasks": "Fake Tasks:",
  "TaskComplete": "Task Completed!",
  ...
  "DetectiveNotesPostIt": "Interrogate crew!",
  "DetectiveNotesSuspectNumber": "{0}:"
}
```

#### Description

- Field `Base Language`: The vanilla language used to spoof the game (and some mods) into thinking it is using. (Acceptable values: `English, Latam, Brazilian, Portuguese, Korean, Russian, Dutch, Filipino, French, German, Italian, Japanese, Spanish, SChinese, TChinese, Irish`)
- Keys correspond to the game's internal member names, so don't edit them or the corresponding translations would not be found.
- Values are your translations.
- If a string is not found in your translation file, it will use English as a fallback.

--------

### `CustomReplacementRule.json` (Optional)

Configuration used to replace hard-coded texts that are not covered by `TranslationData.json`.

#### Example

```json
[
  {
    "key": "Done",
    "value": "完成"
  },
  {
    "key": "(\\d+)\\s*seconds?\\s+remaining",
    "value": "剩余$1秒",
    "isRegex": true
  }
]
```

#### Description

- Field `key`: The exact text or regex pattern to match.
- Field `value`: The replacement text.
- Field `isRegex` (Optional): If `true`, the `key` will be treated as a Regular Expression pattern. In the example above, it matches strings like `10 seconds remaining` and replaces it with `剩余10秒`.
- If `isRegex` is `false` or omitted, the mod performs an exact string match.

--------


<details>
	<summary>Legacy Configuration Usage (obsolete, only for reference)</summary>

### `Languages.json`

The main cofiguration of your custom languages.

#### Example

```json
{
    "Language1":
    {
        "path": ".\\Language_Data\\lang1.lang",
        "base": "English"
    },
    "Language2":
    {
        "path": ".\\Language_Data\\lang2.lang",
        "base": "English",
        "forceReplacementConfigPath": ".\\Language_Data\\my_force_text_replacement_rule.json"
    }
}
```

##### Description

- `Language1` `Language2` is the name of the language, which will be shown in the menu.
- Field `path`: The target file of your translation. In the example above, `.\\Language_DATA\\lang1.lang` `.\\Language_DATA\\lang2.lang` is the path of the file.
- Field `base`: The vanilla language that your custom language is based on. In the example above, `English` is the name of the language that your language is based on. (Acceptable values: `English, Latam, Brazilian, Portuguese, Korean, Russian, Dutch, Filipino, French, German, Italian, Japanese, Spanish, SChinese, TChinese, Irish`)
- Field `forceReplacementConfigPath`: Optional. The value is the path of the target configuration file that records the rule to replace the hard-coded game text. That is to say, you can't find the corresponding translation texts in the translation file that field `path` points to (e.g. Keyboard Binding Settings). 

### `[LANGUAGE]_Example.lang`

The translations of your custom language. You should rename it like `MyOwnLanguage.lang` before modifying it, or you might lose your changes because generating example language files will override it.

#### Example

```json
{
  "None": "STRMISS",
  "BackButton": "Back",
  "AvailableGamesLabel": "Available Games",
  "CreateGameButton": "Create Game",
  "FindGameButton": "Find Game",
  "EnterCode": "Enter Code",
  "GhostIgnoreTasks": "You're dead. Enjoy the chaos.",
  "GhostDoTasks": "You're dead. Finish your tasks to win.",
  "GhostImpostor": "You're dead. You can still sabotage.",
  "ImpostorTask": "Sabotage and kill everyone.",
  "FakeTasks": "Fake Tasks:",
  "TaskComplete": "Task Completed!",
  ...
  "DetectiveNotesPostIt": "Interrogate crew!",
  "DetectiveNotesSuspectNumber": "{0}:"
}
```

##### Description

You can modify the translation texts freely. ~~Any in-game text can be replaced, which means you can even use this method to add translations of phrases commonly used by foreign players, thereby achieving "automatic translation" of messages from foreign players.~~

### `my_force_text_replacement_rule.json` (The target file that the field `forceReplacementConfigPath` in `Languages.json` points to)

Configuration used to replace the texts that are hard-coded in the game, which you can't find the corresponding strings in `[LANGUAGE]_Example.lang`

#### Example

```json
[
    {
        "key": "Done", 
        "value": "完成"
    },
    {
        "key": "(\\d+)\\s*seconds?\\s+remaining",
        "value": "剩余$1秒"
        "isRegex": true
    }
]
```

##### Description

- Field `isRegex`: Optional. Indicates whether the mod should use Regular Expression to match string to replace. If the value is `true`, the mod will use the value of the field `key` to match every text in the game (even it is translated by the game) and use the value of the field `value` to replace the string matched. In the example above, the second translation, which uses Regular Expression, will match strings like `10 seconds remaining` and replace it with `剩余10秒`.
- Field `key`: The exact match of the text you want to translate.
- Field `value`: The translation.

</details>

## Other Features

- You can press `F1` to generate an example language file of the current game language.
- You can press `F2` to reload the configuration of custom languages.
- You can press `F3` to supplement the missing items in the translation file automatically (such as newly added translation items after the game updates).
- The custom language setting will be saved for automatically applying the custom language on the next modded gaming session.
- Language folders starting with `@` will be ignored by the mod.
- Legacy custom language registry configurations will be automatically migrated to the new format. If you're interested in `Languages.json.old`, you can reference `Legacy Configuration Usage` part.
