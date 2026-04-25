<img width="628" align="right" alt="image" src="https://github.com/user-attachments/assets/775255a7-14f9-46b6-ad3c-901dd1286454" />

# Configuration Source

The configuration source option allows you to specify where a given token gets its death effects.  There are four options:
- **Token** If enabled, then the token will store its configuration on itself, it will *not* be available to any other tokens or actors.
- **Actor** If enabled, the configuration will be stored on this token's actor.  It will be shared among any tokens that share this actor.

  **Note:** If **Link Actor Data** is unchecked, then the token will **duplicate** its actor, rather than use the same actor as other tokens.  Therefore, if Link Actor Data is unchecked this option is identical in function to the Token setting.
- **Actor Type** If enabled, the token will get its configuration from the [Actor Type Configuration](Game-Settings#actor-type-configurations) for its given actor type
- **Global** If enabled, the token will use the [Global](Game-Settings#global-configuration) settings.

# Import/Export

These buttons allow for several options to import and export settings.

## Import

- **Paste from Clipboard** Will attempt to import configuration information from the clipboard.
- **Upload JSON** Allows for selecting a JSON file from the local device
- **File Browser** Allows for selecting a JSON file stored on the server
- **Import Preset** Allows for selecting from a handful of pre-created presets.

## Export

- **Copy To Clipboard** Will copy the current configuration to the clipboard
- **Download JSON** Will automatically download a JSON file of the current configuration
- **Save To Server** Will save a JSON file of the current configuration on the server.

# Automatically Triggering Effects

