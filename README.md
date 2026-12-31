# Tokyo Xtreme Racer Drift 2 Native Port

An unofficial fan project by Tofuman. Tofuman and this project are unaffiliated with Genki. The native C++20 player uses SDL3 GPU. Bring your own North American PlayStation 2 disc. No disc image or extracted game data is included.

## Windows x64

**[Download 2026.0.4.1206 for Windows](https://raw.githubusercontent.com/tofuman0/TXRD2-Port-Distribution/main/downloads/txrd2-2026.0.4.1206-Windows-x64.zip)** (8.73 MiB)

This first Windows development build includes Conquest, Record Challenge, Record Tour and VS. Some car reflections and menu transitions still differ from the original. Back up saves before updating.

- Source revision `a3745d3c693df1ada1dd3a0f394b148692231ef6`
- ZIP SHA-256 `99d5245f7059f223e60b9633f8d1a92940a0e442e2db446f2f72aa7a44964ca8`

## Getting started

1. Extract the ZIP to a writable folder. Keep all DLLs beside `txrd2.exe`.
2. Put one uncompressed US **SLUS-21394** ISO (2048-byte sectors) in `data`. Alternatively, place your extracted `BUILD.TOC`, `BUILD.DAT` and complete `MOV` folder directly inside `data`.
3. Launch `txrd2.exe`. Use current graphics drivers with hardware MPEG-2 decoding. The game stores `Save` and `settings.json` beside the executable.

Press Enter to skip startup and again at the title. Use arrows or the D-pad to navigate, Enter or A/B to confirm and Escape or X/Y to return. Alt+Enter toggles borderless fullscreen. F3 shows frame statistics.

## Command-line options

| Option | Purpose |
| --- | --- |
| `--data <folder>` | Use another game data directory. |
| `--width 1280 --height 720` | Set window size. |
| `--fullscreen`, `--widescreen` | Start fullscreen or enable widescreen presentation. |
| `--help`, `--version` | Print usage or version. |
| `--capture shot.png --capture-delay 5` | Capture a frame after five seconds to a new file. |
| `--profile run.csv --profile-delay 5 --profile-seconds 30` | Record frame timings to a new file. |

## Community testing

[Report an issue](https://github.com/tofuman0/TXRD2-Port-Distribution/issues) with your version, hardware, game mode and steps to reproduce it. Keep game files, saves and personal information out of reports.

## Screenshots

![Startup](screenshots/startup.png)
![Garage](screenshots/garage.png)
![Time Attack](screenshots/gameplay.png)

Garage and Time Attack show earlier development builds.

## Third-party software

See `licenses` in the ZIP for notices. The dynamically linked FFmpeg libraries use LGPL 2.1 or later. [FFmpeg source and configuration](third-party/) are available separately.
