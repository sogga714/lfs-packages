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

Core / shell:

- `lfs-base` — meta package providing untracked LFS base versions.
- `htop` — process viewer.
- `btop` — resource monitor with GPU support.
- `fastfetch` — system information tool.
- `fetch` — animated 3D terminal fetch; uses fastfetch logos.
- `pacman-contrib` — `paccache`, `checkupdates`, `pactree`.
- `wl-clipboard`, `cliphist-bin`, `grim`, `slurp`, `fnott`, `playerctl`,
  `wlr-randr`, `yambar` — Wayland desktop utilities.
- `prismlauncher-bin` — Prism Launcher for Minecraft (self-contained Qt6
  portable bundle; provides `prismlauncher`).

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
