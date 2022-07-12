Each field that's contained in `mod.xml` is listed below. The scope of each field is designated by the indention depth of the associated bullet.

- Mod - parent node
  - ID - unique identifier for the mod. It's encouraged to make it something readable like `mod-manager.kiamev.github.com`
  - Name - the name of the mod which users will see, like `FF PR Mod Manager`
  - Description - a description of that the mod does, like `Manages mods for Final Fantasy Pixel Remastsered games`
  - Author - your name, like `KiameV`
  - Version - the current version of the mod. No hard or fast rules here. Numbers make sense though, like `1.0.0`
  - ReleaseDate - when this version of the mod was released. Format YYYY-MM-DD. Example: `2022-07-11` for "11th of July, 2022"
  - Category - this will be a limited set of values like Sprites, Textures, etc but has not been decided yet
  - Link - main page where the mod is hosted, like `https://github.com/KiameV/ffprModManager`
  - Preview - main image to display to the user when they're viewing the mod from the app. This needs to be a full url ending in an image format like .jpg, .png, etc. The mod editor will probably shrink the image to about 400x300 pixels so keep that in mind.
  - ModCompatibility - parent node for specifying mod compatibilites
    - Require - list of required mods
      - ModID - specifies the `ID` of the other mod
      - Version (optional) - specifies the supported `Version`s of the other mod
      - Source - the `Link` of the other mod so users can find it
      - Order (optional) - either `Before` or `After`
     - Forbid - list of required mods
      - [child fields are same as `Require`]