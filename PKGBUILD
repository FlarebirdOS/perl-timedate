pkgname=perl-timedate
pkgver=2.33
pkgrel=1
pkgdesc="Date formating subroutines"
arch=('x86_64')
license=('PerlArtistic')
url="https://search.cpan.org/dist/TimeDate/"
depends=('perl')
options=('!emptydirs')
source=(https://www.cpan.org/authors/id/A/AT/ATOOMIC/TimeDate-${pkgver}.tar.gz)
sha256sums=(c0b69c4b039de6f501b0d9f13ec58c86b040c1f7e9b27ef249651c143d605eb2)

build() {
    cd TimeDate-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd TimeDate-${pkgver}

    make DESTDIR=${pkgdir} install
}
