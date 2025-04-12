## Plugin Installation

Place the Shiden folder in the Plugins folder of your C++ project.<br>
If the Plugins folder doesn't exist, please create it manually.<br>
If your project is not a C++ project, you can convert it by creating any file from Tools > New C++ Class...

After installing the plugin, open your project and select Edit > Plugins.

![image](https://github.com/user-attachments/assets/529e5559-f0d3-45bb-92a2-e6edcdfdcc50)

Search for "shiden" in the plugin list, and you should see Shiden Novel Editor.<br>
Make sure the checkbox next to the plugin icon is enabled.

![image](https://github.com/user-attachments/assets/35d80779-21a0-4980-8298-be7fc0022381)

## Creating a Scenario

The editor can be opened from Window > Shiden Editor.

![image](https://github.com/user-attachments/assets/be031b46-eaf8-4c9c-92fe-77830974c168)

After opening the editor, create a scenario from New Scenario in the top left.<br>
**Please create scenarios in the Shiden/Scenarios folder (this path can be changed in settings).**

![image](https://github.com/user-attachments/assets/eb97e8f5-16ff-46e2-b3db-acf241621c28)

Once the scenario is created, press the Add to End button to add a new line.

![image](https://github.com/user-attachments/assets/9feeb754-c181-4fe5-8ef3-857dbab33553)

As shown in the image below, enter any value in the Text parameter of the Command Detail tab.<br>
If successful, your edits should be reflected in the Scenario Preview tab.

![354770925-a3386996-510d-4a28-a63e-f4339c63ae1f](https://github.com/user-attachments/assets/e59ffbd2-847d-4f8c-8243-00d44476c722)

When you're done editing, press Save in the Shiden Editor tab.

![image](https://github.com/user-attachments/assets/e511a7fc-6188-45f9-a011-7ee4c8fcf0af)

## Creating and Placing a Shiden Actor

Right-click in the Content folder of the Content Browser tab and select Shiden Actor.

![image](https://github.com/user-attachments/assets/5e8475cc-a341-4284-9a51-f11e76c6d215)

Double-click the created AC_MyShidenActor to open the editing screen.<br>
Open Class Defaults and specify the scenario you created earlier in First Scenario.

![image](https://github.com/user-attachments/assets/473a134f-d61c-4c3d-82d3-b046db4ac190)

After editing, don't forget to press the compile button and save button in the top left.

![image](https://github.com/user-attachments/assets/bd0c693f-8e1c-40e3-ad91-09dfe997199b)

Then, drag and drop the edited AC_MyShidenActor to any position in the level.<br>
When you run the game, a title screen like the one below will be displayed.<br>
Selecting NEW GAME will play the scenario you selected earlier.

![image](https://github.com/user-attachments/assets/6bab8d0a-bc2c-4001-a631-7c78da4caf18)

## Project Settings Configuration

Since Shiden is designed not to reference assets directly, building for devices without proper settings will result in errors due to assets not loading.<br>
Open Project Settings and specify the directory containing your assets in `Additional Asset Directories to Cook` under Project - Packaging.

![image](https://github.com/user-attachments/assets/cac6131c-a412-4a13-9852-6cd1716adb3c)
