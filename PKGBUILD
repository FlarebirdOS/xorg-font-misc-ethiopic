pkgname=xorg-font-misc-ethiopic
pkgver=1.0.5
pkgrel=1
pkgdesc="Xorg X11 font misc-ethiopic"
arch=('x86_64')
url="http://xorg.freedesktop.org/"
license=('MIT')
groups=('xorg-fonts' 'xorg')
depends=('xorg-mkfontscale')
makedepends=(
    'xorg-font-util'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/font/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(4749a7e6e1a1eef6c91fcc9a04e8b1c0ed027d40c1599e5a6c93270d8469b612)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install

    find ${pkgdir} -name fonts.dir -exec rm {} +
    find ${pkgdir} -name fonts.scale -exec rm {} +

}
