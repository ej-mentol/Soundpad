# Soundpad

In-game soundboard for MetaHookSv (GoldSrc / Sven Co-op): a VGUI2 library of
sounds with categories, chat triggers, hotkeys, event reactions and text to
speech. Voice broadcasting is delegated to VoiceExtension, a separate plugin;
Soundpad itself never touches the engine voice path.

## Requirements

- MetaHookSv loader (client plugin).
- VGUI2Extension — the window is built from its controls.
- VoiceExtension — a separate plugin, **not included** in this repository or
  in the DLL release. Required for broadcasting; without it Soundpad still
  opens, plays sounds locally and reports one warning per broadcast attempt.

## Install

1. Copy `Soundpad.dll` to `<game>/metahook/plugins/`.
2. Copy `VoiceExtension.dll` (obtained separately, it is not part of this
   release) to the same folder if you want to broadcast.
3. Start the game, open the console and run `soundpad` (or bind a key:
   `bind "p" "soundpad"`).

Only the DLL is distributed; the PDB is a build artifact and is not needed to
run the plugin.

## Window

Four tabs:

- **Soundpad** — category tree on the left, sound list on the right, transport
  and volume/pitch sliders below. List columns: `#`, `Title`, `Size`, `Hotkey`,
  `Chat Trigger`, `Vol`, `Pitch`, `File Path`, `State`.
  Click the `Title`, `Hotkey`, `Chat Trigger` or `File Path` header to sort the
  current view; the stored order in the VDF is left unchanged.
  - `+ File` / `+ Folder` import WAV/MP3/OGG into the active category; imported
    files are copied to `sound/soundpad/<category>/`.
  - Right click: preview, play (cut), queue, set hotkey, set chat trigger, use
    filename as trigger, clear trigger, move to category, delete.
  - All of the above act on the whole selection, not just the clicked row.
  - `Space` plays a local preview of the selection; in the reactions tab it
    fires the selected trigger instead. Double click follows the
    `Dbl-click = Preview` checkbox.
- **Game Reactions** — event triggers for `Death`, `Damage` and `Kill` with a
  condition filter, chance (0.01 % .. 100 %) and per-trigger cooldown.
- **Macros** — ordered sequences of sounds with repeats, pause and pitch step
  per step. Run them from the window, by hotkey or with `sp_seq_play`.
- **Text-To-Speech (TTS)** — Klatter (built-in formant synthesis) or Windows
  SAPI5, with volume, pitch, whisper and random style options.

TTS text expands game-state tokens before synthesis: `%hp%`, `%armor%`, `%dmg%`,
`%dmgtype%`, `%deaths%`, `%kills%`, `%killer%`, `%victim%`, `%map%` and `%name%`.
The same tokens work in TTS reactions and chat-triggered speech.
`%name%` currently expands to the local player; the spectated player is not
resolved yet.

The `State` column shows `PLAYING`, `QUEUED`, `MISSING` or stays empty.

## Chat triggers

Each sound can have a chat trigger — the word players type in chat. A trigger
may list alternatives separated by `,` or `;` (`laugh, haha`), and may carry a
trailing pitch number (`laugh 0.8`). When several sounds share a trigger a
random one is played. Two limits apply, both silent by design: the same sound
does not retrigger within 2 seconds, and identical text from the same sender
within 1 second is treated as a duplicate message.

Triggers are matched against player chat (`SayText` / `TextMsg`). Text printed
by the server is ignored unless it looks like player chat and `sp_allow_server`
is non-zero.

A lone `.` (or `.stop`) stops the track that is playing right now. Sounds that
are already queued keep their place and continue afterwards; repeated dots do
not silently consume the next tracks.

## Console commands

| Command | Description |
| --- | --- |
| `soundpad`, `sp_gui` | Toggle the window |
| `spplay <path\|#row> [vol] [pitch] [q]` | Play with cut; `q` queues instead |
| `spqueue <path\|#row> [vol] [pitch]` | Queue behind the current sound |
| `sp_play [path] [vol] [pitch] [q]` | Server/chat path: queues, never cuts |
| `sp_queue [path] [vol] [pitch]` | Explicit queue form |
| `sppreview <path\|#row> [vol] [pitch]` | Local preview only |
| `sp_preview [path] [vol] [pitch]` | Same, with no arguments uses the selection |
| `sp_stop` | Stop playback and clear the queue |
| `sp_panic` | Emergency stop of everything |
| `sprandom` / `sp_random [category]` | Play a random sound |
| `spnext` / `sp_next [category]` | Next sound |
| `spprev` / `sp_prev [category]` | Previous sound |
| `sp_add <path> [category] [title]` | Add a file to the library |
| `sp_addfolder <dir> [category]` | Import a folder |
| `spsave`, `sp_save` | Save the library |
| `sp_reload` | Reload `soundpad.vdf` and `settings.json` |
| `sp_dump` | Voice backend, transmitting state, mute and master volume |
| `sp_tokens` | Print the current values of the `%...%` game-state tokens |
| `sp_selftest_config` | Round-trip every persisted scalar setting through `settings.json` |
| `sp_trigger <death\|damage\|kill\|chat\|cmd\|teamdeath> [param]` | Fire a reaction manually |
| `sp_seq_play <name>` | Run a macro |
| `sp_medic`, `sp_call_medic` | Fire the `Command` reaction named `medic` |
| `sp_cmd <name>` | Fire `Command` reactions by name |
| `tts`, `sp_tts`, `sp_speak <text>` | Speak text locally and/or in voice |
| `sp_aim_tts` | Print the entity under the crosshair |
| `sp_dot_stop [0\|1]` | Toggle “type `.` to stop the current track” |

