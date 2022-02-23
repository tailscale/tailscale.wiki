## All Platforms

- `tailscale status --json` now shows Tags and PrimaryRoutes for Peers
- `tailscale status --json | jq .TailnetName`
- --auth-key and --authkey both work as `tailscale up` arguments
- enable DERP Return Path Optimization (DRPO)

### Windows
- MSI installer in addition to NSIS
- reject SIDs from deleted/invalid security principals.

### Linux
- more robust detection of systemd-resolved
- efficiently parse large `/proc/net/route` files, like those with an Internet backbone connection
- be more helpful in suggesting `tailscale --operator=USER`

### Synology
- add `tailscale configure-host` to prep a Synology host at boot

