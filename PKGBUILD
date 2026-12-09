# Maintainer: dev-saifan
pkgname=extar-bin
pkgver=1.0.0
pkgrel=1
pkgdesc="A simple, zero-dependency wrapper around tar and zip (like ouch, in Go)"
arch=('x86_64' 'aarch64')
url="https://github.com/dev-saifan/extar"
license=('GPL3')
depends=('tar' 'zstd')
optdepends=(
    'libarchive: bsdtar support for seamless .zip handling'
    'zip: fallback .zip creation'
    'unzip: fallback .zip extraction'
)
provides=('extar')
conflicts=('extar')

source_x86_64=("${pkgname}-${pkgver}-x86_64.zip::${url}/releases/download/v${pkgver}/extar-linux-amd64.zip")
source_aarch64=("${pkgname}-${pkgver}-aarch64.zip::${url}/releases/download/v${pkgver}/extar-linux-arm64.zip")
sha256sums_x86_64=('SKIP')
sha256sums_aarch64=('SKIP')

package() {
    install -Dm755 "${srcdir}/extar" "${pkgdir}/usr/bin/extar"
}
