# Security

## Short answer

For a normal threat model (you control the laptop; the repo is public documentation + local scripts):

- **No remote attack surface** from publishing this repo.
- **No passwords, tokens, SSH keys, Wi‑Fi secrets, or Bluetooth MACs** in the repo.
- The privileged path only runs hardcoded `systemctl restart keyd.service`.

## What was checked

- ShellCheck on all scripts (also in GitHub Actions CI)
- `sha256sum -c SHA256SUMS`
- `systemd-analyze security` on the oneshot unit (**~4.0 OK**)
- No `command()` bindings in the shipped keyd example
- udev rule uses fixed paths/service name (no attacker-controlled shell expansion)
- Rate limits: ≤3 `keyd` restarts / 5 minutes + systemd start limits
- Installer requires explicit review (`YES` / `I_REVIEWED_THE_FILES=1`)

## Residual notes (not remote exploits)

| Note | Why it is acceptable |
|---|---|
| Anyone can clone and run installers | Same as every GitHub project — review before `sudo` |
| Physical HID spoof of this device id | Needs local/physical access; rate-limited; does not steal data |
| `keyd` `command()` elsewhere | Not shipped; heal install never writes `/etc/keyd/` |

CI: ShellCheck + checksum verification on every push/PR.
