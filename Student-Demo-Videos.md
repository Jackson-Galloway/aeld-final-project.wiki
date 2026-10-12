## Overview

This page provides an overview of Jackson Galloway's contribution to the AESD Final Project, **PiLink** — turning a Raspberry Pi 5 into a self-hosted Wi-Fi access point via a custom Buildroot image, with the `aesdsocket` server and `aesdchar` driver from earlier course assignments reachable over that link.

## Video Outline

See [Video](https://photos.app.goo.gl/Ri3fqU7BYMLybZud7)

The video demonstrates:

- Cold boot of the Pi 5 with no manual steps — Wi-Fi driver, hostapd, and udhcpd all start automatically
- Connecting a PC to the `PiLink` Wi-Fi network and receiving a DHCP-assigned address
- SSH login to the Pi over the Wi-Fi link using a key baked into the image
- Sending and receiving data through `aesdsocket`/`aesdchar` over PiLink using the Python host client

My most difficult challenges when implementing this project were:

- `BR2_ROOTFS_OVERLAY` was never set in the initial defconfig, so the rootfs overlay (SSH authorized key, aesdchar init script) silently never landed on the target even though the build succeeded — this masked itself as an SSH/networking problem before being traced back to the missing overlay path
- VirtualBox's bridged networking wouldn't expose any host NICs, blocking the original plan to test from the VM directly — worked around by testing from physical devices (console, direct Ethernet, then the Wi-Fi AP itself) instead of fixing the VM networking
- BusyBox's default config didn't enable `CONFIG_UDHCPD`, requiring a Buildroot config fragment to turn it on before `udhcpd` would even exist on the target

## Lessons Learned

The most important topics I learned from this project were:

- How Buildroot's `BR2_ROOTFS_OVERLAY` and `BR2_EXTERNAL` mechanisms work, and that a successful build doesn't guarantee an overlay actually made it onto the target — it has to be checked directly
- How Linux brings up Wi-Fi hardware: firmware loading (`brcmfmac`), driver auto-load at boot via init scripts, and configuring an access point with `hostapd`/`nl80211`
- How to structure init scripts (`/etc/init.d/S##name`) so that dependent services (Wi-Fi driver → hostapd → udhcpd → aesdsocket) start in the correct order automatically at boot

