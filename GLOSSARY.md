# Brzz Themes

Editor and terminal themes in five families, Ayu (Ayu Dark Contrast), Brzz (Brzz Dark), Geist (Geist Dark and Geist Light), GitHub (GitHub Dark and GitHub Light), and Islands (Islands Dark and Islands Light), all generated from one palette per theme, except where a theme takes a port, or, as in Zerosum, an app's theme is set by hand.

## Language

**Family**:
A set of themes that share a name and a source, such as Geist, whose themes are Geist Dark and Geist Light. Each family has a folder under `palettes/`, holding one palette per theme.
_Avoid_: Theme, for the set

**Port**:
Another project's theme for one app that a palette takes in place of generating that app's theme, changing only the colours its port tables list. Ayu Dark Contrast's Zed and VS Code themes are ports of ayu's own, and GitHub Dark's and GitHub Light's VS Code themes are ports of GitHub's own.

**Selection**:
The background behind the active text selection in an editor.

**Inactive selection**:
The background behind a selection in a list or editor that doesn't have focus.

**Whitespace mark**:
A faint glyph an editor draws to show a space or tab.
_Avoid_: Invisible, whitespace dot

**Indent guide**:
A faint vertical line an editor draws at each indent level.
_Avoid_: Indent line

**Syntax role**:
A kind of source text that the palette gives its own colour, such as a comment, keyword or string.

**Tint**:
A status, accent, or magenta colour composited over the background at its palette's tint alpha. A surface that takes that colour's meaning, such as a diff line or a badge, uses it as its fill, so every **syntax role** keeps its palette's **minimum contrast** on it.

**Chip**:
A token rule a source theme draws as text on its own background, whose text is unreadable without it. VS Code ignores a token rule's background, so a **port** lists its chips and their text takes the chip's colour.

**Accepted shortfall**:
A pair under its palette's **minimum contrast** that the palette keeps on purpose, listed in its `[accepted]` table with the lowest ratio it may fall to.

**Minimum contrast**:
The ratio every text colour must reach on the grounds it's drawn on, 4.5:1 unless a palette sets less. GitHub's palettes set 3:1, so its colours stay as GitHub has them.
