---
name: servicestudio-widget-names
description: Use whenever creating or restructuring UI in OutSystems Service Studio (Reactive web blocks or screens, via applyModelApiCode or by hand), whatever the widget (If, Container, Button, Link, Expression, Text, Icon, Input, table, block instance), or when the user asks to name, rename or tidy the widget tree. Names every widget by its intent so the widget tree reads without opening each widget.
---

# Widget tree names

Give every widget you create a name that says what it is for, in the same `applyModelApiCode` lambda that creates it. Do not wait to be asked.

## What gets a name

All widgets: If, Container, Form, Button, Link, Input, Dropdown, Checkbox, Expression, Text, Icon, Image, List, Table and block instances. Placeholders have no name of their own; skip them.

## How to name

| Widget | Pattern | Examples |
|---|---|---|
| If | `If_` + what is true in the True branch | `If_IsLoading`, `If_HasError`, `If_NoResults` |
| Container, state | `<State>State` | `StartState`, `ErrorState` |
| Container, section | what it holds | `SearchBar`, `TabsHeader`, `SearchResults` |
| Container, only layout | its content + `Content`, `Wrapper` or `Actions` | `SearchInputContent`, `ErrorActions` |
| Button, Link | `Button_` / `Link_` + the action | `Button_TryAgain`, `Link_ClearSearch` |
| Input, Checkbox, Dropdown | `Input_` / `Checkbox_` / `Dropdown_` + the field | `Input_TrackingNumber`, `Checkbox_SelectDelivery` |
| Table, List | `Table_` / `List_` + the records | `Table_Inbound` |
| Expression | the value it shows | `RecipientName`, `InboundItemCount`, `ErrorMessage` |
| Text | what it labels + `Label` or `Text` | `TryAgainLabel`, `LoadingText` |
| Icon, Image | meaning + `Icon` / `Image` | `SearchIcon`, `ScanIcon` |
| Block instance | its role here, not the block name | `InboundItemsTable`, `LoadingSpinner`, `ScanTooltip` |

1. Read the block first (`getWebBlock` / `getScreen`) and follow its own naming style if it has one.
2. Name the intent, not the look or the position: `ErrorState`, not `CenteredBox` or `Container2`. For an If, read its condition and its True branch first.
3. The name must be unique in the block or screen. Put the section first when a part repeats: `ErrorTitle`, `NoResultsTitle`.
4. Never rename a widget that already has a name unless the user asks. The name is used in expressions (`Name.Id`) and can be used in CSS or JavaScript text, which is not updated for you. When asked to rename one, search the block's expressions, scripts and stylesheets for the old name first.
5. On an existing block, name only the widgets you add or change, unless the user asks to tidy the whole tree.

## How to set it (Model API)

```csharp
var box = parent.CreateWidget<ServiceStudio.Plugin.NRWidgets.IContainer>("SearchResults");   // new
var iff = parent.CreateWidget<IIfWidget>("If_NoResults");                                    // new
button.Widgets.OfType<ITextWidget>().Single().Name = "TryAgainLabel";                         // default child
existing.Name = "If_HasError";                                                               // existing, unnamed
```

`IIfWidget`, `ITextWidget` and `IMobileBlockInstanceWidget` need the import `OutSystems.Model.UI.Mobile.Widgets`.

Do not walk `.Widgets` recursively: on a leaf widget it crashes the runner. Go down only through containers, forms, links, buttons, If branches and `PlaceholdersContent`.

Naming alone is a pure widget change: no comment node.

## Check before merge

Read the block back and search for `CreateWidget<...>()` without a name; none of your widgets may be left. The number of widgets must be the same as before a rename.

## Report

List the new names in your reply, or the pattern and the count when there are many.
