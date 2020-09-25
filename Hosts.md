Tailscale on ...

* Raspberry Pi
  * works: https://pkgs.tailscale.com/unstable/#raspbian-buster
* OpenWrt:
  * works: https://willangley.org/how-i-set-up-tailscale-on-my-wifi-router/ (OpenWrt 19.07)
  * bug to make official package & document it all: https://github.com/tailscale/tailscale/issues/724 
* Ubiquiti EdgeRouter:
  * works: https://github.com/tailscale/tailscale/issues/243#issuecomment-692432446 ("ER-12 is mips and ER-10X is mipsle")
  * bug to make official package & document it all: https://github.com/tailscale/tailscale/issues/735 
* PFsense/OPNsense:
  * Tailscale runs on FreeBSD and we have regular active connected FreeBSD users, so it should in theory run fine on PFsense/OPNsense
  * bug to make official package & document it all: https://github.com/tailscale/tailscale/issues/787
* Surface Pro X (windows/amd64):
  * doesn't work; needs arm64 TUN driver built: https://github.com/tailscale/tailscale/issues/462
* Synology:
  * works: https://github.com/nirev/synology-tailscale
  * subnet routing doesn't yet work: https://github.com/tailscale/tailscale/issues/451
* QNAP NAS:
  * works: https://github.com/ivokub/tailscale-qpkg
* Alpine:
  * bug to make official package: https://github.com/tailscale/tailscale/issues/230

Others: see [packaging label](https://github.com/tailscale/tailscale/labels/packaging)

Something missing from this list? [File a bug](https://github.com/tailscale/tailscale/issues/new/choose) and let us know!
