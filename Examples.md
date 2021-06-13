# Simple commands

```csharp
public class MyPlugin : Plugin {
...
public override void OnApplicationStarted() {
    if (AppDomain.CurrentDomain.GetAssemblies()
                 .Select(asm => asm.GetName())
                 .Any(asm => asm.Name == "QuickSearchSDK" && asm.Version.Major == 1 && asm.Version.Minor == 3))
    {
        // Add a simple command that opens the plugin settings:
        var settingsItem = QuickSearch.QuickSearchSDK.AddCommand("MyPlugin Settings", () => OpenSettingsView(), "Open MyPlugin Settings.", "Execute");
        settingsItem.IconChar = QuickSearch.IconChars.Settings;

        // Add a command with multiple actions
        var actions = new List<QuickSearch.SearchItems.ISearchAction<string>> 
        { 
            new QuickSearch.SearchItems.CommandAction() { Name = "Some",  Action = () => SomeAction() },
            new QuickSearch.SearchItems.CommandAction() { Name = "Other", Action = () => OtherAction(capturedParameter)},
        };
        // iconPath can be url, pack uri or absolute file path.
        // Alternatively, use the IconChar property with, for example, one of the chars in QuickSearch.IconChars.
        QuickSearch.QuickSearchSDK.AddCommand("MyPlugin Actions", actions, "Execute MyPlugin Actions", "https://www.MyPlugin.com/icon.png");

        // Add a action that can be selected when a game is selected in the search window.
        QuickSearch.QuickSearchSDK.AddGameAction("MyAction", (Game game) => DoSomethingWithAGame(game));
    }
}
...
}
```

# Settings

```csharp
public class MyPlugin : Plugin {
private MyPluginSettings settings; 
...
public override void OnApplicationStarted() {
    if (AppDomain.CurrentDomain.GetAssemblies()
                 .Select(asm => asm.GetName())
                 .Any(asm => asm.Name == "QuickSearchSDK" && asm.Version.Major == 1 && asm.Version.Minor == 3))
    {
        QuickSearch.QuickSearchSDK.AddPluginSettings("MyPlugin", settings, OpenSettingsView);
    }
}
...
}
```

```csharp
public class MyPluginSettings : ISettings
    {
        ...
        [QuickSearch.Attributes.GenericOption("My Bool Option", Description = "Most amazing bool option doing amazing things")]
        public bool AmazingBool { get; set; } = false;

        [QuickSearch.Attributes.GenericOption("My Enum Option", Description = "Super Enum Option doing super stuff")]
        public MyEnum SuperEnumOption { get => superEnumOption; set {superEnumOption = value; ReactToChange();} }
        private MyEnum superEnumOption = MyEnum.Default;

        [QuickSearch.Attributes.SelectionOption("My Selection Option", new object[] { "First Value", "Second Value" }, Description = "Option with given set of possible values")]
        public string MyStringSelection { get; set; }

        [QuickSearch.Attributes.NumberOption("My float Option", Description = "Number Option with min value but no upper limit", Min = 0, Tick = 0.5)]
        public float MyFloatOption { get; set; }

        [QuickSearch.Attributes.NumberOption("My int Option", Description = "Number Option with min/max values", Min = 0, Tick = 1, Max = 10)]
        public int MyIntOption { get; set; }
        ...
    }
}
```