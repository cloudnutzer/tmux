# Tmux for Mac Users — A Practical Guide & Cheatsheet

> **tmux** lets you run multiple terminal sessions inside one window, split your screen into panes, and keep processes running after you close your laptop. Think of it as a window manager for your terminal.

```
┌─────────────────────────────────────────────────┐
│ Session: myproject                              │
├────────────────────────┬────────────────────────┤
│                        │                        │
│  $ npm run dev         │  $ git log --oneline   │
│  Server running on     │  a1b2c3d Fix auth bug  │
│  localhost:3000        │  e4f5g6h Add login page │
│                        │                        │
├────────────────────────┴────────────────────────┤
│                                                 │
│  $ vim src/App.jsx                              │
│                                                 │
└─────────────────────────────────────────────────┘
  [1] editor  [2] server  [3] tests    "myproject"
```

---

## Table of Contents

- [Install](#install)
- [Core Concepts](#core-concepts)
- [Real-Life Walkthroughs](#real-life-walkthroughs)
- [Essential Commands](#essential-commands)
- [Cheatsheet](#cheatsheet)
- [Customization](#customization)
- [Mac Tips & Gotchas](#mac-tips--gotchas)
- [Going Further](#going-further)

---

## Install

```bash
brew install tmux
```

Verify it worked:

```bash
tmux -V
# tmux 3.x
```

That's it. Works in Terminal.app, iTerm2, Alacritty, Warp, or any other Mac terminal.

---

## Core Concepts

tmux has three building blocks:

```
Session (= a project)
 └── Window (= a tab)
      └── Pane (= a split view)
```

| Concept   | Real-world analogy          | Example                              |
|-----------|-----------------------------|--------------------------------------|
| **Session** | A project workspace       | "webapp" session for your web app    |
| **Window**  | A tab in your browser     | One window for code, one for logs    |
| **Pane**    | Split screen side by side | Editor on the left, terminal on right|

### The Prefix Key

Almost every tmux shortcut starts with a **prefix key**: `Ctrl+b`.

How it works:
1. Press `Ctrl+b` (then release both keys)
2. Press the action key (e.g., `%` to split vertically)

Throughout this guide, `prefix` means `Ctrl+b`.

---

## Real-Life Walkthroughs

### 1. "I want to keep a server running after I close my laptop"

This is the killer feature. Start a session, run your server, detach, and it keeps running.

```bash
# Start a new named session
tmux new -s webapp

# Inside tmux, start your server
npm run dev

# Detach from the session (it keeps running in the background)
# Press: Ctrl+b  then  d

# Close your laptop, go get coffee, come back...

# Reattach to your session — everything is still there
tmux attach -t webapp
```

### 2. "I want to code and see logs side by side"

```bash
# Start a session
tmux new -s work

# Split the screen vertically (left | right)
# Press: Ctrl+b  then  %

# Now you have two panes. Run your editor on the left:
vim app.py

# Move to the right pane
# Press: Ctrl+b  then  → (right arrow)

# Tail your logs on the right:
tail -f /var/log/app.log

# Want a horizontal split too? (top / bottom)
# Press: Ctrl+b  then  "
```

### 3. "I'm SSHed into a remote server and don't want to lose work"

```bash
# SSH into your server
ssh user@myserver.com

# Start a tmux session on the remote machine
tmux new -s deploy

# Do your work...
./deploy.sh

# Detach
# Press: Ctrl+b  then  d

# Disconnect SSH (or lose your connection — doesn't matter)
exit

# Later, SSH back in and reattach
ssh user@myserver.com
tmux attach -t deploy
# Everything is exactly as you left it
```

### 4. "I want multiple projects without 10 terminal tabs"

```bash
# Create sessions for each project
tmux new -s webapp -d      # -d means create but don't attach
tmux new -s api -d
tmux new -s notes -d

# List all sessions
tmux ls
# webapp: 1 windows (created ...)
# api: 1 windows (created ...)
# notes: 1 windows (created ...)

# Attach to one
tmux attach -t api

# Switch to another session from inside tmux
# Press: Ctrl+b  then  s  (shows a session picker)

# Or switch directly
# Press: Ctrl+b  then  (   — previous session
# Press: Ctrl+b  then  )   — next session
```

---

## Essential Commands

### Sessions

```bash
# Create a new session
tmux new -s mysession

# Create a session without attaching to it
tmux new -s mysession -d

# List sessions
tmux ls

# Attach to a session
tmux attach -t mysession

# Detach from current session
# Press: Ctrl+b  then  d

# Kill a session
tmux kill-session -t mysession

# Rename current session
# Press: Ctrl+b  then  $
```

### Windows (tabs)

```bash
# Create a new window
# Press: Ctrl+b  then  c

# Switch to next window
# Press: Ctrl+b  then  n

# Switch to previous window
# Press: Ctrl+b  then  p

# Switch to window by number
# Press: Ctrl+b  then  0-9

# Rename current window
# Press: Ctrl+b  then  ,

# Close current window
# Press: Ctrl+b  then  &
# (or just type 'exit' in the last pane)
```

### Panes (splits)

```bash
# Split vertically (left | right)
# Press: Ctrl+b  then  %

# Split horizontally (top / bottom)
# Press: Ctrl+b  then  "

# Move between panes
# Press: Ctrl+b  then  arrow keys (← ↑ → ↓)

# Resize pane
# Hold: Ctrl+b  then hold arrow key
# (or press Ctrl+b then Alt+arrow for bigger jumps)

# Zoom a pane to full screen (toggle)
# Press: Ctrl+b  then  z

# Close current pane
# Press: Ctrl+b  then  x
# (or just type 'exit')

# Show pane numbers (then press a number to jump to it)
# Press: Ctrl+b  then  q
```

---

## Cheatsheet

### Sessions

| Action                  | Shortcut           | Command Line               |
|-------------------------|--------------------|-----------------------------|
| New session             |                    | `tmux new -s name`          |
| New session (detached)  |                    | `tmux new -s name -d`      |
| List sessions           |                    | `tmux ls`                   |
| Attach to session       |                    | `tmux attach -t name`      |
| Detach                  | `prefix` `d`       |                             |
| Session picker          | `prefix` `s`       |                             |
| Rename session          | `prefix` `$`       |                             |
| Previous session        | `prefix` `(`       |                             |
| Next session            | `prefix` `)`       |                             |
| Kill session            |                    | `tmux kill-session -t name` |
| Kill server (all)       |                    | `tmux kill-server`          |

### Windows

| Action                  | Shortcut           | Command Line                |
|-------------------------|--------------------|-----------------------------|
| New window              | `prefix` `c`       |                             |
| Next window             | `prefix` `n`       |                             |
| Previous window         | `prefix` `p`       |                             |
| Window by number        | `prefix` `0`-`9`   |                             |
| Window picker           | `prefix` `w`       |                             |
| Rename window           | `prefix` `,`       |                             |
| Close window            | `prefix` `&`       |                             |

### Panes

| Action                   | Shortcut                | Command Line |
|--------------------------|-------------------------|--------------|
| Split vertical (left/right)  | `prefix` `%`       |              |
| Split horizontal (top/bottom)| `prefix` `"`       |              |
| Navigate panes           | `prefix` `arrow keys`   |              |
| Zoom pane (toggle)       | `prefix` `z`            |              |
| Close pane               | `prefix` `x`            |              |
| Show pane numbers        | `prefix` `q`            |              |
| Resize pane              | `prefix` + hold arrow   |              |
| Swap pane up             | `prefix` `{`            |              |
| Swap pane down           | `prefix` `}`            |              |
| Convert pane to window   | `prefix` `!`            |              |

### Other Useful Shortcuts

| Action                   | Shortcut                |
|--------------------------|-------------------------|
| Enter scroll/copy mode   | `prefix` `[`            |
| Scroll up/down (in copy mode) | `arrow keys` or `Page Up/Down` |
| Exit copy mode           | `q`                     |
| Command prompt           | `prefix` `:`            |
| Show time                | `prefix` `t`            |
| List all key bindings    | `prefix` `?`            |

> **Reminder:** `prefix` = `Ctrl+b` (press and release, then press the action key)

---

## Customization

tmux is configured via `~/.tmux.conf`. Create this file and add any of these popular tweaks:

```bash
# Create the config file
touch ~/.tmux.conf
```

### Starter Config for Mac Users

```bash
# ~/.tmux.conf

# ── Remap prefix to Ctrl+a (easier to reach) ─────────────
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# ── Enable mouse support (click panes, resize, scroll) ───
set -g mouse on

# ── Start window numbering at 1 (not 0) ──────────────────
set -g base-index 1
setw -g pane-base-index 1

# ── Intuitive split shortcuts ─────────────────────────────
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"

# ── Vim-style pane navigation ─────────────────────────────
bind h select-pane -L
bind j select-pane -D
bind k select-pane -U
bind l select-pane -R

# ── Reload config with prefix + r ─────────────────────────
bind r source-file ~/.tmux.conf \; display "Config reloaded!"

# ── Don't rename windows automatically ────────────────────
set -g allow-rename off

# ── Longer scrollback buffer ──────────────────────────────
set -g history-limit 10000

# ── Reduce escape delay (important for Vim users) ─────────
set -sg escape-time 10

# ── True color support ────────────────────────────────────
set -g default-terminal "screen-256color"
set -ag terminal-overrides ",xterm-256color:RGB"
```

After editing, reload the config:

```bash
# From inside tmux:
# Press: Ctrl+b  then  :
# Type: source-file ~/.tmux.conf

# Or if you added the reload binding above:
# Press: prefix  then  r
```

---

## Mac Tips & Gotchas

### "How do I scroll up?"

The #1 beginner question. Two options:

1. **Mouse mode** (add `set -g mouse on` to your config) — then just scroll with your trackpad
2. **Copy mode** — press `prefix` `[`, then use arrow keys or `Page Up`. Press `q` to exit

### Clipboard / Copy-Paste

Modern tmux (3.2+) works with macOS clipboard out of the box. To copy text:

1. `prefix` `[` to enter copy mode
2. Move to start of text, press `Space` to begin selection
3. Move to end, press `Enter` to copy
4. `Cmd+v` to paste anywhere on your Mac

If copy doesn't work with the system clipboard, add to your config:

```bash
# Fix clipboard on macOS
set -g set-clipboard on
```

### iTerm2 Integration Mode

iTerm2 has a special tmux mode where tmux windows become native iTerm2 tabs:

```bash
tmux -CC new -s mysession
# or
tmux -CC attach -t mysession
```

This gives you native scrollback, search, and split panes while keeping tmux's session persistence.

### Terminal.app Users

Terminal.app works fine with tmux. No special config needed. If colors look wrong, add to your config:

```bash
set -g default-terminal "screen-256color"
```

---

## Going Further

- **`man tmux`** — the built-in manual (comprehensive but dense)
- **[tmux Plugin Manager (tpm)](https://github.com/tmux-plugins/tpm)** — add plugins like better copy mode, session saving, and themes
- **[tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect)** — save and restore tmux sessions across reboots
- **[tmuxinator](https://github.com/tmuxinator/tmuxinator)** — define project layouts in YAML, launch with one command
- **[awesome-tmux](https://github.com/rothgar/awesome-tmux)** — curated list of tmux resources, themes, and plugins

---

## Quick Start — TL;DR

```bash
brew install tmux           # Install
tmux new -s myproject       # Start a session
# Ctrl+b %                  # Split pane vertically
# Ctrl+b "                  # Split pane horizontally
# Ctrl+b arrow              # Move between panes
# Ctrl+b d                  # Detach (session stays alive)
tmux attach -t myproject    # Reattach later
tmux ls                     # List all sessions
```

---

*If this was helpful, give it a star!*
