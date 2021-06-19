General improvements
- primarily a bugfix and stabilization release
- many fixes for various combinations of Linux NetworkManager, systemd-resolved, and resolvconf DNS support
- this release fully deforks wireguard-go, all Tailscale changes have been pushed upstream or moved elsewhere
- while using an exit node, optionally allow access to the local LAN on Windows and MacOS
- support userspace-networking operation in AWS Lambda
- TS_DEBUG_MTU environment variable can be set in /etc/default/tailscaled to change the tailscale0 MTU size; has to be changed for both nodes wanting to use larger packets. Setting the MTU larger than 1468 is unlikely to work.
- early work towards Tailscale-as-a-library (<-- describe this yet?)
- allow extra records in DNS to support LetsEncrypt DNS-01 challenge (<-- describe this yet? Not sure it is done)