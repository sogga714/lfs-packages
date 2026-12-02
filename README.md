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
- `opencode-desktop-bin` — OpenCode desktop client 2.4.3, packaged from the
  official Debian build with its bundled Electron runtime. Provides
  `opencode-desktop`. `xdg-utils`, `libsecret` and `ripgrep` are optional
  enhancements.
- `wine` — Wine 11.0 compatibility layer for running Windows programs.
  Built from the upstream source with LLVM-MinGW and new WoW64, so both
  64-bit and 32-bit Windows applications run without 32-bit host
  libraries. Includes the X11 and Wayland drivers, ALSA/PulseAudio,
  OpenGL and Vulkan support.
- `kdenlive-bin` — non-linear video editor from KDE 26.08.3, packaged
  from the official KDE AppImage into `/opt/kdenlive`. Bundles Qt 6,
  KDE Frameworks 6, MLT, FFmpeg, frei0r and Breeze. Provides
  `kdenlive`; no Qt6/KF6 packages are needed on the host.
- `libreoffice` — free office suite (Writer, Calc, Impress, Draw, Math,
  Base), built from The Document Foundation's official 26.8 Linux
  x86-64 release. Installed under `/opt/libreoffice26.8`; the GTK3 UI
  is available. KDE/Qt, GTK4 and Firebird integration are not included.
  Needs `krb5` and `avahi`.

Core / shell:

- `lfs-base` — meta package providing untracked LFS base versions.
- `krb5` — MIT Kerberos runtime (GSSAPI), used by LibreOffice's bundled
  libcurl.
- `avahi` — mDNS/DNS-SD client libraries, used by LibreOffice Impress.
- `openssh` — OpenSSH 10.6p2 client and server (`ssh`, `scp`, `sftp`,
  `sshd`). Includes the SysV `/etc/rc.d/init.d/sshd` boot script; the
  service is not enabled automatically.
- `htop` — process viewer.
- `btop` — resource monitor with GPU support.
- `fastfetch` — system information tool.
- `fetch` — animated 3D terminal fetch; uses fastfetch logos.
- `cmatrix` — curses-based scrolling "Matrix"-like screen.
- `fsv` — 3D file system visualizer in cyberspace (GTK3 fork, `jabl/fsv`
  3.0), with a desktop entry. Requires `cglm` and `glu`.
- `cglm`, `glu` — OpenGL math and GLU utility libraries used by `fsv`.
- `cava` — console audio visualizer with PulseAudio, PipeWire, ALSA and
  ncurses support. Uses `fftw` and `iniparser`.
- `fftw`, `iniparser` — FFT and INI parsing libraries used by `cava`.
- `pacman-contrib` — `paccache`, `checkupdates`, `pactree`.
- `dmidecode` — SMBIOS/DMI table decoder (`dmidecode`, `biosdecode`, `vpddecode`).
- `dosfstools` — FAT12/16/32 filesystem utilities (`mkfs.fat`, `fsck.fat`,
  `fatlabel`).
- `rar` — proprietary RAR archiver (`rar`, `unrar`) from RARLAB 7.23.
  Provides `unrar`; the trial version is free to use for 40 days.
- `wl-clipboard`, `cliphist-bin`, `grim`, `slurp`, `fnott`, `mako`, `playerctl`,
  `wlr-randr`, `yambar` — Wayland desktop utilities.
- `libnotify` — desktop notification library and `notify-send` tool.
- `prismlauncher-bin` — Prism Launcher for Minecraft (self-contained Qt6
  portable bundle; provides `prismlauncher`).
- `rojo-bin` — Rojo, project management and sync tool for Roblox
  developers (prebuilt upstream Linux binary; provides `rojo`).
- `moviebox-tui-bin` — terminal client for finding, downloading, and
  streaming movies and TV (prebuilt static binary; provides `moviebox-tui`).
  Playback needs `mpv` or `vlc`; DASH downloads need `yt-dlp` and `ffmpeg`.
- `yazi-bin` — blazing fast terminal file manager (prebuilt static binary;
  provides `yazi`). `file` enables MIME detection; `ffmpeg`, `7zip`, `jq`,
  `poppler`, `fd`, `ripgrep`, `fzf`, `zoxide` and `imagemagick` enable
  optional previews and search features.
- `ttf-nerd-fonts-symbols` — symbols-only Nerd Font (3.5.1), used as a
  fallback font for terminal icons in Yazi, Neovim, shell prompts, etc.
  Add `Symbols Nerd Font Mono` after the primary font in the terminal
  config if the terminal does not pick it up automatically.
- `mpv` — free, open-source media player (0.42.0) with Wayland, X11, DRM,
  PipeWire, PulseAudio and ALSA support. Built against FFmpeg 7.1.1,
  `libass` and `libplacebo`.
- `libass`, `libplacebo` — subtitle rendering and GPU-accelerated video
  rendering libraries required by `mpv`.
