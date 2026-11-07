# Problem and root cause

## Symptoms

- Laptop keyboard works fine alone.
- After connecting the HP 350 Bluetooth keyboard:
  - Random keypresses trigger shortcuts (e.g. open a file in an editor).
  - The **laptop keyboard also misbehaves**.
- Power-cycling the HP keyboard (or waiting a long time) eventually restores normal typing.
- Often you **cannot type** `sudo systemctl restart keyd` because both boards are wedged.

## Root cause

1. **Unstable Bluetooth HID** — connect/drop storms (`uhid` add/remove). HP Easy-Switch channels (`F1`/`F2`/`F3`) can worsen this if the wrong channel is active.
2. **Stuck modifiers after disconnect** — if the link drops while Ctrl/Alt/Shift/Super is logically held, the **key-up is lost**. `keyd` re-emits through a **virtual keyboard**, so the stuck state affects the whole seat — including the laptop keyboard.

Related reading:

- [mutter#4885](https://gitlab.gnome.org/GNOME/mutter/-/work_items/4885) (stuck keys after hot-unplug)
- [keyd#202](https://github.com/rvaiya/keyd/issues/202) (modifier/shared state)
- [keyd#1339](https://github.com/rvaiya/keyd/issues/1339) (upstream request from this project)
- [bluez#835](https://github.com/bluez/bluez/issues/835)

## Log signature

```text
keyd: DEVICE: match    03f0:4f09:...  (HP 350/355 Series Keyboard)
...
keyd: DEVICE: removed  03f0:4f09:...  HP 350/355 Series Keyboard
```

Vendor/product: **`03f0:4f09`** (Bluetooth HID id `0005:000003F0:00004F09`).
