This page explains the commands available in Shiden.

## Text Command

This command displays text in the message window.<br>
You can insert variable values using `{ variable_name }`.<br>
If the variable name contains `:`, escape it like `\:`.<br>
Variable prefixes are as follows:

- `{ System::variable_name }` SystemVariable
- `{ Local::variable_name }` LocalVariable
- `{ Predefined::variable_name }` PredefinedSystemVariable

Voice track ID will be 0.<br>
You can add a wait time before showing the next character by writing `<wait time="1.0"/>`.<br>
You can also use special characters like `&lt;` and `&gt;`.

|Parameter Name|Details|
|-|-|
|TextWidgetName|Specifies the text widget name where text will be displayed.|
|TextType|Specifies the text type. The display frame changes based on this type.|
|Text|Specifies the text to display.|
|WaitForInput|Specifies whether to wait for user interaction after text display.|
|InstantTextDisplay|Specifies whether to display text immediately.|
|Voice|Specifies the voice to play alongside the text.|
|VoiceTrackId|Specifies the voice track ID.|
|TextBlip|Specifies the text blip sound.|
|DisableAutoStopPreviousVoices|Specifies whether to prevent stopping the previous voice playback, even when the setting to stop previous voices<br>during dialogue advancement or voice playback is enabled.<br>Use this when you want voices to overlap.|
|ContinueFromThePreviousText|Specifies whether to append to the previous text.|
|Language 2|Specifies the display text for the second language.|
|Language 3||Specifies the display text for the third language.|
|Language 4|Specifies the display text for the fourth language.|
|Language 5|Specifies the display text for the fifth language.|
|Language 6|Specifies the display text for the sixth language.|
|Language 7|Specifies the display text for the seventh language.|
|Language 8|Specifies the display text for the eighth language.|
|Language 9|Specifies the display text for the ninth language.|
|Language 10|Specifies the display text for the tenth language.|

## Image Command

This command displays images.<br>
If no image is specified, Position, Size, and SizeToContent values are ignored, and the current image fades out.<br>
Step is only used when the function is Step.<br>
Blend factor is only used when the function is Ease.<br>
For SlateBrush created from materials, since fade doesn't work, please adjust transparency separately.

|Parameter Name|Details|
|-|-|
|SlotName|Specifies the slot where the image will be displayed.|
|Image|Specifies the image to display. If not specified, the image will fade out.|
|OverwritePosition|Specifies the position to override when displaying the image.|
|OverwriteSize|Specifies the size to override when displaying the image.|
|OverwriteSizeToContent|Specifies the SizeToContent setting to override when displaying the image.|
|FadeFunction|Specifies how the fade works.|
|FadeDuration|Specifies the fade duration in seconds.|
|Steps|Specifies the number of steps, used by the Step fade function.|
|BlendExp|Specifies the exponent used by certain blend functions to control the shape of the curve.|
|WaitForCompletion|Specifies whether to wait for animation completion before proceeding to the next command.|

## Sound Command

This command plays audio sources.<br>
There are three types of Sound:<br>
Note that SoundCue used in this command must have appropriate sound class specified.<br>
For example, with default settings, SoundCue for BGM must have SC_ShidenBGM specified.

|Name|Function|
|-|-|
|BGM|Can play multiple simultaneously with different track IDs.<br>Can stop by specifying track ID.|
|SE|Track ID is invalid.<br>Can play multiple simultaneously without limit.<br>Cannot be stopped.|
|Voice|Can play multiple simultaneously with different track IDs.<br>Can stop by specifying track ID.<br>Previous audio stops when advancing dialogue (configurable in settings).|

Leave the source empty to stop.<br>
Disable Auto Voice Stop value is only valid for Voice.<br>
Start Time value doesn't seem to be reflected for MetaSound Source.

|Parameter Name|Details|
|-|-|
|SoundType|Select the type of sound.|
|TrackId|Specifies the track ID for playback.<br>If a sound is already playing on that track ID, it will be stopped.<br>This item is invalid for SE.|
|SoundSource|Specifies the sound source to play.<br>If empty, stops the currently playing sound on that track ID.|
|Volume|Specifies the playback volume.|
|Pitch|Specifies the sound pitch.|
|StartTime|Specifies the starting position of the sound.|
|FadeType|Specifies whether to fade in or fade out the sound.|
|FadeFunction|Specifies how the fade works.|
|FadeDuration|Specifies the fade duration in seconds.|
|DisableAutoStopPreviousVoices|Only valid for Voice.<br>Specifies whether to prevent stopping the previous voice playback, even when the setting to stop previous voices<br>during dialogue advancement or voice playback is enabled.<br>Use this when you want voices to overlap.|
|WaitForFadeCompletion|Specifies whether to wait for fade completion.|
|WaitForSoundCompletion|Specifies whether to wait for sound completion.<br>Note: This will cause an error if the specified SoundCue is set to loop.|
|UseGlobalBGM|Specifies whether to use global BGM.<br>Global BGM can be played across scenarios.|

