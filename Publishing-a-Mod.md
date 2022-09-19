**Moogle Mod Manager** (M3) is able to discover published mods by two means:
- [Published on Nexus Mod](https://github.com/KiameV/moogle-mod-manager/wiki/Publishing-a-Mod#nexus-mods)
- [Published a Hosted Mod](https://github.com/KiameV/moogle-mod-manager/wiki/Publishing-a-Mod#hosted-mods)
- [Final Steps](https://github.com/KiameV/moogle-mod-manager/wiki/Publishing-a-Mod#final-steps)

## Nexus Mods
M3 will find and allow users to discover Nexus-hosted mods through M3's Finder. Nexus mods are only allowed to support one game.

Simple mods that have no choices can be installed directly by M3. In order for that to work, the _root_ directory must either be `Final Fantasy Data` or `Streaming Assets`. Otherwise the mod will fail to install.

Also, due to limitations with translating html to markdown, the mods' descriptions will not display the same as they do on Nexus. I will make attempts to improve this over time.

For mods that have choices for install, optional content, or want to clean up the mod's description the following steps can be used to _publish a nexus mod to M3_.

From `Author`, select "New From Nexus"

![image](https://user-images.githubusercontent.com/26260306/189808392-f3cbde3c-74a2-4330-8ae8-738c361f45ef.png)

Paste a link to the mod in the next window and press "ok"

![image](https://user-images.githubusercontent.com/26260306/189809848-f5ce3436-96d5-4e7d-8911-52d274b0e53b.png)

### Nexus Mod Definition
![image](https://user-images.githubusercontent.com/26260306/190942032-5d70112e-ce48-48d9-b3df-82cdcb71c09a.png)

On this page, there are multiple tabs to help define the mod. M3 will try its best to populate the fields.

Tab descriptions: (click the link to get more information for each screen)
* [Mod](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Mod-Info-(Nexus)) - General mod information
* [Description](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Description) - Where the mod's description can be edited using _markdown_
* [Compatibility](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Compatibility) - Specifies which mods are required for this mod to work and which mods are not compatible with this mod.
  * If `unity player` is needed by your mod, _do not_ install it with your mod. Instead list `Unity Player` as a `Required` mod.
* [Donation Links](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Donation-Links) - List ways donations are accepted.
* [Always Install](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Always-Install) - (Optional) Defines which files and/or directories will always be installed. If no Configuration is needed, use this. This can be used in tandem with Configurations as well.
* [Configurations](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Configurations) - (Optional) Defines choices for the user and facilitates which files and/or directories to install based on the user's choices.

## Hosted Mods
Mods that are self-hosted and published through M3 must be accessible somewhere: github, personal website, etc.

Hosted mods can also support more than one game as long as the location of install is the same for each game. ie: Every file/dir goes into the root game directory.

![image](https://user-images.githubusercontent.com/26260306/190938776-0e2fbf8e-24b7-4c9c-b8c4-6ad8658ded3d.png)
* [Mod](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Mod-Info-(Hosted)) - General mod information
* [Description](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Description) - Where the mod's description can be edited using _markdown_
* [Compatibility](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Compatibility) - Specifies which mods are required for this mod to work and which mods are not compatible with this mod.
  * If `unity player` is needed by your mod, _do not_ install it with your mod. Instead list `Unity Player` as a `Required` mod.
* Release Notes - (Optional) Specify version release notes using _markdown_
  * See [Description](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Description) for more information
* [Downloadables](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Downloadables) - Defines the downloads that are a part of the mod, these will be used in Always Download and/or Configurations
* [Donation Links](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Donation-Links) - List ways donations are accepted.
* [Games](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Games) - Lists the supported Game/Games
  * If more than one game is specified, the file structure between games must be the same
* [Always Install](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Always-Install) - (Optional) Defines which files and/or directories will always be installed. If no Configuration is needed, use this. This can be used in tandem with Configurations as well.
* [Configurations](https://github.com/KiameV/moogle-mod-manager/wiki/Tab:-Configurations) - (Optional) Defines choices for the user and facilitates which files and/or directories to install based on the user's choices.

## Final Steps
Once all data is filled in, there are additional actions that can be performed:
- `Validate` - Creates a list of fields which were missed or incorrect - this must pass to `Publish` a mod
- `Manual Edit` - Advanced use only and really just here for debugging
  - `Copy as json` - copies the current `Mod Definition` to the clipboard
  - `Paste as json` - pastes what's on the clip board to the current `Mod Definition`
- `Save`
  - 'as json` - creates a local `.json` file locally for later editing via `File`-> `Edit Mod`
  - `submit for review (public release)` - This is how a mod is `Published` and/or `Updated`