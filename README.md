# TUXIXI Linux Package Repository

Official package repository for **TUXIXI Terminal** supporting **Arch Linux (`pacman`)**, **Debian / Ubuntu (`apt` & `.deb`)**, and **Fedora (`dnf` & `.rpm`)**.

---

## Arch Linux / CachyOS / EndeavourOS / Manjaro (`pacman`)

### 1. Add the repository (once)
```bash
sudo tee -a /etc/pacman.conf <<'EOF'

[tuxixi]
SigLevel = Optional TrustAll
Server = https://tuxixi-project.github.io/tuxixi-repo/
EOF
```

### 2. Install
```bash
sudo pacman -Sy tuxixi-terminal
```
*(Or `sudo pacman -Sy tuxixi` · Update: `sudo pacman -Syu` · Remove: `sudo pacman -R tuxixi-terminal`)*

**Direct install (without editing `pacman.conf`):**
```bash
sudo pacman -U https://tuxixi-project.github.io/tuxixi-repo/tuxixi-terminal-2.1.2-1-any.pkg.tar.zst
```

---

## Debian / Ubuntu / Linux Mint / Pop!_OS (`apt` & `.deb`)

### 1. Add the repository (once)
```bash
echo "deb [trusted=yes] https://tuxixi-project.github.io/tuxixi-repo/apt/ ./" | sudo tee /etc/apt/sources.list.d/tuxixi.list
```

### 2. Install
```bash
sudo apt update && sudo apt install tuxixi-terminal
```
*(Update: `sudo apt update && sudo apt upgrade` · Remove: `sudo apt remove tuxixi-terminal`)*

**Direct `.deb` download & install:**
```bash
curl -fSLO https://tuxixi-project.github.io/tuxixi-repo/apt/tuxixi-terminal_2.1.2_all.deb
sudo apt install ./tuxixi-terminal_2.1.2_all.deb
```

---

## Fedora / Nobara / RHEL-based (`dnf` & `.rpm`)

### 1. Add the repository (once)
```bash
sudo tee /etc/yum.repos.d/tuxixi.repo <<'EOF'
[tuxixi]
name=TUXIXI Terminal Repository
baseurl=https://tuxixi-project.github.io/tuxixi-repo/rpm/
enabled=1
gpgcheck=0
EOF
```

### 2. Install
```bash
sudo dnf install tuxixi-terminal
```
*(Update: `sudo dnf upgrade` · Remove: `sudo dnf remove tuxixi-terminal`)*

**Direct `.rpm` install:**
```bash
sudo dnf install https://tuxixi-project.github.io/tuxixi-repo/rpm/tuxixi-terminal-2.1.2-1.noarch.rpm
```

---

## Links

- Main Repository: https://github.com/Tuxixi-Foundation/TUXIXI-Terminal
- Website: https://tuxixi.com.tr
- Email: tuxixi_team@proton.me
