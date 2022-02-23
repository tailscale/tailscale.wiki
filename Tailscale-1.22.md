## All Platforms

- `tailscale status --json` now shows Tags and PrimaryRoutes for Peers
- `tailscale status --json | jq .TailnetName`
- --auth-key and --authkey both work as `tailscale up` arguments
- enable DERP Return Path Optimization (DRPO)
- send heartbeats less often, similar to 1.20 change on mobile platforms

### Windows
- add MSI installer
- reject SIDs from deleted/invalid security principals to avoid `failed to look up user from userid` error

### Linux
- more robust detection of systemd-resolved
- efficiently parse large `/proc/net/route` such as a tailscale node fortunate to have an Internet backbone connection
- be more helpful in suggesting `tailscale --operator=USER`

### Synology
- add `tailscale configure-host` to prep a Synology device at boot

