<h1 align="center">Xln Audio Rc 20 Retro - Retro Plate Reverb Plugin on Windows 10/11</h1>

<p align="center"><i>A modeled plate reverb audio plugin for mixing drums, vocals, and instruments inside a DAW on Windows. This page documents requirements, configuration paths, reverb engine modes, shortcut handling, CLI options, and fixes for common Windows 10/11 audio issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Xln Audio Rc 20 Retro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sandersgabriel.github.io/xln-audio-rc-20-retro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Xln Audio Rc 20 Retro is a VST3/AAX plate reverb plugin that models vintage plate hardware for use inside a Windows DAW. It runs as an insert or send effect and produces a dense, bright ambience suited to drums, vocals, and mix bus sends.

### What It Does

The plugin hosts three selectable plate models built from impulse and algorithmic modeling, with controls for decay time, pre-delay, low/high damping, and wet/dry balance. It processes stereo audio in real time with low added latency so it can be used on live tracking sessions as well as mixdowns.

### Who It Is For

Producers, mixing engineers, and sound designers who want a hardware-flavored plate character without external DSP hardware. It fits both ITB mix workflows inside a DAW and hybrid setups using an outboard send.

### What Ships in the Build

The installer places VST3 and AAX plugin binaries, a standalone settings editor, and a small CLI helper used to validate installs and reset plugin state. Preset banks and the model reference documentation are bundled in the install directory.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | Intel i5 / Ryzen 5, 2 cores | Intel i7 / Ryzen 7, 4+ cores |
| RAM | 8 GB | 16 GB |
| GPU or display | 1280x800, any GPU | 1920x1080, GPU with 256 MB VRAM |
| Storage | 500 MB free | 1 GB free (SSD) |
| Host / format | VST3 or AAX host, 64-bit | VST3 host with sidechain + send support |

## Key Features

* **Three plate models** , switch between Classic, Bright, and Dark plate emulations on the same plugin instance.
* **Decay and pre-delay controls** , set reverb tail length and the gap before the first reflection from 0 to 500 ms.
* **Damping filters** , roll off low and high bands to sit the reverb behind the dry signal.
* **Wet/dry mix and send mode** , run as an insert with internal blend or as a 100% wet send effect.
* **Real-time parameter automation** , expose every knob to the host for automation lanes and MIDI mapping.
* **Preset browser** , load and save presets from the plugin UI or the bundled banks folder.
* **Low added latency** , report host-compatible latency for live monitoring during tracking.
* **Reset and diagnostic CLI** , verify plugin registration and clear stale state via the helper binary.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\XLN Audio\RC 20 Retro\` | Shared install config, license cache, and default preset bank |
| `%APPDATA%\XLN Audio\RC 20 Retro\settings.json` | Per-user plugin settings: UI scale, default model, update channel |
| `%LOCALAPPDATA%\XLN Audio\RC 20 Retro\logs\` | Rotating runtime logs for the plugin and CLI helper |
| `%LOCALAPPDATA%\XLN Audio\RC 20 Retro\presets\` | User-saved preset files and imported banks |
| `%PROGRAMDATA%\XLN Audio\RC 20 Retro\cache\` | Model and impulse caches, safe to delete when troubleshooting |
| `%PROGRAMFILES%\XLN Audio\RC 20 Retro\` | Plugin binaries, VST3 and AAX install targets, CLI helper |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Default plate model | Classic | Applied when a host opens a fresh instance |
| UI scale | 100% | Supports 100, 125, 150, 200 percent; restart host after change |
| Update channel | Stable | Switch to Beta to opt into pre-release plate models |
| Preset auto-load | Enabled | Loads last used preset per host project |
| Log level | Warn | Change to Info or Debug for support cases |
| Telemetry | Disabled | Sends anonymous usage counts only when enabled |
| Latency compensation override | Off | Enable only if the host misreports plugin delay |

## Engine Comparison

| Engine mode | Added latency | CPU load (1 instance) | Decay range | Best for |
|---|---|---|---|---|
| Classic Plate | 0.8 ms | About 2 percent | 0.3 to 8 s | Drums and full mixes, balanced tone |
| Bright Plate | 0.6 ms | About 2 percent | 0.2 to 6 s | Vocals and snare, forward high end |
| Dark Plate | 1.1 ms | About 3 percent | 0.5 to 10 s | Pads and room tails, soft top end |
| Economic | 0.4 ms | About 1 percent | 0.3 to 5 s | High track counts on constrained CPUs |
| True Stereo | 1.4 ms | About 4 percent | 0.3 to 10 s | Bus sends needing wide stereo image |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Bypass plugin | Ctrl+B |
| Cycle plate model | Ctrl+Right / Ctrl+Left |
| Reset current parameter to default | Ctrl+Click on control |
| Fine adjust knob | Shift+Drag |
| Open preset browser | Ctrl+P |
| Save preset | Ctrl+Shift+S |
| A/B compare current settings | Ctrl+A |
| Copy parameter value | Ctrl+Shift+C |
| Toggle UI scale cycle | Ctrl+U |
| Reset all parameters | Ctrl+Shift+R |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--scan` | none | Scan VST3 and AAX install paths and report registration status |
| `--reset-state` | none | Clear plugin cache and restore default settings |
| `--list-models` | none | Print available plate models and their version IDs |
| `--set-default` | model name | Set the default plate model for new instances |
| `--log-level` | `warn`, `info`, `debug` | Set log verbosity for the helper and plugin |
| `--export-presets` | folder path | Export all user presets to a folder |
| `--verify-license` | none | Check license cache and refresh if expired |
| `--version` | none | Print CLI and plugin build version |