## AdjustBGMVolume Command

This command adjusts the volume of currently playing BGM.<br>
If the volume is set to 0, it stops the BGM.

|Parameter Name|Details|
|-|-|
|TrackId|Specifies the target BGM track ID.|
|Volume|Specifies the playback volume.|
|FadeFunction|Specifies how the fade works.|
|FadeDuration|Specifies the fade duration in seconds.|
|WaitForCompletion|Specifies whether to wait for volume adjustment completion.|

## Options Command

This command displays option.

|Parameter Name|Details|
|-|-|
|DestinationVariableKind|Specifies the type of variable to store the selection result.|
|DestinationVariableName|Specifies the name of the variable to store the selection result.<br>After a choice is made, this variable will be assigned a value from 0-4 based on the selected choice.|
|HideTextLayer|Specifies whether to hide the text layer while displaying options.|
|Option 1|Specifies the display content for option 1.|
|Option 2|Specifies the display content for option 2.|
|Option 3|Specifies the display content for option 3.|
|Option 4|Specifies the display content for option 4.|
|Option 5|Specifies the display content for option 5.|
|Language 2 Option 1 ~ Language 10 Option 5 |Specifies the display content for option 1 in the 2nd ~ 10th language.<br>Language 2 Option 1 corresponds to the second language of Option 1, Language 2 Option 2 corresponds to the second language of Option 2, and so on.|

## TextInput Command

This command allows player text input.
For the regular expression of allowed characters, you can specify patterns like:
- Numbers only: [0-9]
- Only abc: [abc]
- Allow anything except numbers: [^0-9]

|Parameter Name|Details|
|-|-|
|MaxLength|Specifies the maximum number of characters that can be input. Unlimited if not specified.|
|MaxLineCount|Specifies the maximum number of lines that can be input. Unlimited if not specified.|
|AllowedCharacterRegex|Specifies allowed characters using regular expression.|
|DefaultText|Specifies the content that is pre-filled in the input field.|
|HintText|Specifies the content shown when the input field is empty.|
|DestinationVariableKind|Specifies the variable type to store the input result.|
|DestinationVariableName|Specifies the variable name to store the input result.|
|HideTextLayer|Specifies whether to hide the text layer while displaying the input field.|

## AssignVariable Command

This command assigns a value to a variable.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type to assign the value to.|
|VariableName|Specifies the variable name to assign the value to.|
|Value|Specifies the value to assign.|

## AssignExpression Command

This command evaluates an expression and assigns the result to a variable.<br>
For details, see [[Expression (en)]] page.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type to assign the value to.|
|VariableName|Specifies the variable name to assign the value to.|
|Expression|Specifies the expression to evaluate.<br>Variables can be referenced using `{VariableName}` format.|

## Calculation Command

This command performs calculations using variable values.<br>
The value type must match the type of the specified variable.

For example:

- `Variable Name` number (type is Integer)
- `Operator` +=
- `Value` 1

This will increase the number value by 1.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type to modify.|
|VariableName|Specifies the variable name to modify.<br>The calculation result will be stored in this variable.|
|Operator|Specifies the calculation operator.|
|Value|Specifies the value to use in the calculation.|

## If Command

This command performs branching.<br>
Commands after the If command are only executed if the condition is met.<br>
Must always be used together with an EndIf command.<br>

Below is an example of branching implementation:

<img src="img/command01.png" width="65%" />

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type used for the condition.|
|VariableName|Specifies the variable name used for the condition.|
|Operator|Specifies the condition operator.|
|RightHandValue|Specifies the right-hand value of the condition.|

## ElseIf Command

This command performs branching.<br>
This command is executed if the If or IfExpression command's condition was false.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the type of variable used for the condition.|
|VariableName|Specifies the name of variable used for the condition.|
|Operator|Specifies the condition operator.|
|RightHandValue|Specifies the right-hand value of the condition.|

## IfExpression Command

This command evaluates an expression and performs branching.<br>
Commands after the IfExpression command are only executed if the condition is met.<br>
Must always be used together with an EndIf command.<br>
For details, see [[Expression (en)]] page.

|Parameter Name|Details|
|-|-|
|Expression|Specifies the expression to evaluate.|

## ElseIfExpression Command

