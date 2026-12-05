# TUXIXI Arch Linux Repository

Official `pacman` repository for **TUXIXI Terminal** (Arch Linux, CachyOS, EndeavourOS, Manjaro).

## Add Repository

Add the following lines to the end of `/etc/pacman.conf`:

```ini
[tuxixi]
SigLevel = Optional TrustAll
Server = https://tuxixi-foundation.github.io/tuxixi-repo/
```

## Install

```bash
sudo pacman -Sy tuxixi-terminal
```

(You can also run `sudo pacman -Sy tuxixi`.)

## Update

```bash
sudo pacman -Syu
```

## Remove

```bash
sudo pacman -R tuxixi-terminal
```
