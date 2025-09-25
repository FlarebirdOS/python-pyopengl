pkgname=python-pyopengl
pkgver=3.1.10
pkgrel=1
pkgdesc="The cross platform Python binding to OpenGL and related APIs"
arch=('x86_64')
url="http://pyopengl.sourceforge.net/"
license=('BSD-3-Clause')
depends=(
    'python'
    'freeglut'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/mcfletch/pyopengl/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(c62c09db3c340647f409df31d06a1b03431a2bf9e3ea6e6c5dd570aa046a5ee6)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
