<h1 align="center">Atlas VPN Premium - Encrypted Desktop VPN Client for Windows 10/11</h1>

<p align="center"><i>Atlas VPN Premium tunnels Windows desktop traffic through WireGuard and IKEv2 endpoints to mask the public IP address and unlock region-restricted catalogs. This page documents requirements, configuration paths, protocol tradeoffs, CLI flags, and fixes for the issues Windows admins and power users hit most often.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-166534?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Atlas VPN Premium on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://raymondsantoso77.github.io/atlas-vpn-premium/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Atlas VPN Premium installs a TAP-less split-tunnel client plus a Windows service (`AtlasVPNService`) that owns the tunnel and the firewall rules. The GUI is a thin shell over the service, and a helper binary (`atlasvpn-cli.exe`) exposes most of the same controls for scripting.

### What It Does

Routes all or selected application traffic through remote exit nodes, replaces the host's visible IPv4 and IPv6 address, and enforces a kill switch that blocks outbound sockets when the tunnel drops. DNS is resolved by Atlas-operated resolvers unless a custom resolver is pinned.

### Who It Is For

Desktop users on Windows 10 and 11 who need a persistent encrypted tunnel, admins deploying per-machine configuration through Group Policy or a config seed, and users who alternate between streaming catalogs in different regions.

### What Ships in the Build

The MSI installs the service, the GUI, the CLI helper, the WireGuard and OpenVPN adapter drivers, the TAP driver for legacy mode, and a tray component that starts with the user session. A `.wgsplit` split-tunnel helper is included for per-app routing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (build 17763) | Windows 11 22H2 or later |
| CPU | 1.0 GHz dual-core, x64 | 2.0 GHz quad-core or better |
| RAM | 2 GB | 4 GB |
| Display | 1280x720, 100% scaling | 1920x1080, per-monitor DPI aware |
| Storage | 250 MB free on system volume | 500 MB free, SSD |
| Network stack | Wintun/TAP driver install permission (admin) | Hardware virtualization disabled conflicts, no third-party LSP shim |

## Key Features

* **WireGuard Tunneling** , establishes a kernel-mode tunnel through Wintun with sub-second handshakes and 1420-byte MTU defaults.
* **Kill Switch** , blocks outbound packets via WFP filters whenever the tunnel interface drops below "connected".
* **Split Tunneling** , routes only the executables listed in `split_tunnel.json` through the exit node while leaving LAN and other traffic direct.
* **Protocol Fallback** , switches to IKEv2 automatically when UDP 51820 is blocked by the local network.
* **Per-App Exclusion** , keeps banking, RDP, and print spooler traffic off the tunnel by process name.
* **Split DNS** , resolves configured domains through a pinned resolver while other lookups still go to Atlas DNS.
* **Tray Controls** , connect, disconnect, and pick a server from the notification-area menu without opening the GUI.
* **Session Recovery** , re-establishes the tunnel after sleep or a network change within roughly 3 seconds.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\AtlasVPN\config.json` | Machine-wide defaults: protocol, kill switch, MTU, and DNS mode |
| `%PROGRAMDATA%\AtlasVPN\split_tunnel.json` | Per-app routing list consumed by the split-tunnel helper |
| `%LOCALAPPDATA%\AtlasVPN\logs\` | Rotating logs, `service.log` and `client.log`, capped at 10 MB each |
| `%APPDATA%\AtlasVPN\account.dat` | Encrypted session token and last-used server, replaced on every login |
| `%APPDATA%\AtlasVPN\prefs.json` | Per-user GUI preferences: theme, tray behavior, last window position |
| `%PROGRAMDATA%\AtlasVPN\updates\state.json` | Update channel selection and last check timestamp |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| `protocol` | `wireguard` | One of `wireguard`, `ikev2`, `openvpn`. Changing forces a re-handshake. |
| `kill_switch` | `true` | Disabling leaves traffic to leak if the tunnel drops; requires service restart. |
| `auto_start` | `false` | Registers a per-user Run key; set to `true` for a boot-time tunnel. |
| `update_channel` | `stable` | `beta` opts into prerelease builds; requires explicit opt-in on each install. |
| `log_level` | `info` | `debug` writes packet-level traces and multiplies log size roughly 5x. |
| `split_tunnel_enabled` | `false` | Set to `true` only after `split_tunnel.json` is populated. |
| `dns_mode` | `atlas` | `custom` uses the resolver in `config.json`; `system` leaks OS DNS. |

## Protocol Comparison

| Protocol | Typical Throughput | Handshake Latency | CPU (idle client) | When to Pick |
|---|---|---|---|---|
| WireGuard | 750 to 900 Mbps | 40 to 90 ms | 1 to 3% | Default. Highest throughput and fastest reconnect. |
| IKEv2 | 350 to 500 Mbps | 60 to 150 ms | 2 to 4% | When UDP 51820 is blocked or mobile-style roaming is common. |
| OpenVPN UDP | 250 to 400 Mbps | 120 to 250 ms | 5 to 9% | Networks with restrictive firewalls that still permit UDP 443. |
| OpenVPN TCP | 150 to 250 Mbps | 200 to 400 ms | 6 to 11% | Last resort on captive-portal networks that drop all UDP. |
| Split Tunnel (WireGuard) | Near native for direct traffic | Unchanged for LAN paths | 1 to 2% | Only specific apps must egress through the exit node. |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Connect or disconnect | `Ctrl+Shift+C` |
| Open server picker | `Ctrl+Shift+S` |
| Open Settings | `Ctrl+,` |
| Toggle split tunneling | `Ctrl+Shift+T` |
| Copy current exit IP | `Ctrl+Shift+I` |
| Show current connection facts | `Ctrl+Shift+D` |
| Show or hide window from tray | `Win+Alt+A` |
| Quick connect to last server | `Ctrl+Shift+Enter` |
| Open log folder | `Ctrl+Shift+L` |
| Pin the tray icon (system tray) | `Win+B`, then `Shift+F10` on the icon |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--connect` | `auto` or a server ID | Establishes the tunnel and blocks until connected |
| `--disconnect` | (none) | Tears down the tunnel and clears WFP filters |
| `--status` | (none) | Prints JSON with `state`, `server`, `protocol`, and `exit_ip` |
| `--server` | `<id>` | Overrides the stored server for the next operation |
| `--protocol` | `wireguard`, `ikev2`, `openvpn-udp`, `openvpn-tcp` | Forces the protocol for one session |
| `--split-pid` | `<pid>` | Adds the running process to the split-tunnel set for the session |
| `--update` | `stable` or `beta` | Switches channel and triggers an immediate update check |
| `--export-config` | `<path>` | Writes a redacted snapshot of `config.json` for auditing |

