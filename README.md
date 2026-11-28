<h1 align="center">Output Movement - Rhythmic Modulation Engine on Windows 10/11</h1>

<p align="center"><i>Output Movement runs MIDI and audio tracks through tempo-locked LFOs, step sequencers and sidechain curves, letting producers automate filters, volume and pan in real time. This page documents the Windows build for engineers, sound designers and mixers who need the reference material before or after installing it: requirements, config paths, settings, shortcuts and CLI flags.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Output Movement on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://treenodeblue5487.github.io/output-movement/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Output Movement is a real-time modulation plug-in and standalone host component that derives its timing from the host transport, an internal clock or incoming MIDI, then drives assigned parameters on a per-track basis. The sections below describe how the Windows 10/11 build is configured and operated.

### What It Does

It generates beat-synced control signals from LFO shapes, step-sequenced values and sidechain envelopes, and routes them to filter cutoff, gain, pan, send levels and other automatable targets. Curves stay phase-locked to the transport so repeated playback is deterministic.

### Who It Is For

Producers arranging electronic and pop material, mix engineers automating stems in a session, and sound designers building tempo-reactive textures. Anyone comfortable with a DAW routing matrix and MIDI assignments will find the modulation graph familiar.

### What Ships in the Build

The Windows installer places the VST3 and AAX plug-in binaries, the standalone routing host, a preset library, the `movement-cli` helper and the loopback MIDI driver. All application data is written under the per-user AppData tree so it can be backed up or migrated independently.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, AVX2 |
| RAM | 8 GB | 16 GB or more |
| GPU / display | 1280x720, DirectX 11 | 1920x1080, DirectX 12 |
| Storage | 2 GB free on the system drive | 10 GB free SSD |
| Host / driver | VST3 host or ASIO driver | ASIO driver with buffer 128 samples or lower |

## Key Features

* **Tempo-Locked LFO Bank** , generates sine, triangle, ramp and random shapes phase-locked to host tempo or a free-running internal clock.
* **Step Sequencer** , drives up to 16 steps per lane with per-step smoothing, probability and swing offsets.
* **Sidechain Curves** , derives envelope followers from an input bus or external key input and reshapes them with attack and release curves.
* **Modulation Matrix** , routes any source to any automatable destination with a bipolar depth, offset and curve shaper.
* **Preset Library** , loads and saves presets in the shared user preset folder with tagging and search.
* **Standalone Host Mode** , runs without a DAW, accepting ASIO audio and MIDI input for live performance.
* **MIDI Learn** , binds any matrix parameter to a CC or note event with per-binding range limits.
* **`movement-cli` Helper** , exports presets, validates routing graphs and profiles CPU usage from a terminal.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\OutputMovement\settings.json` | Main application settings, audio device and engine parameters |
| `%APPDATA%\OutputMovement\Presets` | User-saved presets and imported preset packs |
| `%APPDATA%\OutputMovement\MidiMaps` | MIDI learn binding maps |
| `%PROGRAMDATA%\OutputMovement\Factory` | Factory preset library, read-only for standard users |
| `%LOCALAPPDATA%\OutputMovement\Logs` | Rolling log files used for support tickets |
| `%PROGRAMDATA%\OutputMovement\Driver` | Loopback MIDI driver registration and INF files |

| Setting | Default | Notes |
| --- | --- | --- |
| Auto-start with Windows | Off | Registers a tray icon for standalone mode only |
| Update channel | Stable | Switch to `beta` to receive pre-release build notifications |
| Log level | `info` | Accepts `error`, `warn`, `info`, `debug`; `debug` writes larger logs |
| Telemetry | Off | Sends anonymous crash reports only; no session content is included |
| Audio buffer size | 256 samples | Lower values reduce latency but raise CPU load |
| MIDI Learn channel | All | Restrict to a single channel to avoid CC collisions |
| Phase reset mode | On transport start | Options: `always`, `on-start`, `never` |

## Engine Comparison

| Engine | Timing source | Peak CPU (8-core, 48 kHz) | Modulation rate | When to pick |
| --- | --- | --- | --- | --- |
| LFO | Host transport or internal clock | 2 to 4 % per instance | Up to 1/64 note | Cyclic sweeps and tremolo |
| Step Sequencer | Host transport | 4 to 7 % per instance | 16 steps per lane | Rhythmic gating and pattern stutters |
| Sidechain | Input bus or external key | 5 to 9 % per instance | Envelope-following | Ducking, pumping and reactive FX |
| Hybrid chain | Mixed sources | 8 to 14 % per instance | Combined | Layered movement in dense arrangements |

Measured on a reference 8-core system at 48 kHz with a 128-sample ASIO buffer. Instances stacked beyond four in a single session should be monitored for real-time dropouts.

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Open modulation matrix | `Ctrl+M` |
| Toggle step sequencer lane | `Ctrl+Shift+S` |
| Bypass all modulation | `Ctrl+B` |
| Save current preset | `Ctrl+S` |
| Load preset browser | `Ctrl+O` |
| Reset phase to zero | `Ctrl+R` |
| Toggle MIDI learn mode | `Ctrl+L` |
| Show standalone tray window | `Ctrl+Alt+M` |
| Open log folder | `Ctrl+Shift+L` |
| Toggle transport follow | `Ctrl+T` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--preset` | `path` | Load a specific preset file before starting the host |
| `--list-devices` | none | Print available ASIO and WASAPI devices and exit |
| `--device` | `index` | Select the audio device by index from `--list-devices` |
| `--buffer` | `samples` | Override the audio buffer size in samples |
| `--export-preset` | `path` | Export the loaded preset to a portable file |
| `--validate-routing` | `path` | Check a routing graph for missing destinations |
| `--log-level` | `error\|warn\|info\|debug` | Set log verbosity for this invocation |
| `--profile` | `seconds` | Run a CPU profiling session and write a report |

