pkgname=python-lxml
pkgver=6.0.2
pkgrel=2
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
sha256sums=(cd79f3367bd74b317dda655dc8fcfa304d9eb6e4fb06b7168c5cf27f96e0cd62)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
