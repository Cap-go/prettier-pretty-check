# prettier-pretty-check

A drop-in replacement for Prettier that provides **beautiful, clickable error output** when running `--check`.

## Why?

Prettier's default `--check` output is... not great:

```
Checking formatting...
[warn] src/index.js
[warn] Code style issues found in the above file. Run Prettier with --write to fix.
```

This tool gives you **clickable links and clear descriptions**:

```
❌ Prettier check failed

src/index.js:12:5      Indent         Add 2 spaces of indentation
src/index.js:45:80     Line too long  Line exceeds print width
src/index.js:67:1      Insert         Line needs to be added
src/components/App.tsx:23:15  Spacing  Fix spacing around brackets

✖ 4 formatting errors

Run prettier --write to fix automatically
```

Every line is a **clickable link** (`file:line:col`) that takes you directly to the issue in your editor.

## Features

- **Clickable file links**: `file:line:col` format - click to jump directly to the issue
- **Color-coded categories**: Instantly see what type of issue it is
  - `Indent` - Indentation problems (shows exact space count)
  - `Spacing` - Bracket/brace spacing
  - `Line too long` - Exceeds print width
  - `Semicolon` - Missing or extra semicolons
  - `Quotes` - Wrong quote style
  - `Comma` - Trailing comma issues
  - `Insert` / `Delete` - Lines to add or remove
  - `Format` - General formatting
- **Actionable descriptions**: Clear message explaining what to fix
- **Fix command**: Shows how to auto-fix at the end

## Installation

```bash
npm install prettier-pretty-check --save-dev
# or
bun add prettier-pretty-check --dev
```

## Usage

Use it exactly like Prettier - it's a transparent wrapper that passes all arguments through:

```bash
# Check files (enhanced output)
npx prettier-pretty-check --check "src/**/*.{js,ts}"

# Format files (passes through to Prettier unchanged)
npx prettier-pretty-check --write "src/**/*.{js,ts}"
```

### In package.json

```json
{
  "scripts": {
    "format": "prettier-pretty-check --write \"src/**/*.{js,ts}\"",
    "format:check": "prettier-pretty-check --check \"src/**/*.{js,ts}\""
  }
}
```

### With plugins

All Prettier options and plugins work as expected:

```bash
npx prettier-pretty-check --check "**/*.java" --plugin=prettier-plugin-java
```

## How it works

1. When `--check` is **not** present: passes everything through to Prettier unchanged
2. When `--check` **is** present:
   - Runs Prettier with `--list-different` to find unformatted files
   - For each file, compares original vs formatted output
   - Parses the diff to extract meaningful diagnostics
   - Displays clickable links with categorized descriptions

## Requirements

- Node.js 18+
- Prettier must be installed in your project

## License

MIT
