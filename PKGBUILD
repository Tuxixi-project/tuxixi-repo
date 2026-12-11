# Maintainer: Tuxixi Foundation <tuxixi_team@proton.me>
pkgname=tuxixi-terminal
pkgver=2.2.0
pkgrel=4
_commit=f54444021309360b120cc4625d23b8c6fd95de1f
pkgdesc="A customizable Linux terminal emulator built with Python 3, GTK4, and VTE"
arch=('any')
url="https://github.com/Tuxixi-Foundation/TUXIXI-Terminal"
license=('GPL-3.0-or-later')
depends=('python' 'python-gobject' 'gtk4' 'vte4')
provides=('tuxixi')
conflicts=('tuxixi')
source=("${pkgname}-${pkgver}-${pkgrel}.tar.gz::${url}/archive/${_commit}.tar.gz")
sha256sums=('5df7c8eb7c53d2ad803d2d5e36206c2d43c6f9bf67f28ad74fb5175d0526c885')

package() {
    local src_dir
    src_dir="$(dirname "$(find "$srcdir" -maxdepth 3 -type f -name "main.py" -print -quit)")"

    install -d "$pkgdir/usr/lib/tuxixi/bin"
    install -m644 "$src_dir"/{ui.py,terminal.py,settings.py,themes.py,updater.py,manifest.json} \
        "$pkgdir/usr/lib/tuxixi/"
    install -m755 "$src_dir/main.py" "$pkgdir/usr/lib/tuxixi/main.py"
    install -m755 "$src_dir/bin/"* "$pkgdir/usr/lib/tuxixi/bin/"

    install -d "$pkgdir/usr/bin"
    cat > "$pkgdir/usr/bin/tuxixi-terminal" <<'EOF'
#!/bin/sh
exec python3 /usr/lib/tuxixi/main.py "$@"
EOF
    chmod 755 "$pkgdir/usr/bin/tuxixi-terminal"

    local icon_name="tuxixi"
    if [ -f "$src_dir/tuxixi.svg" ]; then
        install -m644 "$src_dir/tuxixi.svg" "$pkgdir/usr/lib/tuxixi/tuxixi.svg"
        install -Dm644 "$src_dir/tuxixi.svg" \
            "$pkgdir/usr/share/icons/hicolor/scalable/apps/tuxixi.svg"
        install -Dm644 "$src_dir/tuxixi.svg" \
            "$pkgdir/usr/share/icons/hicolor/scalable/apps/org.tuxixi.Terminal.svg"
    elif [ -f "$src_dir/tuxixi-512.png" ]; then
        icon_name="tuxixi-512"
        install -m644 "$src_dir/tuxixi-512.png" "$pkgdir/usr/lib/tuxixi/tuxixi-512.png"
        install -Dm644 "$src_dir/tuxixi-512.png" \
            "$pkgdir/usr/share/icons/hicolor/512x512/apps/tuxixi-512.png"
        install -Dm644 "$src_dir/tuxixi-512.png" \
            "$pkgdir/usr/share/icons/hicolor/512x512/apps/org.tuxixi.Terminal.png"
    fi

    install -d "$pkgdir/usr/share/applications"
    cat > "$pkgdir/usr/share/applications/org.tuxixi.Terminal.desktop" <<EOF
[Desktop Entry]
Version=1.0
Type=Application
Name=TUXIXI Terminal
Comment=TUXIXI Terminal Emulator v${pkgver}
Exec=/usr/bin/tuxixi-terminal
Icon=${icon_name}
Terminal=false
Categories=System;TerminalEmulator;
StartupNotify=true
StartupWMClass=org.tuxixi.Terminal
EOF
    chmod 644 "$pkgdir/usr/share/applications/org.tuxixi.Terminal.desktop"
}
