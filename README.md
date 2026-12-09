# Blazor Rich Text Editor - Markdown Editor

A minimal Blazor sample demonstrating the Markdown editing capabilities of the Syncfusion [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) component. The project shows how to enable Markdown mode, configure formatting options, and extend formatting with custom rules.

## Overview

This sample illustrates using the RTE as a Markdown editor in a Blazor application. It includes examples for default Markdown behavior and a custom formatting scenario to demonstrate how the editor converts between Markdown and rich text.

## Features

- **PDF export support** - Demonstrates how to export Rich Text Editor content as a PDF document.
- **Rich content preservation** - Retains text formatting, headings, lists, tables, and other content elements during PDF export.
- **Document generation** - Converts editor content into a portable PDF format suitable for sharing, printing, and archiving.
- **One-Click export** - Allows users to generate and download PDF files directly from the Rich Text Editor.
- **Formatted output** - Preserves the visual structure and styling of the source content in the exported document.
- **Cross-platform compatibility** - Produces PDF files that can be viewed consistently across different devices and operating systems.
- **Content sharing and Distribution** - Simplifies the process of distributing reports, articles, and business documents in a widely accepted format.
- **Custom export workflow** - Demonstrates how to integrate PDF export functionality into content authoring and document management applications.
- **Syncfusion Rich Text Editor integration** - Showcases PDF export capabilities using the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (Server or WASM --> `RTE_Markdown_Editor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (Server or WASM --> `RTE_Markdown_Editor.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: 

- https://help.syncfusion.com/rich-text-editor-sdk/blazor/markdown-editor/getting-started-with-server-app
- https://help.syncfusion.com/rich-text-editor-sdk/blazor/markdown-editor/getting-started

**Online examples**:

- [Overview sample](https://blazor.syncfusion.com/demos/markdown-editor/overview?theme=fluent2)
- [Markdown custom format](https://blazor.syncfusion.com/demos/markdown-editor/custom-format?theme=fluent2)

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.
