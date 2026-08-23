# Variables Import & Export

A Figma plugin that enables seamless import and export of design tokens to and from JSON format, supporting multiple color and spacing variable types with alias resolution.

## Features

- **Import Variables**: Load design tokens from JSON files into Figma variable collections with support for multiple modes
- **Export Variables**: Extract all Figma variables to JSON format for version control and sharing
- **Multiple Data Types**: Support for color and numeric (spacing) variables
- **Variable Aliases**: Automatic resolution of variable references within imported tokens
- **Mode Management**: Create new modes or add tokens to existing variable collections
- **Flexible Color Formats**: Parse hex, RGB, RGBA, HSL, HSLA, and float RGB color formats
- **Deep Nesting**: Support for nested token structures using forward-slash path syntax

## How It Works

### Import

1. Open **Plugins → Variables Import Export → Import Variables**
2. Select or create a variable collection
3. Select or create a mode within that collection
4. Paste your JSON tokens into the textarea
5. Click **Import Variables**

The plugin creates variables in Figma's native format and resolves any aliases (references to other tokens) in dependency order.

**JSON Format:**
```json
{
  "color": {
    "$type": "color",
    "primary": { "$value": "#3b82f6" },
    "primary-hover": { "$value": "{color.primary}" }
  },
  "spacing": {
    "$type": "number",
    "base": { "$value": 8 },
    "lg": { "$value": 16 }
  }
}
```

### Export

1. Open **Plugins → Variables Import Export → Export Variables**
2. Click **Export Variables**
3. All variables from all collections and modes will be displayed as JSON

Each mode is exported as a separate logical file with the naming pattern: `{CollectionName}.{ModeName}.tokens.json`

**Output Format:**
```json
{
  "color": {
    "primary": {
      "$type": "color",
      "$value": "#3b82f6"
    }
  }
}
```

## Technical Details

### Supported Variable Types

- **COLOR**: Imported hex, RGB, RGBA, HSL, HSLA, or float RGB values; exported as hex or rgba
- **FLOAT**: Numeric values for spacing, sizing, and other dimensions

### Variable Aliases

References to other variables use the format `{path.to.variable}`:
- Dots in token paths are converted to forward slashes internally: `{color.primary}` → `color/primary`
- Aliases are resolved in multiple passes to handle transitive references
- Unresolved aliases are queued for later processing, enabling arbitrary nesting depth

### Color Conversion

