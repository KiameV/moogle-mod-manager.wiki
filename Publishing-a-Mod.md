**Moogle Mod Manager** (M3) is able to discover published mods by two means:
- [Published on Nexus](https://github.com/KiameV/moogle-mod-manager/wiki/Publishing-a-Mod#nexus-mods)
- [Published a Hosted mod through M3](https://github.com/KiameV/moogle-mod-manager/wiki/Publishing-a-Mod#hosted-mods)

## Nexus Mods
M3 will find and allow users to discover Nexus-hosted mods through M3's Finder.

Simple mods that have no choices can be installed directly by M3. In order for that to work, the _root_ directory must either be `Final Fantasy Data` or `Streaming Assets`. Otherwise the mod will fail to install.

Also, due to limitations with translating html to markdown, the mods' descriptions will not display the same as they do on Nexus. I will make attempts to improve this over time.

For mods that have choices for install, optional content, or want to clean up the mod's description the following steps can be used to _publish a nexus mod to M3_.

From `Author`, select "New From Nexus"

![image](https://user-images.githubusercontent.com/26260306/189808392-f3cbde3c-74a2-4330-8ae8-738c361f45ef.png)

Paste a link to the mod in the next window and press "ok"

![image](https://user-images.githubusercontent.com/26260306/189809848-f5ce3436-96d5-4e7d-8911-52d274b0e53b.png)

### Nexus Mod Definition
![image](https://user-images.githubusercontent.com/26260306/189809915-8f142a31-570e-406a-8466-c052db491dc8.png)

On this page, there are multiple tabs to help define the mod. M3 will try its best to populate the fields.

Tab descriptions: (click the link to get more information for each screen)
* [Mod](NexusModGeneralTab) - General mod information
* [Description](DescriptionTab) - Where the mod's description can be edited using _markdown_ - https://www.markdownguide.org/basic-syntax/
  * Currently, M3's markdown only supports paragraphs, text styles, code and quote blocks, 2 levels of header, lists (bullets and ordered) and horizontal rules
* [Compatibility](CompatibilityTab) - Specifies which mods are required for this mod to work and which mods are not compatible with this mod.
* [Donation Links](DonationLinksTab) - List ways donations are accepted.
* [Always Install](AlwaysInstallTab) - (Optional) Defines which files and/or directories will always be installed. If no Configuration is needed, use this. This can be used in tandem with Configurations as well.
* [Configuration](ConfigurationTab) - (Optional) Defines choices for the user and facilitates which files and/or directories to install based on the user's choices.

## Hosted Mods
Mods that are self-hosted and published through M3 must be accessible somewhere: github, personal website, etc.