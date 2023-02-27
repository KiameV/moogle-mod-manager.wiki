# Configurations Tab
When a mod has optional components or has options to ask the user that will change what's installed, `Configurations` and `Choices` can be used to facilitate this.

A `Configuration` can have one or more `Choices`. Each `Choice` can specify another Configuration and/or a set of Files/Dirs to install.

There must be _one_ `root` `Configuration`. When a user installs the mod, the `root` `Configuration` is the fist `Configuration` shown to the user.

## Defining a `Configuration`
![image](https://user-images.githubusercontent.com/26260306/190878913-50a5dfb6-8484-463e-b4af-c55eb3c2eaa8.png)

- `Name` - The name of the `Configuration`, this is displayed to the user as a header for the `Choices`
- `Description` - (Optional) Gives more information to the user about their `Choices`
- `Root` - Whether the current `Configuration` is the root one
  - If no `Configuration` is marked as root, the top one will be shown first
- `Preview Url` - (Optional) Image shown for the `Configuration`
- `Choices` - One or more options the user has for the `Configuration`

## Defining a `Choice`
![image](https://user-images.githubusercontent.com/26260306/190878923-0fb6157f-00ff-4f00-b342-16213334afea.png)

- `Name` - The name of the `Choice`, this is displayed to the user as the label to be selected
- `Description` - (Optional) Gives more information about the `Choice`
- `Next Configuration` - (Optional) If there is another `Configuration` after this `Choice` is selected, specify it here.
- `Preview Url` - (Optional) Image shown when the `Choice` is selected
- `Download Name` - (Optional) Specifies which `Download` to get the files/dirs from
  - Must be set if there are Files/Dirs specified
- Files - (Optional) Files to install from the download
- Dirs - (Optional) Directories to install from the download

**Note**: At least one File or Dir must be specified to be a valid Always Install. Both can be specified as well.

[File/Dir Examples](Example-File-Specifications)

## Testing
To verify that `Configurations` and `Choices` are setup correctly, `[Test]` can be used to see what it'll look like from the user's perspective.

![image](https://user-images.githubusercontent.com/26260306/190879117-efaca295-dc3b-45dc-8913-37eff2a8adfb.png)

## Another way to think about Configs
```
                             [base config]
     [choice 1]               [choice 2]                   [choice 3]
        |                         |                            |
[config from choice 1]      [config from choice 2]          ...
    |             |              |          |
  [ choice 1]   [choice 2]   [choice 1]    ...
```
Depending on how complex you want the tree, you'll have a Configuration for each choice to make

Choices can also share a Config

```
Base Config
- Choice 1 - install file 1 -> go to Config A
- Choice 2 - install file 2 -> go to Config A

Config A
- Choice 1
- Choice 2
- Choice 3
```