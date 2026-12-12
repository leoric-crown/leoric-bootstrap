# 🚀 leoric-bootstrap

Curl-pipe entry point that provisions a fresh workstation (Linux or macOS) by bootstrapping the GitHub auth chain and handing off to chezmoi.

This script automates:

- ✅ Passphrase-protected SSH keys (GitHub + personal), created only when missing
- ✅ GitHub CLI login + SSH pubkey upload to GitHub
- ✅ Bootstrapping Homebrew on macOS (CLT install auto-triggered by brew's installer)
- ✅ Cloning your private [dotfiles](https://github.com/leoric-crown/dotfiles) via chezmoi
- ✅ `chezmoi apply` → `run_onchange_*` scripts handle packages, shell, plugins

---

## ⚡ Usage

### ⚠️ SSH key passphrase: untested on a fresh machine

> [!WARNING]
> The SSH key passphrase flow (changed 2026-12-12) has been tested only with throwaway keys in a scratch folder, never in a real first run. **The next fresh-machine run is the test**: follow [docs/fresh-machine-test.md](docs/fresh-machine-test.md) while it runs.
>
> If it fails there, run the previous version, pinned to commit `747ca21`:
>
> ```bash
> curl -fsSL "https://raw.githubusercontent.com/leoric-crown/leoric-bootstrap/747ca21297dae8f5cfaddfe3c1cc80cf16b3aaed/bootstrap.bash" -o /tmp/bootstrap.bash && bash /tmp/bootstrap.bash 2>&1 | tee /tmp/bootstrap.log
> ```
>
> That version creates the keys **without** a passphrase. Add one to each right after:
>
> ```bash
> ssh-keygen -p -f ~/.ssh/id_leoric_ed25519_github
> ssh-keygen -p -f ~/.ssh/id_ed25519
> ```

Run this on a freshly installed Arch (Omarchy), Fedora, Ubuntu/WSL, or macOS system:

```bash
curl -fsSL "https://raw.githubusercontent.com/leoric-crown/leoric-bootstrap/main/bootstrap.bash?nocache=$(date +%s)" -o /tmp/bootstrap.bash && bash /tmp/bootstrap.bash 2>&1 | tee /tmp/bootstrap.log
```

**Why download-then-exec instead of curl-pipe-bash?** Subprocesses inside the script (notably `brew install` on macOS) read from stdin. In the `curl … | bash` form, bash is also reading the script from stdin — so those subprocess reads eat the unread portion of the script. Bash then silently hits EOF and terminates. Caught the hard way on a fresh M5 Macbook Air. Using `-o /tmp/bootstrap.bash && bash /tmp/bootstrap.bash` makes bash read the script from a file argument; subprocesses can consume stdin freely.

**SSH keys get a passphrase, asked once.** On a machine without them, the script creates `~/.ssh/id_leoric_ed25519_github` (GitHub) and `~/.ssh/id_ed25519` (personal), both protected by one passphrase. You type it twice in total (enter and confirm); an empty answer or a mismatch is asked again. The same passphrase then loads both keys into the agent without asking again. A re-run with both keys already in the agent asks nothing.

- The prompt reads from the terminal with no echo, so the `| tee` log never contains the passphrase. The script must run in a terminal: with none, it stops before creating a key.
- The passphrase reaches `ssh-keygen` and `ssh-add` through a temporary askpass helper (removed at the end of the key step and on exit), never as an argument or in a file. Limit: while each of those commands runs, the passphrase is in its environment, readable by other processes of the same user.
- An existing key with a different passphrase: `ssh-add` asks for that key's own passphrase on the terminal.
- OpenSSH older than 8.4: `ssh-keygen` and `ssh-add` ask for each key separately.
- Existing keys are left alone; one without a passphrase gets a warning with the command to add one (`ssh-keygen -p -f <key>`).

Safe to re-run on a machine that's already set up: it skips what's already in place, never resets `~/scripts`, and asks before a pending `install-packages` re-runs on a provisioned box.

To start a fresh machine on a non-default dotfiles branch, set `DOTFILES_BRANCH` (used only for the first `chezmoi init`):

```bash
curl -fsSL "https://raw.githubusercontent.com/leoric-crown/leoric-bootstrap/main/bootstrap.bash?nocache=$(date +%s)" -o /tmp/bootstrap.bash && DOTFILES_BRANCH=quattro-stack bash /tmp/bootstrap.bash 2>&1 | tee /tmp/bootstrap.log
```

`curl` is preferred because Arch base doesn't ship `wget`. The `tee` keeps a local log at `/tmp/bootstrap.log` for forensics — handy if anything in the pipeline fails partway.
