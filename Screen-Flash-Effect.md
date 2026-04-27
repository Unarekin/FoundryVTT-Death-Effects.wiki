# Screen Flash

[Screen Flash Preview.webm](https://github.com/user-attachments/assets/0fa49c11-9860-4423-b5fc-d517ba5811d0)

As the name might suggest, this effect flashes the screen a given color.

# Settings

<img width="550" align="right" alt="image" src="https://github.com/user-attachments/assets/731ee097-e933-46b1-a4e9-3e46437056aa" />

- **Label:** "Friendly" name by which this effect will be listed on the timeline editor
- **Start:** Time (in milliseconds) when the effect will start
- **Duration:** Length of time (in milliseconds) that this effect will last
- **Color:** The color to flash the screen
- **Background Only:** If enabled, will only flash the background, leaving tokens and tiles visible.  Otherwise, will flash over all canvas elements (but behind Foundry's UI)

# The Levels Module

No particular measures are taken to ensure this effect works well with the [Levels](https://foundryvtt.com/packages/levels) module when flashing only the background, and since it is deprecated as of FoundryVTT v14, no such measures are planned to be implemented in the future.

# FoundryVTT v14 Scene Levels

This module does attempt to provide a reasonable setup when using scene levels in FoundryVTT v14, but as this particular feature is still quite new and as of this writing not yet documented, there may be some unexpected results when flashing only the background.  Should you experience issues or have feedback on how to improve this effect, please submit an [issue](https://github.com/Unarekin/FoundryVTT-Death-Effects/issues) about it.