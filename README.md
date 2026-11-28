<h1 align="center">Uberduck Pro 2026 - AI Voiceover and Rap Studio for Windows 10/11</h1>

<p align="center"><i>Uberduck Pro 2026 generates AI voiceovers and raps from typed text on Windows 10/11, then exports stems and full mixes for video edits, podcasts and game dialogue. This page covers requirements, configuration paths, voice engine comparison, shortcuts, CLI flags and known Windows fixes.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-44cc11?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Uberduck Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://servercodesmall.github.io/uberduck-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Uberduck Pro 2026 is a native Windows desktop application that converts typed scripts into synthesized speech and rap performances, then renders the results to isolated stems or mixed tracks. It targets creators who need repeatable, script-driven audio without recording talent.

### What It Does

Accepts plain text or timestamped scripts, applies a selected voice and performance preset, renders audio locally, and exports WAV or FLAC stems plus a mixed master file. Batch queues let you render entire episode scripts unattended.

### Who It Is For

Podcast editors, video producers, game dialogue designers and content teams that need consistent voice output across many takes. Cloned voice profiles are tied to the local machine and referenced by project file.

### What Ships in the Build

The installer bundles the render engine, a vocal preset library, the CLI helper `udpro-cli.exe`, and a VST3/AAX bridge for inserting rendered stems into a host. Voice model downloads are separate and cached locally after first use.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4-core x64, AVX2 | 8-core x64, AVX-512 |
| RAM | 8 GB | 16 GB or more |
| GPU / display | DX11 GPU, 1280x720 | DX12 GPU with 6 GB VRAM, 1920x1080 |
| Storage | 6 GB free, SSD | 25 GB free NVMe for model cache |
| Voice render | Preset-only mode, no cloning | Local clone training and batch render |

## Key Features

* **Script-to-speech render** , converts typed lines into audio using preset or cloned voice profiles.
* **Rap mode** , aligns syllables to a supplied BPM grid and exports the timing map.
* **Stem export** , writes dry vocal, reverb send and backing stems as separate WAV files.
* **Batch queue** , processes a folder of script files overnight with a single job list.
* **Voice cloning** , trains a local profile from uploaded reference audio and stores it on disk.
* **VST3 bridge** , inserts rendered stems directly into supported DAWs and NLEs.
* **Project versioning** , snapshots script, voice settings and seed so renders are reproducible.
* **CLI helper** , runs headless renders for CI jobs and automated pipelines.

## Configuration

| Path | Purpose |
|------|---------|
| `%APPDATA%\UberduckPro2026\settings.json` | Main application settings, keybinds and render defaults |
| `%LOCALAPPDATA%\UberduckPro2026\Cache\` | Render scratch files, waveform previews, temp stems |
| `%LOCALAPPDATA%\UberduckPro2026\Models\` | Downloaded voice models and clone profiles |
| `%PROGRAMDATA%\UberduckPro2026\Presets\` | Shared preset library available to all users |
| `%APPDATA%\UberduckPro2026\Logs\` | Rotating diagnostic logs, one file per session |
| `%USERPROFILE%\Documents\Uberduck Pro\Projects\` | Default project and export directory |

| Setting | Default | Notes |
|---------|---------|-------|
| Render device | Auto | Switch to CPU if GPU driver causes instability |
| Update channel | Stable | Beta channel exposes pre-release engines |
| Telemetry | Off | Opt-in only, sends anonymous render counts |
| Log level | Info | Set to Debug when filing a support report |
| Batch concurrency | 2 | Raise only if RAM exceeds 16 GB |
| Auto-start with Windows | Disabled | Toggle from Settings, General |
| Export format | WAV 48 kHz / 24-bit | FLAC and 44.1 kHz also available |

## Engine Comparison

| Engine | Render speed (1 min audio) | Clone support | GPU use | Best for |
|--------|---------------------------|---------------|---------|----------|
| Preset Fast | ~4 s | No | Low | Drafts, quick previews |
| Preset Studio | ~12 s | No | Medium | Final voiceover takes |
| Clone Local | ~35 s | Yes | High | Branded recurring characters |
| Rap Align | ~25 s | Yes | Medium | Musical and rhythmic lines |
| Batch Headless | ~8 s per file | Yes | Configurable | Episode-scale overnight runs |

Numeric values measured on an 8-core CPU with 16 GB RAM and a 6 GB GPU, single voice, default quality.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Queue current script for render | `Ctrl+Enter` |
| Cancel active render | `Ctrl+.` |
| Toggle timeline / script view | `Tab` |
| Export stems dialog | `Ctrl+Shift+E` |
| Insert stems into VST3 host | `Ctrl+Shift+I` |
| Show command palette | `Ctrl+K` |
| Open logs folder | `Ctrl+Shift+L` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--script` | `path` | Input script file to render |
| `--voice` | `name-or-id` | Select preset or clone profile |
| `--engine` | `fast\|studio\|clone\|rap` | Force render engine for the job |
| `--format` | `wav\|flac` | Output container format |
| `--stems` | none | Write isolated stems instead of a single mix |
| `--out` | `dir` | Override default export directory |
| `--seed` | integer | Pin randomness for reproducible renders |
| `--headless` | none | Run without UI, suited to scheduled jobs |

```
udpro-cli.exe --script "C:\Projects\ep12.txt" --voice "narrator-01" --engine studio --stems --out "D:\Renders\ep12"
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Render completed successfully |
| 2 | Invalid argument or missing script file |
| 3 | Voice profile not found or locked |
| 4 | GPU render failure, retried on CPU |
| 5 | Disk write failure in output directory |

## Troubleshooting

### Render fails immediately with a GPU context error

Driver-level fault during model upload, usually after a Windows update.
1. Open Settings, Render device and switch to CPU.
2. Update the GPU driver to the latest vendor release.
3. Clear `%LOCALAPPDATA%\UberduckPro2026\Cache\` and restart.
4. Re-run the render with the Studio engine.

### Clone profile sounds distorted after reinstall

Clone profiles reference cached model binaries that were removed.
1. Verify the profile still exists under `Models\`.
2. Re-download the base voice model from the in-app library.
3. Re-link the profile in the voice picker and re-render a short test line.

### Batch queue stalls at 100 percent on one file

A single script line exceeds the model's token limit.
1. Check `Logs\` for the line number reported.
2. Split the offending line into two shorter lines.
3. Reduce batch concurrency to 1 and retry the job.

### VST3 bridge does not appear in DAW

Plugin scan skipped the bridge or the host runs in an isolated sandbox.
1. Confirm the VST3 path is registered in the DAW plugin scan list.
2. Restart the host after installing Uberduck Pro 2026.
3. Enable plugin sandboxing exceptions for the bridge in the host settings.

## FAQ

### Can I move a project and its cloned voice to another Windows machine?

Projects reference profiles by ID. Export the project bundle from the File menu, which packs the script and profile reference, then re-train or re-download the profile on the target machine before rendering.

### Does rap mode require a reference beat?

No. Rap mode can run free-timed, but syllable alignment accuracy improves when you supply a BPM or a reference audio file alongside the script.

### How are renders kept reproducible across machines?

Pin a seed with `--seed` in CLI jobs or the Seed field in the project settings. Voice model download version is stored in the project file so re-renders use the same engine.

## Notes

Uberduck Pro 2026 is a commercial product of Uberduck. Windows, VST3 and AAX are trademarks of their respective owners. Feature availability and model libraries may change between releases; consult the in-app changelog for the exact build you run.