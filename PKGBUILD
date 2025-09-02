pkgname=python-lxml
pkgver=6.0.1
pkgrel=1
pkgdesc="Python3 binding for the libxml2 and libxslt libraries"
arch=('x86_64')
url="https://lxml.de"
license=(
    'BSD-3-Clause'
    'MIT-CMU'
    'MIT'
)
depends=(
    'python'
    'libxslt'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/lxml/lxml/releases/download/${pkgname#*-}-${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(2b3a882ebf27dd026df3801a87cf49ff791336e0f94b0fad195db77e01240690)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
