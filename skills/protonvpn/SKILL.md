---
name: protonvpn
description: Connect, disconnect, switch, or check Proton VPN on this computer with the `vpn` command. Use when the user asks to turn the VPN on or off, change VPN country or server, check whether the VPN is connected, or check their public IP.
---

# Proton VPN

The `vpn` command wraps `wg-quick` with Proton's WireGuard configs. They live in `$(brew --prefix)/etc/wireguard/` on macOS and `/etc/wireguard/` on Linux. Sudo rules let it run without a password.

| Task | Command |
| --- | --- |
| List servers | `vpn list` |
| Connect or switch | `vpn up <name>` |
| Disconnect | `vpn down` |
| Show the active connection | `vpn status` |
| Show the public IP | `vpn ip` |

Run `vpn list` to match what the user asks for, such as "Florida" or "US", to a config name. If no config fits, say so and list the ones that exist. Don't guess.

`vpn up` disconnects the active tunnel first and prints the new public IP. Report that IP to the user.

Always disconnect with `vpn down`, never `wg-quick down`. On macOS, `vpn down` also resets DNS if `wg-quick` leaves Proton's server, 10.2.0.1, set on a network service. With that address left set, websites stop loading even though the connection works.

If sites still don't load after a disconnect on macOS, run `networksetup -getdnsservers Wi-Fi`. If it shows 10.2.0.1, run `sudo networksetup -setdnsservers Wi-Fi Empty`. On Linux, check `/etc/resolv.conf` for 10.2.0.1.

New configs come from account.protonvpn.com, under Downloads, then WireGuard configuration. The user downloads them. Config names must be 15 characters or fewer.