This command evaluates an expression and performs branching.<br>
This command is evaluated when the If or IfExpression command's condition was false.<br>
For details, see [[Expression (en)]] page.

|Parameter Name|Details|
|-|-|
|Expression|Specifies the expression to evaluate.|

## Else Command

This command performs branching.<br>
This command is executed if all previous branch conditions were false.

## EndIf Command

This command marks the end of a branching block.

## LoopWhile Command

This command infinitely loops between LoopWhile and EndLoopWhile while the condition is met.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type used for the condition.|
|VariableName|Specifies the variable name used for the condition.|
|Operator|Specifies the condition operator.|
|RightHandValue|Specifies the right-hand value of the condition.|

## LoopWhileExpression Command

This command evaluates an expression and performs looping.<br>
Loops between LoopWhileExpression and EndLoopWhile while the condition is met.<br>
For details, see [[Expression (en)]] page.

|Parameter Name|Details|
|-|-|
|Expression|Specifies the expression to evaluate.|

## EndLoopWhile Command

This command marks the end of a loop block.

## Tag Command

This command represents a tag.<br>
Used together with the Jump command.

|Parameter Name|Details|
|-|-|
|Name|Specifies the tag name.<br>Please avoid using the same tag name twice in the same scenario.|

## Jump Command

This command performs a jump to a specified tag.

|Parameter Name|Details|
|-|-|
|TagName|Specifies the target tag name to jump to.|

## EndScenario Command

This command ends the currently playing scenario or macro.<br>
Inside a macro, the next scenario specification is ignored and playback resumes from where the original scenario left off.

|Parameter Name|Details|
|-|-|
|NextScenario|Specifies the next scenario to play.<br>This is ignored when called within a macro.|

## Break Command

This command interrupts the currently playing scenario.<br>
When using ShidenActorSample, entering ReturnToTitle as the break reason will return to the title screen.

|Parameter Name|Details|
|-|-|
|Reason|Specifies the reason for interruption.|

## Comment Command

This command is used for comments.<br>
It does not affect actual processing.

|Parameter Name|Details|
|-|-|
|Comment|Specifies the comment text.|

## WidgetAnimation Command

This command plays animations defined in Shiden Widget.

|Parameter Name|Details|
|-|-|
|AnimationName|Specifies the animation name.|
|StartTime|Specifies the starting position of the animation.|
|NumLoops|Specifies the number of times to loop the animation.|
|PlayMode|Specifies the play mode.|
|PlayRate|Specifies the playback speed.|
|RestoreState|Specifies whether to restore the state.|
|WaitForCompletion|Specifies whether to wait for animation completion before proceeding to the next command.|

## Delay Command

This command waits for a specified time.

|Parameter Name|Details|
|-|-|
|Duration|Specifies the wait time in seconds.|

## CallWidgetFunction Command

This command calls functions defined in Shiden Widget.

|Parameter Name|Details|
|-|-|
|FunctionName|Specifies the function name to call.|
|Argument 1|Specifies argument 1.|
|Argument 2|Specifies argument 2.|
|Argument 3|Specifies argument 3.|
|Argument 4|Specifies argument 4.|
|Argument 5|Specifies argument 5.|
|Argument 6|Specifies argument 6.|
|Argument 7|Specifies argument 7.|
|Argument 8|Specifies argument 8.|
|Argument 9|Specifies argument 9.|
|Argument 10|Specifies argument 10.|

## Fade Command

This command performs screen fade in or fade out.<br>
Larger Z-order values appear in front.<br>
Greater than 0: In front of images<br>
Greater than 50: In front of text<br>
Greater than 100: In front of movies<br>
Greater than 150: In front of menus

|Parameter Name|Details|
|-|-|
|LayerName|Specifies the layer name to fade.|
|FadeType|Specifies whether to fade in or fade out.|
|FadeDuration|Specifies the fade duration in seconds.|
|FadeFunction|Specifies how the fade works.|
|TargetColor|Specifies the target color for the fade.|
|Steps|Specifies the number of steps, used by the Step fade function.|
|BlendExp|Specifies the exponent used by certain blend functions to control the shape of the curve.|
|WaitForCompletion|Specifies whether to wait for fade completion before proceeding to the next command.|
|ZOrder|Specifies the fade's ZOrder.|
|UseGlobalFade|Specifies whether to use global fade.<br>Global fade can be applied across scenarios.|

## ChangeVisibility Command

This command changes the visibility state of a specified Widget.

|Parameter Name|Details|
|-|-|
|Name|Specifies the widget name to modify.|
|Visibility|Specifies the post-change Visibility.|

## MoveCanvasPanelSlot Command