## Console variables

| Variable | Default | Description |
| --- | --- | --- |
| `sp_debug` | `0` | Diagnostic output to the console and DebugView |
| `sp_allow_server` | `1` | Allow server-printed chat to trigger sounds |
| `sp_mic_duck` | `1` | Pause playback while `+voicerecord` is held |
| `sp_pause_on_mic` | `0` | Alias of `sp_mic_duck` |
| `sp_reactions` | `1` | Enable event reactions |
| `sp_autohide` | `1` | Persisted; currently no effect |
| `sp_tts_engine` | `klatter` | `klatter` or `sapi` |
| `sp_sapi_voice` | empty | SAPI5 voice name |
| `sp_tts_volume`, `sp_tts_pitch` | `1.0` | TTS level and base pitch |
| `sp_tts_jitter` | `0` | Random word pitch jitter |
| `sp_tts_whisper` | `0` | Whisper synthesis |
| `sp_tts_autosay` | `0` | Speak chat lines |
| `sp_tts_random_style` | `0` | Random voice style per phrase |
| `sp_medic_auto` | `0` | Call the medic automatically below the threshold |

Cvars are runtime-only (not archived in `config.cfg`). The values that have a
UI control are also persisted in `settings.json` and restored on load.

## Configuration

The sound library, categories, chat triggers, hotkeys, reactions, macros,
aliases and bans stay in `svencoop/soundpad/soundpad.vdf` (KeyValues). Scalar
settings (volumes, mute, TTS engine/voice/pitch/volume, booleans and sliders)
are stored in `svencoop/soundpad/settings.json` (JSON).

On the first run with an old VDF, its scalar keys are read once and written to
`settings.json`; after that JSON is authoritative. Missing keys fall back to
defaults, wrong types are ignored, and numbers are clamped to the same ranges
the UI uses. The VDF is left untouched by migration and simply stops emitting
scalar keys on its next save.

Changes are written as they are made; `Save` in the window or `sp_save`
rewrites the library explicitly.

## Limitations

- Broadcasting requires VoiceExtension; without it sounds are local only.
- Effect processing (reverb, tremolo, fades) and the timeline slicer are
  disabled in this build. They only ever worked on WAV because Soundpad decodes
  PCM itself; MP3 and OGG play unprocessed.
- Chat triggers are limited by the per-sound cooldown and duplicate filter
  described above; there is no configuration for either value.
- `sp_ban*` and `sp_alias_*` commands are not registered in this build; the
  player list tab is compiled out.

## Build (optional)

Visual Studio 2022, `Release | Win32`, static CRT. The project needs the MetaHook
SDK: set `METAHOOK_SOURCE_PATH`, or keep a `MetaHook` checkout next to the
plugin directory (`..\..\MetaHook`). The MetaHook checkout must include
`thirdparty/rapidjson` (initialized submodules); CMake validates this. VGUI2
interfaces are vendored in `include/`.

```
build_plugin.bat
```

CMake (standalone) also works and needs the MetaHook and VGUI2Extension source
trees:

```
cmake -S . -B build -A Win32 ^
  -DMETAHOOK_SOURCE_PATH=../../MetaHook ^
  -DVGUI2EXTENSION_SOURCE_PATH=../VGUI2Extension
cmake --build build --config Release
```

## Known issues

Version 0.0.2-dev is a development snapshot. These are knowingly incomplete
behaviors, not commitments to a fix date:

- `%name%` expands to the local player's name; the spectated/crosshair player
  is not resolved yet.
- Macros are provisional: they can be created, played and deleted, but the
  feature is not part of the stable surface and may change.
- OGG files have no local preview or monitor; broadcasting them through
  VoiceExtension works. Reverb, Zigzag and slicing remain WAV-only.
- Sounds that exist only inside a mounted game archive have no local monitor;
  broadcasting still works.
- `sp_autohide` and the Auto-hide checkbox are persisted but have no effect.
- A map change or game exit can wait for an in-flight TTS synthesis or monitor
  decode to finish, because worker threads are joined on shutdown.
- Editing the library rewrites the whole `soundpad.vdf`; on a very large
  library this can cause a short hitch.
- `settings.json` is the only persisted source for scalar settings. If it
  cannot be written, the change is not persisted and is not copied back into
  the VDF.
- A library with zero categories stays empty instead of restoring the demo
  library; the demo content is only created when no VDF exists.
- CMake requires `thirdparty/rapidjson` inside the MetaHook checkout
  (initialized submodules); a clone without it fails validation.
- `sp_selftest_config` is a manual command and has not been exercised in a
  live game session yet.

## License

MIT — see `LICENSE`. Bundled third-party code: minimp3 (CC0 1.0), see
`THIRD_PARTY_NOTICES.md`.
