# LFS pacman repository

Binary packages built for **LFS 13.1**, SysV init, glibc 2.44, x86_64.

## Use

```ini
# /etc/pacman.conf
[lfs]
Server = https://github.com/sogga714/lfs-packages/releases/download/repo
SigLevel = Never
```

```sh
pacman -Sy
pacman -S waybar fastfetch
```

The database and packages live in the `repo` GitHub Release. The git tree only
contains PKGBUILDs and helper files.

## Packages

Applications:

- `spotify` — proprietary music streaming client. Built from Spotify's
  official Debian package; pulls in `nss`, `libcups`, `libdbusmenu`,
  `ayatana-ido`, `libayatana-indicator` and `libayatana-appindicator`.
  On pure Wayland sessions it needs `--enable-features=UseOzonePlatform
  --ozone-platform=wayland` (add them to `~/.config/spotify-flags.conf`).

Core / shell:

- `lfs-base` — meta package providing untracked LFS base versions.
- `htop` — process viewer.
- `btop` — resource monitor with GPU support.
- `fastfetch` — system information tool.
- `fetch` — animated 3D terminal fetch; uses fastfetch logos.
- `cmatrix` — curses-based scrolling "Matrix"-like screen.
- `cava` — console audio visualizer with PulseAudio, PipeWire, ALSA and
  ncurses support. Uses `fftw` and `iniparser`.
- `fftw`, `iniparser` — FFT and INI parsing libraries used by `cava`.
- `pacman-contrib` — `paccache`, `checkupdates`, `pactree`.
- `dmidecode` — SMBIOS/DMI table decoder (`dmidecode`, `biosdecode`, `vpddecode`).
- `wl-clipboard`, `cliphist-bin`, `grim`, `slurp`, `fnott`, `mako`, `playerctl`,
  `wlr-randr`, `yambar` — Wayland desktop utilities.
- `libnotify` — desktop notification library and `notify-send` tool.
- `prismlauncher-bin` — Prism Launcher for Minecraft (self-contained Qt6
  portable bundle; provides `prismlauncher`).
- `moviebox-tui-bin` — terminal client for finding, downloading, and
  streaming movies and TV (prebuilt static binary; provides `moviebox-tui`).
  Playback needs `mpv` or `vlc`; DASH downloads need `yt-dlp` and `ffmpeg`.

X11 compatibility:

- `xwayland` — X server for the Wayland session, enabling Steam and other
  X11-only clients. Pulls in `libglvnd`, `libxfont2`, `libfontenc`,
  `libxcvt`, `libxshmfence`, `libtirpc`, `nettle`, `libxkbfile`, `xkbcomp`,
  `xorgproto` and `xorg-util-macros`.

Gaming:

- `lib32-steam` — 32-bit runtime stack for Steam (glibc, X11, Mesa/Vulkan,
  audio, NSS; repacked from Arch multilib binaries).
- `lib32-nvidia-utils` — 32-bit NVIDIA userspace libraries matching the
  installed 615.78.08 driver.
- `steam` — Valve's Steam client. Requires an X11 display or Xwayland; a
  pure Wayland session without Xwayland cannot start the client.

Waybar and its build chain:

- `libsigc++`, `glibmm`, `atkmm`, `cairomm`, `pangomm`, `gtkmm3`
- `gtk-layer-shell`, `jsoncpp`, `fmt`, `spdlog`
- `waybar` — built with Mango workspace support, pulseaudio, PipeWire, MPRIS,
  libinput, and libudev. Tray and libnl/network modules are disabled for now.

## Build

Run as a non-root user; `makepkg` refuses root.

```sh
cd <package>
makepkg -f
```

Publish `*.pkg.tar.zst`, then `lfs.db` and `lfs.files`, to the `repo` release.
Upload packages before the database.
