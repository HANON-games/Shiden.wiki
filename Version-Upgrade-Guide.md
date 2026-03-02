This page outlines the steps required to upgrade from previous versions.

- [Upgrade Steps](#upgrade-steps)
    - [Ver.1.13.0+](#ver1130)
    - [Ver.1.11.0+](#ver1110)
    - [Ver.1.10.0+](#ver1100)
    - [Ver.1.8.0+](#ver180)
    - [Ver.1.7.0+](#ver170)
    - [Ver.1.5.1+](#ver151)
    - [Ver.1.4.0+](#ver140)
    - [Ver.1.2.0+](#ver120)

## Upgrade Steps

### Ver.1.13.0+

#### Impact of Various Sample File Updates

ShidenActor and other components may encounter compilation errors due to the support for Gallery Mode and updates to various sample files.
If you encounter compilation errors, please refer to the sample implementations and make appropriate corrections.

#### Impact of CommandDefinition Specification Changes

Due to a revision in the CommandDefinition specification,
if you have defined custom commands, you will need to reconfigure their arguments.

### Ver.1.11.0+

#### Impact of Editor Extension (ShidenInput) Specification Changes

Several specifications of ShidenInput have been changed, and only classes inheriting from EUW_ShidenInputBase can now be used for command definitions.
If your class does not inherit from EUW_ShidenInputBase, we apologize for the inconvenience, but we recommend rebuilding it.
Also, if you encounter any compilation errors, please make appropriate corrections.

### Ver.1.10.0+

#### Impact of Global Fade Specification Changes

If you are using Global Fade in Blueprint, you may encounter compile errors.  
If an error occurs, please correct it and recompile.

#### Impact of ShidenManagerInterface Specification Changes

If you are using functions defined in ShidenManagerInterface in Blueprint, you may encounter compile errors.  
If an error occurs, please correct it and recompile.

#### Impact of Editor Extension (ShidenInput) Specification Changes

The specifications of ShidenInput have changed significantly. We apologize for the inconvenience, but we recommend rebuilding it.  
Additionally, if you are using the VariableNameInputTemplate template, please modify it as needed, as the template parameter  VariableKindSourceIndex has been changed to VariableKindSourceArgName.  
Please note that ShidenInput is expected to undergo further specification changes in the future.

#### Impact of CommandDefinition Specification Changes

If you have defined custom commands, modifications may be necessary.  
We apologize for the inconvenience, but please review your command definitions.

### Ver.1.8.0+

#### Impact of Refactoring C++ Includes

If you are extending functionality in C++, compilation errors may occur.  
If errors do occur, please review and correct your includes accordingly.

#### ShidenActor

The load process for the save data in ShidenActorSample has been revised.  
Existing ShidenActor implementations can still be used without modification, but please update them if necessary.

### Ver.1.7.0+

The order of the arguments for the Options command has been changed.  
Normally, this change does not affect behavior, but for the CSV import/export feature,  
the Options command is not compatible with previous versions.  
Therefore, if you have exported scenarios to CSV that use the Options command,  
please follow the steps below:  

1. Import the CSV file into the editor
2. Update Shiden
3. After the update, export the CSV again if necessary

### Ver.1.5.1+

In versions 1.5.1 and later, the following assets have been removed.  
Please replace them as needed.
- Content/Samples/FFE_ShidenForceFeedbackSample.uasset
- Content/Misc/ClearTexture.uasset

### Ver.1.4.0+

#### ShidenTextWidget and ShidenSaveSlot (only if you have created one)

1. As needed, add Decorators to the Appearance/DecoratorClasses of the RichTextBlock. By adding BP_ShidenRichTextBlockRubyDecorator, you can enable ruby text support.

<img src="img/version-up08.png" width="100%" />

### Ver.1.2.0+

#### ShidenActor

1. The section outlined in red below has been added. Copy the implementation from Plugins/Shiden Visual Novel Editor Content/Samples/AC_ShidenActorSample into your own ShidenActor as needed.

<img src="img/version-up01.png" width="100%" />

2. Compile and make sure no errors are reported.

#### ShidenWidget (only if you have created one)

1. The GetSaveSlotMetadata function should now show an error, so delete it once.

<img src="img/version-up02.png" width="100%" />

2. Open the Functions tab, click Override, and add GetSaveSlotMetadata again.

<img src="img/version-up03.png" width="60%" />

3. Copy the contents of GetSaveSlotMetadata from Plugins/Shiden Visual Novel Editor Content/Samples/WBP_ShidenWidgetSample and paste them into the GetSaveSlotMetadata function you recreated in step 2.

<img src="img/version-up04.png" width="80%" />

4. Several connections will be broken and show errors like in the image below. Reconnect the nodes correctly.

<img src="img/version-up05.png" width="80%" />

Once everything is wired correctly it should look like this:

<img src="img/version-up06.png" width="80%" />

5. Compile and make sure no errors are reported.

6. The section outlined in red below has been added. Copy the implementation from Plugins/Shiden Visual Novel Editor Content/Samples/WBP_ShidenWidgetSample into your own ShidenWidget.

<img src="img/version-up07.png" width="100%" />

7. Compile again and confirm that no errors remain.
