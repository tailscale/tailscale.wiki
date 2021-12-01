**pre-release notes; Tailscale 1.20 is not yet out**

## Platform independent
- bug fixes, cleanups, log spam reduction
- `tailscaled` now allows running the outgoing SOCKS5 and HTTP proxies on the same port.
- the SOCKS5/HTTP proxies now allow connecting via subnet routers & exit nodes when run in `userspace-networking` mode
- many more debug metrics available
- added new `tailscale ip -1` flag

## Linux
- `tailscale file cp` sends via the local tailscaled now, so it now supports `tailscaled` running in tun-free, `userspace-networking` mode (such as on Synology DSM7 unless you [enable TUN mode](https://tailscale.com/kb/1152/synology-outbound/))

## iOS
-

## Synology
-

## Android
- Talkback support

