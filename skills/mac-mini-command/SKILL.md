---
name: mac-mini-command
description: Send commands to a Mac mini over SSH via Tailscale. Use when asked to run commands on a Mac mini, manage a remote Mac, check Mac mini status, deploy to a Mac mini, or execute remote tasks on macOS.
allowed-tools: Bash, Read, Write, Edit, Grep, Glob, AskUserQuestion
license: Apache-2.0
---

# Mac Mini Command Interface

Send commands to a Mac mini over SSH using Tailscale as the secure network layer.

## Invoke This Skill When

- User asks to "run a command on the Mac mini" or "send a command to the Mac mini"
- User wants to check status, deploy, build, or manage a remote Mac
- User mentions remote macOS administration or automation
- User wants to execute shell commands on a networked Mac mini

## Prerequisites

- `ssh` available in the local shell
- Tailscale installed and running on both devices (the local machine and the Mac mini)
- SSH access enabled on the Mac mini (System Settings > General > Sharing > Remote Login)

## Phase 1: Gather Connection Details

Discover the Mac mini on the Tailscale network, then ask for any missing details.

### Discover via Tailscale

```bash
# List all Tailscale devices to find the Mac mini
tailscale status

# Get the Mac mini's Tailscale IP directly (if hostname is known)
tailscale ip -4 <mac-mini-hostname>
```

The Mac mini will appear with its Tailscale hostname (e.g., `mac-mini`) and a `100.x.y.z` IP address. Either can be used as the SSH target.

### Preferred: Use Tailscale MagicDNS

If MagicDNS is enabled on the tailnet, connect using the device name directly:

```bash
ssh user@mac-mini
```

### Connection Details

| Detail | Required | Example |
|--------|----------|---------|
| Tailscale hostname or IP | Yes | `mac-mini`, `100.64.1.10` |
| Username | Yes | `admin`, `deploy` |
| SSH key path | No (default: `~/.ssh/id_*`) | `~/.ssh/mac_mini_key` |

Store gathered values for reuse across phases:

```
HOST=<tailscale_hostname_or_ip>
USER=<username>
KEY=<key_path>  # optional
```

**Note:** Tailscale SSH (beta) can eliminate the need for SSH keys entirely. If enabled, authentication is handled by Tailscale ACLs. Check with: `tailscale status --peers --json | grep -i ssh`.

## Phase 2: Verify Connectivity

Test the Tailscale connection and SSH access.

```bash
# 1. Verify Tailscale can reach the Mac mini
tailscale ping "$HOST"

# 2. Test SSH connection (timeout after 5 seconds)
ssh -o ConnectTimeout=5 -o BatchMode=yes ${KEY:+-i "$KEY"} "$USER@$HOST" "echo 'Connection successful' && hostname && sw_vers -productVersion"
```

If connectivity fails, troubleshoot:

| Issue | Diagnostic |
|-------|-----------|
| Tailscale ping fails | Check that Tailscale is running on both devices: `tailscale status` |
| Device not in `tailscale status` | Ensure both devices are logged into the same tailnet |
| SSH connection refused | Enable Remote Login on the Mac mini: System Settings > General > Sharing > Remote Login |
| Permission denied | Check SSH key is authorized, or enable Tailscale SSH in ACLs |
| Host key verification | Run `ssh-keyscan "$HOST" >> ~/.ssh/known_hosts` (confirm with user first) |

## Phase 3: Execute Commands

Run commands on the Mac mini via SSH over Tailscale. Always use non-interactive mode.

### Single Command

```bash
ssh -o ConnectTimeout=10 -o BatchMode=yes ${KEY:+-i "$KEY"} "$USER@$HOST" "<command>"
```

### Multiple Commands

```bash
ssh -o ConnectTimeout=10 -o BatchMode=yes ${KEY:+-i "$KEY"} "$USER@$HOST" bash -s <<'REMOTE_SCRIPT'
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
| Screenshot | `screencapture -x /tmp/screen.png` |

### File Transfer

Tailscale provides a built-in file transfer mechanism alongside traditional tools.

```bash
# Tailscale Send (no SSH needed)
tailscale file cp <local_file> mac-mini:

# Traditional SCP over Tailscale
scp ${KEY:+-i "$KEY"} "<local_path>" "$USER@$HOST:<remote_path>"

# Copy FROM Mac mini
scp ${KEY:+-i "$KEY"} "$USER@$HOST:<remote_path>" "<local_path>"

# Sync directory TO Mac mini
rsync -avz -e "ssh ${KEY:+-i "$KEY"}" "<local_dir>/" "$USER@$HOST:<remote_dir>/"
```

## Phase 4: Present Results

After executing commands:

1. Show the command output clearly
2. Highlight any errors or warnings
3. Suggest follow-up actions if relevant

Format results:

```
## Mac Mini Command Result
- Host: <tailscale_hostname> (<tailscale_ip>)
- Command: <what was run>
- Status: <success/failure>
- Output:
  <command output>
```

## Security Constraints

| Rule | Detail |
|------|--------|
| **Confirm destructive commands** | Always ask before running `rm -rf`, `diskutil`, `shutdown`, `reboot`, or system-altering commands |
| **No credential storage** | Never store passwords in files or command history. Prefer SSH key or Tailscale SSH auth |
| **No unauthorized access** | Only connect to machines the user has explicit authorization to access |
| **Sanitize output** | Do not expose sensitive data (tokens, passwords, private keys) found in command output |
| **Non-interactive only** | Use `BatchMode=yes` to prevent interactive password prompts that would hang |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `tailscale ping` fails | Ensure Tailscale is running: `tailscale up` on both devices |
| Device offline in tailnet | Check Mac mini is awake and Tailscale menubar icon shows "Connected" |
| `ssh: connect to host ... port 22: Connection refused` | Enable Remote Login on the Mac mini via System Settings |
| `Host key verification failed` | Add host key with `ssh-keyscan` or remove old entry from `~/.ssh/known_hosts` |
| `Permission denied (publickey)` | Copy SSH public key: `ssh-copy-id "$USER@$HOST"`, or enable Tailscale SSH |
| Command hangs | Ensure `BatchMode=yes` is set; check if command requires user input |
| `command not found` on remote | Use full paths (e.g., `/usr/local/bin/brew`) or source profile: `source ~/.zprofile && <cmd>` |
| Slow connection | Tailscale uses DERP relays if direct connection fails; check `tailscale netcheck` for relay latency |
