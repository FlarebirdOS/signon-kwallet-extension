pkgname=signon-kwallet-extension
pkgver=25.08.2
pkgrel=1
pkgdesc="KWallet integration for signon framework"
arch=('x86_64')
url="https://www.kde.org"
license=('LGPL-2.0-or-later')
groups=('kde-applications' 'kde-network')
depends=(
    'gcc-libs'
    'glibc'
    'kwallet'
    'qt6-qtbase'
    'signond'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(6a602e12cddfb9266a38b5480faca8e4b78992b8404aa2c8b29b06979aa6e75c)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D QT_MAJOR_VERSION=6
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}

