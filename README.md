# Tmux — Quick Start Guide for Mac

## Install

```bash
brew install tmux
```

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
