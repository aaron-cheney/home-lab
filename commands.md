# Command Cheat Sheet

## Networking

### `ip a` (Linux)
Shows network interfaces, IP addresses, and MAC addresses.
- `inet` = IPv4 address (e.g., 192.168.18.128/24)
- `link/ether` = MAC address
- `inet6 fe80::` = IPv6 link-local (ignore for now)

### `ifconfig` (Linux, older)
Same info as `ip a`, older tool.

### `ipconfig getifaddr en0` (macOS)
Prints the Mac's IPv4 address on Wi-Fi (en0).

## Reading IP addresses

| What you see | What it is |
|---|---|
| `192.168.18.128` | Device's IPv4 address (look on `eth0` / `en0`) |
| `/24` or `255.255.255.0` | Netmask: which part is the network |
| `x.x.x.255` | Broadcast: everyone on this network |
| `127.0.0.1` | Loopback (IPv4): the machine talking to itself |
| `::1` | Loopback (IPv6) |
| `fe80::...` | IPv6 link-local |
| `00:0c:29:...` | MAC address (`00:0c:29` = VMware) |
| `ff:ff:ff:ff:ff:ff` | Layer 2 broadcast MAC (ARP requests go here) |

**Rule:** For "what's my IP," look for `inet` on the real interface (`eth0` / `en0`). Skip `lo`, `inet6`, and `.255`.

## Files & navigation

### `mkdir -p <folder>`
Make a folder (`-p` = no error if it already exists).

### `cd <folder>`
Change directory. `cd ~` will change the directory to  home.

### `ls`
List files. `ls ~/whatever*` lists files matching a pattern.

### `cat <file>`
Prints a file's contents to the screen.

### `rm <file>`
Deletes a file. Use carefully -  No trash can, so it's gone.

### `nano <file>`
Open a file in the nano text editor.
- Ctrl+O, Enter = save
- Ctrl+X = exit
- Ctrl+K = cut a line, Ctrl+U = paste it
- Ctrl+W = search

## Git

### `git --version`
Check git is installed.

### `git config --global user.name "Name"`
### `git config --global user.email "email"`
Set who your commits are from (use GitHub's noreply email).

### `git config --global init.defaultBranch main`
New repos start on `main`.

### `git config --list`
Show current git settings.

## SSH

### `ssh-keygen -t ed25519 -C "label"`
Create an SSH key pair in `~/.ssh/`.
- `id_ed25519` = **private** key. Never share.
- `id_ed25519.pub` = **public** key. Safe to give to GitHub.
- Press Enter at the file prompt to use the default location.

### `ssh-keygen -p -f ~/.ssh/id_ed25519`
Change the key's passphrase (public key stays the same).

### `ssh -T git@github.com`
Test the SSH connection to GitHub. Verify the fingerprint against GitHub's docs the first time.


### `git remote -v`
List remotes (where the GitHub copy lives).

### `git remote remove <name>`
Delete a remote (e.g., a typo like `orgin`).

### Git workflow: edit → add → commit → push
```
git status
git add <file>
git commit -m "message"
git push
```
Always read `git status` before `git add`. Never commit passwords, keys, or recovery codes.

## Admin

### `sudo <command>`
Run one command with admin rights (asks for *your* password).

### `sudo apt update`
Refreshes the list of available packages and their latest versions.

### `sudo apt install <package>`
Installs software packages.

### `rmdir <folder>`
Deletes an **empty** folder.

