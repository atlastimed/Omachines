---
name: omachines-vm
description: Run commands, transfer files or test a desktop inside an existing Omachines Windows or Omarchy VM.
---

# Omachines guests

Run `omachines-agent` on the host. Name the guest explicitly, regardless of the panel selection. Use guest tools, paths and screenshots for guest tests. Host Hyprcu controls only the host.

```bash
omachines-agent omarchy status
omachines-agent omarchy start
omachines-agent omarchy run 'hostname; id -un; pwd'
omachines-agent windows start --desktop
omachines-agent windows run '$env:COMPUTERNAME'
```

`status` succeeds even for a stopped VM. Start only the requested guest. Use `start` for SSH or `start --desktop` to also wait for a signed-in desktop and Cua. Preserve running guests. Shut down a temporary guest only when authorized.

## Commands and files

Pass one single-quoted command to `run`. For multiline Bash, feed a quoted heredoc to `omachines-agent omarchy run 'bash -se'`. In PowerShell use `exit $LASTEXITCODE` to propagate native failures.

Build in the guest filesystem. The pinned SSH aliases support file transfers and forwarding. Exclude secrets and host build artifacts. Use a fresh shared directory for results.

| Host | Guest |
| --- | --- |
| `~/OmarchyVM` | Omarchy `~/Shared` |
| `~/Windows` | Windows `\\host.lan\Data` |

## Guest desktop

Use the guest MCP bridge when connected. The host CLI works even with VM MCP disabled.

```bash
omachines-agent omarchy cua list_windows '{"app":"foot","session":"my-vm-task"}'
omachines-agent omarchy run 'cua-driver describe get_window_state'
omachines-agent omarchy cua end_session '{"session":"my-vm-task"}'
```

Choose a unique session label and reuse it on calls accepting `session`. Verify the guest PID and window ID before acting on current element tokens. End only your own session.

`omarchy-vm screenshot "$host_output"` takes a host path. CLI `cua … --image` takes a guest path. Use an absolute shared path or copy the result back with `scp`.

If blocked, check SSH, desktop and Cua separately in the Agents tab. Check Omarchy boot with `omarchy-vm status --json`. Verify changed SSH host keys at the guest console before updating pins. Windows SSH may work while the desktop is locked or disconnected. Use authorized console handoff for a disconnected session or ask the user to unlock it.