- `yt-dlp` — feature-rich command-line audio/video downloader (youtube-dl
  fork), installed as a Python package. Also provides a `youtube-dl`
  compatibility command. `ffmpeg` is needed for merging and
  post-processing; `deno` (or another supported JS runtime) is required by
  some YouTube clients.
- `python-certifi` — Mozilla CA bundle for Python, needed for HTTPS
  certificate verification (the LFS Python has no usable trust store).

X11 compatibility:

- `xorg-server` — X.Org X server 21.1.26 with the `Xvfb` virtual
  framebuffer server, built with glamor and GLX support.
- `mesa` — Mesa 26.1.7 OpenGL/EGL/GLES/GBM stack using the softpipe Gallium
  software rasterizer (no LLVM dependency). Provides software GL 3.3 and
  works with `Xvfb` via `LIBGL_ALWAYS_SOFTWARE=1`.
- `x11-apps` — `xwd` window dump utility (provides `xwd`).
- `libpciaccess`, `xorg-font-util` — PCI access library and X.Org font
  utility metadata used by the X server.
- `xwayland` — X server for the Wayland session, enabling Steam and other
  X11-only clients. Pulls in `libglvnd`, `libxfont2`, `libfontenc`,
  `libxcvt`, `libxshmfence`, `libtirpc`, `nettle`, `libxkbfile`, `xkbcomp`,
  `xorgproto` and `xorg-util-macros`.
- `xwayland-satellite` — rootless Xwayland integration that gives a
  pure-Wayland compositor a usable X11 display without needing compositor
  support (Wine, Roblox Studio via Vinegar, games without Wayland support).
  Start it once per session (`xwayland-satellite &`) and export `DISPLAY`.
  Pulls in the XCB utility stack below.
- `xcb-util`, `xcb-util-renderutil`, `xcb-util-image`, `xcb-util-cursor` —
  XCB helper libraries (atoms, aux functions, render-util, XImage port and
  cursor loading). Required to build and run `xwayland-satellite`.

Gaming:

- `vulkan-headers`, `vulkan-icd-loader`, `lib32-vulkan-icd-loader`,
  `vulkan-tools` — Vulkan SDK 1.4.363 headers, loader, 32-bit loader and
  `vulkaninfo`/`vkcube` tools.
- `gamescope` — SteamOS session compositing window manager, built with the
  DRM, PipeWire and Gamescope WSI layer; SDL2, AVIF and libei input emulation
  are disabled.
- `gamemode`, `lib32-gamemode` — GameMode client libraries and daemon. The
  daemon uses `basu` for sd-bus on this SysV system; no systemd unit is
  installed.
- `mangohud`, `lib32-mangohud` — Vulkan/OpenGL performance overlay.
- `nvtop` — GPU process monitor for NVIDIA, AMD, Intel and other DRM GPUs.
- `pciutils` — `lspci`, `setpci` and PCI access library.
- `mesa-utils` — `glxinfo`, `eglinfo`, `glxgears`, `vkgears` and friends.
- `glslang`, `libdecor`, `libxres`, `libxmu`, `libice`, `libsm`, `libxt`,
  `luajit`, `libxkbcommon-x11`, `xcb-util-wm` — supporting libraries for the
  gaming stack.
- `lib32-steam` — 32-bit runtime stack for Steam (glibc, X11, Mesa,
  audio, NSS; repacked from Arch multilib binaries). The 32-bit Vulkan loader
  is provided by `lib32-vulkan-icd-loader`.
- `lib32-nvidia-utils` — 32-bit NVIDIA userspace libraries matching the
  installed 615.78.08 driver.
- `steam` — Valve's Steam client. Requires an X11 display or Xwayland; a
  pure Wayland session without Xwayland cannot start the client.

Waybar and its build chain:

- `libsigc++`, `glibmm`, `atkmm`, `cairomm`, `pangomm`, `gtkmm3`
- `gtk-layer-shell`, `jsoncpp`, `fmt`, `spdlog`
- `waybar` — built with Mango workspace support, pulseaudio, PipeWire, MPRIS,
  libinput, and libudev. Tray and libnl/network modules are disabled for now.

Development:

- `cargo` — Rust toolchain 1.100.1 (`rustc`, `cargo`, `rust-std`, `rustfmt`,
  `clippy`) installed from the official static `x86_64-unknown-linux-gnu`
  release tarball. Provides and conflicts with `rust`/`rustc`; builds
  crates with the system `gcc` linker. No `rustup`, no cross targets and no
  `rust-docs`/`rust-analyzer`.

## Build

Run as a non-root user; `makepkg` refuses root.

```sh
cd <package>
makepkg -f
```

Publish `*.pkg.tar.zst`, then `lfs.db` and `lfs.files`, to the `repo` release.
Upload packages before the database.
