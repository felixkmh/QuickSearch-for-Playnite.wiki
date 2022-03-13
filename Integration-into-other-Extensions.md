# Guidelines
## Referencing Assemblies

The QuickSearchSDK consists of two assemblies, `QuickSearchSDK.dll` and `QuickSearchSDK.Attributes.dll` which need to be referenced by your extension project. Both need to be distributed with your extension. 

## Using QuickSearchSDK

The static class `QuickSearch.QuickSearchSDK` provides mehods to add commands, game actions, settings or your own classes implementing `ISearchItemSource`s or `ISearchItems`s to QuickSearch.

## Deriving classes that implement QuickSearch.SearchItems.* interfaces

If you want to create your own search items, sources and actions, simply implement the corresponding interfaces: `ISearchItemSource<TKey>`, `ISearchSubItemSource<TKey>`, `ISearchItem<TKey>`, `ISearchKey<TKey>`, `ISearchAction<TKey>`, or `ISubItemsAction<TKey>`.

## Settings

QuickSearch will automatically add entries to open the settings view for each enabled extension. If you also want some of the options to be visible/editable through QuickSearch, you need to reference `QuickSearchSDK.Attributes` and add the right attribute to each option property. All attributes must have a `Name` which will be the display name of the option.

|Attribute|Displayable Types|Editable Types|Optional Properties|
|-----|-----|-----|-----|
|`GenericOptionAttribute`|`object`,`bool`, `enums`|`bool`, `enums`|`string Description`|
|`SelectionOptionAttribute`|`object`|`object`|`string Description`,`object[] Options`|
|`NumberOptionAttribute`|`float`, `double`, `int`|`float`, `double`, `int`|`string Description`, `double Min`, `double Max`, `double Tick`|

See page [Examples](https://github.com/felixkmh/QuickSearch-for-Playnite/wiki/Examples#settings) for examples on how these attributes can be used.
### Localization
The fields `Name` and `Description` have support for localization. Simply use the key of the localization string as the text for each of them. If they start with `LOC`, they will be replaced with the appropriate string.