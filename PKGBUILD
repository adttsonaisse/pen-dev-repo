# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
# Repack dari tarball resmi pen.dev (highagency/pen-desktop-releases). Tidak build dari source.

pkgname=pen-dev-bin
pkgver=2.0.1
pkgrel=1
pkgdesc='Pen — AI-powered design canvas (repack dari tarball resmi pen.dev)'
arch=('x86_64')
url='https://www.pen.dev'
license=('LicenseRef-Pen-EULA')
provides=('pen-dev' 'pencil-dev')
conflicts=('pen-dev' 'pen-dev-appimage' 'pencil-dev' 'pencil-dev-bin' 'pencil-dev-appimage')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'gtk3'
  'hicolor-icon-theme'
  'libcups'
  'libdrm'
  'libnotify'
  'libsecret'
  'libxss'
  'libxtst'
  'mesa'
  'nss'
  'util-linux-libs'
  'xdg-utils'
)
optdepends=(
  'libappindicator-gtk3: dukungan ikon system tray'
)
options=('!strip' '!debug')
noextract=("Pen-${pkgver}-linux-x64.tar.gz")
source=(
  "Pen-${pkgver}-linux-x64.tar.gz::https://github.com/highagency/pen-desktop-releases/releases/download/v${pkgver}/Pen-${pkgver}-linux-x64.tar.gz"
  'pen-dev.png'
  'LICENSE'
)
sha256sums=(
  '8932ffd01d466aa72d268a34c8da2fe421722bbf53b4d58eb140b0ade365d463'
  '350c8ee7d693783fc20bdf80f4dceed1ee6f4ddb67476b7f6688a3d6a3e46590'
  'a2b5bf017e7ae36e8d7d97fcf2537962e2dea8beb3990ef77427a14ff6dcab6e'
)

_tarball="Pen-${pkgver}-linux-x64.tar.gz"

package() {
  cd "$srcdir"

  install -d "$pkgdir/opt/pen-dev" "$pkgdir/usr/bin"

  # Ekstrak isi tarball langsung ke /opt/pen-dev tanpa folder root Pen-*-linux-x64/
  bsdtar -xf "$_tarball" --strip-components=1 -C "$pkgdir/opt/pen-dev"

  if [[ ! -f "$pkgdir/opt/pen-dev/pen" ]]; then
    echo 'Binary /opt/pen-dev/pen tidak ditemukan setelah ekstraksi tarball' >&2
    return 1
  fi

  # Normalisasi izin direktori & file tanpa mengikuti symlink
  find "$pkgdir/opt/pen-dev" -type d -exec chmod 755 {} +
  find "$pkgdir/opt/pen-dev" -type f -perm /111 -exec chmod a+x {} +
  find "$pkgdir/opt/pen-dev" -type f \( -name '*.so' -o -name '*.so.*' -o -name '*.node' \) -exec chmod a+x {} +
  find "$pkgdir/opt/pen-dev" ! -type l -exec chmod go-w {} +

  chmod 755 "$pkgdir/opt/pen-dev/pen"

  # Arch Linux mendukung unprivileged user namespaces secara default,
  # jadi chrome-sandbox cukup 0755 (tanpa SUID).
  if [[ -f "$pkgdir/opt/pen-dev/chrome-sandbox" ]]; then
    chmod 755 "$pkgdir/opt/pen-dev/chrome-sandbox"
  fi

  ln -sfn /opt/pen-dev/pen "$pkgdir/usr/bin/pen-dev"
  ln -sfn pen-dev "$pkgdir/usr/bin/pencil-dev"

  if [[ -f "$pkgdir/opt/pen-dev/resources/app.asar.unpacked/out/mcp-server-linux-x64" ]]; then
    chmod 755 "$pkgdir/opt/pen-dev/resources/app.asar.unpacked/out/mcp-server-linux-x64"
    ln -sfn "resources/app.asar.unpacked/out/mcp-server-linux-x64" "$pkgdir/opt/pen-dev/mcp-server"
  fi

  install -Dm644 /dev/stdin "$pkgdir/usr/share/applications/pen-dev.desktop" <<'EOF'
[Desktop Entry]
Name=Pen
Comment=Design on canvas. Land in code.
Exec=pen-dev %U
Icon=pen-dev
Terminal=false
Type=Application
Categories=Development;Graphics;
StartupWMClass=Pen
MimeType=x-scheme-handler/pencil;x-scheme-handler/pen;
EOF

  install -Dm644 "$srcdir/pen-dev.png" "$pkgdir/usr/share/icons/hicolor/256x256/apps/pen-dev.png"
  mkdir -p "$pkgdir/usr/share/pixmaps"
  ln -sfn /usr/share/icons/hicolor/256x256/apps/pen-dev.png "$pkgdir/usr/share/pixmaps/pen-dev.png"

  install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
