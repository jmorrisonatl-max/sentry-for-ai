---
name: mac-mini-command
description: Send commands to a Mac mini over SSH. Use when asked to run commands on a Mac mini, manage a remote Mac, check Mac mini status, deploy to a Mac mini, or execute remote tasks on macOS.
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, AskUserQuestion
license: Apache-2.0
---

# Mac Mini Command Interface

Send commands to a Mac mini (or any remote macOS machine) over SSH from your AI coding assistant.

## Invoke This Skill When

- User asks to "run a command on the Mac mini" or "send a command to the Mac mini"
- User wants to check status, deploy, build, or manage a remote Mac
- User mentions remote macOS administration or automation
- User wants to execute shell commands on a networked Mac mini

## Prerequisites

- `ssh` available in the local shell
- SSH access configured for the target Mac mini (key-based auth recommended)
- The Mac mini must be powered on and network-reachable

## Phase 1: Gather Connection Details

Ask the user for any missing details. Check for an existing SSH config entry first.

```bash
# Check if user has an SSH config alias for the Mac mini
grep -i "mac\|mini" ~/.ssh/config 2>/dev/null
```

| Detail | Required | Example |
|--------|----------|---------|
| Hostname or IP | Yes | `mac-mini.local`, `192.168.1.50`, or SSH config alias |
| Username | Yes (unless in SSH config) | `admin`, `deploy` |
| SSH port | No (default: 22) | `22`, `2222` |
| SSH key path | No (default: `~/.ssh/id_*`) | `~/.ssh/mac_mini_key` |

Store gathered values for reuse across phases:

```
HOST=<hostname_or_ip>
USER=<username>
PORT=<port>
KEY=<key_path>  # optional
```

## Phase 2: Verify Connectivity

Test the SSH connection before running any commands.

```bash
# Basic connectivity test (timeout after 5 seconds)
ssh -o ConnectTimeout=5 -o BatchMode=yes -p ${PORT:-22} ${KEY:+-i "$KEY"} "$USER@$HOST" "echo 'Connection successful'"
```

If connectivity fails, troubleshoot:

| Issue | Diagnostic |
|-------|-----------|
| Connection refused | Verify Remote Login is enabled: System Settings > General > Sharing > Remote Login |
| Host key verification | Run `ssh-keyscan -p ${PORT:-22} "$HOST" >> ~/.ssh/known_hosts` (confirm with user first) |
| Permission denied | Check SSH key is authorized on the Mac mini, or ask user for password auth preference |
| Timeout | Verify hostname/IP and network connectivity with `ping -c 1 "$HOST"` |

## Phase 3: Execute Commands

Run commands on the Mac mini via SSH. Always use non-interactive mode.

### Single Command

```bash
ssh -o ConnectTimeout=10 -o BatchMode=yes -p ${PORT:-22} ${KEY:+-i "$KEY"} "$USER@$HOST" "<command>"
```

### Multiple Commands

```bash
ssh -o ConnectTimeout=10 -o BatchMode=yes -p ${PORT:-22} ${KEY:+-i "$KEY"} "$USER@$HOST" bash -s <<'REMOTE_SCRIPT'
<command_1>
<command_2>
<command_3>
REMOTE_SCRIPT
```

### Common Operations

| Task | Command |
|------|---------|
| System info | `uname -a && sw_vers` |
| Disk usage | `df -h` |
| Memory/CPU | `top -l 1 -s 0 \| head -12` |
| Running processes | `ps aux \| head -20` |
| List user files | `ls -la ~/` |
| Check uptime | `uptime` |
| Restart service | `launchctl kickstart -k system/<service>` |
| Xcode build | `cd /path/to/project && xcodebuild -scheme <Scheme> -destination 'platform=macOS' build` |
| Homebrew update | `brew update && brew upgrade` |
| Check logs | `log show --predicate '<predicate>' --last <duration>` |
| Wake display | `caffeinate -u -t 1` |

### File Transfer

```bash
# Copy file TO Mac mini
scp -P ${PORT:-22} ${KEY:+-i "$KEY"} "<local_path>" "$USER@$HOST:<remote_path>"

# Copy file FROM Mac mini
scp -P ${PORT:-22} ${KEY:+-i "$KEY"} "$USER@$HOST:<remote_path>" "<local_path>"

# Sync directory TO Mac mini
rsync -avz -e "ssh -p ${PORT:-22} ${KEY:+-i "$KEY"}" "<local_dir>/" "$USER@$HOST:<remote_dir>/"
```

## Phase 4: Present Results

After executing commands:

1. Show the command output clearly
2. Highlight any errors or warnings
3. Suggest follow-up actions if relevant

Format results:

```
## Mac Mini Command Result
- Host: <hostname>
- Command: <what was run>
- Status: <success/failure>
- Output:
  <command output>
```

## Security Constraints

| Rule | Detail |
|------|--------|
| **Confirm destructive commands** | Always ask before running `rm -rf`, `diskutil`, `shutdown`, `reboot`, or system-altering commands |
| **No credential storage** | Never store passwords in files or command history. Prefer SSH key auth |
| **No unauthorized access** | Only connect to machines the user has explicit authorization to access |
| **Sanitize output** | Do not expose sensitive data (tokens, passwords, private keys) found in command output |
| **Non-interactive only** | Use `BatchMode=yes` to prevent interactive password prompts that would hang |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `ssh: connect to host ... port 22: Connection refused` | Enable Remote Login on the Mac mini via System Settings |
| `Host key verification failed` | Add host key with `ssh-keyscan` or remove old entry from `~/.ssh/known_hosts` |
| `Permission denied (publickey)` | Copy SSH public key: `ssh-copy-id -p ${PORT:-22} "$USER@$HOST"` |
| `Network is unreachable` | Check that both machines are on the same network or VPN |
| Command hangs | Ensure `BatchMode=yes` is set; check if command requires user input |
| `command not found` on remote | Use full paths (e.g., `/usr/local/bin/brew`) or source profile: `source ~/.zprofile && <cmd>` |
