# Adapt for other Bluetooth keyboards

1. Connect the keyboard and find HID identity:

```bash
udevadm info /sys/devices/virtual/misc/uhid/* | grep -E 'HID_ID|HID_NAME'
```

2. Edit `udev/99-hp350-keyd-heal.rules` and replace:

- `ENV{HID_ID}=="..."`  
- `ENV{HID_NAME}=="..."`  

with your device’s values.

3. Reinstall:

```bash
I_REVIEWED_THE_FILES=1 sudo -E ./install.sh
```

4. Smoke-test by powering the keyboard off and confirming the laptop keyboard stays usable.
