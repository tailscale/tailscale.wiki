## All Platforms
- MagicDNS recursive resolution returns SERVFAIL if all upstream resolvers fail
- fix `tailscale ping -c N` to properly exit after N ping requests even if there are timeouts
- portmapper: send discovery packet for IGD specifically, some routers don't respond to `ssdp:all`
- `tailscale up --operator=""` will correctly remove a previously set operator account

### Linux
- implement specific DNS support for AWS, Google Cloud, and Azure to add internal split DNS domain
- fix Tailscale SSH support for Arch Linux

### Windows
- set registry values to not send DNS changes concerning our interface to AD domain controllers.
- update Windows split DNS settings to work alongside other NRPT entries set by group policy.

### macOS
- suppress unnecessary routing table rewrites if there are no actual changes, avoid spurious "network changed" errors in Chrome
- 100.64.0.0/10

### iOS
- min-version is iOS15
- add portmapper support for NAT-PMP, PCP, UPnP
- add MagicDNS support for TCP

### Android
- Android can now be an exit node. This functionality was available but hidden in the last several releases.