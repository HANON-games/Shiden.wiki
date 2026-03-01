This page explains variables in Shiden.

## Types of Variables

There are the following types of variables:

|Type|Details|
|-|-|
|UserVariable|Variables saved per save slot|
|SystemVariable|Variables saved in system save|
|LocalVariable|Variables that can only be used within the current scenario|
|PredefinedVariable|Basic configuration values among SystemVariables that are predefined|

## Variable Data Types

There are 7 variable data types:

- Boolean
- String
- Integer
- Float
- Vector2
- Vector3
- AssetPath

> [!NOTE]
> AssetPath type is an alias of String type.
> Internally, it is treated as a String.

## AssetPath Types

AssetPath type has the following types.
If it is Any, any asset can be specified.

- Any
- SlateBrush
- SoundBase
- MediaSource
- Texture
- ForceFeedbackEffect

## Modifying Variables

Variables can be modified using the following commands:

- AssignVariable command
- AssignExpression command
- Calculation command
- Random command

They can also be modified through Blueprint.

## PredefinedSystemVariable

PredefinedSystemVariable includes the following items:<br>
PredefinedSystemVariable stores system variables that may be changed in-game.

|Parameter Name|Details|
|-|-|
|SkipSpeedRate|Specifies the playback speed during conversation skip.|
|MasterVolume|Sets the master volume.|
|BGMVolume|Sets the BGM volume.|
|SEVolume|Sets the SE volume.|
|VoiceVolume|Sets the voice volume.|
|LanguageIndex|Specifies the language setting as a number.<br>0 corresponds to the default language, 1 to language 2, and so on.<br>Note that the language setting is intended for changes at the title, and changing it during gameplay may not work correctly.|
|CharacterWaitTime|Specifies the text speed per character.|
|AutoModeWaitTime|In auto mode, specifies how many seconds to wait after displaying text before moving to the next command.|
|ShouldWaitForVoiceInAutoMode|Specifies whether to wait for voice playback to finish after displaying text in auto mode.|
|VoiceStopCondition|Specifies voice stop settings. Can automatically stop the previous voice when advancing dialogue or when the next voice plays.|
|TextBlipTriggerMode|Specifies whether to play the blip sound at a fixed character interval or a fixed time interval when the text command has a blip sound specified.|
|BlipIntervalSeconds|Specifies the interval in seconds for playing the blip sound when TextBlipTriggerMode is set to TimeInterval.|
|BlipIntervalCharacters|Specifies the interval in characters for playing the blip sound when TextBlipTriggerMode is set to CharacterInterval.|
|SkipCondition|Specifies the conditions under which text can be skipped.|
|ClickWaitingGlyph|Specifies the click waiting glyph.|
|IsGalleryMode|Specifies whether gallery mode is active.|
|PlatformName|Contains the platform name. This value is automatically updated.|

## Changing PredefinedSystemVariable Default Values

Default values for PredefinedSystemVariable can be specified in ProjectSettings.<br>
To reflect these default values in the editor, open Shiden Debugger and click `Reset Predefined System Variables of System Save`.<br>

> [!IMPORTANT]
> The saved system save values take precedence over the settings. If you change the default values, don't forget to overwrite the system save with the default values.

![image](img/variables01.png)
