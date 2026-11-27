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
pacman -S wl-clipboard grim slurp fnott playerctl wlr-randr yambar
```

The database and packages live in the `repo` GitHub Release. The git tree only
contains PKGBUILDs and helper files.

## Packages

- `lfs-base` — meta package providing untracked LFS base versions so
  dependencies resolve. Includes pacman, glibc, gcc-libs, ncurses, wayland,
  cairo, pango, fcft, tllist, libyaml, dbus, glib2, fontconfig, and friends.
- `htop` — interactive process viewer.
- `wl-clipboard` — `wl-copy` / `wl-paste`.
- `cliphist-bin` — clipboard history (prebuilt static binary).
- `grim` — screenshots.
- `slurp` — region selection.
- `fnott` — lightweight notification daemon.
- `playerctl` — MPRIS media control and `playerctld`.
- `wlr-randr` — output configuration for wlroots compositors.
- `yambar` — lightweight status bar.
- `pacman-contrib` — `paccache`, `checkupdates`, `pactree`, and friends.

## Build

Run as a non-root user; `makepkg` refuses root.

```sh
cd <package>
makepkg -f
```

Publish `*.pkg.tar.zst`, then `lfs.db` and `lfs.files`, to the `repo` release.
Upload packages before the database.
