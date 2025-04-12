This page explains how to extend the Shiden Editor.

You can create custom Widgets for use in the Command Detail tab of the editor by following these steps:

## Creating a Widget

Right-click in the Content Browser and select Editor Input.

![image](https://github.com/user-attachments/assets/75b63706-d12f-4c68-9d7c-4a972145ceec)

## Editing the Widget

Open the Widget you just created and edit the following functions:

|Function Name|Details|
|-|-|
|InitInputTemplate|Parameters specified in the Data Asset are passed.<br>Use this to change display content based on parameters.|
|SetValueFromString|The value loaded from the scenario is passed.<br>Set this value in the Widget's input field.|
|GetValueAsString|Passes the input value to the Shiden Editor.<br>This value will be reflected in the scenario.<br>Convert the input value to a string and return it.|

To notify the Shiden Editor that a value has been input to the Widget, call the OnValueChanged function of EUW_ShidenInputBase.

![image](https://github.com/user-attachments/assets/52208ab0-a6f8-41a6-98a4-462e8b0c9182)
