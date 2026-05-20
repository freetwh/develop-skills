---
name: terminal-code-reader
description: Safely inspect code that is open in a macOS Terminal session, especially remote SSH/Vim/Neovim sessions, when direct SSH credentials or Computer Use access are unavailable. Use when the user says code is visible in Terminal, asks Codex to read or scroll terminal-hosted code, inspect a remote file without modifying it, compare code shown in a live terminal against local code, or continue investigation from a Terminal buffer.
---

# Terminal Code Reader

## Overview

Use this skill to read and analyze code from an existing macOS Terminal session while preserving the user's live terminal state as much as possible. Favor read-only observation, avoid direct edits, and never print secrets in full.

## Workflow

1. Try the least invasive path first.
   - If a local checkout is available, inspect local files with `rg`, `sed`, and `nl`.
   - If direct SSH works with existing credentials, run read-only remote commands such as `rg`, `sed`, `nl`, `cat`, `find`, `ps`, and `lsof`.
   - If direct SSH fails but the user has Terminal open, read Terminal's buffer with AppleScript.

2. Read the current Terminal buffer:

```bash
osascript -e 'tell application "Terminal" to get contents of selected tab of front window'
```

3. Identify context before navigating.
   - Capture the window/tab title and process stack:

```bash
osascript -e 'tell application "Terminal" to get name of front window' \
  -e 'tell application "Terminal" to get custom title of selected tab of front window' \
  -e 'tell application "Terminal" to get processes of selected tab of front window'
```

   - Check local process metadata without touching the Terminal UI:

```bash
ps -axo pid,ppid,command | rg 'ssh|vim|nvim|python|target-host-or-file'
lsof -nP -iTCP@HOST:22 2>/dev/null || true
```

4. If the selected tab is in Vim/Neovim and the user wants deeper inspection, prefer Vim ex commands that display read-only output.
   - Ask only when the action could disturb important state. For simple read-only output, proceed carefully.
   - Use `do script` to send commands to the selected Terminal tab when direct key events are blocked:

```bash
osascript -e 'tell application "Terminal" to do script ":echo expand('\'%:p\'')" in selected tab of front window'
```

   - Run shell commands from Vim with `:!` to inspect files without editing:

```vim
:!grep -R -nE 'auth|signature|hmac|nonce|ticket|secret|timestamp|sha' /path/src 2>/dev/null | head -n 200
:!nl -ba /path/src/auth.py | sed -n '1,140p'
:!sed -n '1,190p' /path/src/config.py
```

   - If output pauses at `Press ENTER or type command to continue`, send an empty command with `do script ""` only if needed to continue. Avoid writing, saving, quitting, or changing buffers unless the user explicitly asks.

## Safety Rules

- Treat the Terminal session as live user state. Do not run destructive commands, write files, restart services, kill processes, or exit editors.
- Keep actions read-only unless the user explicitly asks for edits and the repository/filesystem policy allows it.
- Do not use `:w`, `:q`, `:x`, insert mode, shell redirection, `tee`, `scp`, `rsync`, `git checkout`, `git reset`, or service control commands during inspection.
- When reading secrets or auth code, print only lengths, presence booleans, hashes, or masked values. For example:

```bash
python3 -c 'import json,hashlib; p="/path/binding.json"; d=json.load(open(p)); s=d.get("deviceSecret") or ""; print("sn="+str(d.get("sn"))); print("deviceSecret_len="+str(len(s))); print("deviceSecret_sha256="+hashlib.sha256(s.encode()).hexdigest())'
```

- If a command might expose full tokens, passwords, API keys, private keys, access tokens, or device secrets, rewrite it to mask or hash sensitive fields first.
- If AppleScript key events are blocked, do not fight macOS permissions. Use Terminal's `contents` and `do script` mechanisms, or ask the user to paste/move the content.

## Analysis Pattern

When comparing both sides of a protocol:

- Locate the call site first, then the implementation.
- Capture exact formulas, field locations, encodings, timestamp units, ordering, and response shape.
- Compare sanitized runtime configuration against client logs using hashes and lengths, not raw secrets.
- Distinguish "signature mismatch" caused by actual HMAC mismatch from guard failures that reuse the same error code, such as SN mismatch or missing fields.

In the final answer, summarize what was read, which paths/lines matter, what could not be accessed, and the most likely mismatch points.
