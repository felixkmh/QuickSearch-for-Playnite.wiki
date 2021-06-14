# Guidelines

To ensure that all extensions still load even if an extension references an outdated version of the QuickSearchSDK, you should adhere to the following the guidenlines, if you want to integrate QuickSearch into your Playnite extension.

## Referencing Assemblies

The QuickSearchSDK consists of two assemblies, `QuickSearchSDK.dll` and `QuickSearchSDK.Attributes.dll` which need to be referenced by your extension project. 

It's important **_not to distribute_** a local copy of `QuickSearchSDK.dll` with your extension to avoid extensions failing to load due to conflicts of different versions of it. 

A copy of `QuickSearchSDK.Attributes.dll` **_must always_** be distributed with your extension. This assembly does not contain any logic and will not be subject to breaking changes.

## Using QuickSearchSDK

The static class `QuickSearch.QuickSearchSDK` provides mehods to add commands, game actions, settings or your own classes implementing `ISearchItemSource`s or `ISearchItems`s to QuickSearch.

To avoid your extension crashing if QuickSearch is not installed, every instantiation/declaration of a class/variable from the `QuickSearchSDK.dll` or of classes that derives a class/interface from the `QuickSearchSDK.dll`, and every call to a method of QuickSearchSDK must be put inside a guarding if-clause, depending on the version of the `QuickSearchSDK.dll` you are using. Example if you use QuickSearchSDK version 1.3.*:
``` csharp
if (AppDomain.CurrentDomain.GetAssemblies()
             .Select(asm => asm.GetName())
             .Any(asm => asm.Name == "QuickSearchSDK" && asm.Version.Major == 1 && asm.Version.Minor == 3))
{
// Calls to QuickSearchSDK and class instantiations
}
```
Changes of the minor and major version indicate breaking changes, so this guard prevents your extension from integrating with an incompatible version of QuickSearch. Also, if QuickSearch is not installed in the same Playnite installation, this guard ensures that your extension still loads properly.

Also, you should only make calls to the QuickSearchSDK after your plugin's `OnApplicationStarted()` method was called, at which point the `QuickSearchSDK.dll` should have been loaded by Playnite, given that QuickSearch is installed.

## Deriving classes that implement QuickSearch.SearchItems.* interfaces

If you want to create your own classes that implement `ISearchItemSource<TKey>`, `ISearchSubItemSource<TKey>`, `ISearchItem<TKey>`, `ISearchKey<TKey>`, `ISearchAction<TKey>`, or `ISubItemsAction<TKey>`, these classes should be declared in a seperate assembly, i.e. .dll file which can then be referenced by your main project and distributed with your extension.
This is also a measure to avoid problems with different versions of the QuickSearchSDK used by different extensions or if QuickSearch is not installed at all.

If you need to access methods, fields or properties of your plugin, you can pass `delegates`, `Action<>`s or `Func<>`s to those derived classes that can then be called when necessary. This avoids a ring dependency by referencing your plugin in that seperate assembly.