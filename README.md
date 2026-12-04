# scoop-bucket

Scoop bucket for [molcajete](https://github.com/molcajete-dev/molcajete), [molcajete-sunshine](https://github.com/molcajete-dev/molcajete-sunshine), and [molcajete-voxl](https://github.com/molcajete-dev/molcajete-voxl) on Windows (`x86_64`).

## Install

```powershell
scoop bucket add molcajete https://github.com/molcajete-dev/scoop-bucket

# Core gateway and daemon (optional ffmpeg enables NVENC/QSV/AMF hardware encoding)
scoop install molcajete
scoop install ffmpeg

# Optional: Sunshine / Apollo / Moonlight external protocol plugin
scoop install molcajete-sunshine

# Optional: voxl external protocol plugin
scoop install molcajete-voxl
```

## Manifests

- `molcajete`: installs `molcajete-gateway.exe` and `molcajeted.exe`, persisting `config` (`molcajeted.toml`, `gateway.toml`) and `data` across upgrades (`run-molcajeted.ps1` / `run-gateway.ps1` included).
- `molcajete-sunshine`: installs `molcajete-sunshine.exe`, persisting `config` across upgrades (`run-sunshine.ps1` included).
- `molcajete-voxl`: installs `molcajete-voxl.exe` and `run-voxl.ps1`, persisting `config` across upgrades.
