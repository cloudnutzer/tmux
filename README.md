# Tmux — Quick Start Guide for Mac

## Install

```bash
brew install tmux
```

---

## What do the commands and flags mean?

| Part | Stands for | What it does |
|------|-----------|--------------|
| `new` | **new** session | Creates a brand new tmux session |
| `attach` | **attach** to session | Reconnects you to a session that's already running |
| `-s` | **s**ession name | Gives your session a name when you create it |
| `-t` | **t**arget | Tells tmux which session you want to connect to |

So when you type `tmux new -s work` it means: "tmux, create a **new** session and name it (`-s`) **work**."

And `tmux attach -t work` means: "tmux, **attach** me to the **target** (`-t`) session called **work**."

---

## 1. Start a new session

```bash
tmux new -s example
```

This creates a new tmux session named "example" and drops you into it.

---

## 2. List sessions

```bash
tmux ls
```

Shows all running tmux sessions.

---

## 3. Detach from a session

Detaching leaves the session running in the background while you go back to your normal terminal.

Here's the key combo — it's a **two-step** action, not a simultaneous press:

1. Press **Ctrl + b** (hold Ctrl, tap b) — then **let go of both keys**
2. Now press **d** by itself

That's it. You're back in your regular terminal. The session is still running.

---

## 4. Rejoin a session

```bash
tmux attach -t example
```

This reattaches you to the session named "example". Everything is exactly as you left it.

---

## Practical everyday examples

### Work on a remote server without losing your progress

You SSH into a server, start a tmux session, and do your work. Even if your internet drops, the session keeps running.

```bash
ssh myserver
tmux new -s deploy
# do your work...
# internet dies or you close the laptop — no problem
```

Later, reconnect:

```bash
ssh myserver
tmux attach -t deploy
# everything is exactly where you left it
```

### Run multiple things at the same time

Start one session for your server and another for watching logs:

```bash
tmux new -s server
# start your server, then detach: Ctrl+b, then d

tmux new -s logs
# tail your logs here, then detach: Ctrl+b, then d
```

Check what's running:

```bash
tmux ls
# server: 1 windows (created ...)
# logs: 1 windows (created ...)
```

Jump into whichever one you need:

```bash
tmux attach -t logs
```

### Quick "I'll come back to this later"

You're in the middle of something but need to switch tasks:

```bash
tmux new -s bugfix
# start debugging...
# Ctrl+b, then d  (detach — session keeps running)

tmux new -s feature
# work on the new feature...
# Ctrl+b, then d

tmux ls              # see both sessions
tmux attach -t bugfix   # pick up where you left off
```

### Kill a session you no longer need

```bash
tmux kill-session -t logs
```

This stops and removes the session named "logs". The `-t` flag tells tmux which session to target — same as with `attach`.

---

## SSH + tmux one-liners

You can combine SSH and tmux into a single command so you connect to a remote server **and** land inside a tmux session right away — no extra typing after login.

**Troubleshooting: `command not found: tmux`**

If tmux works when you SSH in normally but fails with one-liners like `ssh user@host "tmux ls"`, the problem is PATH. When SSH runs a remote command directly, it uses a non-interactive shell that doesn't load your `.zshrc` or `.bash_profile` — so the directory where tmux lives (e.g. `/usr/local/bin` or `/opt/homebrew/bin`) isn't in the PATH.

Find where tmux is on the remote server (log in normally and run `which tmux`), then use the full path:

```bash
ssh -t user@1.1.1.1 "/usr/local/bin/tmux new -A -s research"
```

Or fix it permanently by adding the path to `~/.zshenv` on the remote server (this file is loaded by **all** shell types, including non-interactive):

```bash
# Add this line to ~/.zshenv on the remote server:
export PATH="/usr/local/bin:$PATH"
```

### Quick note: SSH `-t` vs tmux `-t`

Don't get confused — they look the same but mean completely different things:

| Flag | Context | Stands for | What it does |
|------|---------|-----------|--------------|
| `-t` | **ssh** | **t**erminal | Forces SSH to open a real terminal (tmux needs this to work) |
| `-t` | **tmux** | **t**arget | Tells tmux which session to connect to |

You need the SSH `-t` because tmux requires an interactive terminal. Without it, tmux will refuse to start.

### Attach to an existing session on a remote server

```bash
ssh -t user@1.1.1.1 "tmux attach -t research"
```

One command. You type your password, and you're inside the "research" session.

### Create a new session on a remote server

```bash
ssh -t user@1.1.1.1 "tmux new -s research"
```

### Attach if session exists, otherwise create it

This is the most useful one — you don't have to remember if the session already exists:

```bash
ssh -t user@1.1.1.1 "tmux attach -t research || tmux new -s research"
```

Translation: "Try to attach to **research**. If it doesn't exist, create it."

### Even shorter: tmux `new-session` with `-A`

tmux has a built-in shortcut that does exactly the above in fewer words:

```bash
ssh -t user@1.1.1.1 "tmux new -A -s research"
```

The `-A` flag means: **a**ttach if the session already exists, otherwise create it. This is the ultimate one-liner.

### List sessions on a remote server without logging in

```bash
ssh user@1.1.1.1 "tmux ls"
```

No `-t` needed here — you're just asking for a list, not opening a terminal.

### Real-world example: daily workflow

```bash
# Morning — connect and start (or resume) your work session:
ssh -t dev@myserver.com "tmux new -A -s work"

# Do your work... Ctrl+b, then d to detach. SSH closes automatically.

# Afternoon — pick up right where you left off:
ssh -t dev@myserver.com "tmux new -A -s work"
```
