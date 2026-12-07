# claude-protonvpn

Lets Claude Code connect, switch, and disconnect Proton VPN on macOS or Linux. It uses WireGuard configs from Proton and `wg-quick`, with a sudoers rule so Claude can run `wg-quick` without a password prompt.

## Why WireGuard

Proton has no official MCP server. Its official CLI runs only on Linux, and running it in a VM or container would route only that VM's traffic. Driving the Proton Mac app through computer use works but is slow and unreliable. `wg-quick` is a plain command that works the same way on both systems, so Claude Code can run it directly.

## Setup

1. Sign in at account.protonvpn.com and go to Downloads, then WireGuard configuration. Choose macOS or GNU/Linux, pick a server, and click Create. Repeat for each server you want. Picking specific servers needs a paid plan, and each config file connects to one server. Rename each file to 15 characters or fewer, such as `us-fl.conf`. WireGuard rejects longer interface names.

2. Follow the steps for your system below.

3. Install the Claude Code skill so Claude knows to use `vpn`:

   ```bash
   ln -s "$PWD/skills/protonvpn" ~/.claude/skills/protonvpn
   ```

### macOS

1. Install WireGuard and move the configs into place:

   ```bash
   brew install wireguard-tools
   sudo mkdir -p /opt/homebrew/etc/wireguard
   sudo mv ~/Downloads/*.conf /opt/homebrew/etc/wireguard/
   sudo chmod 600 /opt/homebrew/etc/wireguard/*.conf
   ```

2. Let your user run `wg-quick`, `wg` and `networksetup` without a password. `vpn down` uses `networksetup` to reset DNS when `wg-quick down` leaves it pointing at Proton:

   ```bash
   echo "$(whoami) ALL=(root) NOPASSWD: /opt/homebrew/bin/wg-quick, /opt/homebrew/bin/wg, /usr/sbin/networksetup" | sudo tee /etc/sudoers.d/wireguard
   sudo chmod 440 /etc/sudoers.d/wireguard
   ```

3. Put the `vpn` script on your PATH:

   ```bash
   ln -s "$PWD/bin/vpn" /opt/homebrew/bin/vpn
   ```

On an Intel Mac, replace `/opt/homebrew` with `/usr/local` in every step.

### Linux

1. Install WireGuard with your package manager, such as `sudo apt install wireguard-tools` or `sudo dnf install wireguard-tools`. Proton's configs set a DNS server, and `wg-quick` needs a `resolvconf` command to apply it. If `wg-quick up` fails with `resolvconf: command not found`, install `openresolv`. On a system that uses systemd-resolved, you can instead run `sudo ln -s /usr/bin/resolvectl /usr/local/bin/resolvconf`.

2. Move the configs into place. `vpn` lists configs and checks that they exist without sudo, so the directory has to be readable. The key files stay root-only:

   ```bash
   sudo mkdir -p /etc/wireguard
   sudo chmod 755 /etc/wireguard
   sudo mv ~/Downloads/*.conf /etc/wireguard/
   sudo chmod 600 /etc/wireguard/*.conf
   ```

3. Let your user run `wg-quick` and `wg` without a password:

   ```bash
   echo "$(whoami) ALL=(root) NOPASSWD: $(command -v wg-quick), $(command -v wg)" | sudo tee /etc/sudoers.d/wireguard
   sudo chmod 440 /etc/sudoers.d/wireguard
   ```

4. Put the `vpn` script on your PATH:

   ```bash
   sudo ln -s "$PWD/bin/vpn" /usr/local/bin/vpn
   ```

## Usage

```bash
vpn list          # config names
vpn up us-fl      # connect, printing the new public IP
vpn status
vpn down
vpn ip
```

In Claude Code you can say "connect to the Florida VPN" or "turn off the VPN".

## Notes

- Quit the Proton VPN app while you use this so the two don't conflict.
- Only one WireGuard tunnel runs at a time. `vpn up` disconnects the active one first.
- Never commit `.conf` files. They hold your WireGuard private key. `.gitignore` excludes them.
- In zsh, don't paste a command with a trailing `# comment`. zsh passes the comment words to the command as arguments unless `interactive_comments` is set.
