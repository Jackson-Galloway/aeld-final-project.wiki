# PiLink

Final project for CU Boulder's Advanced Embedded Linux Development course.

PiLink turns a Raspberry Pi 5 running a custom Buildroot image into a self-hosted Wi-Fi access point. At power-on the Pi starts a WPA2 network called `PiLink`, hands out addresses with DHCP, and accepts SSH logins. The `aesdsocket` server and `aesdchar` driver from earlier course assignments run over this link, and a Python client on the host PC talks to them.

- [Project Overview](Project-Overview) — goals, architecture, hardware, and how this project builds on earlier assignments
- [Building the Image](Building-the-Image) — how to build, flash, and boot the image
- [Schedule](Schedule) — the three sprints, their issues, and current status
- [Videos](Student-Demo-Videos) - Demo video link for the project
- [README](https://github.com/Jackson-Galloway/aeld-final-project#readme) — quick summary and source layout
