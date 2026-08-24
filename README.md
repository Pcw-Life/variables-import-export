# Variables Import & Export

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)
[![Figma Plugin](https://img.shields.io/badge/figma-plugin-lightgrey)](#installation)

A powerful Figma plugin to streamline design token management. Import and export colors and numeric values as JSON with intelligent alias resolution, nested paths, and flexible color parsing.

---

## 📋 Table of Contents

- [Quick Start](#quick-start)
- [✨ Features](#features)
- [🎯 Usage](#usage)
- [📝 JSON Format & Examples](#json-format--examples)
- [⚙️ Technical Details](#technical-details)
- [🔧 Development](#development)
- [💡 Contributing](#contributing)
- [🚀 Roadmap](#roadmap)
- [📄 License](#license)

---

## 🚀 Quick Start

Get up and running in three simple steps:

1. **Clone or download** this repository
2. **In Figma:** Plugins → Development → Import plugin from manifest...
3. **Select** `manifest.json` from this repo
4. **Run** from Plugins → Variables Import Export

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📥 **Import Variables** | Seamlessly import variables from JSON into Figma collections and modes |
| 📤 **Export Variables** | Export all variables to JSON per collection/mode |
| 🎨 **Color & Numeric Support** | Handle `color` and `float` variable types |
| 🔗 **Alias Resolution** | Automatically resolve variables that reference other variables |
| 🌈 **Flexible Color Input** | Support hex, rgb/rgba, hsl/hsla, and float RGB objects |
| 📍 **Nested Tokens** | Organize tokens via forward-slash paths (e.g., `button/primary/bg`) |

---

## 🎯 Usage

### Import Variables

<div align="center">
  <img src="https://via.placeholder.com/800x500?text=Import+Variables+UI" alt="Import Variables Interface" width="600" />
  <p><em>Import UI showing JSON textarea and collection selector</em></p>
</div>

**Steps:**

1. Open Plugins → **Variables Import Export** → **Import Variables**
2. Choose or create a **variable collection**
3. Choose or create a **mode** in that collection
4. Paste your **JSON tokens** into the textarea
5. Click **Import Variables**

### Export Variables

<div align="center">
  <img src="https://via.placeholder.com/800x500?text=Export+Variables+UI" alt="Export Variables Interface" width="600" />
  <p><em>Export UI showing collection and mode selection</em></p>
</div>

**Steps:**

1. Open Plugins → **Variables Import Export** → **Export Variables**
2. Click **Export Variables**
3. The plugin generates JSON files named: `{CollectionName}.{ModeName}.tokens.json`

---

## 📝 JSON Format & Examples

### Basic Color + Alias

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

### Nested Tokens

Organize complex token hierarchies with nested paths:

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

### Complex Alias Chain (Transitive References)

The plugin handles multi-level alias resolution:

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

---

## ⚙️ Technical Details

### Supported Types

| Type | Format | Examples |
|------|--------|----------|
| **color** | Hex, RGB/RGBA, HSL/HSLA, or float objects (0–1) | `#3b82f6`, `rgb(59, 130, 246)`, `{r: 0.23, g: 0.51, b: 0.96}` |
| **float** | Numeric values | `8`, `16`, `24` |

### Aliases & Resolution

- **Reference syntax:** `{path.to.variable}` (dots are converted to slashes internally)
- **Multi-pass resolution:** Handles transitive chains where variables reference other variables
- **Error handling:** Unresolvable aliases are reported; circular references are detected

### Color Parsing & Export

```
Input Formats:       Output Format:
─────────────────────────────────────────
Opaque colors    →   Hex (#RRGGBB)
Colors w/ alpha  →   RGBA (rgba(r,g,b,a))
Float channels   →   Preserved with full precision
```

### Nested Paths

JSON hierarchy maps directly to variable names with forward slashes:

```
JSON Structure         Variable Name
──────────────────────────────────────
button
  └─ primary
     └─ bg          →  button/primary/bg
```

---

## 🚨 Limitations & Troubleshooting

| Issue | Details |
|-------|---------|
| **Unsupported Types** | Only `color` and `float` are supported; `string` and `boolean` are not implemented |
| **Circular References** | The plugin detects cycles and reports unresolved tokens — avoid circular alias chains |
| **Large Token Sets** | Very large files may take time; consider splitting into smaller imports |
| **Unresponsive Plugin** | Try a minimal example, check the Figma console for errors, or reload the plugin |

---

## 🔧 Development

### Local Testing

1. Clone the repository
2. In Figma: Plugins → Development → Import plugin from manifest...
3. Select `manifest.json`
4. Edit `code.js`, then reload the plugin to test changes

### Important Files

```
├── code.js              Main plugin logic (Figma API integration)
├── import.html          Import UI & form
├── export.html          Export UI & output
├── manifest.json        Plugin metadata & permissions
└── README.md            This file
```

### Suggested Code Entry Points

- **`importJSONFile()`** — Parse JSON and create variables
- **`exportToJSON()`** — Extract variables and generate JSON
- **`createCollection()`** — Manage collections and modes
- **`processAliases()`** — Resolve alias references
- **Color utils** — Format conversion and parsing functions

---

## 💡 Contributing

We welcome contributions! Here's how to get started:

### Steps

1. **Fork** the repository
2. **Create a branch:** `git checkout -b feature/your-feature-name`
3. **Make changes** and test locally
4. **Commit:** `git commit -m "Describe your change"`
5. **Push** and open a Pull Request

### Please Include

- Clear title and description
- Minimal reproduction steps for bugs
- Tests or manual verification for behavioral changes

### Reporting Issues

1. Check existing issues: https://github.com/Pcw-Life/variables-import-export/issues
2. Include:
   - Steps to reproduce
   - Example JSON
   - Figma version and OS
   - Screenshots (if relevant)

---

## 🚀 Roadmap

- [ ] Add `string` and `boolean` token support
- [ ] Export presets (e.g., tokens grouped by design system)
- [ ] CLI/batch import support
- [ ] Unit tests for color parsing and alias resolution
- [ ] Support for custom variable naming conventions
- [ ] Import validation and error reporting improvements

---

## 📄 License

MIT — see [LICENSE](./LICENSE) file.

---

## 👏 Credits

Originally developed by the project contributors.  
*Update this line if you'd like to attribute a specific author.*

---

<div align="center">

**Made with ❤️ for Figma design systems**

</div>
