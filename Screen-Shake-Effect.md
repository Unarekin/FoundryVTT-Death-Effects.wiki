[Screen Shake Preview.webm](https://github.com/user-attachments/assets/3d3026ef-ca53-4c76-81a0-d243cddc4d49)

This effect will shake the screen.

# Settings

<img width="550" align="right" alt="image" src="https://github.com/user-attachments/assets/ac67b40e-5026-46e8-b43c-e75f21133051" />

- **Label:** "Friendly" name by which this effect will be listed on the timeline editor
- **Start:** Time (in milliseconds) when the effect will start
- **Duration:** Length of time (in milliseconds) that this effect will last
- **Strength:** The relative "strength" of the shake effect, representing the distance to the left or right that the screen will travel in a given iteration
- **Background Only:** If enabled, will only shake the background and not tokens or tiles.
- **Easing:** See [Easing](Easing)

# The Levels Module

No particular measures are taken to ensure this effect works well with the [Levels](https://foundryvtt.com/packages/levels) module when flashing only the background, and since it is deprecated as of FoundryVTT v14, no such measures are planned to be implemented in the future.

# FoundryVTT v14 Scene Levels

When set to background only, this effect will shake the background and foreground layers of all scene levels, with the expectation that these represent terrain.