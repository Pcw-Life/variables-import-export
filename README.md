# Variables Import & Export

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)
[![Figma Plugin](https://img.shields.io/badge/figma-plugin-lightgrey)](#installation)

A Figma plugin to import and export design tokens (colors and numeric values) as JSON, with alias resolution, nested paths, and flexible color parsing.

## Table of Contents
- [Quick Start](#quick-start)
- [Features](#features)
- [Usage](#usage)
  - [Import](#import)
  - [Export](#export)
- [JSON Format & Examples](#json-format--examples)
- [Technical Details](#technical-details)
  - [Supported Types](#supported-types)
  - [Aliases & Resolution](#aliases--resolution)
  - [Color Parsing & Export](#color-parsing--export)
  - [Nested Paths](#nested-paths)
- [Limitations & Troubleshooting](#limitations--troubleshooting)
- [Development](#development)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [License](#license)
- [Credits](#credits)

## Quick Start
1. Clone or download this repository
2. In Figma: Plugins → Development → Import plugin from manifest...
3. Select this repo's `manifest.json`
4. Run the plugin from Plugins → Variables Import Export

## Features
- Import variables from JSON into Figma variable collections and modes
- Export all variables to JSON per collection/mode
- Support for `color` and numeric (`float`) variable types
- Alias resolution for variables that reference other variables
- Flexible color input: hex, rgb/rgba, hsl/hsla, and float RGB objects
- Nested tokens via forward-slash paths (e.g., `button/primary/bg`)

## Usage

### Import
1. Plugins → Variables Import Export → Import Variables
2. Choose or create a variable collection
3. Choose or create a mode in that collection
4. Paste JSON tokens into the textarea
5. Click **Import Variables**

### Export
1. Plugins → Variables Import Export → Export Variables
2. Click **Export Variables**
3. The plugin returns JSON for all collections and modes. Each exported file uses the naming pattern:
   `{CollectionName}.{ModeName}.tokens.json`

## JSON format & examples

Basic color + alias example:

```json
{
  "color": {
    "$type": "color",
    "primary": { "$value": "#3b82f6" },
    "primary-hover": { "$value": "{color.primary}" }
  },
  "spacing": {
    "$type": "float",
    "base": { "$value": 8 },
    "lg": { "$value": 16 }
  }
}
```

Nested tokens example:

```json
{
  "button": {
    "primary": {
      "bg": { "$value": "#3b82f6" },
      "fg": { "$value": "{color.primary}" }
    }
  }
}
```

Complex alias chain (transitive references):

```json
{
  "color": {
    "$type": "color",
    "a": { "$value": "#111111" },
    "b": { "$value": "{color.a}" },
    "c": { "$value": "{color.b}" }
  }
}
```

## Technical details

### Supported types
- `color` — color tokens. Accepted formats: `#RGB`, `#RRGGBB`, `rgb()`, `rgba()`, `hsl()`, `hsla()`, and float RGB objects (0–1).
- `float` — numeric values used for spacing, sizes, etc.

### Aliases & resolution
- References use `{path.to.variable}`. Internally dots are converted to slashes: `{color.primary}` → `color/primary`.
- Aliases are resolved in multiple passes so that transitive chains are handled.
- Unresolvable aliases are retried; circular references are detected and reported.

### Color parsing & export
- Parsing supports hex, rgb/rgba, hsl/hsla, and float formats.
- Export behavior:
  - Opaque colors → exported as hex (e.g., `#RRGGBB`)
  - Colors with alpha → exported as `rgba(r,g,b,a)`
- Float precision for 0–1 channels is preserved.

### Nested paths
- Nested JSON structures map to variable names with forward slashes. Example:
  - JSON path `button -> primary -> bg` → variable `button/primary/bg`.

## Limitations & troubleshooting
- Only `color` and `float` types are currently supported. `string` and `boolean` are not implemented.
- Circular references may cause failures. The plugin attempts to detect cycles and will report unresolved tokens — avoid circular alias chains.
- Very large token sets may take time to import — consider splitting very large files into smaller imports.
- If the plugin becomes unresponsive:
  - Try a minimal example to reproduce.
  - Check the browser/desktop Figma console for errors.
  - Use the provided minimal example in this README to verify basic behavior.

## Development

Local testing
1. Clone the repo
2. Open Figma → Plugins → Development → Import plugin from manifest...
3. Select `manifest.json`
4. Make edits to `code.js`, then reload the plugin in Figma

Important files
- `code.js` — main plugin logic (Figma API integration)
- `import.html` — import UI
- `export.html` — export UI
- `manifest.json` — plugin metadata

Suggested code entry points
- `importJSONFile()` — parse JSON and create variables
- `exportToJSON()` — extract variables
- `createCollection()` — manage collections and modes
- `processAliases()` — alias resolution
- Color utils — format conversion / parsing

## Contributing
We welcome contributions.

Steps:
1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make changes and test locally
4. Commit: `git commit -m "Describe your change"`
5. Push and open a Pull Request

Please include:
- Clear title and description
- Minimal repro for bugs
- Tests or manual verification steps for behavioral changes

## Submitting an issue
- Search existing issues at: https://github.com/Pcw-Life/variables-import-export/issues
- Include: steps to reproduce, example JSON, Figma version and OS, screenshots if relevant

## Roadmap (suggested)
- Add `string` and `boolean` token support
- Add export presets (e.g., tokens grouped by design system)
- Add CLI/batch import support
- Add unit tests for color parsing and alias resolution

## License
MIT — see LICENSE file.

## Credits
Originally developed by the project contributors. (Update this line if you'd like to attribute a specific author.)
