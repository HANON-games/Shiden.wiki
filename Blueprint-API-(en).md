This page explains the Blueprint API defined in Shiden.

## About Categories

The Blueprint API provided by Shiden is included in the `Shiden Visual Novel` category.

> [!WARNING]
> There is also a `SvnInternal` category, but **this is for internal implementation and should not be used in principle.**

## MacroLibrary

These are macros intended for use with Shiden Actor.

|Macro Name|Details|
|-|-|
|PlayScenariosUntilComplete|Plays a scenario.<br>Handles cases where another scenario is called within the scenario or save data is loaded.<br>You should generally use this macro.|
|PlayScenariosFromSaveUntilComplete|Plays a scenario from a specified save slot.<br>Handles cases where another scenario is called within the scenario or save data is loaded.<br>You should generally use this macro.|
|PlayScenario|Plays a scenario.<br>Requires proper handling as it ends when the scenario status becomes Break, Complete, or Error.|
|PlayScenarioByPackageName|Plays a scenario specified by package name.<br>Requires proper handling as it ends when the scenario status becomes Break, Complete, or Error.|
|PlayScenarioFromSave|Plays a scenario from a specified save slot.<br>Requires proper handling as it ends when the scenario status becomes Break, Complete, or Error.|

![image](img/blueprint01.png)

## BlueprintFunctionLibrary

### ShidenBlueprintLibrary

|Function Name|Details|
|-|-|
|IsAutoTextMode|Returns whether auto mode is enabled.|
|SetAutoTextMode|Toggles auto mode.|
|IsGalleryMode|Returns whether gallery mode is enabled.|
|SetGalleryMode|Toggles gallery mode.|
|GetOrLoadAsset|Gets an asset from a path and loads it if necessary.<br>Primarily intended to be called within commands.|
|UnloadAssets|Disposes of loaded assets.|
|MakeErrorMessage|Creates an error message.<br>Primarily intended to be called within commands.|
|AddBacklogItem|Adds a BacklogItem to the Backlog.|
|UpdateBacklogItem|Updates the content of a BacklogItem.|
|GetBacklogItems|Gets the current Backlog.|
|ClearBacklogItems|Clears the Backlog content.|
|GetShidenTextTypes|Gets the list of TextTypes.|
|ClearAllCache|Deletes all Shiden-related cache.|
|IsScreenFadeCompleted|Returns whether the global screen fade for the specified layer is completed.|
|ResetScreenFadeLayers|Resets all screen fade layers.|
|PlayGlobalBGM|Plays a global BGM that persists across scenarios.|
|StopGlobalBGM|Stops the global BGM with the specified track ID.|
|StopGlobalBGMs|Stops all global BGMs.|
|AdjustGlobalBGMVolume|Adjusts the volume of a global BGM.|
|PauseGlobalBGM|Pauses or unpauses the global BGM with the specified track ID.|
|PauseAllGlobalBGMs|Pauses or unpauses all global BGMs.|
|GetValueOrDefault|Gets the value of an FShidenOptionalString. Returns the default value if no value is set.|

### ShidenSaveBlueprintLibrary

