# Upstream

This repo is a **workaround**. The durable fix belongs in `keyd`: on `DEVICE: removed`, synthesize key-up for keys still held on that device (at least modifiers).

**Issue filed:** https://github.com/rvaiya/keyd/issues/1339

Until that lands, udev remove → restart `keyd` clears the stuck virtual-keyboard state without needing a working keyboard to type a recovery command.
