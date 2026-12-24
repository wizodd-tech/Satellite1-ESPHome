# voice_assistant (patched copy)

This directory is ESPHome's `voice_assistant` component, copied from
[ESPHome 2026.10.2](https://github.com/esphome/esphome/tree/2026.10.2/esphome/components/voice_assistant).
It is listed in `external_components`, so it replaces the component built into ESPHome when this firmware is
compiled.

| File | State |
|---|---|
| `__init__.py` | Unmodified. GPLv3 part of the ESPHome License. |
| `voice_assistant.cpp`, `voice_assistant.h` | **Modified by Wizodd Technologies LLC on 2026-10-13, carried over to 2026.10.2 on 2026-12-24.** MIT part of the ESPHome License. |

What was changed and why is in [`PATCHES.md`](../../../PATCHES.md) at the top of the repository.
The merge of upstream v0.3.0 into this branch carries the unmodified copy, and the commit after it is the
modification, so `git show` on that commit shows the changes line by line.

It must be built with the ESPHome version it was copied from. See "Keeping up with upstream" in `PATCHES.md`.
