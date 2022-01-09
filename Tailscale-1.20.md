**pre-release notes; Tailscale 1.20 is not yet out**

## Platform independent
- bug fixes, cleanups, log spam reduction
- when using an exit node, DNS queries will be forwarded to the exit node for resolution
- `tailscaled` now allows running the outgoing SOCKS5 and HTTP proxies on the same port.
- the SOCKS5/HTTP proxies now allow connecting via subnet routers & exit nodes when run in `userspace-networking` mode
- many more debug metrics available
- added new `tailscale ip -1` flag
- CLI now lets you select exit node by name
- CLI now shows you which nodes are offering exit nodes
- CLI now refuses to let you pick an invalid exit node (when connected)
- packet filter now supports matching any IP protocol number (previously only TCP, UDP, ICMP and SCTP) when enabled in ACLs 
- added `Online` boolean to `tailscale status --json`, made `tailscale status` show offline nodes
- added `tailscale up --json`
- MagicDNS now works over IPv6 when CGNAT IPv4 is disabled using `DisableIPv4: true` in ACL
- choose a new DERP if the current DERP is removed from the DERPmap.

## Linux
- `tailscale file cp` sends via the local tailscaled now, so it now supports `tailscaled` running in tun-free, `userspace-networking` mode (such as on Synology DSM7 unless you [enable TUN mode](https://tailscale.com/kb/1152/synology-outbound/))

## Windows
- GUI support for running an exit node

## FreeBSD
- now supports running in a jail (if devd isn't available, it falls back to network status polling mode)

## macOS
- GUI support for running an exit node

## iOS
- send heartbeats less often, to conserve battery

## Synology
- Taildrop send & receive works. To receive, create a shared folder named "Taildrop" and in Permissions, give the System user "tailscale" read/write access, then restart Tailscale.

## Android
- Talkback support
- report in the UI when connectivity is lost; this functionality was present but broken in prior releases
- implement DNS config reporting, no longer require fallback DNS to be configured in admin panel
- add a menu selection to generate a bug report
- send heartbeats less often, to conserve battery