```bash
"%PROGRAMFILES%\XLN Audio\RC 20 Retro\rc20cli.exe" --scan --log-level debug
```

| Exit Code | Meaning |
|---|---|
| 0 | Success, no action required |
| 1 | Plugin not found in scan paths |
| 2 | License cache invalid or expired |
| 3 | Preset export or import failed |
| 4 | Invalid argument or missing parameter value |

## Troubleshooting

### Plugin not listed in the DAW after install

The host does not show RC 20 Retro in the VST3 plugin browser even though the installer completed.

1. Confirm the VST3 is present at `%PROGRAMFILES%\XLN Audio\RC 20 Retro\VST3\` and the host VST3 path includes that folder.
2. Run `rc20cli.exe --scan` and check the exit code and log output.
3. Rescan plugins inside the DAW, not the whole system.
4. If the log shows a missing license, run `rc20cli.exe --verify-license`.
5. Restart the DAW after a successful scan.

### Crackles or dropouts during playback

Audio stutters or the plugin adds buffer underruns during busy sessions.

1. Switch the instance to the Economic engine mode to cut CPU load.
2. Increase the host audio buffer to 256 or 512 samples.
3. Disable latency compensation override in `settings.json`.
4. Close other plugin instances in the same project that use RC 20 Retro and compare load.
5. Set log level to `info` and check the timestamped entries for the affected session.

### Preset browser empty or presets missing

The preset panel loads but shows no user banks after a reinstall or profile change.

1. Verify presets exist at `%LOCALAPPDATA%\XLN Audio\RC 20 Retro\presets\`.
2. Run `rc20cli.exe --export-presets` to a temp folder and confirm files are readable.
3. Delete `%PROGRAMDATA%\XLN Audio\RC 20 Retro\cache\` and reopen the plugin.
4. Re-import the bundled bank from the install directory.
5. Restart the host so the preset index rebuilds.

### High-pitched noise on first instance after OS update

A short squeal or glitch plays when the first plugin instance opens following a Windows update.

1. Update the audio interface driver to the vendor build for your Windows version.
2. Set the plugin to launch with a neutral model via `rc20cli.exe --set-default Classic`.
3. In the DAW, disable plugin auto-resume or session restore for the affected track.
4. Confirm the sample rate in the project matches the interface clock.
5. If it persists, clear state with `rc20cli.exe --reset-state` and reopen.

## FAQ

### Can I run RC 20 Retro on a send bus and still automate the wet mix?

Yes. Set the mix to 100 percent wet and automate the send level in the host instead of the plugin mix knob. The plugin exposes the wet/dry control to automation, but send-bus workflows usually sound cleaner when the host handles the level.

### Does the plugin support mono and stereo tracks?

Both. On a mono track the plugin produces a mono-compatible plate response, and on a stereo track it uses the True Stereo engine mode for a wider image. You can force mono processing on a stereo track by setting the width control to zero.

### How much latency does RC 20 Retro add when used for live tracking?

Latency depends on engine mode, ranging roughly from 0.4 ms in Economic mode to 1.4 ms in True Stereo mode. The plugin reports its latency to the host so automatic compensation is applied, but for live monitoring verify the reported value in your DAW's plugin manager.

## Notes

XLN Audio, RC 20 Retro, and related marks are trademarks of their respective owners. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page documents plugin behavior for reference only.