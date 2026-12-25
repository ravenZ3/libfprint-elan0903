# Elan 04f3:0903 fingerprint sensor on Linux (96x96 version)

Stock libfprint lists this sensor as supported, but on many ASUS laptops it
enrolls and then never matches (`verify-no-match`). The stock `elan` driver
treats it as a swipe sensor. It is a press sensor.

This repo adds `04f3:0903` to the `elanpress` press-sensor driver proposed in
[libfprint MR 654](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/654).
**The driver is the work of the MR 654 authors** (Filip Spanne, Mohammad Nauman,
Hugo Sales and others). The change here is small: the device ID, a match cutoff
measured on a 96x96 sensor, and a much stricter cutoff for any other size.

It is experimental and has not been reviewed by the libfprint maintainers.

## Check your sensor

```
lsusb -d 04f3:0903
```

The same USB ID is sold with **two sensor sizes, 96x96 and 80x80**. This was
only tested on 96x96: an ASUS VivoBook X515DAP, firmware `0x0170`, Arch Linux,
fprintd 1.94.5. To see your size after installing, stop fprintd, run it with
`sudo G_MESSAGES_DEBUG=all /usr/lib/fprintd -t`, run `fprintd-verify` in another
terminal and look for `sensor dimensions`.

If yours is 80x80, use a project tested on that size instead, such as
[Lumberj3ck/fingerprint-driver-scan](https://github.com/Lumberj3ck/fingerprint-driver-scan)
or [0xbitx/elanpress](https://github.com/0xbitx/elanpress).
Another 96x96 option with a different matcher is
[Kymap40/elan-0903-press](https://github.com/Kymap40/elan-0903-press).

## Install on Arch

```
git clone https://github.com/ravenZ3/libfprint-elan0903
cd libfprint-elan0903
makepkg -s
fprintd-delete $USER
sudo pacman -U libfprint-elan0903-*.pkg.tar.zst
sudo systemctl restart fprintd
fprintd-enroll -f right-index-finger
fprintd-verify
```

Pacman asks to replace the stock `libfprint`. Prints enrolled with the old
driver do not work with this one, which is why they are deleted first.

Enrolling takes 20 touches. Press, hold for about a second, lift. Do not swipe.
Shift the finger slightly between touches.

To go back: `fprintd-delete $USER`, `sudo pacman -S libfprint`, then
`sudo systemctl restart fprintd`.

On other distros, build the [`driver`](../../tree/driver) branch, or apply
`elanpress-0903.patch` on top of MR 654 (commit `94881904`).

## Results

One laptop, one 20-touch enrollment, all within about ten minutes.

| Touches | Count | Best score per touch | Accepted at 0.70 |
|---|---|---|---|
| Enrolled finger | 30 | 0.516 to 0.857 | 28 |
| Not the enrolled finger | 30 | 0.346 to 0.584 | 0 |

The cutoff was chosen after the first 20 enrolled and 10 other touches. The
last 10 and 20 were fresh touches: 8 of 10 and 0 of 20 accepted. The driver stops
searching once a score passes the cutoff, so accepted scores in that second
round are lower bounds.

## Security: read this first

- **Small sample.** 0 of 30 wrong touches still allows a true false-accept rate
  of up to about 10%. It has not been measured against a set of other people.
- **Treat it as a convenience**, not as strong protection. Think twice before
  using it for `sudo`.
- **It stores fingerprint images.** Prints in `/var/lib/fprint` hold pictures of
  your finger, not extracted features. Root, or anyone with an unencrypted copy
  of the disk, can read them.
- **No liveness detection.**
- **No thermal cutoff.** The driver turns off libfprint's 3-minute limit, so a
  lock screen can keep the sensor on. Unlocking with hyprlock worked after a
  long lock and after suspend on the test laptop.
- **Sizes other than 96x96** use a 0.95 cutoff. That value is borrowed from
  0xbitx/elanpress and was not tested here.

## License

LGPL-2.1-or-later, same as libfprint. See [COPYING](COPYING).