This command changes the position of a CanvasPanelSlot.

|Parameter Name|Details|
|-|-|
|SlotName|Specifies the slot name.|
|EasingFunction|Specifies the easing function.|
|Duration|Specifies the movement duration in seconds.|
|ChangeType|Specifies whether to use absolute coordinates or relative coordinates from current position.|
|OverwritePosition|Specifies the position to override.|
|OverwriteSize|Specifies the size to override.|
|OverwriteZOrder|Specifies the ZOrder to override.|
|Steps|Specifies the number of steps, used by the Step fade function.|
|BlendExp|Specifies the exponent used by certain blend functions to control the shape of the curve.|
|WaitForCompletion|Specifies whether to wait for animation completion before proceeding to the next command.|

## AutoSave Command

This command performs auto-save.

|Parameter Name|Details|
|-|-|
|SlotName|Specifies the save slot.|
|OverrideThumbnail|Specifies image as thumbnail.<br>If not specified, uses a screenshot as thumbnail.|

## Random Command

This command assigns a random number to a variable.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type to assign the value to.|
|DestinationVariableName|Specifies the variable name to assign the value to.|
|Min|Specifies the minimum value for the random number.|
|Max|Specifies the maximum value for the random number.|

## WaitForClick Command

This command waits for input.

|Parameter Name|Details|
|-|-|
|CanSkip|Specifies whether this command can be skipped with the skip button.|

## WaitUntil Command

This command waits until a specified condition is met.

|Parameter Name|Details|
|-|-|
|VariableKind|Specifies the variable type used for the condition.|
|VariableName|Specifies the variable name used for the condition.|
|Operator|Specifies the condition operator.|
|RightHandValue|Specifies the right-hand value of the condition.|

## ForceFeedback Command

This command vibrates controllers or smartphones.

|Parameter Name|Details|
|-|-|
|FeedbackEffect|Specifies the feedback effect to play.|

## PlayMedia Command

This command plays media.<br>
ElectraPlayer is recommended for MediaSource Player.<br>
Larger Z-order values appear in front.<br>
Greater than 0: In front of images<br>
Greater than 50: In front of text<br>
Greater than 150: In front of menus<br>

|Parameter Name|Details|
|-|-|
|MediaSource|Specifies the media source to play.|
|CanOpenPauseMenu|Specifies whether the pause menu can be opened during playback.|
|MediaZOrder|Specifies the media's ZOrder.|

## ChangeMaterialScalarParameter Command

This command manipulates the Scalar parameter of Image or Retainer Box material.

|Parameter Name|Details|
|-|-|
|Target|Specifies Image or Retainer Box.|
|TargetName|Specifies the name of the Image or Retainer Box.|
|ParameterName|Specifies the parameter name contained in the material.|
|EasingFunction|Specifies the easing function.|
|Duration|Specifies the duration of the change in seconds.|
|ChangeType|Specifies whether to use absolute value or relative value from current value.|
|EndValue|Specifies the target value after change.|
|Steps|Specifies the number of steps, used by the Step fade function.|
|BlendExp|Specifies the exponent used by certain blend functions to control the shape of the curve.|
|WaitForCompletion|Specifies whether to wait for animation completion before proceeding to the next command.|

## ChangeMaterialTextureParameter Command

This command manipulates the Texture parameter of Image or Retainer Box material.

|Parameter Name|Details|
|-|-|
|Target|Specifies Image or Retainer Box.|
|TargetName|Specifies the name of the Image or Retainer Box.|
|ParameterName|Specifies the parameter name contained in the material.|
|Texture|Specifies the texture after change.|

## RunMacro Command

This command executes a macro.
If the specified macro has arguments, they can also be set.

|Parameter Name|Details|
|-|-|
|MacroName|Specifies the macro name to execute.|

## RunMacroInParallel Command

This command executes a macro in parallel (strictly speaking, concurrently).
If the specified macro has arguments, they can also be set.

|Parameter Name|Details|
|-|-|
|NewProcessName|Specifies the new process name.<br>Cannot specify Default.|
|MacroName|Specifies the macro name to execute.|

## StopParallelProcess Command

This command stops a parallel executing process.<br>
It's recommended to set wait for completion to true as it may cause issues otherwise.

|Parameter Name|Details|
|-|-|
|ProcessName|Specifies the process name to stop.|
|Reason|Specifies the reason for stopping.|
|StopTiming|Specifies when to stop.|
|WaitForCompletion|Specifies whether to wait for target process completion before proceeding to the next command.|

## Print Command

This command outputs a string to the log.

|Parameter Name|Details|
|-|-|
|Content|Specifies the content to output.|
