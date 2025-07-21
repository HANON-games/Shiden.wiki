This page explains how to edit Shiden Widgets.

## Creating a Shiden Widget

To use a custom Widget, follow these steps:

### Creating a Widget

Right-click in the Content Browser tab and select Shiden Widget to create one.

![image](https://github.com/user-attachments/assets/1e24768f-ea4a-4757-bf2a-dae5295d77a5)

### Editing the Widget

Open the created Widget and edit its layout.<br>
Layers are pre-divided according to their content.<br>
Edit while referring to the sample content.

![image](https://github.com/user-attachments/assets/0cde3263-bd76-4d88-bfc2-0e15ad89effd)

### Widget Layers

The Widget layer structure is as follows:

```
BaseLayer
├ ImageLayer
├ TextBaseLayer
│  ├ TextLayer
│  └ OptionLayer
│  └ TextInputLayer
├ MediaLayer
└ MenuBaseLayer
   ├ MediaPauseMenuLayer
   └ BacklogLayer
   └ SaveMenuLayer
   └ ConfigMenuLayer
```

> [!NOTE]
> TextBaseLayer and MenuBaseLayer are special layers. Items within TextBaseLayer are treated as text, while items within MenuBaseLayer are treated as menus.

### Specifying Widget Items from Commands

Widgets placed within a Shiden Widget can be controlled from commands by specifying the Widget name.<br>
Widgets contained within child Widgets can be specified using the format `{ChildWidgetName}.{TargetWidgetName}`.<br>
The main types of Widgets that support command operations are as follows:

|Widget Type|Commands to Use|
|-|-|
|RichTextBlock|Text command, etc.|
|Image|Image command, etc.|
|CanvasPanel|MoveCanvasPanel command, etc.|
|Animation|WidgetAnimation command|
|RetainerBox|ChangeMaterialScalarParameter command, etc.|

Note that the ChangeVisibility command works with all types of Widgets.

## Changing the Widget Used for Scenario Playback and Preview

The Widget used for scenario playback and preview can be changed from Widget Class in Project Settings.

![image](https://github.com/user-attachments/assets/5b02aa45-183d-476a-af2c-a844b60f00e0)

## Text Widget
Text Widget is a Widget used for displaying text within a Shiden Widget.<br>
You can increase the number of text frames by creating your own Text Widget.

### Adding Text Types
Two Text Types are provided by default: Default for narration and dialogue, and Name for speaker names. However, you can add custom types.<br>
Additional Type names can be specified in ProjectConfig's AdditionalTextTypes.

### Creating a Custom Text Widget

Like Shiden Widget, Text Widget can be created from the right-click menu in the Content Browser tab.<br>
While the layout is flexible, you must place a Text Block or Rich Text Block with a name corresponding to the Text Type.
