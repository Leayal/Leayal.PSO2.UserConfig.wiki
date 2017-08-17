# Welcome to the Leayal.PSO2.UserConfig wiki!
### I'll go straight to the point~!

## How to use this?
### I've tried to make it work like JSON in Javascript. So you can use like this:
> Sample Userconfig file `user.pso2`:
```
Ini = {
    FrameKeep = 60,
    TraceToChatLog = true,
    MultiThread = true,
    Config = {
        Simple = {
            DrawLevel = 6,
        },
        Notice = {
            GuildDialog = true,
            MultiToast = true,
            HideRecommendOrderNotice = false,
            FriendDialog = true,
            PartyIgnoreJoinNotice = false,
            TradeDialog = true,
            ShowPremiumNotice = false,
            PartyDialog = true,
            ShowItemLog = true,
            PartyRareItemNotice = false,
        },
    },
}
```

### You can fetch `FrameKeep` value like this:
```csharp
string GetFrameKeep()
{
    using (var config_editor = new PSO2UserConfiguration())
    {
        // Read the config file
        config_editor.ReadFromFile(System.IO.Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
            "SEGA", "PHANTASYSTARONLINE2", "user.pso2"));
        // Get the value
        return config_editor["Ini"].Values["FrameKeep"];
    }
}
```
### Or set the `FrameKeep` value like this:
```csharp
void SetFrameKeep(int framekeepnumber)
{
    string config_path = System.IO.Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
        "SEGA", "PHANTASYSTARONLINE2", "user.pso2");
    using (var config_editor = new PSO2UserConfiguration())
    {
        // Read the config file
        config_editor.ReadFromFile(config_path);
        // Set the value
        config_editor["Ini"].Values["FrameKeep"] = framekeepnumber.ToString();
        // Save the changes
        config_editor.SaveAs(config_path);
    }
}
```
### You can recursively go deep to get or set value like this:
```csharp
string GoDeeeep()
{
    string config_path = System.IO.Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.MyDocuments),
        "SEGA", "PHANTASYSTARONLINE2", "user.pso2"),
        result = string.Empty;
    using (var config_editor = new PSO2UserConfiguration())
    {
        // Read the config file
        config_editor.ReadFromFile(config_path);
        // Set the value
        config_editor["Ini"]["Config"]["Simple"].Values["DrawLevel"] = "5";
        // Get the value
        result = config_editor["Ini"]["Config"]["Notice"].Values["PartyRareItemNotice"];
        // Save the changes
        config_editor.SaveAs(config_path);
    }
    return result;
}
```

### For more detail. You can look at [The example file](https://github.com/Leayal/Leayal.PSO2.UserConfig/blob/master/PSO2UserConfigurationExample.cs).
# Happy coding. Cheers~!