```
atlasvpn-cli.exe --connect --server de-fra-07 --protocol wireguard --status
```

| Exit Code | Meaning |
|---|---|
| `0` | Operation succeeded |
| `1` | Generic failure, see `client.log` |
| `2` | Invalid flag or argument |
| `3` | Tunnel could not establish within timeout |
| `5` | Account session expired, re-login required |

## Troubleshooting

### Tunnel connects but DNS lookups fail

The GUI shows "connected" while browsers report DNS errors. This is the most common symptom on networks with a captive DNS proxy.

1. Open Settings, set `dns_mode` to `custom`, and enter `1.1.1.1` and `9.9.9.9`.
2. Run `ipconfig /flushdns`, then `atlasvpn-cli.exe --disconnect` and `--connect --protocol wireguard`.
3. Confirm the adapter's DNS servers with `Get-DnsClientServerAddress -InterfaceAlias Atlas*`.
4. If lookups still fail, restart `AtlasVPNService` from `services.msc`.

### Kill switch blocks all traffic after an unclean shutdown

Outbound sockets time out even with the tunnel disconnected, usually after a crash or a forced power-off.

1. Restart `AtlasVPNService` (or run `net stop AtlasVPNService && net start AtlasVPNService` as admin).
2. In the GUI, toggle the kill switch off then on to reapply WFP filters.
3. Run `netsh wfp show filters` and confirm no orphan rules remaining in the `AtlasVPN-Orphan` sublayer.
4. If orphan rules persist, uninstall the WFP provider via the repair option in the MSI.

### Adapter stuck in "Identifying network"

Windows labels the Wintun adapter as "Identifying" and traffic falls back to the physical NIC, leaking the real IP.

1. Disable and re-enable the `AtlasVPN Tunnel` adapter in `ncpa.cpl`.
2. Set the metric on the tunnel adapter below the physical adapter in IPv4 advanced settings.
3. Confirm `netstat -rn` shows the tunnel as the default route for the duration of the connection.
4. Disable any third-party LSP or filter driver (older antivirus, some enterprise DLP agents) that shims winsock.

### Streaming service still detects the home region

The catalog stays local after connecting to a foreign exit node. Usually a cached session or a browser's own DoH is the cause.

1. Connect to a server in the target region and verify the exit IP with `atlasvpn-cli.exe --status`.
2. Move `--protocol` from IKEv2 to WireGuard; some CDNs treat IKEv2 on UDP 500 as suspicious.
3. Open a fresh private window after the tunnel is up; do not reuse a signed-in session.
4. In the browser, disable "Secure DNS" so it uses Atlas DNS, and clear site data for the streaming host.

## FAQ

### Why does `atlasvpn-cli.exe --status` show a different IP than a browser?

The CLI reads the exit IP observed by the tunnel health probe, which runs every 30 seconds. If a browser shows another value, a per-app exclusion or a system proxy is bypassing the tunnel; check `split_tunnel.json` and the Windows proxy settings under Settings, Network and Internet, Proxy.

### Can I run Atlas VPN Premium alongside another VPN client or a corporate ZTNA agent?

Only one WFP tunnel provider may own the default route at a time. Atlas VPN Premium will refuse to connect when it detects a competing Wintun or TAP adapter, but it will not stop the other agent. Coexistence works best when the other agent is configured for split routing on an internal subnet and Atlas VPN Premium handles only the default route.

### How do I purge stored credentials before handing a laptop to another user?

Sign out from the GUI to invalidate the session token, then delete `%APPDATA%\AtlasVPN\account.dat` and `%APPDATA%\AtlasVPN\prefs.json`. Remove `%PROGRAMDATA%\AtlasVPN\config.json` if you also want to clear machine-wide defaults. Uninstalling the MSI does not remove these files, so do this manually on a shared image.

## Notes

Atlas VPN Premium is a commercial product of Atlas VPN; Windows, Wintun, WireGuard, and OpenVPN are trademarks of their respective owners. Documentation reflects the current Windows client and may lag behind shipped builds.