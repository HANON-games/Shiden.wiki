This page explains the Shiden Asset List.

## Overview
Shiden Asset List is a tool that visualizes assets used in scenarios.
It can be opened from Window > Shiden Asset List.

<img src="img/assetlist01.png" width="90%" />

Shiden Asset List includes the following items.

|Item Name|Details|
|-|-|
|Asset List|Shows information about assets currently referenced in scenarios.|
|Search Unused Assets in Scenarios|Allows searching for assets not referenced in scenarios.|

> [!WARNING]
> Assets specified in non-read-only variables may not appear in the Asset List.

## Asset List

Asset List includes the following items:

|Item Name|Details|
|-|-|
|Assets Used in Scenarios|Shows assets currently referenced in scenarios and their usage count.|
|Missing Assets|Shows information about scenarios that reference non-existent assets.<br>If values appear here, please fix the scenarios appropriately.|

## Search Unused Assets in Scenarios

Specify the directory path you want to search and select Search to  
display all assets under that directory that are not used in any scenarios.
