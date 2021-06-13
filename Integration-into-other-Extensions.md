# Guidelines

To ensure that all extensions still load even if an extension references an outdated version of the QuickSearchSDK, you should adhere to the following the guidenlines, if you want to integrate QuickSearch into your Playnite extension.

## Referencing Assemblies

The QuickSearchSDK consists of two assemblies, `QuickSearchSDK.dll` and `QuickSearchSDK.Attributes.dll` which need to be referenced by your extension project. 

It's important **_not to distribute_** a local copy of `QuickSearchSDK.dll` with your extension to avoid extensions failing to load due to conflicts of different versions of it. 

A copy of `QuickSearchSDK.Attributes.dll` **_must always_** be distributed with your extension. This assembly does not contain any logic and will not be subject to breaking changes.

## Deriving classes that implement QuickSearch.SearchItems.* interfaces

If you want to create your own classes that implement `ISearchItemSource<TKey>`, `ISearchSubItemSource<TKey>`, `ISearchItem<TKey>`, `ISearchKey<TKey>`, `ISearchAction<TKey>`, or `ISubItemsAction<TKey>`, these classes should be declared in a seperate assembly, i.e. .dll file which can then be referenced by your main project and distributed with your extension.

If you need to access methods, fields or properties of your plugin, you can pass `delegates`, `Action<>`s or `Func<>`s to those derived classes that can then called when necessary. This avoids a ring dependency by referencing your plugin in that seperate assembly.