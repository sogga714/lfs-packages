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
pacman -S htop
```

The database and packages live in the `repo` GitHub Release. The git tree only
contains PKGBUILDs and helper files.

## Packages

- `lfs-base` — meta package that provides the untracked LFS base versions
  (glibc, gcc-libs, ncurses, bash, openssl, ...) so dependencies resolve.
- `htop` — interactive process viewer.

## Build

Run as a non-root user; `makepkg` refuses root.

```sh
cd htop
makepkg -f
```

Publish `*.pkg.tar.zst`, then `lfs.db` and `lfs.files`, to the `repo` release.
Upload packages before the database.
