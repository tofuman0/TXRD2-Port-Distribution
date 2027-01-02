# Tokyo Xtreme Racer Drift 2 Native Port

An unofficial fan project by Tofuman. Tofuman and this project are unaffiliated with Genki. The native C++20 player uses SDL3 GPU. Bring your own North American PlayStation 2 disc. No disc image or extracted game data is included.

## Windows x64

**[Download 2027.0.4.1254 for Windows](https://raw.githubusercontent.com/tofuman0/TXRD2-Port-Distribution/main/downloads/txrd2-2027.0.4.1254-Windows-x64.zip)** (8.79 MiB)

This development build puts the start and finish lines at the correct race sections. In shorter races such as Terada’s Hakone battle, the FINISH banner and chequered road stripe now appear where the timer stops. Back up `Save` and `settings.json` before updating.

- **Options → Game Config → Course Guide** controls the minimap independently of the Course Bar.
- **Options → Game Config → page 2** lets you choose Auto, D3D12 or Vulkan under Renderer. Restart the game to apply the change. If the preferred renderer fails to start, the game tries the other one.
- **Engine Improvements** and **Billowing Tyre Smoke** are experimental and default to off. Engine Improvements changes steering, tyre heat and grip, handbrake response, automatic shifts and tyre marks. Billowing Tyre Smoke adds larger, longer-lasting smoke clouds.
- **Pause → Controller Settings** lets you adjust steering and trigger response with either handling mode. Changes are saved in `settings.json`.

The extracted Windows package reached the New Game menu using a US disc image. A separate check confirmed the finish banner, road stripe and both minimap markers in Terada’s race. Other races still need player testing. Some reflections and menu transitions still differ from the original.

- Source revision `629fdb9a44e8e30d18600ba445701546a70d58f9`
- ZIP SHA-256 `01c6bcd049056e3476405ceec1c5c540971c746dcc6272d18862df9a6f3bc3ec`

## Linux x86-64

**[Download 2027.0.4.1216 for Linux](https://raw.githubusercontent.com/tofuman0/TXRD2-Port-Distribution/main/downloads/txrd2-2027.0.4.1216-Linux-x64.tar.gz)**

Extract the archive and run ./run.sh. Put your US SLUS-21394 ISO or extracted game files in data, or pass --data /path/to/data. Back up Save and settings.json before updating.

Built and checked on Ubuntu 24.04 under WSL with software Vulkan. Requires compatible glibc, libstdc++, OpenSSL 3, VA-API, DRM and Vulkan drivers. Hardware movie decoding is attempted first, with software decoding used if initialization or the first decoded frame fails. Version 1214 addresses startup failures where VA-API initializes but rejects the first movie packet. SteamOS hardware retesting remains outstanding. Startup and keyboard menu navigation were checked. Native Linux hardware performance, controllers and gameplay remain unqualified.

- Source revision ee0bbbb8b24d044c17a26896fcd5745c1a9c415e
- TAR.GZ SHA-256 833a66c4d817553dbbd3e53863a8e83bbd003d27ae8c53ee2351d1d601207e55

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
