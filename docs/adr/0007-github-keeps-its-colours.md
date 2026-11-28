# GitHub keeps its colours

The GitHub family, GitHub Dark and GitHub Light, takes GitHub's VS Code themes Dark Default and Light Default as they are, rather than moving each colour as far as 4.5:1 needs, as Brzz and Islands do. The gates of ADRs 0001 to 0003 would move dozens of them: Light's comment `#6e7781` clears 4.5:1 only on white (4.55:1), and GitHub's find fills leave comments at about 1.5:1. So a palette can set `minimum_contrast`, and GitHub's set `3`, the WCAG minimum for large text and non-text. The build still stops below it, so only the surfaces where code becomes unreadable need a decision, and a later edit that makes one worse still fails CI. Two surfaces sit outside the build's reach: Zed's half-alpha selection over the active match (ADR 0002), which the palettes keep at 3:1 by hand, and the colours Xcode computes for itself (ADR 0004). Every other family stays at 4.5:1.

Where a surface falls under 3:1, each was decided on its own:

| Surface | GitHub's own | Decided |
| --- | --- | --- |
| Find matches, every app | `#9e6a03` and `#f2cc6080` in Dark, `#bf8700` in Light; comments 1.45 to 1.77:1. Light's other matches, `#fae17d80`, already keep 3.97:1 | The same colours at the most alpha at which code keeps 3:1, capped at GitHub's own, outlined in the active-match colour as in ADR 0002. The active match keeps 3:1 under Zed's half-alpha selection too (ADR 0002), which leaves Dark's active fill dimmer than the others, so its border sets it apart |
| Dark's selection | None set, so VS Code's `#264f78`; comments 2.76:1 | `#264f78` at 93%, `#234970` |
| Light's selection | VS Code's `#add6ff`; comments 2.996:1 | Kept, as an `accepted` shortfall |
| Ghostty's selected search match, Dark | ANSI black `#484f58` on `#9e6a03`, 1.78:1 | `find_active_text`, which defaults to ANSI black, set to the background `#010409` (4.42:1) |
| Claude Code's "remember" label, Light | Bright magenta `#a475f9` on the info tint, 2.81:1 | A `[claude_code]` override to GitHub's magenta `#8250df` (4.38:1) |
| `markup.ignored`, `markup.untracked`, and Light's `^M` in VS Code | Text colours meant for a chip, whose `background` VS Code ignores; about 1.1:1 | The port's `chips` list gives each the chip's colour as its text |

An `accepted` entry names a gate's failure exactly as the build prints it, with the lowest ratio it may fall to, so an edit that makes it worse still fails, and the build fails on an entry that no longer falls short, so the list can't outlive the shortfall.

Dark draws everything on `#010409`, GitHub's inset canvas, which its VS Code theme uses for the terminal, sidebar, and panels. The `#0d1117` editor canvas goes too, in every app and in VS Code's title, activity, and status bars, so Dark is one flat surface separated by GitHub's `#30363d` borders. Its tint alpha is `26`, the alpha of GitHub's own diff line fills; Light keeps the default `1a`, since GitHub's light diff fills are pale colours of their own rather than tints. Both selection overlays are translucent at 50%, compositing to the selection over the background like the other families', so a pane shows through under a dragged tab in Zed and VS Code. Light keeps GitHub's white editor and `#f6f8fa` panel. Its terminals use white, since bright white falls to 2.85:1 on the panel and is 3.04:1 on white.

VS Code takes GitHub's own themes as ports, as Ayu's does (ADR 0005), so its mapping stays GitHub's. The ports change only Dark's `#0d1117`, the selection, the find fills and borders, the terminal background, and the chip rules above. Every other app is generated from the palettes, with GitHub's token colours assigned to the shared syntax roles. Where a role covers text GitHub colours two ways, the palette takes the commoner one: punctuation stays plain where GitHub's operators are red, and Zed's Markdown headings take GitHub's heading blue without its bold.
