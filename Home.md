# HP 350 + keyd heal

Auto-heal for a common Linux failure: a flaky **HP 350/355 Bluetooth keyboard** disconnects while `keyd` is remapping it, a **modifier key-up is lost**, and **both** the external keyboard **and** the laptop keyboard start behaving wrongly (random shortcuts, “stuck” typing).

**Repository:** https://github.com/KOUSTAV2409/hp350-keyd-heal  
**Upstream ask (keyd):** https://github.com/rvaiya/keyd/issues/1339

## Wiki map

| Page | Contents |
|---|---|
| [[Problem-and-Root-Cause]] | Symptoms, why both keyboards break, log signature |
| [[Install-and-Uninstall]] | Install, optional soft-heal, uninstall, smoke test |
| [[Security]] | What this does / does not expose |
| [[Adapt-Other-Keyboards]] | Point the udev rule at another BT keyboard |
| [[Upstream]] | Desired keyd fix vs this workaround |

## Quick start

```bash
git clone https://github.com/KOUSTAV2409/hp350-keyd-heal.git
cd hp350-keyd-heal
sudo ./install.sh   # review SHA-256 listing, type YES
```

Smoke test: turn the HP keyboard **off** → laptop keyboard should keep working → check:

```bash
journalctl -u keyd -u hp350-keyd-heal --since "1 min ago" --no-pager
```
