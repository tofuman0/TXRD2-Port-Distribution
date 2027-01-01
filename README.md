# Tokyo Xtreme Racer Drift 2 Native Port

An unofficial fan project by Tofuman. Tofuman and this project are unaffiliated with Genki. The native C++20 player uses SDL3 GPU. Bring your own North American PlayStation 2 disc. No disc image or extracted game data is included.

## Windows x64

**[Download 2026.0.4.1212 for Windows](https://raw.githubusercontent.com/tofuman0/TXRD2-Port-Distribution/main/downloads/txrd2-2026.0.4.1212-Windows-x64.zip)** (8.74 MiB)

This Windows development build restores the Gymkhana course map, corrects the direction arrow, level and timer displays, and keeps gauges readable during the countdown. Some car reflections and menu transitions still differ from the original. Back up saves before updating.

- Source revision `915c5ee002f26d300bc6c4ae478066ddb42750da`
- ZIP SHA-256 `830eaedefd74197478cb0452b92838e33f753974fd7685a9ad31ca317be796d3`

## Linux x86-64

**[Download 2026.0.4.1214 for Linux](https://raw.githubusercontent.com/tofuman0/TXRD2-Port-Distribution/main/downloads/txrd2-2026.0.4.1214-Linux-x64.tar.gz)**

Extract the archive and run ./run.sh. Put your US SLUS-21394 ISO or extracted game files in data, or pass --data /path/to/data. Back up Save and settings.json before updating.

Built and checked on Ubuntu 24.04 under WSL with software Vulkan. Requires compatible glibc, libstdc++, OpenSSL 3, VA-API, DRM and Vulkan drivers. Hardware movie decoding is attempted first, with software decoding used if initialization or the first decoded frame fails. Version 1214 addresses startup failures where VA-API initializes but rejects the first movie packet. SteamOS hardware retesting remains outstanding. Startup and keyboard menu navigation were checked. Native Linux hardware performance, controllers and gameplay remain unqualified.

- Source revision d585cc759a5bc7b845c11662b770c99215086438
- TAR.GZ SHA-256 f76f53b68a4b33ab8418f0ebd05038592cb568b9422549b96de4c164f5ed32ee

Matched Windows and Linux screenshots appear below.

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

| Screen | Windows | Linux |
| --- | --- | --- |
| Startup | ![Windows startup](screenshots/startup.png) | ![Linux startup](screenshots/linux-startup.png) |
| Conquest Garage | ![Windows garage](screenshots/garage.png) | ![Linux garage](screenshots/linux-garage.png) |
| Time Attack | ![Windows Time Attack](screenshots/gameplay.png) | Matching Linux gameplay capture pending. |

Windows captures show an earlier development build. Linux captures show 2026.0.4.1213 under Ubuntu 24.04 WSL.

## Third-party software

See `licenses` in the ZIP for notices. The dynamically linked FFmpeg libraries use LGPL 2.1 or later. [FFmpeg source and configuration](third-party/) are available separately.
