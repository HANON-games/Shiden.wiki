This page explains the Shiden Debugger.

## Overview

Shiden Debugger is a debugger that helps with scenario debugging.<br>
It can be opened from Window > Shiden Debugger.

<img src="img/debugger01.png" width="70%" />

Shiden Debugger includes the following items:

|Item Name|Details|
|-|-|
|Update Variable|Updates variable values.<br>This feature is only available in Play in Editor mode.|
|User Variables|Displays the current state of UserVariables.|
|Local Variables|Displays the current state of LocalVariables.|
|System Variables|Displays the current state of SystemVariables.|
|Predefined System Variables|Displays the current state of Predefined System Variables.|
|Scenario Properties|Displays the current state of Scenario Properties.<br>For information about Scenario Properties, see [here](https://github.com/HANON-games/Shiden/wiki/Custom-Commands).|
|Progress Stack|Displays the current scenario progress status.|

Clicking the `Reset Predefined System Variables of System Save` button allows you to<br>
overwrite the system save with default values.

## About Progress Stack

Shiden manages scenario progress using a stack.<br>
Stacks are created for each process, and indices are assigned in the order they are added to the stack.
