# Change log

All notable changes to the "cyberdyne" extension will be documented in this file.

## 1.0.0

### Added
- Semantic token colors, so highlighting stays consistent once a language server loads
- Themed peek view, search matches, word highlights, bracket matching, bracket pairs, and error/warning/info markers
- Installation steps in the README, and full attribution for the palette

### Changed
- Control keywords (`if`, `for`, `return`, `import`, ...) are now pink like other keywords instead of white
- Variables inside code blocks are no longer the same color as errors
- Terminal bright black is lighter (`#8085b5`), so dimmed text such as shell autosuggestions is readable
- Links are now cyan and underlined

### Fixed
- Text that disappeared when hovering secondary buttons and the extension Install button
- Low-contrast text in the debugging status bar, status bar errors, and info messages
- Markdown inline code, code fences, blockquote markers, and separators
- Deeply nested JSON keys
- Broken README badges and license links

## 0.1.3
- README: palette swatches and terminal colors

## 0.1.2
- README: simplified

## 0.1.1
- New icon
- Added the MIT license

## 0.1.0
- Initial release: Cyberdyne dark theme
- Semantic tokens + terminal ANSI
- Accessibility/contrast tuning
