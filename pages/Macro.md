This page explains macros in Shiden.

## What are Macros

In Shiden, you can create macros by combining several commands. Macros in Shiden function as convenient custom commands.

Using macros provides the following benefits and allows for efficient scenario creation:

- You can combine frequently used sequences of commands
    - Reduces repetitive input
    - When you want to change behavior, you only need to modify the macro
- Using the RunMacroAsParallel command, you can execute macros while running scenarios
- Since macro arguments can be freely defined, you can freely decide input/output formats when creating scenarios centered around CSV/JSON data

## How to Create Macros

Macros can be created from File > New Macro in Shiden Editor.
In the macro editing screen, you can input commands just like in scenarios.

<img src="https://github.com/HANON-games/Shiden/wiki/img/macro01.png" width="80%" />

## About Macro Parameters

You can set macro parameters for macros.
Macro parameters are values that can be passed as arguments when executing macros.
Macro parameters have the following features:

- You can define Enum parameters
- You can set default values
- You can set ReadOnly attributes

When the ReadOnly attribute is enabled, asset loading is optimized, so it's recommended to enable the ReadOnly attribute if you won't be changing parameters during macro execution.

## Macro Creation Example

As an example, let's consider a command that displays three elements: "character image," "character name," and "dialogue" when inputting a speaker and dialogue.
(Prepare by editing the Shiden Widget in advance and adding a Character panel to display character images in the center)

<img src="https://github.com/HANON-games/Shiden/wiki/img/macro02.png" width="80%" />

A macro that displays "character image," "character name," and "dialogue" when inputting speaker and dialogue can be expressed as follows:

![](https://github.com/HANON-games/Shiden/wiki/img/macro03.png)

The macro parameters prepare two: "Speaker" representing the speaker and "Text" representing the dialogue. Both types are String, and since values won't be changed during macro processing, enable the ReadOnly attribute.
Also, set Speaker as an Enum as shown in the figure below. This makes argument specification a dropdown, preventing input errors in speaker names.

![](https://github.com/HANON-games/Shiden/wiki/img/macro04.png)

Once you've created the macro, let's call the created macro.

Create a new scenario and use the RunMacro command to call the macro you just created.
For example, inputting as follows can express Shiden-chan's dialogue.

<img src="https://github.com/HANON-games/Shiden/wiki/img/macro05.png" width="90%" />

The entire scenario looks like this:
By using macros, you can make scenarios themselves more readable and easier to write.