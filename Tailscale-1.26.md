## All Platforms
- Added `tailscale ping --peerapi <peer>` to check connectivity to a peer using the PeerAPI.
- tailscale.com/client/tailscale package refactored w/ LocalClient type
- allow LoginInteractive via localapi
- MagicDNS supports DNS/TCP and handling IP fragmented UDP frames
- add an overall 10 second timeout for recursive MagicDNS queries
- add Wake-on-LAN function to peerapi (no UI for it yet)

### Windows
- fix MagicDNS lookup of own hostname
- fix handling of >50 Split DNS domains
- resolve one source of shutdown delay (may still be more)
- add TS_NOLAUNCH property to allow admins to deploy silent MSI installs without automatically starting the GUI.

### macOS
- [Tailscaled-on-macOS](https://tailscale.com/kb/1065/macos-variants/) now supports MagicDNS (including Split DNS)

### iOS
- add bug report UI

### Synology
- Allow the NAS disks to hibernate by moving telemetry buffering to tmpfs
- Fix HTTP proxy handling