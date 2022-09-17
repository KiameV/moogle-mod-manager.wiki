# Configurations Tab
When a mod has optional components or has options to ask the user that will change what's installed, `Configurations` and `Choices` can be used to facilitate this.

A `Configuration` can have one or more `Choices`. Each `Choice` can specify another Configuration and/or a set of Files/Dirs to install.

There must be _one_ `root` `Configuration`. When a user installs the mod, the `root` `Configuration` is the fist `Configuration` shown to the user.

## Defining a Configuration
![image](https://user-images.githubusercontent.com/26260306/190878913-50a5dfb6-8484-463e-b4af-c55eb3c2eaa8.png)

- `Name` - The name of the `Configuration`, this is displayed to the user as a header for the `Choices`
- `Description` - (Optional) Gives more information to the user about their `Choices`
- `Root` - Whether the current `Configuration` is the root one
  - If no `Configuration` is marked as root, the top one will be shown first
- `Preview Url` - (Optional) Image shown for the `Configuration`
- `Choices` - One or more options the user has for the `Configuration`