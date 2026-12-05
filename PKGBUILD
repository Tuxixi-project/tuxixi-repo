# Maintainer: Tuxixi Foundation <tuxixi_team@proton.me>
pkgname=tuxixi-terminal
pkgver=2.1.2
pkgrel=1
pkgdesc="A lightweight, customizable Linux terminal emulator built with Python 3, GTK4, and VTE"
arch=('any')
url="https://github.com/Tuxixi-Foundation/TUXIXI-Terminal"
license=('GPL-3.0-or-later')
depends=('python' 'python-gobject' 'gtk4' 'vte4')
provides=('tuxixi')
conflicts=('tuxixi')
source=("${pkgname}-${pkgver}.tar.gz::${url}/releases/download/v${pkgver}/tuxixi_terminal_v${pkgver}.tar.gz")
sha256sums=('6b2b5a381a7e4ce205237c342d6e851758405eecd91a965e807e3c5c65ccacae')

package() {
    local src_dir
    src_dir="$(dirname "$(find "$srcdir" -maxdepth 3 -type f -name "main.py" -print -quit)")"

    install -d "$pkgdir/usr/lib/tuxixi/bin"
    install -m644 "$src_dir"/{ui.py,terminal.py,settings.py,themes.py,updater.py,manifest.json,tuxixi-512.png} \
        "$pkgdir/usr/lib/tuxixi/"
    install -m755 "$src_dir/main.py" "$pkgdir/usr/lib/tuxixi/main.py"
    install -m755 "$src_dir/bin/"* "$pkgdir/usr/lib/tuxixi/bin/"

    install -d "$pkgdir/usr/bin"
    cat > "$pkgdir/usr/bin/tuxixi-terminal" <<'EOF'
#!/bin/sh
exec python3 /usr/lib/tuxixi/main.py "$@"
EOF
    chmod 755 "$pkgdir/usr/bin/tuxixi-terminal"

    install -Dm644 "$src_dir/tuxixi-512.png" \
        "$pkgdir/usr/share/icons/hicolor/512x512/apps/tuxixi-512.png"
    install -Dm644 "$src_dir/tuxixi-512.png" \
        "$pkgdir/usr/share/icons/hicolor/512x512/apps/org.tuxixi.Terminal.png"

    install -d "$pkgdir/usr/share/applications"
    cat > "$pkgdir/usr/share/applications/org.tuxixi.Terminal.desktop" <<EOF
[Desktop Entry]
Version=1.0
Type=Application
Name=TUXIXI Terminal
Comment=TUXIXI Terminal Emulator v${pkgver}
Exec=/usr/bin/tuxixi-terminal
Icon=tuxixi-512
Terminal=false
Categories=System;TerminalEmulator;
StartupNotify=true
StartupWMClass=org.tuxixi.Terminal
EOF
    chmod 644 "$pkgdir/usr/share/applications/org.tuxixi.Terminal.desktop"
}
