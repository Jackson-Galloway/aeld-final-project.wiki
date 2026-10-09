# Building the Image

Steps to build and flash the PiLink Buildroot image for Raspberry Pi 5, as verified in Sprint 1.

## Build

```bash
git clone git@github.com:Jackson-Galloway/aeld-final-project.git
cd aeld-final-project
git submodule update --init --recursive
./build.sh
```

`build.sh` starts the build process. The first build usually takes one to two hours. Later builds after a config-only change are much faster since packages stay cached.

The resulting image is located at `buildroot/output/images/sdcard.img` — a complete, bootable disk image (boot + rootfs partitions).

## Flash

Identify the SD card's device node first — **do not guess**:
```bash
lsblk -o NAME,SIZE,LABEL,MOUNTPOINT,TYPE
```
Confirm the size matches the SD card before proceeding. Then, unmount the card if mounted and then flash the SD card using:
```bash
sudo umount /dev/sdX1   # unmount anything auto-mounted on the device that is determined from lsblk, which device name will replace "sdX1"
sudo dd if=buildroot/output/images/sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync # replace "sdx" with actual device name
sync
```

## Boot

- Insert the SD card into the Pi 5.
- Connect an Ethernet cable **before** powering on. 
- Connect the 5V/5A USB-C power supply.
- If you want to see boot output on a display, use the **HDMI0** port — the Pi 5 has two micro-HDMI ports and only uses the primary one by default.

A successful boot ends at a `buildroot login:` prompt (if connected to display) or an SSH-reachable host (over Ethernet).

## Log in

- **If Using Monitor** username `root`, password: just press Enter (no password is set).
- **Over SSH**: the image ships with a dedicated key-only login — no root password is baked into the project.
  ```bash
  ssh -i ~/.ssh/pilink_ed25519 -o IdentitiesOnly=yes root@<pi-ip>
  ```
  The matching public key is baked into the image via `base_external/rootfs_overlay/root/.ssh/authorized_keys`.

## Finding the Pi's IP

If the Pi does not automatically populate with a DHCP address (found through router DHCP server log), then a static ip will have to be set manually from the device console.
```bash
ifconfig eth0 192.168.50.1 netmask 255.255.255.0 up
```
and an IP on that subnet that will communicate on the machine initiating ssh.
