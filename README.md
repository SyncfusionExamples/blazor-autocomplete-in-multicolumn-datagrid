# Blazor AutoComplete in Multi Column Data Grid

A Blazor WebAssembly sample that demonstrates the [Syncfusion Blazor AutoComplete](https://www.syncfusion.com/blazor-components/blazor-autocomplete) component displaying search suggestions in a multi-column layout. Instead of a traditional single-text suggestion list, matching records are shown with multiple fields arranged in a structured table, making it easier to identify and select the desired record.

## Features

- **MultiColumn ComboBox Integration** - Embeds the Syncfusion MultiColumn ComboBox as a custom editor within a DataGrid.
- **Autocomplete Search** - Enables users to quickly search and filter records with built-in autocomplete functionality.
- **Multi-Column Data Display** - Displays multiple fields in the dropdown, making it easier to identify and select records.
- **Custom Grid Editing** - Demonstrates how to replace the default Grid editor with a MultiColumn ComboBox editor.
- **Row Editing Support** - Allows users to edit Grid records using a rich dropdown experience.
- **Data Binding** - Binds Grid and MultiColumn ComboBox components to a shared data source for seamless updates.
- **Enhanced User Experience** - Improves data selection accuracy by presenting additional contextual information in the dropdown.
- **DataGrid Integration** - Showcases interaction between the Blazor DataGrid and MultiColumn ComboBox components.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`AutoCompleteInMultiColumn.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `AutoCompleteInMultiColumn.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

* `Pages/Home.razor` — the AutoComplete sample page with multi-column suggestion templates.
* `DataModel/Product.cs` — the product data used to populate the AutoComplete suggestions.

## References

**Documentation**: https://blazor.syncfusion.com/documentation/autocomplete/getting-started