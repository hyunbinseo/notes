# Config

These files apply on edit:

| File                         | Target                               | Method   |
| ---------------------------- | ------------------------------------ | -------- |
| `claude/CLAUDE.md`           | `~/.claude/CLAUDE.md`                | Symlink  |
| `editorconfig/.editorconfig` | `~/.editorconfig`                    | Symlink  |
| `oxfmt/.oxfmtrc.json`        | `~/.oxfmtrc.json`                    | Symlink  |
| `skills/dependabot-triage/`  | `~/.claude/skills/dependabot-triage` | Symlink  |
| `zed/keymap.json`            | `~/.config/zed/keymap.json`          | Symlink  |
| `zsh/functions.zsh`          | `~/.zshrc`                           | `source` |

These files are references. Copy them and keep them updated:

| File                   | Target                                     |
| ---------------------- | ------------------------------------------ |
| `claude/settings.json` | `~/.claude/settings.json`                  |
| `vscode/settings.json` | `~/.config/Code/User/settings.json`        |
| `zed/extensions.md`    | `~/.local/share/zed/extensions/installed/` |
| `zed/settings.json`    | `~/.config/zed/settings.json`              |
