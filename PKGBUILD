# Maintainer: Phil Lui <phillui37@gmail.com>
pkgname=keel-bin
pkgver=1.3.0
pkgrel=1
pkgdesc="GC-first, 5-axis orthogonal programming language with a zero-OCaml self-hosted compiler (prebuilt binary)"
arch=('x86_64')
url="https://keellang.github.io"
license=('LicenseRef-MITNC-1.0')
depends=('glibc' 'clang')
optdepends=(
  'z3: SMT optimization and contract verification'
  'nodejs: WebAssembly target execution'
)
provides=('keel')
conflicts=('keel')
options=('!strip' '!debug')
source=("keel-${pkgver}-x86_64-unknown-linux-gnu.tar.gz::https://github.com/keellang/keel/releases/download/v${pkgver}/keel-${pkgver}-x86_64-unknown-linux-gnu.tar.gz")
sha256sums=('eddbaff976634dfd53eb449c67ade00af591912700b467c62178b7c7e5ebc8a7')

package() {
  local _root="${srcdir}/keel-${pkgver}-x86_64-unknown-linux-gnu"

  install -dm755 "${pkgdir}/usr/lib/keel"
  cp -a "${_root}/bin" "${_root}/runtime" "${_root}/std" "${pkgdir}/usr/lib/keel/"
  chmod 755 "${pkgdir}/usr/lib/keel/bin/keel"

  install -dm755 "${pkgdir}/usr/bin"
  cat > "${pkgdir}/usr/bin/keel" <<'EOF'
#!/bin/sh
exec /usr/lib/keel/bin/keel "$@"
EOF
  chmod 755 "${pkgdir}/usr/bin/keel"

  install -Dm644 "${_root}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${_root}/README.md" "${pkgdir}/usr/share/doc/${pkgname}/README.md"
  install -Dm644 "${_root}/CHANGELOG.md" "${pkgdir}/usr/share/doc/${pkgname}/CHANGELOG.md"
}
