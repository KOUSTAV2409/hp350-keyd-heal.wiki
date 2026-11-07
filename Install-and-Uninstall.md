# Install and uninstall

## Requirements

- Linux with `systemd` + `udev`
- [`keyd`](https://github.com/rvaiya/keyd) installed and enabled
- Optional soft heal: `wtype`, `libnotify`

## Install (system heal)

```bash
git clone https://github.com/KOUSTAV2409/hp350-keyd-heal.git
cd hp350-keyd-heal
sudo ./install.sh
```

`install.sh` prints SHA-256 of each file and requires typing **`YES`** (or `I_REVIEWED_THE_FILES=1` after you have reviewed).

It installs only:

- `/usr/local/bin/hp350-keyd-heal`
- `/etc/systemd/system/hp350-keyd-heal.service`
- `/etc/udev/rules.d/99-hp350-keyd-heal.rules`

## Optional mouse soft-heal

```bash
./install-user.sh
```

Then open the app launcher with the mouse → **Heal Keyboard**.

## Optional keyd F-key example

```bash
sudo cp keyd-hp350.conf.example /etc/keyd/hp350.conf
sudo systemctl restart keyd
```

Example uses **only** built-in keyd actions (no `command()`).

## Uninstall

```bash
sudo ./uninstall.sh
./uninstall-user.sh
```

## Smoke test

1. HP keyboard on and working → turn it **off**.
2. Laptop keyboard should still work.
3. Logs should show heal restarting `keyd`:

```bash
journalctl -u keyd -u hp350-keyd-heal --since "1 min ago" --no-pager
```
