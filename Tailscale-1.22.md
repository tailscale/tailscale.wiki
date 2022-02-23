## All Platforms

- enable DERP Return Path Optimization (DRPO), allowing an existing DERP connection to be used for return traffic to remove one round trip time of latency
- send heartbeats less often, matching 1.20 change on mobile platforms
- `tailscaled --state=mem:` registers as an ephemeral node and does not store state to disk
- `tailscale status --json` now shows Tags and PrimaryRoutes for Peers
- `tailscale status --json | jq .TailnetName` will show the name of the tailnet
- --auth-key and --authkey both work as `tailscale up` arguments
- TS_PERMIT_CERT_UID can contain a uid or username for `tailscale cert`

### Windows
- New: MSI installer
- reject SIDs from deleted/invalid security principals to avoid `failed to look up user from userid` error

### Linux
- Fixed: more robust detection of systemd-resolved
- Fixed: efficiently parse extremely large `/proc/net/route` files
- Fixed: be more helpful in suggesting `tailscale --operator=USER` to use with Taildrop

### Synology
- Changed: Added `/var/packages/Tailscale/target/bin/tailscale configure-host` to restore needed permissions. We recommend adding this as a scheduled task at boot.
