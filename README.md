# aurforge

An unofficial pacman repository that builds selected AUR packages for x86-64-v4 using GitHub Actions.

> [!WARNING]
> This is a personal, unofficial repository. It is not affiliated with Arch Linux, CachyOS,
> or the upstream projects of the packages it contains.

## Requirements

CachyOS with a CPU that supports x86-64-v4 (AVX-512). Check with:

```shell
/lib/ld-linux-x86-64.so.2 --help | grep x86-64-v4
```

The output should show `x86-64-v4 (supported, searched)`.

## Usage

Packages in this repository are **not signed**. Use it at your own risk.

Add to `/etc/pacman.conf` (skips if already added):

```shell
grep -q '^\[aurforge\]' /etc/pacman.conf || printf '
[aurforge]
SigLevel = Optional TrustAll
Server = https://github.com/sshkgs/aurforge/releases/download/repo
' | sudo tee -a /etc/pacman.conf
```

Then install only the packages you need:

| Package | Upstream |
|---|---|
| `katemark-git` | [katemark](https://github.com/obook/katemark) |
| `kwin-effect-rounded-corners-git` | [KDE-Rounded-Corners](https://github.com/matinlotfali/KDE-Rounded-Corners) |
| `plasma6-applets-appgrid` | [plasma6-applet-appgrid](https://github.com/xarbit/plasma6-applet-appgrid) |
| `plasma6-applets-audio-visualizer` | [plasma-audio-visualizer](https://github.com/luisbocanegra/plasma-audio-visualizer) |
| `plasma6-applets-panel-colorizer` | [plasma-panel-colorizer](https://github.com/luisbocanegra/plasma-panel-colorizer) |

```shell
sudo pacman -Syu <package>
```

## License

This repository contains only the build scripts and workflow definitions used to build the packages. 
The packages themselves are the property of their respective upstream projects and are 
distributed under their own licenses. See each package's PKGBUILD and upstream repository for details.

The packages are provided "as is", without warranty of any kind. Use them at your own risk.