|Function Name|Details|
|-|-|
|ConvertSaveTextureToTexture2D|Converts FShidenSaveTexture to Texture2D.|
|SaveUserData|Saves to a user slot.<br>Thumbnail and SlotMetadata contain information to be displayed on the save screen.|
|SaveSystemData|Performs a user-defined system save.|
|SavePredefinedSystemData|Performs a predefined system save.|
|PrepareUserData|Prepares a user save game instance before saving.<br>Use this when you need to customize the save game before committing.|
|CommitUserData|Commits a prepared user save game to storage.|
|PrepareSystemData|Prepares a system save game instance before saving.<br>Use this when you need to customize the save game before committing.|
|CommitSystemData|Commits a prepared system save game to storage.|
|AcquireSaveSlots|Gets save slot information.|
|LoadUserData|Retrieves and applies save data from a user slot.|
|GetLatestUserSaveSlotName|Gets the slot name of the most recent user slot.|
|LoadSystemData|Retrieves and applies user-defined system save data.|
|LoadPredefinedSystemData|Retrieves and applies predefined system save data.|
|RetrieveUserData|Retrieves user save data without applying it.<br>Use this when you need to inspect or modify the save game before applying.|
|ApplyUserData|Applies a retrieved user save game to the current game state.|
|RetrieveSystemData|Retrieves system save data without applying it.<br>Use this when you need to inspect or modify the save game before applying.|
|ApplySystemData|Applies a retrieved system save game to the current game state.|
|DeleteUserData|Deletes user save data.|
|DeleteSystemData|Deletes user-defined system save data.|
|DeletePredefinedSystemData|Deletes predefined system save data.|
|DoesAnyUserDataExist|Returns whether one or more user slot saves exist.|
|DoesUserDataExist|Returns whether a save exists in the specified user slot.|
|DoesSystemDataExist|Returns whether user-defined system save data exists.|
|DoesPredefinedSystemDataExist|Returns whether predefined system save data exists.|
|ClearLoadedSystemData|Discards loaded user-defined system save data.|
|ClearLoadedPredefinedSystemData|Discards loaded predefined system save data.|
|ClearLoadedUserData|Discards loaded user save data.|

### ShidenScenarioBlueprintLibrary

|Function Name|Details|
|-|-|
|ConvertToStringArray|Converts ScenarioProperty values to an array of strings.|
|ConvertToStringMap|Converts ScenarioProperty values to a map of strings.|
|GetValueAsString|Converts ScenarioProperty values to a string.|
|IsScenarioPlaying|Returns whether a scenario is currently playing.|
|SetCurrentScenarioIndex|Specifies which line to execute in the specified process.<br>Primarily intended to be called within commands.|
|RequestCancelScenario|Requests to stop the specified process.|
|RequestCancelScenarioAll|Requests to stop all processes.|
|IsCancelRequested|Returns whether a stop has been requested for the specified process.|
|MarkAsRead|Marks the current line of the scenario as read.<br>Primarily intended to be called within commands.|
|IsRead|Determines whether the current line has been read.|
|CanSkipCommand|Returns whether the current line can be skipped.<br>Determined by whether the command running in the Default process has been read.|
|FindScenarioProperty|Gets a Scenario Property.|
|RegisterScenarioProperty|Adds a property to Scenario Property.|
|RegisterScenarioPropertyFromArray|Adds a string array to Scenario Property.|
|RegisterScenarioPropertyFromMap|Adds a string map to Scenario Property.|
|RemoveScenarioProperty|Removes a property from Scenario Property.|
|ClearAllScenarioProperties|Removes all Scenario Properties.|
|ClearScenarioProperties|Removes all Scenario Properties for a specific command.|

### Variable Operations

