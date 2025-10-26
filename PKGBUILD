pkgname=(
    libcap-ng
    python-capng
)
pkgbase=libcap-ng
pkgver=0.8.5
pkgrel=1
pkgdesc="A library for Linux that makes using posix capabilities easy"
arch=('x86_64')
url="https://people.redhat.com/sgrubb/libcap-ng/"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=('glibc')
makedepends=(
    'python'
    'swig'
)
source=(https://github.com/stevegrubb/libcap-ng/archive/v${pkgver}/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(e4be07fdd234f10b866433f224d183626003c65634ed0552b02e654a380244c2)

prepare() {
    cd ${pkgbase}-${pkgver}

    # make stupid autotools happy -_-
    touch NEWS
    autoreconf -fiv
}

build() {
    cd ${pkgbase}-${pkgver}

    local configure_args=(
        --enable-static=no
        --with-python3
        --without-python
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package_libcap-ng() {
    cd ${pkgbase}-${pkgver}

    make DESTDIR=${pkgdir} install

    _pick python-capng ${pkgdir}/usr/lib64/python*
}

package_python-capng() {
    pkgdesc+=" (Python bindings)"
    depends+=(
        'libcap-ng'
        'python'
    )

    mv -v python-capng/* ${pkgdir}
}