- **Parsing**: Supports hex (#RGB, #RRGGBB), rgb(), rgba(), hsl(), hsla(), and float object formats
- **Exporting**: Opaque colors export as hex; colors with alpha export as rgba()
- **Precision**: Full float precision (0-1) is preserved for RGB components

### Nested Paths

Token paths use forward slashes for nesting:
```json
{
  "button": {
    "primary": {
      "bg": { "$value": "#3b82f6" }
    }
  }
}
```

Creates a variable named `button/primary/bg` in Figma.

## Installation

1. Clone or download this repository
2. In Figma, go to **Plugins → Development → Import plugin from manifest...**
3. Select the `manifest.json` file from this repository

## Repository Structure

```
├── code.js          Main plugin logic (Figma API integration)
├── manifest.json    Plugin configuration and metadata
├── import.html      UI for importing variables
├── export.html      UI for exporting variables
└── README.md        This file
```

### Core Modules

- **code.js**: 
  - `importJSONFile()` - Parses JSON and creates Figma variables
  - `exportToJSON()` - Extracts variables from Figma collections
  - `createCollection()` - Manages collection and mode creation
  - `processAliases()` - Resolves variable references in dependency order
  - Color utility functions for format conversion

- **import.html**:
  - Dropdown selectors for existing collections/modes or input fields for new ones
  - Textarea for JSON token input
  - Real-time UI updates based on selection

- **export.html**:
  - Display area for exported JSON output
  - Export button to trigger variable extraction

## Limitations

- Only supports COLOR and FLOAT variable types (BOOLEAN, STRING not yet implemented)
- Variable group creation must be done through the JSON structure (no manual grouping UI)
- Circular variable references may cause infinite loops

## Development

To modify the plugin:

1. Edit `code.js` for import/export logic
2. Edit `import.html` or `export.html` for UI changes
3. Update `manifest.json` if adding new commands
4. Reload the plugin in Figma to test changes

## Contributing

We welcome contributions from the community! Whether you're reporting bugs, suggesting features, or submitting code improvements, your help makes this project better.

### How to Contribute

1. **Fork the repository** - Click the "Fork" button at the top right of the repository page
2. **Create a feature branch** - `git checkout -b feature/your-feature-name`
3. **Make your changes** - Edit the relevant files (JavaScript in `code.js`, UI in `import.html`/`export.html`)
4. **Test your changes** - Load the modified plugin in Figma and verify it works as expected
5. **Commit your changes** - `git commit -m "Add a clear description of your changes"`
6. **Push to your branch** - `git push origin feature/your-feature-name`
7. **Submit a Pull Request** - Open a PR against the main branch with a description of your changes

### Pull Request Guidelines

When submitting a pull request, please:

- **Provide a clear title** that describes the change at a glance
- **Include a detailed description** explaining:
  - What problem does this solve?
  - How does it work?
  - Any breaking changes or migration steps?
- **Reference related issues** using `#issue-number` if applicable
- **Keep commits atomic** - Each commit should represent a logical change
- **Test thoroughly** - Verify import/export functionality works with various token structures
- **Follow the existing code style** - Maintain consistency with the current codebase

### Types of Contributions

- **Bug Fixes**: Problems with import/export, color parsing, alias resolution, etc.
- **New Features**: Support for additional variable types, export formats, or UI improvements
- **Documentation**: Improvements to this README, inline code comments, or examples
- **Performance**: Optimizations for large token sets or complex alias chains
- **Plugin UI**: Enhancements to the import/export interface

## Submitting an Issue

Found a bug or have a suggestion? We'd love to hear about it!

### Before Submitting an Issue

1. **Check existing issues** - Search the [Issues](https://github.com/jake-figma/variables-import-export/issues) tab to see if someone has already reported the problem
2. **Try the latest version** - Make sure you're using the most recent version of the plugin
3. **Test with a minimal example** - Reproduce the issue with the simplest possible token JSON

### Reporting a Bug

Please include the following information:

- **Clear title** - Summarize the issue in one sentence
- **Description** - What did you expect to happen? What actually happened?
- **Steps to reproduce** - Detailed instructions to recreate the issue
- **Example JSON** - Include a minimal token JSON that triggers the bug
- **Environment**:
  - Figma version
  - Browser/OS
  - Plugin version (if known)
- **Screenshots or screen recordings** - If applicable, attach visuals showing the problem

**Example bug report:**
```
Title: Import fails with nested color aliases

Description:
When importing a JSON with deeply nested color aliases (3+ levels), 
the import process hangs and variables are not created.

Steps to reproduce:
1. Open Import Variables plugin
2. Create new collection "Test"
3. Paste the attached JSON
4. Click Import Variables
5. Plugin becomes unresponsive

Attached: example-tokens.json
Figma version: 123.0 (macOS)
```

### Suggesting an Enhancement

Please include:

- **Clear title** - Summarize the feature request
- **Description** - What problem does this solve? Who would benefit?
- **Use cases** - Provide examples of how you'd use this feature
- **Possible implementation** - Optional: suggest how it might work

**Example feature request:**
```
Title: Add support for STRING and BOOLEAN variable types

Description:
Currently, only COLOR and FLOAT types are supported. Many design systems 
use string tokens (fonts, animations) and boolean flags.

Use case:
Export typography tokens like font families and weights, or feature flags 
for dark mode variations.
```

## Code of Conduct

Please be respectful and constructive in all interactions. We're building this together!

## License

MIT

## Credits

Created by [jake-figma](https://github.com/jake-figma)
