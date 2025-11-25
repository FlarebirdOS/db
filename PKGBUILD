pkgname=db
pkgver=6.2.32
pkgrel=1
pkgdesc="The Berkeley DB embedded database system"
arch=('x86_64')
url='https://www.oracle.com/technology/software/products/berkeley-db/index.html'
license=('AGPL-3.0-only')
depends=(
    'bash'
    'gcc-libs'
)
source=(https://download.oracle.com/berkeley-db/${pkgname}-${pkgver}.tar.gz
    db-4.8.30-tls-configure.patch)
sha256sums=(a9c5e2b004a5777aa03510cfe5cd766a4a3b777713406b02809c17c8e0e7a8fb
    3be0f53795f58508b2b1e289349c03f383c16e295e3c98155074be9fda9b4d4e)

prepare() {
    cd ${pkgname}-${pkgver}

    # fix dbstl_container build error
    patch -Np1 -i ${srcdir}/db-4.8.30-tls-configure.patch

    cd dist

    ./s_config
}

build() {
    cd ${pkgname}-${pkgver}/build_unix

    local configure_args=(
        --enable-compat185
        --enable-shared
        --enable-static
        --enable-cxx
        --enable-dbm
        --enable-stl
        ${configure_options}
    )

    export CFLAGS+=" -std=gnu99"

    ../dist/configure "${configure_args[@]}"

    make LIBSO_LIBS=-lpthread
}

package() {
    cd ${pkgname}-${pkgver}/build_unix

    make DESTDIR=${pkgdir} install

    rm -r ${pkgdir}/usr/docs
}
