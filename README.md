# Cloudy Light Theme – VS Code Extension

This theme is based on a slightly warm gray with sky blue and lime green as the main accent colors. Its purpose is to be easy on the eyes and to keep attention focused on the subject at hand.

## Installation

1. Go to the [VS Marketplace](https://marketplace.visualstudio.com/vscode) and search for `cloudy light`.
1. Click the **Install** button.
1. [Open the Theme Picker](https://code.visualstudio.com/docs/configure/themes) and select `Cloudy Light` by `code708`.

## Override this theme

You can override this (or any other) theme with a personal configuration file. For details, see the [color theme documentation](https://code.visualstudio.com/api/extension-guides/color-theme). It’s a quick and convenient way to make small customizations.

## Contributing

1. Clone this repository and open it in VS Code.
1. Press `F5` to open a new window with your extension loaded.
1. Open the Color Theme Picker (`⌘K ⌘T`) and choose `Cloudy Light`.
1. Make changes to the `/src/cloudy-light-theme.json` file.
1. UI: For changes to the outer UI (status bar, file explorer, etc.), refer to the Theme Color reference.
1. Syntax: For changes to code highlighting, inspect syntax scopes using **Developer: Inspect Editor Tokens and Scopes** from the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P` on Mac) in the Extension Development Host window.
1. Polish your changes, commit them, and open a PR.

### Token colorization

- Token colorization is based on standard TextMate themes. Colors are applied to one or more scopes.

To learn more about scopes and how they’re used, see the [color theme](https://code.visualstudio.com/api/extension-guides/color-theme) documentation.

## Publishing

> Only maintainers of this repository should publish a new version.

This repository uses [changesets](https://github.com/changesets/changesets) to automatically update [CHANGELOG.md](CHANGELOG.md) and publish new versions to the [VS Marketplace](https://marketplace.visualstudio.com/items?itemName=code708.cloudy-light-theme).