# ncursys

[![Build](https://github.com/JimiGR1/ncursys/actions/workflows/build.yml/badge.svg)](https://github.com/JimiGR1/ncursys/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/JimiGR1/ncursys)](https://github.com/JimiGR1/ncursys/releases/latest)
[![License: GPL-3.0-or-later](https://img.shields.io/github/license/JimiGR1/ncursys)](LICENSE)
[![Packaging status](https://repology.org/badge/tiny-repos/ncursys.svg)](https://repology.org/project/ncursys/versions)
[![deb-get](https://img.shields.io/badge/deb--get-available-blue)](https://github.com/wimpysworld/deb-get)

An interactive terminal disk usage viewer with a navigable tree, written in C with ncurses.

![ncursys demo](docs/demo.gif)

ncursys scans a directory and shows it as a tree that you can expand and
collapse in place, so you can follow several branches at once and see
exactly where your space went.

## Features

- **Expandable tree view**: open and close directories in place, without
  losing sight of the rest of the hierarchy
- **Live updates while scanning**: the scan runs in the background and the
  tree refreshes as it goes, so you can start exploring before it finishes
- **Parent-relative percentages** with a bar for every entry
- **Per-directory counts** of items, subdirectories and files
- **Accurate sizes**: allocated blocks are counted like `du`, directories
  included, and hard links are counted only once
- **Multithreaded scanning**: uses CPU count + 2 worker threads by default
- **`-x` / `--one-file-system`** to stay on one filesystem, like `du -x`

### How it compares

| Tool       | Interactive | Tree expands in place | % of parent | File/dir counts |
|------------|:-----------:|:---------------------:|:-----------:|:---------------:|
| **ncursys**| yes         | yes                   | yes         | yes             |
| ncdu / gdu | yes         | no (one level at a time) | yes      | partial         |
| dust       | no          | static output         | yes         | no              |

## Installation

### Gentoo

Available in the [GURU](https://github.com/gentoo/guru) overlay:

    sudo eselect repository enable guru
    sudo emerge --sync guru
    sudo emerge app-misc/ncursys

### Debian / Ubuntu

A prebuilt `.deb` package (amd64) is attached to the
[latest release](https://github.com/JimiGR1/ncursys/releases/latest).
Download it from there, or from the command line, and install it with apt:

    wget https://github.com/JimiGR1/ncursys/releases/download/v2.0.0/ncursys_2.0.0-1_amd64.deb
    sudo apt install ./ncursys_2.0.0-1_amd64.deb

Or install it with [deb-get](https://github.com/wimpysworld/deb-get), which
also keeps it up to date (`deb-get upgrade`):

    deb-get install ncursys
	
### macOS / Homebrew

Available from the JimiGR1/tap Homebrew tap (works on macOS and on Linux with Homebrew):

	brew install jimigr1/tap/ncursys
	
### From source

See [Building from source](#building-from-source) below.

## Building from source

### Dependencies

- [GLib](https://gitlab.gnome.org/GNOME/glib) 2.x
- ncurses, wide-character build (`ncursesw`)
- A C compiler (gcc or clang)
- [Meson](https://mesonbuild.com) and Ninja
- pkg-config

**Debian / Ubuntu:**

    sudo apt install build-essential meson ninja-build pkgconf libglib2.0-dev libncurses-dev

**Fedora:**

    sudo dnf install gcc meson ninja-build pkgconf-pkg-config glib2-devel ncurses-devel

**Arch Linux:**

    sudo pacman -S base-devel meson ninja pkgconf glib2 ncurses

**Gentoo:**

    sudo emerge dev-libs/glib sys-libs/ncurses dev-build/meson virtual/pkgconfig
	
**macOS (Homebrew):**

	brew install meson ninja pkgconf glib ncurses
	export PKG_CONFIG_PATH="$(brew --prefix ncurses)/lib/pkgconfig:$PKG_CONFIG_PATH"

Homebrew's ncurses is needed because the ncurses that ships with macOS does not provide ncursesw for pkg-config.

### Build and install

    meson setup build
    meson compile -C build
    sudo meson install -C build

This installs `ncursys` to `/usr/local/bin` by default. To install
somewhere else, pass a prefix to the setup step, for example
`meson setup build --prefix=/usr`.

A plain `Makefile` is also included for quick builds (`make`), but Meson is
the recommended build system.

## Usage

    ncursys <path> [--threads=N] [-x | --one-file-system]

| Argument                  | Required | Description                                          |
|---------------------------|----------|------------------------------------------------------|
| `<path>`                  | Yes      | Directory to scan.                                   |
| `--threads=N`             | No       | Number of worker threads (default: CPU count + 2).   |
| `-x`, `--one-file-system` | No       | Skip directories on other filesystems, like `du -x`. |

### Keys

| Key       | Action                       |
|-----------|------------------------------|
| `↑` / `↓` | Move up / down               |
| `Enter`   | Expand / collapse directory  |
| `q`       | Quit                         |

### Examples

Scan the whole system:

    sudo ncursys /

Scan only the root filesystem (skips `/proc`, `/sys` and other mounts):

    sudo ncursys -x /

Scan a home directory with 8 threads:

    ncursys /home/user --threads=8

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) for the full text.

## Author

Dimitris Trivizakis, dim.trivizakis@yandex.com