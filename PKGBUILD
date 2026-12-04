# Maintainer: kafudz <kafudzsocial@gmail.com>

# Colour variants to install, any of:
# default purple pink red orange yellow green teal grey (or: all)
_themes=(default orange)

pkgname=fluent-gtk-theme-kafudz-git
_pkgname=Fluent-gtk-theme
pkgver=r0.g0000000
pkgrel=1
pkgdesc="Fluent design GTK theme (kafudz fork, git version)"
arch=('any')
url="https://github.com/kafudz/Fluent-gtk-theme"
license=('GPL-3.0-or-later')
depends=('gtk3' 'gnome-themes-extra' 'gtk-engine-murrine')
makedepends=('git' 'sassc')
provides=('fluent-gtk-theme')
conflicts=('fluent-gtk-theme')
options=('!strip')
source=("git+$url.git")
sha256sums=('SKIP')

pkgver() {
  cd "$_pkgname"
  printf 'r%s.g%s' "$(git rev-list --count HEAD)" "$(git rev-parse --short HEAD)"
}

package() {
  cd "$_pkgname"
  install -dm755 "$pkgdir/usr/share/themes"
  ./install.sh --dest "$pkgdir/usr/share/themes" --theme "${_themes[@]}"
  install -Dm644 COPYING "$pkgdir/usr/share/licenses/$pkgname/COPYING"
}
