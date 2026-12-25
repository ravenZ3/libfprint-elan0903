# libfprint with the elanpress driver (libfprint MR 654) on the Elan 04f3:0903.
# Based on Arch's libfprint PKGBUILD. No introspection data or API docs.
pkgname=libfprint-elan0903
pkgver=1.94.100.r45.g18d72450
pkgrel=1
pkgdesc="Library for fingerprint readers, with a press driver for the Elan 04f3:0903"
url="https://fprint.freedesktop.org/"
arch=(x86_64)
license=(LGPL-2.1-or-later)
depends=(libgcc glib2 glibc libgudev libgusb openssl pixman)
makedepends=(git glib2-devel meson systemd)
provides=(libfprint=1.94.100 libfprint-2.so)
conflicts=(libfprint)
options=(!debug)
source=("libfprint::git+https://github.com/ravenZ3/libfprint-elan0903.git#commit=18d72450578ba5dfae68d086da4d484d3eb8ef20")
b2sums=(SKIP)

build() {
  meson setup libfprint build --prefix=/usr --libdir=lib --libexecdir=lib \
    --sbindir=bin --buildtype=plain --wrap-mode=nodownload -Db_pie=true \
    -Ddrivers=default -Dintrospection=false -Ddoc=false -Dinstalled-tests=false
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package() {
  meson install -C build --destdir "$pkgdir"
}
