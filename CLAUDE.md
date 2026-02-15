# CLAUDE.md

## Project Overview

A self-contained calculator web application built with vanilla HTML, CSS, and JavaScript. The UI is in Japanese (title: "計算機"). There are no external dependencies, no build system, and no package manager — the entire app lives in a single `index.html` file.

## Repository Structure

```
calculator-app/
├── CLAUDE.md        # This file
└── index.html       # Entire application (HTML + CSS + JS)
```

## Technology Stack

- **HTML5** — semantic markup, single-page structure
- **CSS3** — inline `<style>` block, CSS Grid layout, glassmorphic dark theme
- **Vanilla JavaScript** — inline `<script>` block, ES6+ syntax, no frameworks or libraries

## How to Run

Open `index.html` in any modern web browser. No server, build step, or installation required.

## Architecture

The application is a single HTML file with three embedded sections:

### CSS (lines 7–130)
- Dark theme with colors: `#1a1a2e` (background), `#16213e` (calculator body), `#0f3460` (display)
- Button types styled by class: `.btn-number`, `.btn-operator`, `.btn-equals`, `.btn-clear`, `.btn-special`
- 4-column CSS Grid layout for buttons with 12px gap
- Press animation via `transform: scale(0.95)` on `:active`

### HTML (lines 132–163)
- Calculator display: `#expression` (shows ongoing expression) and `#result` (shows current value)
- Buttons use inline `onclick` handlers calling global JS functions
- Zero button spans two columns via `.span-two`

### JavaScript (lines 165–273)
Global state variables:
- `current` — current number string being entered (default: `'0'`)
- `previous` — stored left operand for pending operation
- `operator` — current arithmetic operator (`+`, `-`, `*`, `/`, or `null`)
- `shouldResetDisplay` — flag indicating next digit input should replace the display

Key functions:
| Function | Purpose |
|---|---|
| `updateDisplay()` | Syncs `current` to the `#result` element |
| `appendNumber(num)` | Appends a digit to `current` |
| `appendDot()` | Adds decimal point (prevents duplicates) |
| `setOperator(op)` | Sets operator, chains calculations if one is pending |
| `calculate(silent)` | Executes the pending operation; `silent=true` skips expression display update |
| `clearAll()` | Resets all state to defaults |
| `toggleSign()` | Negates `current` |
| `percent()` | Divides `current` by 100 |

Keyboard support (via `keydown` listener):
- `0-9` — digit entry
- `.` — decimal point
- `+`, `-`, `*`, `/` — operators
- `Enter` or `=` — calculate
- `Escape` — clear
- `Backspace` — delete last digit

## Conventions and Patterns

- **No build tools** — no bundler, transpiler, linter, or formatter is configured
- **No tests** — no testing framework or test files exist
- **Global scope** — all state and functions are in the global JS scope
- **Inline event handlers** — buttons use `onclick` attributes rather than `addEventListener`
- **Operator symbols mapping** — internal operators (`+`, `-`, `*`, `/`) are mapped to display symbols (`+`, `−`, `×`, `÷`) within functions
- **Precision** — results are clamped to 12 significant figures via `toPrecision(12)`
- **Error handling** — division by zero shows `'エラー'` (Japanese for "error")

## Development Guidelines

- This is a zero-dependency project. Do not introduce package managers or build tools unless explicitly requested.
- All code lives in `index.html`. Keep the single-file architecture unless there is a clear reason to split.
- The UI language is Japanese. Maintain Japanese for user-facing strings.
- When adding features, follow the existing pattern: global functions called via inline `onclick` handlers.
- Preserve the dark color scheme and glassmorphic design aesthetic.
