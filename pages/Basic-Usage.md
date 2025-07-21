## Plugin Installation

Place the Shiden folder in the Plugins folder of your C++ project.<br>
If the Plugins folder doesn't exist, please create it manually.<br>
If your project is not a C++ project, you can convert it by creating any file from Tools > New C++ Class...

After installing the plugin, open your project and select Edit > Plugins.

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic01.png" width="50%" />

Search for "shiden" in the plugin list, and you should see Shiden Novel Editor.<br>
Make sure the checkbox next to the plugin icon is enabled.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic02.png)

## Creating a Scenario

The editor can be opened from Window > Shiden Editor.

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic03.png" width="70%" />

After opening the editor, create a scenario from File > New Scenario in the top left.<br>
**Please create scenarios in the Shiden/Scenarios folder (this path can be changed in settings).**

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic04.png" width="70%" />

Once the scenario is created, press the Add to End button to add a new line.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic05.png)

As shown in the image below, enter any value in the Text parameter of the Command Detail tab.<br>
If successful, your edits should be reflected in the Scenario Preview tab.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic06.png)

When you're done editing, press Save in the Shiden Editor tab.

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic07.png" width="50%" />

## Creating and Placing a Shiden Actor

Right-click in the Content folder of the Content Browser tab and select Shiden Actor.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic08.png)

Double-click the created AC_MyShidenActor to open the editing screen.<br>
Open Class Defaults and specify the scenario you created earlier in First Scenario.

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic09.png" width="65%" />

After editing, don't forget to press the compile button and save button in the top left.

<img src="https://github.com/HANON-games/Shiden/wiki/img/basic10.png" width="60%" />

Then, drag and drop the edited AC_MyShidenActor to any position in the level.<br>
When you run the game, a title screen like the one below will be displayed.<br>
Selecting NEW GAME will play the scenario you selected earlier.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic11.png)

## Project Settings Configuration

Since Shiden is designed not to reference assets directly, building for devices without proper settings will result in errors due to assets not loading.<br>
Open Project Settings and specify the directory containing your assets in `Additional Asset Directories to Cook` under Project - Packaging.

![image](https://github.com/HANON-games/Shiden/wiki/img/basic12.png)
