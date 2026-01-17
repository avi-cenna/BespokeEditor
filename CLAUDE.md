# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CotEditor is a lightweight, macOS-native plain-text editor written in Swift. It uses Cocoa's document-based architecture with `NSTextView` at its core.

- **Platform**: macOS Sequoia 15+
- **Language**: Swift 6.2 (partly Swift 5 mode)
- **IDE**: Xcode 26.2
- **Architecture**: Sandbox and hardened runtime enabled

## Build Commands

### Build for Development (Ad-hoc)
1. Open `CotEditor.xcodeproj` in Xcode
2. Edit `Configurations/CodeSigning.xcconfig`:
   - Comment out `#include "CodeSigning-Default.xcconfig"`
   - Uncomment `#include "CodeSigning-AdHoc.xcconfig"`
3. Build the "CotEditor" scheme

### Run Tests
```bash
# Package tests (fast, no Xcode UI)
swift test --package-path Packages/EditorCore
swift test --package-path Packages/MacUI
swift test --package-path Packages/SyntaxMap

# Main app tests (requires Xcode)
xcodebuild test -scheme CotEditor CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO -skipPackagePluginValidation
```

### Linting
SwiftLint runs automatically via build plugins. Configuration is in `.swiftlint.yml`.

## Architecture

### Main Application (`CotEditor/Sources/`)
Organized into functional modules:
- **Application** - App delegate, services, updater, donation
- **Document** - Document management, `Document.swift` is the core NSDocument subclass
- **Document Window** - Window controllers, content views, inspector, sidebar, text views
- **Models** - Key bindings, modes, scripts, snippets, syntax, themes
- **Setting Managers** - Preference and settings persistence
- **Settings Window** - All settings UI organized by pane
- **Text Finder** - Find/replace functionality
- **Panels** - Character inspector, comparator
- **Scanners** - Line ending and syntax scanning
- **Scripting Support** - AppleScript integration

### Swift Packages (`Packages/`)
Reusable modules extracted from the main app:

**EditorCore** - Core text editing functionality:
- `CharacterInfo`, `FileEncoding`, `LineEnding` - Text attribute handling
- `Syntax` - Syntax definition parsing and validation
- `TextFind` - Find/replace engine
- `TextEditing` - Text manipulation utilities
- `StringUtils` - String extensions and processing

**MacUI** - macOS UI components:
- `ControlUI`, `RegexHighlighting`, `Shortcut`

**SyntaxMap** - Syntax definition mapping:
- `SyntaxMapBuilder` generates `SyntaxMap.json` during build

### Resources (`CotEditor/Resources/`)
- `Syntaxes/` - 72 bundled syntax definitions (YAML format)
- `Themes/` - Built-in editor themes
- `cot` - Command-line tool executable

## Coding Style

- Never omit `self` except in `willSet`/`didSet`
- Add `final` to classes and extension methods by default
- Insert blank line after class/function declaration opening brace:
  ```swift
  func bark() {

      print("moof")
  }
  ```
- Write `guard` statements on one line when returning simple values:
  ```swift
  guard !foo.isEmpty else { return nil }
  ```
- Indented switch cases (see `.swiftlint.yml` `switch_case_alignment`)

## Adding New Syntax Definitions

Put new syntax YAML files directly in `/CotEditor/Resources/Syntaxes/`. The `SyntaxMap.json` is auto-generated during build - do not edit it manually.

## Localization

String catalogs (`.xcstrings`) are located in:
- `CotEditor/Resources/Localizables/`
- `CotEditor/Storyboards/mul.lproj/`
- Package `Resources/` directories

Use macOS standard terminology - reference TextEdit.app and Apple's localization glossary.
