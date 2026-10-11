# Schedule

Three one-day sprints. Live tracking is on the [project board](https://github.com/users/Jackson-Galloway/projects/2/views/4); this page is a snapshot of scope per sprint.

## Sprint 1 — Thursday, Oct 8, 2026

- [#2 Buildroot image for Raspberry Pi 5](https://github.com/Jackson-Galloway/aeld-final-project/issues/2)
- [#3 Wi-Fi driver and firmware bring-up](https://github.com/Jackson-Galloway/aeld-final-project/issues/3) (blocked by #2)
- [#4 Package aesdsocket and aesdchar in Buildroot](https://github.com/Jackson-Galloway/aeld-final-project/issues/4) (blocked by #2)
- [#5 Project management setup](https://github.com/Jackson-Galloway/aeld-final-project/issues/5) — done

## Sprint 2 — Friday, Oct 9, 2026

hostapd access point on `wlan0` (static 192.168.4.1/24, SSID `PiLink`, WPA2, `country_code=US`); BusyBox `udhcpd` handing out 192.168.4.10–50; SSH over Wi-Fi from the PC; init scripts in `/etc/init.d/` that start hostapd and udhcpd after `S40network`.

- [#6 hostapd wireless access point](https://github.com/Jackson-Galloway/aeld-final-project/issues/6) (blocked by #3)
- [#7 DHCP server on wlan0](https://github.com/Jackson-Galloway/aeld-final-project/issues/7) (blocked by #6)
- [#8 SSH over Wi-Fi](https://github.com/Jackson-Galloway/aeld-final-project/issues/8) (blocked by #7)
- [#9 Start access point at boot](https://github.com/Jackson-Galloway/aeld-final-project/issues/9) (blocked by #6 and #7)

## Sprint 3 — Saturday, Oct 10, 2026

`aesdsocket` (port 9000) and `aesdchar` start at boot and are reachable over PiLink; Python client in `host/`; reliability testing (five power cycles, reconnect without restarting the Pi); demo video and final wiki updates. Stretch: NAT pass-through from Wi-Fi to the Pi's Ethernet uplink.

- [#10 aesdsocket and aesdchar over Wi-Fi](https://github.com/Jackson-Galloway/aeld-final-project/issues/10) (blocked by #4 and #9)
- [#11 Host PC client](https://github.com/Jackson-Galloway/aeld-final-project/issues/11) (blocked by #10)
- [#12 Reliability testing](https://github.com/Jackson-Galloway/aeld-final-project/issues/12) (blocked by #9 and #10)
- [#13 Demo video and final documentation](https://github.com/Jackson-Galloway/aeld-final-project/issues/13) (blocked by #11 and #12)
