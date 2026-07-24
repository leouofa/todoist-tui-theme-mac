# Solarized Dark for Todoist TUI

A Solarized Dark theme and configuration for
[Todoist TUI](https://github.com/hy4ri/todoist-tui).

The palette uses Solarized colors throughout Todoist TUI, including task
priorities, recurring tasks, calendar selections, tabs, notifications, and the
status bar.

## Installation

Install and run Todoist TUI once so it creates its configuration directory.
Then download this repository and copy the configuration file:

```sh
git clone https://github.com/leouofa/todoist-tui-theme-mac.git
cp ~/.config/todoist-tui/config.yaml ~/.config/todoist-tui/config.yaml.backup
cp todoist-tui-theme-mac/config.yaml ~/.config/todoist-tui/config.yaml
```

If you cloned the repository under a different name, adjust the final path
accordingly. Restart Todoist TUI to apply the theme.

## Configuration

In addition to the Solarized Dark palette, the included configuration enables:

- Vim-style keybindings
- Inbox as the startup view
- Compact calendar view

To keep your existing Todoist TUI preferences, copy only the `ui.theme` section
from [`config.yaml`](config.yaml) into your current
`~/.config/todoist-tui/config.yaml`.

## Palette

| Role | Color |
| --- | --- |
| Base background | `#002B36` |
| Selection background | `#073642` |
| Muted text | `#586E75` |
| Primary text | `#839496` |
| Highlight | `#268BD2` |
| Cyan accent | `#2AA198` |
| Success | `#859900` |
| Warning | `#B58900` |
| Error | `#DC322F` |
| Priority 2 | `#CB4B16` |
| Selected text | `#FDF6E3` |

## Requirements

- [Todoist TUI](https://github.com/hy4ri/todoist-tui)
- A terminal with true-color support
