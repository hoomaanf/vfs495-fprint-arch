# Maintainer: hoomaanf <hoomaanfelfeli@gmail.com>
#
# Arch port of the Debian packaging in https://github.com/saifulmd0/vfs495-linux (MIT).
# HP's proprietary Validity driver is NOT in this repository: it is downloaded from HP at
# build time, checked against a pinned hash and patched locally. Do not publish the built
# *.pkg.tar.zst, because it contains HP's (patched) binary.

pkgname=vfs495-fprint
pkgver=0.1.5
pkgrel=1
_commit=18a2f4d3e372d0e545068e59063f4b395aee964b
pkgdesc='Fingerprint login (fprintd) for the Validity VFS495 (138a:003f) swipe reader in older HP laptops'
arch=('x86_64')
url='https://github.com/saifulmd0/vfs495-linux'
license=('MIT' 'LicenseRef-HP-proprietary')   # MIT: upstream code; HP: Validity binary built in
depends=('fprintd' 'libfprint' 'gdb' 'python' 'python-dbus' 'python-gobject' 'libusb-compat')
makedepends=('git' 'gcc' '7zip')
options=('!strip' '!debug')                   # never touch the patched HP binary
install="$pkgname.install"
noextract=('sp84530.tar')
source=("$pkgname::git+$url.git#commit=$_commit"
        'sp84530.tar::https://ftp.hp.com/pub/softpaq/sp84501-85000/sp84530.tar'
        'vfs495-bridge.service'
        'fprintd-vfs495.conf')
# sp84530.tar: sha256 of the file downloaded from HP on 2026-12-05 (upstream pins md5
# 9877c69c4f4b57a00f9e4afbcd9baacc; `md5sum sp84530.tar` should print the same value).
sha256sums=('SKIP'
            'dc9128f965532dd0140d9bcf662ef7a4180ba5fd182c5f8056119c0e967c0364'
            'c2d80fa34af9b596c4507b7cba0849007f0c80bff762fcebdeda78e8772d1630'
            '84ae7bacb55a8aeb7a5bdfadcc1dba962f4a4e501445f6e4051f471823386ad6')

prepare() {
  cd "$srcdir/$pkgname/packaging/vfs495-fprint/usr/lib/vfs495-fprint"
  # upstream keeps the HP binary in /var/lib; here it lives inside the package
  sed -i 's|^HP = "/var/lib/vfs495-fprint"|HP = "/usr/lib/vfs495-fprint/hp"|' capture.py
  sed -i 's|/var/lib/vfs495-fprint/validity-sensor-unlocked|/usr/lib/vfs495-fprint/hp/validity-sensor-unlocked|' match.py
  grep -q '/usr/lib/vfs495-fprint/hp' capture.py || { echo 'capture.py patch failed'; return 1; }
  grep -q '/usr/lib/vfs495-fprint/hp' match.py   || { echo 'match.py patch failed'; return 1; }
  if grep -q '/var/lib/vfs495-fprint' bridge.py capture.py match.py harvest_assembled.py; then echo 'leftover /var/lib path'; return 1; fi
}

build() {
  cd "$srcdir"
  rm -rf hp && mkdir -p hp/rpm hp/lib
  bsdtar -xf sp84530.tar -C hp
  cd hp/rpm
  7z x -y ../SP84530/Validity-Sensor-Setup-4.5-136.0.x86_64.rpm >/dev/null
  7z x -y ./*.cpio >/dev/null
  cd ..

  # 5-byte patch: skip the gate in main() (VA 0x44122d -> jmp 0x4412b4) so the diagnostic
  # commands used by the capture path run. Aborts if the binary is not Validity 4.5-136.
  python - rpm/usr/sbin/validity-sensor validity-sensor-unlocked <<'PY'
import sys
src, dst = sys.argv[1], sys.argv[2]
d = bytearray(open(src, 'rb').read())
off = 0x44122d - 0x400000
assert d[off:off+4] == bytes.fromhex('488b7b08'), 'unexpected binary (need Validity 4.5-136)'
d[off:off+5] = b'\xe9' + (0x4412b4 - (0x44122d + 5)).to_bytes(4, 'little', signed=True)
open(dst, 'wb').write(d)
PY

  # the HP binary links OpenSSL 0.9.8 but never calls it (crypto is static): empty stubs
  local stub="$srcdir/$pkgname/packaging/vfs495-fprint/usr/lib/vfs495-fprint/stub.c"
  gcc -shared -fPIC -Wl,-soname,libssl.so.0.9.8    -o lib/libssl.so.0.9.8    "$stub"
  gcc -shared -fPIC -Wl,-soname,libcrypto.so.0.9.8 -o lib/libcrypto.so.0.9.8 "$stub"
}

package() {
  local up="$srcdir/$pkgname/packaging/vfs495-fprint"
  local lib="$pkgdir/usr/lib/vfs495-fprint"

  # HP binary (patched) + shim libraries: root-owned, never writable by users
  install -Dm755 "$srcdir/hp/validity-sensor-unlocked" "$lib/hp/validity-sensor-unlocked"
  install -Dm755 "$srcdir/hp/lib/libssl.so.0.9.8"      "$lib/hp/lib/libssl.so.0.9.8"
  install -Dm755 "$srcdir/hp/lib/libcrypto.so.0.9.8"   "$lib/hp/lib/libcrypto.so.0.9.8"
  find "$srcdir/hp/rpm" -name 'HPUsbVFS495.img' -exec install -Dm644 {} "$lib/hp/HPUsbVFS495.img" \;

  # upstream scripts
  install -Dm755 "$up/usr/lib/vfs495-fprint/bridge.py"  "$lib/bridge.py"
  install -Dm755 "$up/usr/lib/vfs495-fprint/capture.py" "$lib/capture.py"
  install -Dm755 "$up/usr/lib/vfs495-fprint/match.py"   "$lib/match.py"
  install -Dm644 "$up/usr/lib/vfs495-fprint/harvest_assembled.py" "$lib/harvest_assembled.py"
  install -Dm755 "$up/usr/bin/vfs495-capture" "$pkgdir/usr/bin/vfs495-capture"
  install -Dm755 "$up/usr/bin/vfs495-match"   "$pkgdir/usr/bin/vfs495-match"

  # systemd: bridge service + fprintd drop-in (virtual image device)
  install -Dm644 "$srcdir/vfs495-bridge.service" "$pkgdir/usr/lib/systemd/system/vfs495-bridge.service"
  install -Dm644 "$srcdir/fprintd-vfs495.conf"   "$pkgdir/usr/lib/systemd/system/fprintd.service.d/vfs495.conf"

  # Deliberately NOT installed: upstream's udev "uaccess" rule (it would give every process
  # of the logged-in user raw USB access to the sensor) and its pam-auth-update profile.

  install -Dm644 "$srcdir/$pkgname/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
  install -Dm644 "$startdir/README.md" "$pkgdir/usr/share/doc/$pkgname/README.md"
}
