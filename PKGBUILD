pkgname=libpsl
pkgver=0.21.5
pkgrel=1
pkgdesc="Public Suffix List library"
arch=('x86_64')
url="https://github.com/rockdaboot/libpsl"
license=('MIT')
depends=(
    'libidn2'
    'libunistring'
)
makedepends=(
    'meson'
    'python'
)
source=(https://github.com/rockdaboot/libpsl/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(1dcc9ceae8b128f3c0b3f654decd0e1e891afc6ff81098f227ef260449dae208)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D runtime=libidn2
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}
