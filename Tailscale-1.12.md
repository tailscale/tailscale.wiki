# Bug fixes, improvements
- fix saving of preferences in when bringing tailscale from down to up
- clamp EDNS size when forwarding DNS queries
- support serverless container operation with AWS App Runner, Azure App Services, AWS Lightsail Containers, and (likely) other AWS container services built atop AWS Fargate infrastructure
- add uPNP client support as another way to traverse NAT firewalls (NAT-PMP was already being used).

# Platform-specific
## Windows
- better DNS support for WSL2
- UI toggle to allow LAN access while using an exit node

## MacOS
- fix double escaping of filenames sent via Taildrop

## Linux
- add MIPS64 binaries
- print more useful error message from `tailscale up` if tailscaled is not running

## iOS

## Android
- if a device has no Tailscale IPv4 address, like an ephemeral node, display the IPv6 address

## Synology
- add packages for 88f6281, 88f6282, hi3535