|Function Name|Details|
|-|-|
|UpdateUserBoolean|Updates a boolean type UserVariable.|
|UpdateUserInteger|Updates an integer type UserVariable.|
|UpdateUserFloat|Updates a float type UserVariable.|
|UpdateUserString|Updates a string type UserVariable.|
|UpdateUserVector2|Updates a vector2 type UserVariable.|
|UpdateUserVector3|Updates a vector3 type UserVariable.|
|GetUserVariableNames|Gets the names of all UserVariables.|
|UserVariableNum|Gets the number of UserVariable types.|
|FindUserVariableDefinition|Gets the definition of a UserVariable.|
|ResetUserVariable|Changes a UserVariable's value to its default.|
|FindUserVariable|Gets a UserVariable.|
|ResetUserVariables|Changes all UserVariable values to their defaults.|
|FindUserVariableAsString|Gets a UserVariable and converts it to a string.|
|UpdateSystemBoolean|Updates a boolean type SystemVariable.|
|UpdateSystemInteger|Updates an integer type SystemVariable.|
|UpdateSystemFloat|Updates a float type SystemVariable.|
|UpdateSystemString|Updates a string type SystemVariable.|
|UpdateSystemVector2|Updates a vector2 type SystemVariable.|
|UpdateSystemVector3|Updates a vector3 type SystemVariable.|
|FindSystemVariableDefinition|Gets the definition of a SystemVariable.|
|ResetSystemVariable|Changes a SystemVariable's value to its default.|
|GetSystemVariableNames|Gets the names of all SystemVariables.|
|SystemVariableNum|Gets the number of SystemVariable types.|
|FindSystemVariable|Gets a SystemVariable.|
|ResetSystemVariables|Changes all SystemVariable values to their defaults.|
|FindSystemVariableAsString|Gets a SystemVariable and converts it to a string.|
|InitLocalVariable|Initializes a LocalVariable for the specified scenario in the specified process.|
|UpdateLocalBoolean|Updates a boolean type LocalVariable.|
|UpdateLocalInteger|Updates an integer type LocalVariable.|
|UpdateLocalFloat|Updates a float type LocalVariable.|
|UpdateLocalString|Updates a string type LocalVariable.|
|UpdateLocalVector2|Updates a vector2 type LocalVariable.|
|UpdateLocalVector3|Updates a vector3 type LocalVariable.|
|FindLocalVariableDefinition|Gets the definition of a LocalVariable.|
|FindLocalVariable|Gets a LocalVariable.|
|FindLocalVariableAsString|Gets a LocalVariable and converts it to a string.|
|ResetLocalVariable|Changes a LocalVariable's value to its default.|
|RemoveLocalVariablesInCurrentScope|Removes LocalVariable values in the current scope.|
|RemoveLocalVariablesInProcess|Removes LocalVariable values in the specified process.|
|ResetAllLocalVariables|Changes all LocalVariable values to their defaults.|
|UpdatePredefinedSystemVariableByString|Updates a PredefinedSystemVariable using a string.|
|FindPredefinedSystemVariableAsString|Gets a PredefinedSystemVariable and converts it to a string.|
|SetMasterVolume|Changes the master volume.|
|SetBGMVolume|Changes the BGM volume.|
|SetSEVolume|Changes the SE volume.|
|SetVoiceVolume|Changes the Voice volume.|
|ResetPredefinedSystemVariables|Changes PredefinedSystemVariable values to their defaults.|
|GetPredefinedSystemVariable|Gets a PredefinedSystemVariable.|
|FindPredefinedSystemVariableDefinition|Gets the definition of a PredefinedSystemVariable.|

## K2Node

|Function Name|Details|
|-|-|
|GetCommandArguments|Gets command arguments.|

## ShidenManager

All of these are intended to be called within commands or hook functions.

|Function Name|Details|
|-|-|
|FindShidenDigitalInput|Gets the state of a digital input action.|
|FindShidenAxis1DInput|Gets the state of a 1D axis input action.|
|FindShidenAxis2DInput|Gets the state of a 2D axis input action.|
|FindShidenAxis3DInput|Gets the state of a 3D axis input action.|
|PlaySound|Plays 2D sound.|
|StopSound|Stops the sound with the specified track ID.<br>Cannot be used for SE.|
|StopSounds|Stops all sounds of the specified type.|
|AdjustBGMVolume|Changes the volume of currently playing BGM.|
|PauseSound|Pauses or resumes the sound with the specified track ID.|
|PauseAllSounds|Pauses or resumes all sounds.|
|PlayForceFeedback|Vibrates the controller or smartphone.|
|GetVoicePlaybackState|Gets the playback state and audio level of the voice on the specified track.<br>Useful for lip sync animation.|

## ShidenWidget

