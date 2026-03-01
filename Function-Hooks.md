This page explains the function hooks available in Shiden.

You can hook arbitrary processes during scenario execution by implementing ShidenHookInterface in Shiden Actor.

The Interface includes the following functions:

|Function Name|Details|
|-|-|
|OnPrePlayScenario|Called once after initialization is complete and before scenario execution begins.|
|OnPostPlayScenario|Called once after the scenario is completed or interrupted and post-processing is finished.|
|OnPrePreProcessCommand|Called before PreProcessCommand is called.|
|OnPostPreProcessCommand|Called after PreProcessCommand is called.|
|OnPreProcessCommand|Called before ProcessCommand is called.<br>Note that for commands that wait for input, this will be called every Tick.|
|OnPostProcessCommand|Called after ProcessCommand is called.|
|OnUserDataRetrieved|Called after user save data is retrieved from a save slot.|
|OnSystemDataRetrieved|Called after system save data is retrieved.|

![image](img/hook01.png)
