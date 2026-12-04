# Known issues

Version: 0.0.2-dev

This file tracks behavior that is knowingly incomplete in the current
development snapshot. It is not a commitment to a fix date: items are either
addressed before the next release or moved into the regular changelog.

## Runtime

- `%name%` expands to the local player's name. The spectated/crosshair player
  is not resolved yet; the TTS tab and README say so explicitly.
- Macros are provisional. They can be created, played and deleted, but the
  feature is not part of the stable surface and its behavior may change.
- OGG files have no local preview or monitor of their own. Broadcasting them
  through VoiceExtension works; local playback and the monitor are WAV/MP3
  only. Reverb, Zigzag and slicing remain WAV-only.
- Sounds that exist only inside a mounted game archive have no local monitor.
  Broadcasting still works; the monitor worker only reads local files.
- `sp_autohide` (and the Auto-hide checkbox) is persisted but has no effect.
- A map change or game exit can wait for an in-flight TTS synthesis or monitor
  decode to finish, because the worker threads are joined on shutdown.
- Editing the library rewrites the whole `soundpad.vdf`. On a very large
  library this can cause a short hitch at the moment of the edit.
- `settings.json` is the only persisted source for scalar settings. If that
  file cannot be written, the change is not persisted and is not copied back
  into the VDF.
- Deleting all categories is allowed, but a library with no categories is
  shown empty until one is added; the plugin no longer recreates the demo
  library over an existing file.

## Build

- CMake requires `thirdparty/rapidjson` inside the MetaHook checkout. A
  MetaHook clone without initialized submodules fails validation instead of
  silently missing the header.

## Diagnostics

- `sp_selftest_config` is a manual console command. It is not run
  automatically and has not been exercised in a live game session yet.
