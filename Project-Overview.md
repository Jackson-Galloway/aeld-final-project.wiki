# Project Overview

## What it is

PiLink turns a Raspberry Pi 5 into a self-hosted wireless access point. At power-on, the Pi starts its own Wi-Fi network, hands out addresses to connecting devices, and accepts SSH logins, so a PC can connect and work with it without any cables or existing network. The `aesdsocket` server and `aesdchar` driver from earlier assignments run over this link, with a Python client on the PC. The motivation is to learn how headless embedded Linux devices are reached and configured in the field, a pattern used by IoT setup modes and portable appliances.

```mermaid
flowchart LR
    PC["Host PC<br/>(Windows 11 + VirtualBox Linux VM)<br/>SSH + Python client"] <-. "Wi-Fi (PiLink network)" .-> PI["Raspberry Pi 5<br/>Buildroot Linux"]
    PSU["5V/5A USB-C power supply"] --> PI
    PI --- AP["hostapd + udhcpd<br/>access point and DHCP"]
    PI --- SSH["Dropbear<br/>SSH server"]
    PI --- APP["aesdsocket + aesdchar"]
```

## Build system

Buildroot (pinned to release 2026.05.3, the first stable release after Pi 5 support landed upstream), driven from an external tree (`base_external/`) in this repo, based on `raspberrypi5_defconfig` plus the additions in `base_external/configs/pilink_rpi5_defconfig`.

## Hardware platform

Raspberry Pi 5 ([Buildroot board support](https://github.com/buildroot/buildroot/tree/master/board/raspberrypi)) with its onboard Wi-Fi (Infineon/Cypress CYW43455-class chip, `brcmfmac` driver) and a 5V/5A USB-C power supply. The host is a Windows 11 PC, developing inside a VirtualBox Linux VM, with its own Wi-Fi adapter to join the PiLink network once it's up.

## Open source projects

- [Buildroot](https://buildroot.org)
- [Raspberry Pi Linux kernel](https://github.com/raspberrypi/linux) (`brcmfmac` Wi-Fi driver)
- [hostapd](https://w1.fi/hostapd/) (access point, sprint 2)
- [BusyBox](https://busybox.net) (`udhcpd` DHCP server, sprint 2)
- [Dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) (SSH)
- [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git) and [wireless-regdb](https://git.kernel.org/pub/scm/linux/kernel/git/wens/wireless-regdb.git) (Wi-Fi firmware and regulatory data)

## Previous assignment content

- `aesdsocket` (Assignments 5–6), extended to serve over the wireless interface: [aeld-assignment-3-and-later](https://github.com/Jackson-Galloway/aeld-assignment-3-and-later)
- `aesd-char-driver` with `llseek`/`ioctl` seek support (Assignments 8–9), used as the on-target log store: [aeld-assignment-3-and-later](https://github.com/Jackson-Galloway/aeld-assignment-3-and-later)
- Buildroot external tree and packaging (Assignments 5, 7–9 — the `aesd-assignments` kernel-module package recipe), adapted for the Pi 5: [aeld-assignment-9](https://github.com/Jackson-Galloway/aeld-assignment-9)

## Course content covered

Buildroot packaging, kernel modules and character drivers, socket servers and daemons, and init scripts for automatic startup.

## Content not covered in the course

Wireless access point mode: bringing up the Pi 5's Wi-Fi firmware and driver, running hostapd through nl80211, serving DHCP on the wireless interface, and starting the full network stack automatically at boot.

## Use with other courses

Not used with any other course.

## Source code organization

- [aeld-final-project](https://github.com/Jackson-Galloway/aeld-final-project): Buildroot external tree, rootfs overlay, init scripts, PC client
- [aeld-assignment-3-and-later](https://github.com/Jackson-Galloway/aeld-assignment-3-and-later): `aesdsocket` and `aesd-char-driver` source
- [aeld-assignment-9](https://github.com/Jackson-Galloway/aeld-assignment-9): earlier Buildroot external-tree work this project's packaging is based on
