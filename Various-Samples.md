This page explains the various samples included in Shiden.

## About Samples

Shiden includes the following sample implementations:

- Backlog screen
- Save screen
- Settings screen
- Title screen

These screens can be accessed from the default ShidenActor or ShidenWidget.

> [!IMPORTANT]
> These are only sample implementations, so their use is not mandatory and you can replace them with screens created from scratch.

> [!NOTE]
> You can create copies of sample implementations from the Shiden Visual Novel section by right-clicking in the Content Browser tab, making it possible to create screens based on sample implementations.

## Backlog Screen

The backlog screen displays logs of previously shown dialogue. The sample implementation also supports voice playback.

The backlog screen sample implementation consists of two assets:

- WBP_MyBacklog
- WBP_MyBacklogItem

Basic processing such as loading the backlog is implemented in `WBP_MyBacklog`, and the display of each individual dialogue line is handled by `WBP_MyBacklogItem`.

## Save Screen

The save screen manages save data. The sample implementation supports quick save and auto save, with slots configured as follows:

- slot0: Quick save
- slot1: Auto save
- slot2-6: User saves

By default, there are 5 user save slots, but the number of slots can be easily changed.

The save screen sample implementation consists of two assets:

- WBP_MySaveMenu
- WBP_MySaveSlot

Basic processing such as loading save data is implemented in `WBP_MySaveMenu`, and the display of each save slot and actions when selecting slots are handled by `WBP_MySaveSlot`.

## Settings Screen

The settings screen allows various configurations. The sample implementation provides the following settings:

- Volume adjustment
    - Master volume
    - BGM volume
    - SE volume
    - Voice volume
- Conditions for stopping currently playing voice
- Whether to wait for voice playback completion during auto mode
- Text display speed
- Auto mode speed
- Whether to skip unread text

You can add custom settings or remove unnecessary items based on the sample implementation.

> [!Note]
> Shiden supports language switching, but it's designed not to allow switching during gameplay. If you want to add language switching functionality, it's recommended to make it available only on the title screen.

## Title Screen

The title screen is intended to be displayed when the game starts. The sample implementation includes the following features:

- Function to start the game from the beginning
- Function to load and start from the save data with the latest update time
- Function to select and start from save data