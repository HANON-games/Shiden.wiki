This page explains the specifications of the Backlog system.

## Overview

In Shiden, the content displayed in the Backlog is stored in the EngineSubsystem as an array of BacklogItems.  
BacklogItem has the following properties:

|Item Name|Details|
|-|-|
|Command|Contains command information, including command name and argument values.<br>Note that argument values are stored with variables replaced by their actual values.|
|AdditionalProperties|A Map for storing information needed for the Backlog beyond command information.|

## AdditionalProperties for Each Command

Among the standard commands, Text, Options, and TextInput commands call the BacklogItem addition process at the end of ProcessCommand.
The contents of AdditionalProperties for each command are as follows:

### Text Command

In the Text command, text for each Text Type contained in the target Text Widget is stored in AdditionalProperties.  
The Key is the Text Type, and the Value is the text content for that Text Type.

For details about Text Widget, see [04. Widget Editing](https://github.com/HANON-games/Shiden/wiki/04.-Widget-Editing#text-widget).

### Options Command

|Item Name|Details|
|-|-|
|SelectedOption|Stores the index of the option selected by the player.|
 
### TextInput Command

|Item Name|Details|
|-|-|
|InputText|Stores the text content input by the player.|

## Manipulating Backlog in Custom Commands

You can add or update BacklogItems using the following nodes.  
Note that simply adding a BacklogItem will not display it in the Backlog screen.  
You need to write processing to select and display the content of BacklogItems by referring to the implementation of WBP_ShidenBacklogSample.

![image](https://github.com/user-attachments/assets/445e575f-4cb7-4b35-a0ce-3e4c307c8781)
