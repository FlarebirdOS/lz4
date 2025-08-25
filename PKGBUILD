pkgname=lz4
pkgver=1.10.0
pkgrel=1
pkgdesc="Extremely fast compression algorithm"
arch=('x86_64')
url="https://lz4.github.io/lz4"
license=('BSD-2-Clause' 'GPL-2.0-or-later')
depends=('glibc')
source=(https://github.com/lz4/lz4/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b)

build() {
    cd ${pkgname}-${pkgver}

    make CC="${CHOST}-gcc" BUILD_STATIC=no PREFIX=/usr
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} BUILD_STATIC=no PREFIX=/usr LIBDIR=/usr/lib64 install
}
