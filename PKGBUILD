# Maintainer: Jan Alexander Steffens (heftig) <heftig@archlinux.org>
# Contributor: Jan de Groot <jgc@archlinux.org>

pkgbase=libsoup
pkgname=(
  libsoup
  libsoup-docs
)
pkgver=2.74.3
pkgrel=5
pkgdesc="HTTP client/server library for GNOME"
url="https://wiki.gnome.org/Projects/libsoup"
arch=(x86_64)
license=(LGPL-2.0-or-later)
depends=(
  brotli
  glib-networking
  glib2
  glibc
  krb5
  libpsl
  libsysprof-capture
  libxml2
  sqlite
  zlib
)
makedepends=(
  git
  glib2-devel
  gobject-introspection
  gtk-doc
  meson
  samba
  vala
)
checkdepends=(
  apache
  php-apache
)
source=(
  "git+https://gitlab.gnome.org/GNOME/libsoup.git#tag=$pkgver"
  0001-Disable-flaky-test.patch
  0002-Don-t-use-RFC-2069-Digest-with-httpd-2.4.69-and-later.patch
)
b2sums=('9f2a278482af7ab851aa08b69f59bdd9de8187cac8cb2ac0d904ff087155afaadab253842d7c48fd8e162b3cba742565226e3ec390e671dc7921075fc089949d'
        'b468451f6e411c3a4e0b03b593ea8498f74d73bca6ee679baa6c81c45de0773ddc5d627000dcc3738c9ae4ba59cad36c63ca074c6f4bfb7c3574cda3452a670e'
        '400fa2c36332fb0501c95e8d1ad029a9a088516e3bae4641a3a5cab710a5d246dac247ac5324bb9c8b6544316ab711c23e1835f595dec6c51ce6721467c87590')

prepare() {
  cd libsoup

  # Update to branch HEAD for CVE fixes
  # https://gitlab.archlinux.org/archlinux/packaging/packages/libsoup/-/issues/1
  git cherry-pick -n 2.74.3..5739a090529209c2afc13f482256573bcd9ce940

  # https://gitlab.gnome.org/GNOME/libsoup/-/issues/120
  git apply -3 ../0001-Disable-flaky-test.patch

  # Backport upstream fix for httpd 2.4.69+ rejecting AuthDigestQop none
  git apply -3 ../0002-Don-t-use-RFC-2069-Digest-with-httpd-2.4.69-and-later.patch
}

build() {
  local meson_options=(
    -D gtk_doc=true
  )

  arch-meson libsoup build "${meson_options[@]}"
  meson compile -C build
}

check() {
  meson test -C build --print-errorlogs
}

package_libsoup() {
  depends+=(
    libbrotlidec.so
    libgssapi_krb5.so
    libg{lib,object,io}-2.0.so
    libpsl.so
  )
  optdepends=('samba: Windows Domain SSO')
  provides+=(libsoup{,-gnome}-2.4.so)

  meson install -C build --destdir "$pkgdir"

  mkdir -p doc/usr/share
  mv {"$pkgdir",doc}/usr/share/gtk-doc
}

package_libsoup-docs() {
  pkgdesc+=" (documentation)"
  depends=()

  mv doc/* "$pkgdir"
}

# vim:set sw=2 sts=-1 et:
