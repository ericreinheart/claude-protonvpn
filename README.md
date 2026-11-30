# claude-vpn

Lets Claude Code connect, switch, and disconnect Proton VPN on a Mac. It uses WireGuard configs from Proton and `wg-quick`, with a sudoers rule so Claude can run `wg-quick` without a password prompt.

## Setup

1. Download WireGuard configs from your Proton account (Downloads, WireGuard configuration). Rename each file to 15 characters or fewer, such as `us-fl.conf`. WireGuard rejects longer interface names.

2. Install WireGuard and move the configs into place:

   ```bash
   brew install wireguard-tools
   sudo mkdir -p /opt/homebrew/etc/wireguard
   sudo mv ~/Downloads/*.conf /opt/homebrew/etc/wireguard/
   sudo chmod 600 /opt/homebrew/etc/wireguard/*.conf
   ```

3. Let your user run `wg-quick` and `wg` without a password:

   ```bash
   echo "$(whoami) ALL=(root) NOPASSWD: /opt/homebrew/bin/wg-quick, /opt/homebrew/bin/wg" | sudo tee /etc/sudoers.d/wireguard
   sudo chmod 440 /etc/sudoers.d/wireguard
   ```

4. Put the `vpn` script on your PATH:

   ```bash
   ln -s "$PWD/bin/vpn" /opt/homebrew/bin/vpn
   ```

5. Append `CLAUDE.md.snippet` to `~/.claude/CLAUDE.md` and edit the `Available` line to list your config names.

On an Intel Mac, replace `/opt/homebrew` with `/usr/local` in every step.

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

- Only one WireGuard tunnel runs at a time. `vpn up` disconnects the active one first.
- Never commit `.conf` files. They hold your WireGuard private key. `.gitignore` excludes them.
- In zsh, don't paste a command with a trailing `# comment`. zsh passes the comment words to the command as arguments unless `interactive_comments` is set.
