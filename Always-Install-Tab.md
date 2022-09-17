# Always Install
![image](https://user-images.githubusercontent.com/26260306/190866844-417ee8a5-b6f2-4abe-92d7-9961fadb519f.png)

Specifies which files to _always_ install. This step can be specified alone or in tandem with `Configurations`.

- `Download Name` - Name of the download to get the file/directories from
- `Files` - (Optional) Files to install from the download
- `Dirs` - (Optional) Directories to install from the download
Note: At least one File or Dir must be specified to be a valid `Always Install`. Both can be specified as well.

## Examples:
zip:
```
StreamingAssets\assets\bundle.bundle
```

**Either**:

`Files` can be written as:
- `From` - "StreamingAssets/assets/bundle.bundle"
- `To FF PR/` - "FINAL FANTASY VI_Data/StreamingAssets/assets/bundle.bundle"

**Or**:

`Dirs` can be written as:
- From` - "StreamingAssets"
- `To FF PR/` - "FINAL FANTASY VI_Data/StreamingAssets"
- `Recursive` - checked