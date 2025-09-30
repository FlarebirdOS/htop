pkgname=htop
pkgver=3.4.1
pkgrel=1
pkgdesc="Interactive process viewer"
arch=('x86_64')
url="https://htop.dev"
license=('GPL-2.0-or-later')
depends=('libcap' 'libnl' 'ncurses')
makedepends=('lm-sensors')
options=('!emptydirs')
source=(https://github.com/htop-dev/htop/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(904f7d4580fc11cffc7e0f06895a4789e0c1c054435752c151e812fead9f6220)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --enable-affinity
        --enable-capabilities
        --enable-delayacct
        --enable-openvz
        --enable-sensors
        --enable-unicode
        --enable-vserver
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

