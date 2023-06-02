# Prim011 Me&You ver 1.3

***

## Overview
This product is ideal for portable video conferencing devices. It does connect to the 4G/LTE network for an uplink and downlink and allows the user to run immediately into the Google Hangouts conferencing systems. Thanks to its 7" touchscreen display, the
device configuration is extremely easy and it has been designed for non-expert users,
so that they can also enjoy our technology.

## Accessing the System remotely
Via WiFi over SSH: this method implies logging into the device as a Pi user,
which has been configured as a superuser.

**IMPORTANT**
The pi’s password is _xxxx_

Here is an example of how to use it, from a Linux command shell, via
secure communication link:
```
someone@somewhere:~$ ssh pi@miniNAS
pi@mininas's password:
Linux miniNAS 4.19.58-v7+ #1245 SMP Fri Jul 12 17:25:51 BST 2019 armv7l
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue May 5 12:21:51 2020
pi@miniNAS:~ $ 
```

## Single Application mode
To enable the device to boot in a single application mode, Hangouts (by Google) in this
context, it would be enough to follow these steps:
1. log in to the device remotely via SSH
```
someone@somewhere:~$ ssh pi@miniNAS
pi@miniNAS's password:
Linux miniNAS 4.19.58-v7+ #1245 SMP Fri Jul 12 17:25:51 BST 2019 armv7l
The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.
Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

Last login: Fri May 8 23:23:03 2020
```
2. Navigate to ~/.config/lxsession/LXDE-pi
```
pi@miniNAS:~ $ cd .config/lxsession/LXDE-pi/
```
3. Rename autostart_bak to autostart:
```
pi@miniNAS:~/.config/lxsession/LXDE-pi $ ls
autostart_bak
pi@miniNAS:~/.config/lxsession/LXDE-pi $ mv autostart_bak autostart
```

4. Reboot:
```
pi@miniNAS:~/.config/lxsession/LXDE-pi $ sudo reboot
```
the autostart file contains instructions for booting only one application, in our context
Chromium browser into hangouts, here is how it looks like:
```
## Start chromium at first
@chromium --kiosk --disable-session-crashed-bubble --disable-infobars --disable-restore-session-state
https://hangouts.google.com/
@unclutter -idle 1 -root
```

To revert to the previous setting, with a full Raspbian interface in the background, repeat the previous steps and at point 3

## Technical Specifications
Here are the Technical Specifications for the Me&You product:
### Mechanical and Thermal Specifications 
| Feature | Comments |
| --- | --- |
| Form Factor | 20 x 12 x 5 cm (with external case) |
| Weight | 650g (net weight with all accessories) |

### Electrical Specifications 
| Feature | Comments |
| --- | --- |
| Cortex-A72 ARMv8 CPUs | Broadcom BCM2711, Quad-core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz |
| x4 FPU | VFPv4; NEON supported |
| GPU | Broadcom VideoCoreIV @250 MHz OpenGL ES 2.0, (24 GFLOPS) 1080p30 H.264/MPEG-4 AVC high-profile decoder and encoder |
| RAM | 4GB LPDDR2 SDRAM |
| WiFi Connectivity | 2.4GHz and 5GHz WiFi 802.11ac LAN - Aggregate Data Transfer rate 72 Mbps (typical) |
| OS Applications | Raspbian OS, Chromium, Hangouts Chromium app |