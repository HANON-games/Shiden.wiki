This page explains how to create custom commands.

# Creating Commands

## How to Create Custom Commands

Right-click in the Content Browser tab and select Shiden Command to create one.

![image](https://github.com/user-attachments/assets/161f2180-6b6f-4aa7-a9db-82cd87fb6304)

Open the created Blueprint and edit the following functions:

|Function Name|Details|
|-|-|
|PreProcessCommand|Initialization process that runs once for the command.<br>**If variables are defined in the command, they must be initialized here.**|
|ProcessCommand|Processing that continues until it advances to the next command, or reaches completion, interruption, or error state.|
|RestoreFromSaveData|Process called when loading from save data.<br>Restores state from save data.|
|PreviewCommand|Process called instead of PreprocessCommand and ProcessCommand during preview.|

## Making Custom Commands Selectable in the Editor

Right-click in the Content Browser tab and select Shiden Command Definitions to create one.

![image](https://github.com/user-attachments/assets/d8151dcf-a76c-4b2c-bfce-2d733ead8b41)

Open the created asset and define the command name and its arguments.

![image](https://github.com/user-attachments/assets/bd6c6488-534e-410a-8323-435206aa9e52)

The argument items are as follows:

|Item Name|Description|
|-|-|
|ArgName|Item name used internally|
|DisplayName|Item name displayed in the editor|
|DefaultValue|Default value for the item|
|TemplateWidget|Widget used for inputting values in the editor|
|TemplateParamters|Parameters for controlling the TemplateWidget|
|IsAssetToBeLoaded|Whether the asset needs to be loaded. If checked, the asset specified in this item will be loaded when loading the scenario.|

After completing the definition, add the command definition to CommandDefinitions in Project Settings.

![image](https://github.com/user-attachments/assets/6b6a4008-060e-4b12-a9fa-a44589315e6a)

After restarting the editor, the added command should be selectable in the Shiden Editor.

# Writing Command Processing

## Command Processing Flow

Commands are processed in the following flow:

```mermaid
flowchart LR
    classDef process fill:#ff9,stroke:#333,stroke-width:3px;

    A([Call Command]) --> B
    B[PreProcessCommand]:::process--> C[ProcessCommand]:::process
    C -->|DelayUntilNextTick| C
    C -->|Next| D([To Next Command])
    C -->|Break| E([Break Scenario])
    C -->|Complete| F([Complete Scenario])
    C -->|Error| G([Error])
```

## Getting Command Arguments

You can easily get command arguments using the GetCommandArguments function.

![image](https://github.com/user-attachments/assets/3f4f55d1-add5-475d-b817-3c94ec0aa079)

## Getting Input

You can get input values using GetShidenInput from the Scenario Manager.

## Saving and Restoring State

When saving and loading, you need to save and restore the original state.<br>
Shiden has functionality for saving and restoring state.

### Saving State

Use RegisterScenarioProperty, RegisterScenarioPropertyFromArray, or RegisterScenarioPropertyFromMap to save the current state.<br>
You can save strings, string arrays, or string maps in ScenarioProperties.<br>
Assign your own command name to CommandName.<br>
You can set any values for Key and Value.

![image](https://github.com/user-attachments/assets/6341bee8-578c-4475-b275-70c6ccfab6e5)

Values set here will be saved when saving the game.

### Restoring State

When save data is loaded, RestoreFromSaveData is called once.<br>
ScenarioProperties contains the Key-Value pairs saved with RegisterScenarioProperty,<br>
so restore the state from these values.

![image](https://github.com/user-attachments/assets/697d87e3-5493-4449-ac6c-995c849f019f)
