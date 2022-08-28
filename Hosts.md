# Tailscale on ...

## Primary operating systems

The 5 primary platforms that Tailscale runs on are:

* Linux
  * https://pkgs.tailscale.com/stable/
  * https://pkgs.tailscale.com/unstable/
* Windows
  * https://tailscale.com/kb/1022/install-windows
* macOS
  * Mac App Store: https://apps.apple.com/ca/app/tailscale/id1475387142?mt=12
  * Why no DMG? https://tailscale.com/kb/1065/macos-package-dmg
    * Homebrew status: https://github.com/tailscale/tailscale/issues/177
    * Get a standalone ("DMG") working without Mac App Store: https://github.com/tailscale/tailscale/issues/718
* iOS
  * https://tailscale.com/kb/1020/install-ios
  * App Store: https://apps.apple.com/us/app/tailscale/id1470499037?ls=1
* Android
  * Play Store: https://play.google.com/store/apps/details?id=com.tailscale.ipn&hl=en_US
  * All open source: https://github.com/tailscale/tailscale-android


## Other operating systems, distros

* Alpine:
  * see https://pkgs.alpinelinux.org/packages?name=tailscale
  * prior bug about making a package: https://github.com/tailscale/tailscale/issues/230
* [Illumos](https://illumos.org/)
  * works (code compiles, runs, we have active users)
  * blog post: https://blog.shalman.org/tailscale-for-illumos/
  * bug for more official support/packaging: https://github.com/tailscale/tailscale/issues/798
* OpenBSD
  * works (code compiles, runs, we have active users)
  * https://rakhesh.com/linux-bsd/tailscale-on-openbsd/
  * now in ports: https://cvsweb.openbsd.org/cgi-bin/cvsweb/ports/net/tailscale/ "OpenBSD 7.0 users will be able to pkg_add tailscale once 7.0 is released!"
* FreeBSD
  * works (code compiles, runs, we have active users)
* NetBSD
  * should work, but might require slight tweaks in places, no active users
* TrueNAS SCALE
  * https://truecharts.org/docs/charts/stable/tailscale/

## Hosted environments

* Google Cloud Run
  * https://tailscale.com/kb/1108/cloudrun/
  * you get root, but fake gVisor-sandboxed root, and TUN isn't available. but works in userspace mode.
* Google Colaboratory
  * same. works as of Tailscale 1.12

## Hardware

* Raspberry Pi
  * works: https://pkgs.tailscale.com/unstable/#raspbian-buster
* OpenWrt:
  * blog post: https://willangley.org/how-i-set-up-tailscale-on-my-wifi-router/ (OpenWrt 19.07)
  * bug to make official package & document it all: https://github.com/tailscale/tailscale/issues/724 
* Ubiquiti EdgeRouter:
  * blog post: https://tky.io/2020/11/running-tailscale-on-a-ubiquiti-edgerouter/
  * works: https://github.com/tailscale/tailscale/issues/243#issuecomment-692432446 ("ER-12 is mips and ER-10X is mipsle")
  * bug to make official package & document it all: https://github.com/tailscale/tailscale/issues/735 
* PFsense:
  * Tailscale run on FreeBSD and OPNsense (below) so it should work similarly
* OPNsense:
  * see https://tailscale.com/kb/1097/install-opnsense
* Surface Pro X (windows/amd64):
  * works as of Tailscale 1.4: https://github.com/tailscale/tailscale/issues/462
* Synology:
  * works: https://github.com/tailscale/tailscale-synology (courtesy [@nirev](https://github.com/nirev), who transferred it to the Tailscale GitHub org for co-maintenance with us)
  * subnet routing doesn't yet work: https://github.com/tailscale/tailscale/issues/451
* QNAP NAS:
  * works: https://github.com/ivokub/tailscale-qpkg
  * tracking bug for newer, automated builds: https://github.com/tailscale/tailscale/issues/1346
* Netgear ReadyNAS:
  * Debian-based; existing packages likely work?
  * packaging request: https://github.com/tailscale/tailscale/issues/882
* Home Assistant / Hassio
  * see https://github.com/tsujamin/hass-addons
  * tracking bug: https://github.com/tailscale/tailscale/issues/1336
* Ubiquiti Networks UniFi Dream Machine (UDM) Pro
  * https://github.com/MinisculeGirraffe/Tailscale-UDMPro

## Other

Others: see [packaging label](https://github.com/tailscale/tailscale/labels/packaging).

Something missing from this list? [File a bug](https://github.com/tailscale/tailscale/issues/new/choose) and let us know!
