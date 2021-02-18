# tailscaled on macOS

There are multiple ways to use Tailscale on macOS:

1. The sandboxed GUI from the App Store: https://apps.apple.com/us/app/tailscale/id1475387142?mt=12
2. The standalone GUI DMG (in development, not yet available)
3. The open source `tailscaled` and `tailscale` CLI tools.

This page is about how to do (3), use `tailscaled` and `tailscale`.

# Requirements

## Install Go

Install Go 1.15+ (Intel Macs) or Go 1.16+ (M1/Apple Silicon ARM macs), from https://golang.org/dl/ or Homebrew, etc.

We recommend Go 1.16.

## Compile Tailscale

With Go 1.16, it's as easy as:
```
$ go install tailscale.com/cmd/tailscale{,d}@main
```

That'll put the binaries in `$(go env GOPATH)/bin`, so likely `$HOME/go/bin`. You can copy or symlink those binaries into your `$PATH`, or make your `$PATH` include that directory.

### Run the `tailscaled` (daemon)

```
$ sudo tailscaled
```

Or, to run it in the background under launchd so it starts at system boot:

```
$ sudo tailscaled install-system-daemon
```

That copies the binary to `/usr/local/bin` and installs a plist in `/Library/LaunchDaemons//com.tailscale.tailscaled.plist` and starts `com.tailscale.tailscaled`.

(to stop/uninstall, use: `sudo tailscaled uninstall-system-daemon`)

### Use the `tailscale` CLI tool

See https://tailscale.com/kb/1080/cli (but ignore the `/Applications/Tailscale.app/Contents/MacOS/Tailscale` part; that's the path to the GUI's CLI)

```
$ tailscale up       # (any optional arguments)
$ tailscale status
````

Enjoy.

Use https://forum.tailscale.com/ for support.

## Comparison to GUI version

Compared to the GUI version of Tailscale, running `tailscaled` instead has the following differences:

* `tailscaled` on macOS is much newer and less tested, but it seems to all work.
* the App Store version uses the Apple Network Extension API; `tailscaled` uses the `/dev/utun` TUN interface
* MagicDNS works, but you need to set 100.100.100.100 as your DNS server yourself. It doesn't yet change your DNS config.
* `tailscaled` can run at system boot before any user has logged in (e.g. letting you VNC to your computer after a power outage)
* is fully open source (Tailscale GUI parts aren't open source on non-free operating systems)

## Comparison to Linux `tailscaled`

* `tailscaled` on Linux [can be a subnet router](https://tailscale.com/kb/1019/subnets) ("relay node"); `tailscaled` on macOS can not. https://github.com/tailscale/tailscale/issues/1367 tracks adding such support.