This page explains various settings and how to modify them.

## Project Settings

The following items can be configured:

|Item Name|Details|
|-|-|
|MasterSoundClass|Specifies the master sound class.|
|BGMSoundClass|Specifies the BGM sound class. SoundCues that use this class or its child classes as their sound class are treated as BGM in Shiden.|
|SESoundClass|Specifies the SE sound class. SoundCues that use this class or its child classes as their sound class are treated as SE in Shiden.|
|VoiceSoundClass|Specifies the Voice sound class. SoundCues that use this class or its child classes as their sound class are treated as Voice in Shiden.|
|SoundClassMix|Specifies the SoundClassMix used in Shiden.|
|ScenarioPaths|Contains pairs of scenario IDs and paths.<br>Used for scenario loading and read status management.<br>As this value is auto-generated, it cannot be edited.|
|PredefinedSystemVariable|Allows setting default values for PredefinedSystemVariable.|
|ScenarioDirectoryPath|Specifies the folder for storing scenarios.<br>Only files within this folder can be loaded as scenarios.|
|MacroDirectoryPath|Specifies the folder for storing macros.<br>Only files within this folder can be loaded as macros.|
|Presets|Saved presets are recorded here.|
|CommandDefinitions|Specifies command definitions.<br>Commands included in these definitions are loaded into the editor.|
|AdditionalTextTypes|Specifies additional Text Types used in Text Widget.|
|DefaultWidgetClass|Specifies the Default Widget used in-game and in preview.|
|UserVariableDefinitions|Allows defining UserVariables.|
|SystemVariableDefinitions|Allows defining SystemVariables.|
|AutoSaveOnMobileAppWillDeactivate|Saves to the `Auto Save` slot just before the application becomes inactive.|
|UserSaveGameClass|Specifies the SaveGame class used as UserSaveGame.|
|SystemSaveGameClass|Specifies the SaveGame class used as SystemSaveGame.|

![image](img/config01.png)

## Editor Preferences

Editor Preferences has two types of settings: project-wide settings and per-user settings.

### Project-wide Settings

The following items can be configured:

|Item Name|Details|
|-|-|
|CommandRedirectors|Specifies CommandRedirectors. When the Shiden editor starts, command names and arguments are rewritten according to these Redirectors settings.|
|DefaultCommand|Specifies the default command name set when adding new lines in the Shiden editor.|
|ExpandPresets|Specifies whether to expand presets when exporting to CSV/JSON.|
|EnableScenarioSync|Specifies whether to enable bidirectional synchronization between scenario assets and external CSV/JSON files.<br>When enabled, external file changes are automatically imported and scenario assets can be exported to external files.|
|ScenarioSyncFormat|Specifies the file format (CSV or JSON) used for scenario synchronization.|
|ScenarioSyncDirectoryPath|Specifies the directory path for scenario file synchronization, relative to the project directory.|

### Per-user Settings

The following items can be configured:

|Item Name|Details|
|-|-|
|PreviewSize|Specifies the size of the preview window.|
|CombineEditorWindows|Specifies whether to combine the scenario editor and preview window into a single window.|
|PreviewPosition|Specifies whether to display the preview window on the left or right side when editor windows are combined.|
|ShidenDebuggerRefreshInterval|Specifies the refresh interval for the debugger.|
|AutoSaveScenario|Specifies whether to enable automatic saving of scenarios.|
|UseAdvancedMode|Specifies whether to use Advanced Mode. Enabling Advanced Mode increases the number of items displayed in the editor.|
|ForceShowAllCommandArguments|Specifies whether to display all command arguments in the editor regardless of visibility conditions.|

![image](img/config02.png)
