# Brzz Themes

Editor and terminal themes for Claude Code, Ghostty, herdr, the Herdr desktop app, NetNewsWire, Rex, Slack, T3 Code, VS Code, Xcode 27, Zed, and Zerosum, in five families:

- **Ayu**: Ayu Dark Contrast, [ayu](https://github.com/ayu-theme/ayu-colors)'s dark theme on a neutral black with brighter text, for easier focus. Its Zed and VS Code themes are ayu's own for those apps, with the backgrounds, text, and greys swapped, along with any colour that falls short of 4.5:1.
- **Brzz**: Brzz Dark, the colours of [John Sundell's Xcode theme](https://github.com/JohnSundell/XcodeTheme), each lightened only as far as 4.5:1 needs, with softer fills behind code, for long sessions.
- **Geist**: Geist Dark and Geist Light, built from the colours of Vercel's [Geist terminal themes](https://vercel.com/geist/terminal).
- **GitHub**: GitHub Dark and GitHub Light, the colours of GitHub's [VS Code themes](https://github.com/primer/github-vscode-theme) Dark Default and Light Default, kept as GitHub has them rather than moved for contrast, with Dark on GitHub's darker `#010409` throughout. Its VS Code themes are GitHub's own, changing only Dark's editor background, the selection, the find matches, the terminal background, and the few token colours VS Code can't show. GitHub Dark also comes as a theme for T3 Code, and the family as a Zerosum theme, a shade off these colours.
- **Islands**: Islands Dark and Islands Light, the colours of JetBrains' [Islands themes](https://github.com/JetBrains/intellij-community/tree/master/platform/platform-resources/src/themes/islands) and the editor schemes they use, each moved only as far as 4.5:1 needs, with the editor set apart from the window around it.

This is an unofficial project, not made or endorsed by the ayu project, John Sundell, Vercel, GitHub, or JetBrains. Ayu's starting colours belong to ayu's authors, under the MIT licence; Brzz's to John Sundell's Xcode theme, also under the MIT licence; Geist's colours to Vercel's Geist design system; GitHub's to GitHub's VS Code themes, under the MIT licence; and Islands' starting colours to JetBrains' IntelliJ Platform, under the Apache 2.0 licence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ghostty-dark.webp">
  <img alt="Ghostty in Geist, showing the 16 ANSI colours, git log, ls and a diff" src="docs/screenshots/ghostty-light.webp">
</picture>

## Palette

![Swatches for Ayu Dark Contrast's background, foreground, accent, syntax roles, and 16 ANSI colours, each with its hex value](docs/palette-ayu-dark-contrast.svg)

![Swatches for Brzz Dark's background, foreground, accent, syntax roles, and 16 ANSI colours, each with its hex value](docs/palette-brzz-dark.svg)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/palette-geist-dark.svg">
  <img alt="Swatches for Geist's background, foreground, accent, syntax roles, and 16 ANSI colours, each with its hex value" src="docs/palette-geist-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/palette-github-dark.svg">
  <img alt="Swatches for GitHub's background, foreground, accent, syntax roles, and 16 ANSI colours, each with its hex value" src="docs/palette-github-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/palette-islands-dark.svg">
  <img alt="Swatches for Islands' background, foreground, accent, syntax roles, and 16 ANSI colours, each with its hex value" src="docs/palette-islands-light.svg">
</picture>

## Install

### Claude Code

Copy the Claude Code themes into the `themes/` folder of your Claude Code config directory, `~/.claude` unless `CLAUDE_CONFIG_DIR` points elsewhere:

```sh
themes="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/themes"
mkdir -p "$themes"
cp claude-code/*.json "$themes/"
```

Then pick a theme, such as **Ayu Dark Contrast** or **Geist Dark**, with `/theme`. Claude Code reloads the folder while it runs, but restart it once if `themes/` didn't exist when it started. Its **auto** theme switches only between the built-in themes, so a custom theme doesn't follow the system appearance.

### Ghostty

Copy the Ghostty themes into `~/.config/ghostty/themes/`:

```sh
mkdir -p ~/.config/ghostty/themes
cp ghostty/* ~/.config/ghostty/themes/
```

Then set `theme = Ayu Dark Contrast`, `theme = Brzz Dark`, `theme = Geist Dark`, `theme = Geist Light`, `theme = GitHub Dark`, `theme = GitHub Light`, `theme = Islands Dark`, or `theme = Islands Light` in your Ghostty config. To follow the system appearance, pair a light and a dark theme, such as `theme = light:Geist Light,dark:Ayu Dark Contrast`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/ghostty-dark.webp">
  <img alt="Ghostty in Geist, showing the 16 ANSI colours, git log, ls and a diff" src="docs/screenshots/ghostty-light.webp">
</picture>

### herdr

herdr can't load a separate theme file, so paste the contents of `herdr/ayu.toml`, `herdr/brzz.toml`, `herdr/geist.toml`, `herdr/github.toml`, or `herdr/islands.toml` into `~/.config/herdr/config.toml`, replacing the `[theme]` table and every `[theme.custom]`, `[theme.custom.dark]`, and `[theme.custom.light]` table already there. Keep any other `[theme]` keys you want, such as `name`, under the pasted `[theme]` header. Then run:

```sh
herdr server reload-config
```

Ayu and Brzz have no light theme, so their snippets leave `auto_switch` off and herdr stays on their dark theme. Geist's, GitHub's, and Islands' snippets turn on `auto_switch`, so herdr uses each family's dark or light theme to match the colour scheme your terminal reports. Ghostty reports dark only with a conditional theme, so a fixed `theme = Geist Dark` still reports light and herdr picks Geist Light. In Ghostty, use a conditional theme instead, such as `theme = light:Geist Light,dark:Geist Dark`, as the [Ghostty](#ghostty) section describes. To keep herdr on Geist Dark instead, pick a theme in herdr's settings, which turns `auto_switch` off and leaves Geist Dark. Each snippet sets every colour herdr themes, so it looks the same whichever base theme `theme.name` picks.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/herdr-dark.webp">
  <img alt="herdr in Geist, with git log, ls and a diff in two panes" src="docs/screenshots/herdr-light.webp">
</picture>

### Herdr desktop app

For Herdr 0.1.15 or later. Copy the Herdr desktop themes into `~/.config/herdr-app/themes/`:

```sh
mkdir -p ~/.config/herdr-app/themes
cp herdr-app/*.json ~/.config/herdr-app/themes/
```

Then pick a dark theme, such as **ayu dark contrast** or **geist dark**, and a light one, **geist light**, **github light**, or **islands light**, in Settings → Look. Each layout keeps its own pair, so pick them in every layout you use. Herdr follows the system appearance between the two.

### NetNewsWire

With NetNewsWire running, open `netnewswire/Ayu.nnwtheme`, `netnewswire/Brzz.nnwtheme`, `netnewswire/Geist.nnwtheme`, `netnewswire/GitHub.nnwtheme`, or `netnewswire/Islands.nnwtheme` and accept the install prompt. Opening it while NetNewsWire is closed only launches the app, so open it again. Then pick **Ayu**, **Brzz**, **Geist**, **GitHub**, or **Islands** in NetNewsWire → Settings → General → Article Theme. Ayu's and Brzz's article views stay dark; Geist's, GitHub's, and Islands' follow the system appearance between their dark and light themes. Articles use the system fonts, SF Pro for text and SF Mono for code, on macOS and iOS alike, with nothing to install. Each family also has an ML theme, such as `netnewswire/Brzz ML.nnwtheme` (**Brzz ML**), that sets text in MonoLisaText and code in MonoLisaCode where they're installed, falling back to SF Pro and SF Mono.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/netnewswire-dark.webp">
  <img alt="NetNewsWire in Geist, showing an article" src="docs/screenshots/netnewswire-light.webp">
</picture>

### Rex

Rex imports the Ghostty files. In its Settings → Themes → Import Theme, click **Import** and pick a dark theme, `ghostty/Ayu Dark Contrast`, `ghostty/Brzz Dark`, `ghostty/Geist Dark`, `ghostty/GitHub Dark`, or `ghostty/Islands Dark`, then do the same for a light one, `ghostty/Geist Light`, `ghostty/GitHub Light`, or `ghostty/Islands Light`. Rex files each theme under the appearance it matches and selects it there, so Dark Mode uses the dark theme and Light Mode the light one. Importing a second theme for the same appearance selects it in the first one's place. To return to a theme after picking another, select it again on the same page.

A Rex theme has no key for the sidebar: with **Tint with theme** on, Rex shades it from the theme, and otherwise uses macOS's own shade. For Geist Dark, pick **Glass** under Settings → Interface → Appearance → Interface style. In **Classic**, the selected tab barely shows against the black; in Glass it shows clearly.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/rex-dark.webp">
  <img alt="Rex in Geist, showing the 16 ANSI colours, git log, ls and a diff" src="docs/screenshots/rex-light.webp">
</picture>

### Slack

Slack's custom themes set only four colours: the sidebar, selected items, presence, and the unread badge. Slack picks the rest, so its message pane keeps Slack's own grey in dark mode. In Slack → Preferences → Appearance, pick **Dark** under Colour mode, then under Custom theme click **Import** and paste the line from `slack/Ayu Dark Contrast.txt`, `slack/Brzz Dark.txt`, `slack/Geist Dark.txt`, `slack/GitHub Dark.txt`, or `slack/Islands Dark.txt`. For light mode, pick **Light** and paste `slack/Geist Light.txt`, `slack/GitHub Light.txt`, or `slack/Islands Light.txt` instead. Leave **Window gradient** off.

### T3 Code

Only GitHub Dark has a T3 Code theme. Copy `t3-code/github-dark.json` into the `themes/` folder of T3 Code's data directory, `~/.t3/userdata/themes/`, then pick **GitHub Dark** in T3 Code's theme settings.

A T3 Code theme sets the window's colour roles, such as the sidebar, toolbar, messages, code blocks, and the terminal's background and selection. T3 Code works out every role the theme leaves out from its canvas and accent, and keeps its own ANSI colours in the terminal.

### VS Code

Package the extension with Node installed:

```sh
cd vscode && npx --yes @vscode/vsce package -o brzz-themes.vsix
```

Brzz Themes replaces the earlier `geist-themes` extension, so uninstall that first if you have it. In VS Code (or a fork such as Cursor), run **Extensions: Install from VSIX…** and pick `vscode/brzz-themes.vsix`, then choose **Ayu Dark Contrast**, **Brzz Dark**, **Geist Dark**, **Geist Light**, **GitHub Dark**, **GitHub Light**, **Islands Dark**, or **Islands Light** with **Preferences: Color Theme**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/vscode-dark.webp">
  <img alt="VS Code in Geist, editing build.py" src="docs/screenshots/vscode-light.webp">
</picture>

### Xcode 27

Xcode 27 keeps themes in its settings rather than in `.xccolortheme` files. Quit Xcode, then run:

```sh
./install-xcode.py
```

Then, in Xcode → Settings → Appearance → Theme → **Choose…**, pick **Ayu Dark Contrast**, **Brzz Dark**, **Geist Dark**, **GitHub Dark**, or **Islands Dark** for the dark appearance and **Geist Light**, **GitHub Light**, or **Islands Light** for the light one. Running it again updates the themes in place.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/xcode-dark.webp">
  <img alt="Xcode in Geist, editing build.py" src="docs/screenshots/xcode-light.webp">
</picture>

### Zed

Copy `zed/ayu.json`, `zed/brzz.json`, `zed/geist.json`, `zed/github.json`, and `zed/islands.json` into `~/.config/zed/themes/` (`zed/ayu.LICENSE` is the licence of the Zed theme `zed/ayu.json` is made from), then pick **Ayu Dark Contrast**, **Brzz Dark**, **Geist Dark**, **Geist Light**, **GitHub Dark**, **GitHub Light**, **Islands Dark**, or **Islands Light** with `cmd-k cmd-t`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/zed-dark.webp">
  <img alt="Zed in Geist, editing build.py" src="docs/screenshots/zed-light.webp">
</picture>

### Zerosum

Only GitHub has a Zerosum theme. Zerosum has no theme import, so it's set by hand. In Zerosum → Settings → Appearance, open **Color theme**, choose **Create your own**, and set:

- **Accent**, which reads **Light mode accent** once **Dark mode accent** is on **Choose**: **Custom color**, **Hex** `#0969da`, GitHub Light's accent.
- **Background**: **Accent**, with **Strength** at **Subtle**.
- **Dark mode accent**: **Choose**, then **Custom color**, **Hex** `#2f81f7`, GitHub Dark's accent.

Then click **Save theme**. Zerosum works out the rest itself, a shade off GitHub's colours: dark mode sits on `#0e1217` rather than GitHub Dark's `#010409` and lightens the accent to `#5d9eff`, and light mode greys GitHub Light's white page and darkens the accent to `#0060cd`. Color mode is set on each device, so pick **System** there to follow the system appearance.

## Changing colours

Every theme, and each palette card under `docs/`, is generated from `palettes/`, apart from the Zerosum theme, which is set by hand. Each family of themes has its own folder there: `family.toml` holds the family's name, the name its NetNewsWire theme identifiers derive from, its source credit, and its disclaimer; every other `.toml` is one theme's palette, and a palette with a `[t3_code]` table, naming any colours its T3 Code theme takes in place of the defaults, gets a T3 Code theme too. Edit a palette, then regenerate:

```sh
./build.py
```

Commit the palette and the generated files together. CI fails when they disagree.
