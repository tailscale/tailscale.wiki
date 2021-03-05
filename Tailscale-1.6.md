# Tailscale 1.6 Release Notes [DRAFT]

## Headline Features

* Default routes
* IPv6
* Portmapping (NAT-PMP only for now, not PCP or UPnP, but covers many popular devices: Google Wifi, etc. TODO: make a longer list)
  - Users behind pfSense/OPNsense will want to enable NAT-PMP in "Services")
* SOCKS5 server
* Userspace networking with `--tun=userspace-networking`, without requiring root.
* Local API (currently just the `whois` handler)

## Bug fixes, improvements

* DNS fallback mechanism to let Tailscale start on systems with broken or unavailable DNS

## Platform-specific

### Linux

### Windows

* In prior releases, the Tailscale background service and the GUI binary were the same binary. In Tailscale 1.6, the background service is now just the open source `tailscaled.exe` (which people can build themselves: https://github.com/tailscale/tailscale#building). In summary there are three binaries:
  - `tailscaled.exe` (the open source daemon that does all the networking)
  - `tailscale.exe` (the open source CLI tool to control the daemon)
  - `tailscale-ipn.exe` (the GUI to control the daemon)
* The Windows service is now named just "Tailscale" (previously it was "Tailscale IPN")
* The installer & uninstaller have been cleaned up and should now work correctly on multi-user Windows machines.

### macOS

* tailscaled now runs on macOS: https://github.com/tailscale/tailscale/wiki/Tailscaled-on-macOS
* the network link monitor was rewritten on macOS and should now adapt to changes quicker and from more parts of Tailscale, notably when the network is entirely unavailable (e.g. wifi is off)
* the Command-Q shortcut now works when the menu bar icon is open

## Synology

The Synology packaging has been transferred to Tailscale's GitHub organization (thanks, [@nirev](https://github.com/nirev)!) and Tailscale is now a co-maintainer (although we haven't done much yet). We plan to upload Tailscale to the Synology Package Center once we polish some things (like adding a web UI for config), but for now the SPK packages are available from:

* https://github.com/tailscale/tailscale-synology/releases