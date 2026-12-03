# dotfiles

These are my personal dotfiles and other configs I like. Maybe you'll like them too.

## Claude Code status line and status bar

Both show the same things at a glance: the repo and branch you're in, how close the context is to auto-compacting, how close you are to your rate limits, what the session has cost so far, and whether the prompt cache is still warm. One is for the terminal, the other for the desktop app.

### Terminal: `.claude/statusline-command.sh`

A two-line status line. Requires bash 5, git, jq and GNU coreutils (Linux, or Git Bash on Windows). Copy it to `~/.claude/` and add this to `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "bash ~/.claude/statusline-command.sh",
  "refreshInterval": 60
}
```

The context gauge runs to the point where Claude Code auto-compacts, such as `/400k`, rather than to the end of the window. Claude Code doesn't pass that point to the script, so it reads `CLAUDE_CODE_AUTO_COMPACT_WINDOW`, then `autoCompactWindow` in `~/.claude/settings.json` (which `/autocompact` sets), and otherwise assumes the `auto` default of 400k. The desktop status bar gets the exact point from Claude Code.

### Desktop: `.claude/mods/status-bar`

One line above the prompt in Claude Code Desktop. It stays gray until something needs your attention: context halfway to auto-compacting, or a rate limit past 60%. Click any label to see the exact numbers.

The band needs the session's Claude Code process. When memory runs low, the desktop app shuts down sessions that have sat idle for half an hour or so, and after the app relaunches (it updates itself while you're away), a session's process doesn't start until you send it a message. Either way the band is gone until your next message starts the process again.

It needs `git` and `jq` on your `PATH`. Install it once per machine:

```bash
claude plugin install status-bar --marketplace evanwon/dotfiles
```

Or, in the desktop app: **+** next to the prompt box → **Plugins** → **Add marketplace** `evanwon/dotfiles` → **Add plugin** on `status-bar`.

The cache timer assumes a one-hour cache. If you use five-minute caching, add `--config cacheTtl=5m` to the install command, or change it later with `claude plugin configure status-bar`.

To update: `claude plugin update status-bar`. To remove: `claude plugin uninstall status-bar`.

## Claude Code cache alert: `.claude/mods/cache-alert`

A notification ten minutes before a session's prompt cache goes cold, so you can reply while the cache is still warm. Once the cache expires, the next message has to send the whole context again at full price.

It only alerts when both of these are true:

- **The session is waiting on you.** Its last turn ended on a question (the desktop app's next-step question, or a final line ending in `?`), is still showing a question or a plan for you to approve, stopped with steps left on its task list, or failed on an API error. A turn that ends with just a summary counts as done. Only a message from you counts as an answer: a turn something else started, like a background task's notice, keeps the session waiting, unless it finishes the task list that was left.
- **The context is large**: at least 75,000 tokens by default. Below that, rebuilding the cache costs little.

You get at most one alert each time a session goes idle. On Windows it's a toast from the Claude app, headed by the session's title, that stays on screen until you click it (which opens that session in Claude Desktop) or press **Dismiss**. Your next message in the session takes it back, or off the screen if it has already shown, and so does archiving the session. Elsewhere it goes through Claude Code's own terminal notification.

Type `/cache-alert` in a session to see whether it would get an alert and to send a test notification.

If the cache has already gone cold, the mod asks before your next message goes out: it names how long ago the cache went cold and how much context the message re-sends, with **Send** and **Cancel**. Cancel holds the message back, and the desktop app keeps it in the message box. It only asks when the context meets the same 75,000-token threshold, and it skips slash commands, messages typed while Claude is still working, and runs where nobody can answer (`claude -p`). Turn it off with `coldGate=false`.

The desktop app shuts down sessions that have sat idle for half an hour or so when memory runs low, and after it relaunches (it updates itself while you're away), a session's process doesn't start until you send it a message. On Windows the alert still comes: when a turn ends, the mod hands the toast to Windows, which shows it at its time whether or not the session is running. Elsewhere the alert is a timer in the session's process, so a session the app has shut down gets none. When the process starts again, the mod rebuilds what it knew from the session's transcript, so the check before sending on a cold cache still works. That rebuild needs `jq` on your `PATH`.

Install it once per machine:

```bash
claude plugin install cache-alert --marketplace evanwon/dotfiles
```

Like the status bar, it assumes a one-hour cache. Change that with `cacheTtl=5m`, which alerts two minutes ahead instead, and the token threshold with `minContextTokens`. Pass either as `--config` to the install command, or change it later with `claude plugin configure cache-alert`.

## Shell and terminal

| File | What it does |
|---|---|
| `shell/evanw.zsh-theme` | An oh-my-zsh prompt: an arrow that turns red after a failed command, the git branch with a mark when there are uncommitted changes, and the current directory on the right. |
| `shell/inputrc` | Turns off the terminal bell, which flashes the screen in Windows Terminal. |
| `iterm2/profile.json` | My iTerm2 profile with the Dracula colors. Import it from **Settings → Profiles → Other Actions → Import JSON Profiles**. |

Link or copy them where your tools expect them, for example:

```bash
ln -s ~/src/dotfiles/shell/inputrc ~/.inputrc
ln -s ~/src/dotfiles/shell/evanw.zsh-theme ~/.oh-my-zsh/custom/themes/
```

## Checks before a push

`scripts/hooks/pre-push` checks each commit being pushed, exported from git so uncommitted changes don't count: `claude plugin validate`, `claude plugin test` and `tsc` for each mod, that a mod changed since `origin/main` has a new version in its `.claude-plugin/plugin.json` (`claude plugin update` installs only a version it doesn't have), `bash -n` on the status line script, and that `.claude-plugin/marketplace.json` parses and names folders that exist. A failure refuses the push. It takes about 20 seconds and needs `claude`, `jq` and Node (`npx`) on your `PATH`. There's no CI: this hook is the check.

A Claude Code session in this repo turns it on (`.claude/settings.json` sets `core.hooksPath` when the session starts). Elsewhere, turn it on once with:

```bash
git config core.hooksPath scripts/hooks
```

`tsc` needs this Claude Code version's mod types. There's no command that writes them: the engine writes them to a temp folder when the `plugin-authoring` skill loads. The hook keeps a copy in `~/.cache/dotfiles/` once it finds them. Until then it skips `tsc` and says so; loading the skill once (ask a session to make or change a mod) fixes that, and again after each Claude Code update.

## License

MIT. See [LICENSE](LICENSE).
