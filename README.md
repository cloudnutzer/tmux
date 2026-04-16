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
