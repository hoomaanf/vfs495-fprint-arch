# vfs495-fprint for Arch Linux

Fingerprint login (fprintd + PAM) for the **Validity VFS495 (`138a:003f`)** swipe reader found in
older HP EliteBook / ProBook / ZBook laptops, packaged for Arch Linux.

This repository contains **only packaging**. All the real work (reverse engineering, capture
harness, event-driven bridge) is by **saifulmd0 and contributors**:
<https://github.com/saifulmd0/vfs495-linux> (MIT). The PKGBUILD pins upstream commit
`18a2f4d` (v0.1.5) and adapts its Debian packaging to Arch.

> **Status:** builds and works (fprintd `verify-match`) on an HP ProBook 450 G5: Arch kernel 7.3.6-arch1-2, KDE Plasma 6.8.3, fprintd 1.94.5-2, libfprint 1.94.100-2.

## Read this first

- **HP's proprietary driver is not included here.** `makepkg` downloads HP's SoftPaq `sp84530`
  from HP, verifies its sha256, extracts the `validity-sensor` binary and applies upstream's
  5-byte patch. Review HP's terms yourself. **Do not upload the built `*.pkg.tar.zst`** (it
  contains HP's patched binary) and do not commit `*.tar`, `*.rpm` or `validity-sensor*`.
- **It runs a closed-source binary under `gdb` as root.** Upstream says so too ("a harness, not
  a driver"). The binary is patched so its diagnostic commands (some can write OTP/flash
  memory of the sensor) are reachable; the capture path only calls `getprintwait -doinit`.
  Never run `validity-sensor-unlocked` by hand with arguments you do not understand.
- Differences from upstream's Debian package, on purpose:
  - **No udev `uaccess` rule.** It would give every process of the logged-in user raw USB access
    to the sensor (raw scans, raw commands). Everything here runs as root instead.
  - **No automatic PAM changes** and **no network access at install time**.
  - The HP binary lives in `/usr/lib/vfs495-fprint/hp` (root-owned), not `/var/lib`.
  - The service gets `PrivateTmp`, `ProtectHome`, `UMask=0077` and a root-only runtime dir.
- Password login always stays as a fallback. A wrong PAM edit can still lock you out of
  `sudo`/GUI login: **keep a root shell open on a TTY (`Ctrl+Alt+F3`) and back up every file
  before editing.** TTY login (`/etc/pam.d/login`) is not touched by anything below.

## Build and install

```bash
git clone https://github.com/hoomaanf/vfs495-fprint-arch && cd vfs495-fprint-arch
makepkg -si
sudo systemctl daemon-reload && sudo systemctl restart fprintd
sudo systemctl enable --now vfs495-bridge
fprintd-list $USER          # should show "Virtual image device for debugging"
```

Requirements: x86_64, an Arch `libfprint` that includes the `virtual_image` driver (the stock
package does: `grep -c -a virtual_image /usr/lib/libfprint-2.so.2` prints a non-zero number),
`fprintd`, `gdb`.

### Migrating from a manual install

If you followed the manual steps (files in `/opt/vfs495`, your own units in `/etc/systemd`),
remove them first so they do not override the packaged ones:

```bash
sudo systemctl disable --now vfs495-bridge
sudo rm -f /etc/systemd/system/vfs495-bridge.service
sudo rm -f /etc/systemd/system/fprintd.service.d/virtimg.conf /etc/systemd/system/fprintd.service.d/debug.conf
sudo systemctl daemon-reload
# keep /opt/vfs495 until the package works, then: sudo rm -rf /opt/vfs495
```

Enrolled prints in `/var/lib/fprint/` survive.

## How it works

`fprintd` is pointed at libfprint's *virtual image* device through a drop-in
(`FP_VIRTUAL_IMAGE=/run/fprint/virtimg_sock`). `bridge.py` stays idle until fprintd's device
reports `finger-needed`, then runs one capture (HP's binary under gdb, which holds the sensor's
secure session) and sends the assembled image to that socket. fprintd does the matching
(NBIS/bozorth3). A swipe is accepted when any enrolled print scores **40 or more**.

Because the capture starts only when fprintd asks for a finger, **wait about 2 seconds after
the prompt before swiping** (the sensor needs that long to arm).

## Enrolling and swiping (what actually made it reliable)

Matching is only as good as the consistency of your swipes. What worked on an HP ProBook 450 G5:

- Same hand position and same posture every time (rest the wrist on the same spot).
- **Center the fingertip on the sensor.** If a strip of one side of the image stays empty, the
  finger is off-center.
- One continuous, steady motion: about 1 to 1.5 seconds for the whole fingertip, no pauses, no
  going back, light constant pressure, finger flat.
- Cover a long stretch (images of roughly 260-300 rows). Short scans cover a different part of
  the finger each time and score near zero against each other.
- Wait a few seconds between attempts. Many fast scans in a row can leave the sensor in a stuck
  state (every scan tiny): only a **full power-off** (shut down, wait 10 s) clears it, not a reboot.
- Enroll with the same technique you will use every day; five identical swipes beat five
  "careful" ones.

Check quality without guessing:

```bash
sudo vfs495-match --capture 3        # capture 3 swipes and score them against each other and your print
journalctl -u fprintd | grep score   # live scores for every verify (>= 40 = match)
```

Good scans have no horizontal seams, a single fingertip and similar coverage. Scans are
biometric data: delete anything you copy out of `/run/vfs495-fprint/`.

## PAM (do this yourself, one file at a time)

Open a root TTY first, back up the file, test in a second terminal.

**`sudo`**: add as the first `auth` line of `/etc/pam.d/sudo`:

```
auth    sufficient    pam_fprintd.so timeout=10 max-tries=3
```

**Plasma Login Manager** (copy `/usr/lib/pam.d/plasmalogin` to `/etc/pam.d/plasmalogin`, then put
these three lines before the existing `auth include system-login`; password is checked first, an
empty password field falls through to the fingerprint):

```
auth    [success=1 default=ignore]    pam_unix.so try_first_pass
auth    sufficient                    pam_fprintd.so timeout=10 max-tries=3
auth    include                       system-login
```

At the login screen press Enter on the empty password field, wait ~2 s, swipe.

**KDE lock screen**: `kde-fingerprint` already ships with `pam_fprintd`, so nothing to add.
Known KDE behavior (not specific to this driver): the lock screen must be woken by a key or
mouse move before the fingerprint works, and fingerprint unlock does not unlock KWallet.
If `faillock` counts failures after fingerprint unlocks, add `auth required pam_faillock.so
authsucc` to a copy of `kde-fingerprint` in `/etc/pam.d`.

If you get locked out: from a TTY, restore your backup; `sudo faillock --user $USER --reset`
clears a temporary lockout.

## Uninstall

```bash
sudo systemctl disable --now vfs495-bridge
sudo pacman -Rns vfs495-fprint
fprintd-delete $USER          # optional: delete enrolled prints
```

Then remove the `pam_fprintd` lines you added (they are harmless if left).

## Credits and license

Packaging files: MIT (see `LICENSE`). Upstream code (`bridge.py`, `capture.py`, `match.py`,
`harvest_assembled.py`): MIT, (c) saifulmd0 and contributors, installed from the pinned upstream
commit. The HP/Validity binary is proprietary and is only downloaded and patched locally at build
time.
