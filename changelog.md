# A54 Enhanced v2.39

## New
- Optional 30 media volume steps
- Optional 24-bit speaker audio (experimental)
- Fewer debug logs option (Bluetooth snoop, atrace)
- Camera services restart option in Action; they also restart on boot after a camera lib change
- Vulkan toggle also sets `vendor.debug.c2.sbwc.enable`
- `dalvik.vm.dex2oat64.enabled=true`
- App compaction disabled (UN1CA)
- Camera: digital zoom up to 25x, Camera-Patcher base, RAW option
- Live Blur and Vulkan toggles in Action
- Update notifications through KernelSU

## Changes
- GPU driver removed (unstable)
- Looser firmware check
