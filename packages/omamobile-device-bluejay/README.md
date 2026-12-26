<!-- SPDX-License-Identifier: MIT -->
# Pixel 6a first-light policy

**This package alone is not a supported Pixel 6a install.** It is the package
`device/bluejay/device.conf` names, so `tools/build-rootfs` can build a 6a
image with the `[omamobile]` repository configured. Version 0.2.0 has been
built and its `test/all` run on a laptop only: it has not been installed or
booted on a phone.

It follows the Pixel 6 package (`omamobile-device-oriole` 0.2.2) file for file
and starts from the first-light draft in
[#346](https://github.com/omamobile/omamobile/pull/346). Installation stages
files only and enables no services. The optional `omamobile-setup-system`
configures locale and time and enables timesyncd.

## What it installs

- `reboot-to`, the storage udev rules, the usb0 address (172.16.42.1, with USB
  as the last gateway at metric 2000) and NetworkManager kept off usb0: the
  same files as the other device packages. The storage rules continue the
  initramfs's read-only guard; they do not set partitions read-only
  themselves, so a guarded initramfs and a matching kernel are prerequisites.
- `device.conf`, a copy of the descriptor, at `/usr/share/omamobile/device.conf`.
- A coldplug blacklist, `omamobile-bluejay-bringup.conf`: the list the tested
  development root used (`device/bluejay/bringup/vendor/modprobe.d/`), which
  keeps the SPI and ALIX touch, PCIe and BCM4389 Wi-Fi, Panfrost and its
  clock, gs-decon, the USB-C controller, the charger and the modem drivers
  from loading by themselves. It is `blacklist` only: an explicit `modprobe`
  still works, for an attended, staged start. The historical
  `options salixp alix_stage=0` line is not carried, since the merged driver
  ([kernel #229](https://github.com/omamobile/linux-omamobile/pull/229)) has
  no staging option. Built-in drivers are outside modprobe policy.
- All four sleep modes disabled, and logind ignoring the power key, its long
  press, the suspend key and idle: the development root's settings. Suspend
  is unqualified on bluejay.
- UPower's critical action set to PowerOff. Power-off has not been qualified
  on bluejay and may restart the phone.

## What it leaves out

With this package alone the phone comes up to USB networking and SSH. The
screen stays on the retained boot framebuffer, and touch, Wi-Fi and the GPU
do not start. The development startup that brings those up on one tested
handset lives in `device/bluejay/bringup/`, pinned to its own kernel release,
and is not installed here ([UPSTREAM](../../device/bluejay/UPSTREAM.md)).

There is no `omamobile-bootctl` and no boot-success marker: marking slot B on
the gs101 phones is on hold
([#252](https://github.com/omamobile/omamobile/issues/252)). On an unmarked
slot B the bootloader can use up its retries and select slot A; with Linux on
`userdata`, stock on slot A is not a working way back without restoring
`userdata` on purpose. No watchdog setting, battery startup, radio, charging,
haptics, audio, sensors or camera service is included.

Version 0.2.0 sorts above the 0.1.x development packages that ran on the
tested handset. Those carried startup files this package does not; replacing
one needs an attended migration, not a routine upgrade.

Run `test/all` for a native helper build and the staged installation checks.
