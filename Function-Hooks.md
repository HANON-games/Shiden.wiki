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

![image](https://github.com/user-attachments/assets/2921bffc-f258-4613-8bd5-3547ef62bf51)
