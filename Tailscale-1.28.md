## All Platforms
- MagicDNS recursive resolution returns SERVFAIL if all upstream resolvers fail
- fix `tailscale ping -c N` to properly exit after N ping requests even if there are timeouts
- portmapper: send discovery packet for IGD specifically, some routers don't respond to `ssdp:all`
- `tailscale up --operator=""` will correctly remove a previously set operator account
- add `ExitNodeStatus` to `tailscale status --json`

### Linux
- implement specific DNS support for AWS, Google Cloud, and Azure to add internal split DNS domain
- fix Tailscale SSH support for Arch Linux

### Windows
- set registry values to not send DNS changes concerning our interface to AD domain controllers
- update Windows split DNS settings to work alongside other NRPT entries set by group policy
- suppress nonfunctional link-local IPv6 addresses on Tailscale interface, Powershell `ping (hostname)` now works correctly
- set AllowSameVersionUpgrades attribute on MajorUpgrade tag in Windows MSI script

### macOS
- suppress unnecessary routing table rewrites if there are no actual changes, avoid spurious "network changed" errors in Chrome
- 100.64.0.0/10 (?)

### iOS
- the minimum iOS version is now iOS15, which makes substantially more memory available
- add portmapper support for NAT-PMP, PCP, UPnP
- add MagicDNS support for TCP

### Android
- Android can now be an exit node. This functionality was available but hidden in the last several releases