# TUXIXI Arch Linux Repository

Official `pacman` repository for **TUXIXI Terminal** on Arch Linux and Arch-based distributions (CachyOS, EndeavourOS, Manjaro, Garuda, etc.).

## Quick Setup

### 1. Add the Repository

Run this command once to add `[tuxixi]` to `/etc/pacman.conf`:

```bash
sudo tee -a /etc/pacman.conf <<'EOF'

[tuxixi]
SigLevel = Optional TrustAll
Server = https://tuxixi-project.github.io/tuxixi-repo/
EOF
```

<details>
<summary>Or add it manually to <code>/etc/pacman.conf</code></summary>

```ini
[tuxixi]
SigLevel = Optional TrustAll
Server = https://tuxixi-project.github.io/tuxixi-repo/
```

</details>

### 2. Install TUXIXI Terminal

```bash
sudo pacman -Sy tuxixi-terminal
```

*(You can also run `sudo pacman -Sy tuxixi`.)*

## Usage

- **Launch:** open **TUXIXI Terminal** from your application menu or run `tuxixi-terminal`
- **Update:** `sudo pacman -Syu`
- **Remove:** `sudo pacman -R tuxixi-terminal`

## Direct Install (Without Adding Repo)

If you prefer not to edit `/etc/pacman.conf`, you can install the package directly:

```bash
sudo pacman -U https://tuxixi-project.github.io/tuxixi-repo/tuxixi-terminal-2.1.2-1-any.pkg.tar.zst
```

## Links

- Main Repository: https://github.com/Tuxixi-Foundation/TUXIXI-Terminal
- Website: https://tuxixi.com.tr
- Email: tuxixi_team@proton.me