|Function Name|Details|
|-|-|
|SaveGame|Saves current progress with a specified thumbnail.|
|SaveGameWithScreenCapture|Saves current progress.|
|CaptureScreenToTexture2D|Captures the current state of the widget.|
|StartFade|Starts a fade effect.<br>Owner process name must be included to prevent multiple processes from operating on the same layer.<br>As process existence is not checked, specify any name when calling from outside commands.|
|IsFadeCompleted|Returns whether the fade process is completed for the specified layer.|
|ClearAllFade|Removes all Shiden Fade Widgets generated by fade processing.|
|FindImage|Gets an Image.|
|ClearAllImages|Clears all Images.|
|FindTextWidget|Gets a TextWidget.|
|ClearAllTexts|Clears the text of all TextWidgets.|
|StartImageFade|Starts image fade processing.<br>Owner process name must be included to prevent multiple processes from operating on the same Image.<br>As process existence is not checked, specify any name when calling from outside commands.|
|IsImageFadeCompleted|Returns whether the fade process is completed for the specified Image.|
|SetOptions|Sets options.|
|GetSelectedOption|Gets the selected option.<br>Returns -1 if nothing is selected.|
|IsOptionSelected|Returns whether an option has been selected.|
|PlayMedia|Plays media.|
|IsMediaCompleted|Returns whether media playback is completed.|
|CollapseMedia|Hides media display.|
|OpenMediaPauseMenu|Pauses media and displays the pause menu.|
|FindRetainerBox|Gets a RetainerBox.|
|MakeMaterialParamsKey|Generates a key to get parameters for specific operations from management parameters (RetainerBoxMaterialParams, ImageMaterialParams) contained in Shiden Widget.|
|StartImageMaterialScalarChange|Starts changing Image material parameters.<br>Owner process name must be included to prevent multiple processes from operating on the same Image.<br>As process existence is not checked, specify any name when calling from outside commands.|
|IsImageMaterialParameterChangeCompleted|Returns whether Image material parameter changes are completed.|
|StartRetainerBoxMaterialScalarChange|Starts changing RetainerBox material parameters.<br>Owner process name must be included to prevent multiple processes from operating on the same RetainerBox.<br>As process existence is not checked, specify any name when calling from outside commands.|
|IsRetainerBoxMaterialParameterChangeCompleted|Returns whether RetainerBox material parameter changes are completed.|
|StartCanvasPanelSlotMove|Starts moving a CanvasPanelSlot.<br>Owner process name must be included to prevent multiple processes from operating on the same CanvasPanelSlot.<br>As process existence is not checked, specify any name when calling from outside commands.|
|IsCanvasPanelMoveSlotCompleted|Returns whether CanvasPanelSlot movement is completed.|
|FindCanvasPanelSlot|Gets a CanvasPanelSlot.|
|FindAnimation|Gets a WidgetAnimation.|
|ResetAllAnimations|Resets all WidgetAnimations to their initial state.|
|SetInputModeTextInput|Changes to an InputMode suitable for text input.|
|SetInputModeOptionSelection|Changes to an InputMode suitable for option selection.|
|SetInputModeGameAndUI|Changes InputMode to GameAndUI.|
|IsTextSubmitted|Returns whether text input in TextWidget has been submitted.|
|GetTextInput|Gets text entered in text input.|
|SanitizeInput|Removes invalid characters from text input.|
|IsSkipPressed|Returns whether the skip button on the Widget is being pressed.|
|GetVisibilityByName|Gets the visibility of the current Widget.|
|SetVisibilityByName|Changes Widget visibility.|
|IsMenuOpen|Determines whether a menu is open.|
|UpdateWidgetCache|Reloads all Widgets contained in ShidenWidget.|
|UpdateAllWidgetAnimations|Reloads all WidgetAnimations contained in ShidenWidget.|

### ShidenTextWidget

|Function Name|Details|
|-|-|
|GetAllFullTexts|Gets the text for all Text Types.|
|GetFullText|Gets the text for the specified Text Type.<br>Gets the full text even if only part of it is currently displayed.|
|GetCurrentText|Gets the currently displayed text for the specified Text Type.|
|OpenWindow|Opens the TextWidget.|
|CloseWindow|Closes the TextWidget.|
|SetText|Sets text for the specified Text Type.<br>Length specifies how many characters to display.|
|ClearText|Clears the text set for the specified Text Type.|
|ClearAllTexts|Clears text for all Text Types.|
|PreviewText|Sets text for the specified Text Type.<br>Called instead of SetText during preview.|
