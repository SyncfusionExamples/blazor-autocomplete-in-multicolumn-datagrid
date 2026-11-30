# Blazor AutoComplete in Multi Column Data Grid

A Blazor WebAssembly sample that demonstrates the [Syncfusion Blazor AutoComplete](https://www.syncfusion.com/blazor-components/blazor-autocomplete) component displaying search suggestions in a multi-column layout. Instead of a traditional single-text suggestion list, matching records are shown with multiple fields arranged in a structured table, making it easier to identify and select the desired record.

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

* Checkout this project to a location in your disk.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Navigate to the repository root.

```bash
cd blazor-autocomplete-in-multicolumn-datagrid
dotnet restore
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Project structure

* `Pages/Home.razor` — the AutoComplete sample page with multi-column suggestion templates.
* `DataModel/Product.cs` — the product data used to populate the AutoComplete suggestions.

## References

**Documentation**: https://blazor.syncfusion.com/documentation/autocomplete/getting-started