# TUXIXI Linux Package Repository

Official **GPG-signed** package repository for **TUXIXI Terminal** supporting **Arch Linux (`pacman`)**, **Debian / Ubuntu (`apt` & `.deb`)**, and **Fedora (`dnf` & `.rpm`)**.

- **GPG Key Fingerprint:** `6837F2E5B5B8A494F8BD6432ED66FD53AD903375`
- **Public Key (ASCII):** `https://tuxixi-project.github.io/tuxixi-repo/tuxixi.asc`
- **Public Key (Keyring):** `https://tuxixi-project.github.io/tuxixi-repo/tuxixi.gpg`

---

## Arch Linux / CachyOS / EndeavourOS / Manjaro (`pacman`)

### 1. Import and trust the GPG key (once)
```bash
curl -fsSL https://tuxixi-project.github.io/tuxixi-repo/tuxixi.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key 6837F2E5B5B8A494F8BD6432ED66FD53AD903375
```

### 2. Add the repository (once)
```bash
sudo tee -a /etc/pacman.conf <<'EOF'

[tuxixi]
SigLevel = Required DatabaseRequired
Server = https://tuxixi-project.github.io/tuxixi-repo/
EOF
```

### 3. Install
```bash
sudo pacman -Sy tuxixi-terminal
```
*(Or `sudo pacman -Sy tuxixi` · Update: `sudo pacman -Syu` · Remove: `sudo pacman -R tuxixi-terminal`)*

---

## Debian / Ubuntu / Linux Mint / Pop!_OS (`apt` & `.deb`)

### 1. Import the GPG key and add the repository (once)
```bash
sudo mkdir -p /usr/share/keyrings
curl -fsSL https://tuxixi-project.github.io/tuxixi-repo/tuxixi.gpg | sudo tee /usr/share/keyrings/tuxixi.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/tuxixi.gpg] https://tuxixi-project.github.io/tuxixi-repo/apt/ ./" | sudo tee /etc/apt/sources.list.d/tuxixi.list
```

### 2. Install
```bash
sudo apt update && sudo apt install tuxixi-terminal
```
*(Update: `sudo apt update && sudo apt upgrade` · Remove: `sudo apt remove tuxixi-terminal`)*

---

## Fedora / Nobara / RHEL-based (`dnf` & `.rpm`)

### 1. Add the repository (once)
```bash
sudo tee /etc/yum.repos.d/tuxixi.repo <<'EOF'
[tuxixi]
name=TUXIXI Terminal Repository
baseurl=https://tuxixi-project.github.io/tuxixi-repo/rpm/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://tuxixi-project.github.io/tuxixi-repo/tuxixi.asc
EOF
```

### 2. Install
```bash
sudo dnf install tuxixi-terminal
```
*(Update: `sudo dnf upgrade` · Remove: `sudo dnf remove tuxixi-terminal`)*

---

## Migrating Existing Users to GPG Verification

If you added this repository before GPG signing was enabled:

- **Arch Linux (required before `pacman -Syu`):** Run the two `pacman-key` commands in the Arch section above once, and optionally change `SigLevel` in `/etc/pacman.conf` to `Required DatabaseRequired`.
- **Debian / Ubuntu (recommended):** Re-run the Debian / Ubuntu commands above to replace `[trusted=yes]` with `[signed-by=/usr/share/keyrings/tuxixi.gpg]`.
- **Fedora (recommended):** Re-run the Fedora `tuxixi.repo` command above to switch from `gpgcheck=0` to `gpgcheck=1` and `repo_gpgcheck=1`.

---

## Links

- Main Repository: https://github.com/Tuxixi-Foundation/TUXIXI-Terminal
- Website: https://tuxixi.com.tr
- Email: tuxixi_team@proton.me