```
movement-cli --device 2 --buffer 128 --preset "%APPDATA%\OutputMovement\Presets\pad-motion.omp" --log-level debug
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Invalid argument or unknown flag |
| `2` | Preset file not found or failed validation |
| `3` | Audio device unavailable |
| `4` | Routing validation reported errors |

## Troubleshooting

### No Audio Output in Standalone Mode

The transport runs but the meters stay flat because the selected device is not the one Windows exposes as default.

1. Run `movement-cli --list-devices` and note the index of the ASIO device.
2. Pass the index with `--device` or set it in `settings.json`.
3. Set the host's audio device to the same ASIO driver.
4. Confirm the output channel mapping in the routing matrix matches the hardware outputs.

### Modulation Drifts Out of Sync

Tempo-locked curves land slightly off the beat after a long session, usually because the host is not sending transport position.

1. Enable `Transport Follow` from the toolbar or press `Ctrl+T`.
2. Set `Phase reset mode` to `on-start` in settings.
3. Restart playback from the top of the timeline rather than mid-bar.
4. Verify the host's tempo map has no manual tempo changes over the affected range.

### MIDI Learn Bindings Not Responding

CC messages reach the device but assigned parameters do not move.

1. Open the MIDI map file in `%APPDATA%\OutputMovement\MidiMaps` and confirm the channel matches.
2. Restrict `MIDI Learn channel` in settings if multiple controllers share a channel.
3. Rebind the control with `Ctrl+L` and move the fader through its full range.
4. Check that no other application has claimed the MIDI port exclusively.

### High CPU Load with Multiple Instances

Fan speed rises and dropouts appear when several instances are stacked in one session.

1. Switch heavy instances from Hybrid chain to LFO or Step Sequencer where possible.
2. Raise the ASIO buffer to 256 or 512 samples.
3. Use `movement-cli --profile 30` to identify the busiest instance.
4. Freeze or render completed tracks that no longer need live modulation.

## FAQ

### Does Output Movement sync to external MIDI clock?

Yes, when no host transport is present the engine can follow incoming MIDI clock on the selected input port. Set the timing source to `MIDI clock` and confirm the clock rate matches the tempo shown in the toolbar.

### Can I migrate presets and MIDI maps between two Windows machines?

Copy the `%APPDATA%\OutputMovement` tree to the same path on the target machine. Presets and MIDI maps are stored as plain files and contain no machine-specific identifiers.

### What happens to my routing graphs when I upgrade the build?

Routing graphs are versioned and migrated automatically on first launch. Keep a backup of `settings.json` and the `Presets` folder before installing a beta build, since downgrades do not convert newer graphs backward.

## Notes

Output Movement is a product of Output, Inc. Windows, ASIO, VST3 and AAX are trademarks of their respective owners. Feature availability and measured performance may vary by plug-in version, host application and audio hardware configuration.