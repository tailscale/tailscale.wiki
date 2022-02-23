## All Platforms

- New: DERP Return Path Optimization (DRPO), allowing an existing DERP connection to be used for return traffic to remove one round trip time of latency
- New: `tailscaled --state=mem:` registers as an ephemeral node and does not store state to disk
- New: `tailscale status --json` now shows Tags and PrimaryRoutes for Peers
- New: `tailscale status --json | jq .TailnetName` will show the name of the tailnet
- Fixed: send heartbeats less often, matching 1.20 change on mobile platforms
- Changed: `--auth-key` and `--authkey` both work as `tailscale up` arguments
- Changed: `TS_PERMIT_CERT_UID` can contain a uid or username for `tailscale cert`

### Windows
- New: MSI installer
- Fixed: Reject SIDs from deleted/invalid security principals to avoid `failed to look up user from userid` error

### Linux
- Fixed: More robust detection of systemd-resolved
- Fixed: Efficiently parse extremely large `/proc/net/route` files
- Fixed: Be more helpful in suggesting `tailscale --operator=USER` to use with Taildrop

### Synology
- Changed: Add `/var/packages/Tailscale/target/bin/tailscale configure-host` to restore needed permissions. We recommend adding this as a scheduled task at boot.
