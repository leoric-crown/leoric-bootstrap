# CLAUDE.md — leoric-bootstrap

## Status: SLIM curl-pipe entry point

Renamed `ansible-bootstrap` → `leoric-bootstrap` on 2026-05-14: the ansible invocation was removed in commit `22cdce9` (2026-05-13), so the old name was a documentation lie. The crown-jewel SSH/gh auth dance stays; provisioning is now done by chezmoi `run_onchange_*.sh.tmpl` scripts (see related repos).

Usage:

```bash
curl -fsSL "https://raw.githubusercontent.com/leoric-crown/leoric-bootstrap/main/bootstrap.bash?nocache=$(date +%s)" -o /tmp/bootstrap.bash && bash /tmp/bootstrap.bash 2>&1 | tee /tmp/bootstrap.log
```

**Download-then-exec, not pipe-to-bash.** Subprocesses inside the script (notably `brew install` on macOS) read from stdin; if bash itself is consuming the script from stdin (curl-pipe-bash form), those subprocess reads eat the unread portion of the script and bash silently terminates when it hits EOF. Caught the hard way on the M5 Macbook Air first run (2026-05-14). Using `-o /tmp/bootstrap.bash && bash /tmp/bootstrap.bash` makes bash read the script from a file argument; stdin is independent and subprocesses can consume it without scrambling execution.

(`curl` over `wget` — Arch base ships curl, not wget. The `tee` keeps a forensics log.)

**Branches:**
- `main` — current
- `archive/pre-2026-refactor` — preservation snapshot of the ansible-era state

## Crown jewel — DO NOT TOUCH

The following sections of `bootstrap.bash` represent 77 commits of accumulated bugfixes. Do not reorder, refactor for style, or "clean up." Edit only with specific reason and explicit user approval.

### Sudo keepalive (top of script, before `SCRIPTSDIR=`)

Background loop `sudo -n true; sleep 60` with PID captured and killed on EXIT trap. Subtle ordering; commit `85f0f8e` fixed double-agent spawning, commit `2591387` added the proper EXIT trap.

### SSH + gh + known_hosts dance (from `[+] Setting up SSH key for GitHub` to `[+] Pre-seeding github.com host keys`)

Ordering is **load-bearing**:

1. ed25519 keygen at `~/.ssh/id_leoric_ed25519_github` and `~/.ssh/id_ed25519` (idempotent: skips if exists). **New keys always get a passphrase**, one passphrase for both, asked once (see "SSH key passphrase" below). With no terminal, `new_ssh_key` exits 1 before creating anything. After creating a key it checks the key really has a passphrase and stops if not. An existing key is never changed; one without a passphrase gets a warning naming `ssh-keygen -p -f <key>`.
2. ssh-agent spawn guard (only spawns if `SSH_AUTH_SOCK` unset **or** socket file gone — avoids classic double-agent footgun)
3. "Already loaded?" check before adding (`key_in_agent`): the key's fingerprint, from `ssh-keygen -lf <key>.pub` (second field), fixed-string matched in `ssh-add -l`. Until 2026-12-12 it grepped for the key's path, which never matched because the agent lists keys by comment, so every run re-added (and, with a passphrase, re-asked). Loading goes through `add_key_to_agent` (the asked-once passphrase; a failure still stops the script).
4. SSH config heredoc with `IdentitiesOnly yes` (critical — prevents agent from offering wrong keys + getting rate-limited by GitHub)
5. **`insteadOf "https://github.com/" → git@github.com:`** rewrite, so subsequent HTTPS-style URLs resolve via SSH key. **Script-scoped since 2026-11-16** (git env-config `GIT_CONFIG_COUNT`/`KEY_0`/`VALUE_0`), never written to `~/.gitconfig`; see below.
6. SSH probe (`github_ssh_ok`): if GitHub already accepts the key, steps 6a/6b are skipped entirely, so a provisioned box never needs the scope refresh (which opens a browser).
   - 6a. `gh auth` with a `write:public_key` (or `admin:public_key`) scope — login or refresh.
   - 6b. `gh ssh-key add` with title `<hostname -s> bootstrap <date>`, skipped if the key material is already listed; then the probe runs again and reports. **This is what solves the chicken-and-egg** of "need GitHub access to clone the repos containing GitHub credentials."
7. `ssh-keyscan github.com >> ~/.ssh/known_hosts` (idempotent grep). Commit `b266f24` added this to fix the first-clone yes/no prompt.

Commits `9092f78` ("defer ssh-key add till later") and `b266f24` (known_hosts) explicitly fixed ordering bugs. **Do not reorder.**

### `insteadOf` rewrite, script-scoped (set in the SSH dance, cleared at `[+] Running chezmoi config`)

The rewrite lives only in the script's environment (`GIT_CONFIG_COUNT=1` + `GIT_CONFIG_KEY_0`/`VALUE_0`) and is `unset` right before the chezmoi pull/apply, so the chezmoi-managed `~/.gitconfig` is the only URL-rewrite source from then on. Until 2026-11-16 it was `git config --global` + `--unset`. On a provisioned box that wrote into the chezmoi-managed `~/.gitconfig`, and the unset left an empty `[url "git@github.com:"]` section behind, which made `chezmoi update` stop and ask about an externally modified file.

### SSH key passphrase, asked once (owner's decision 2026-12-12)

> **Status: UNTESTED on a fresh machine.** Tested only with throwaway keys in a scratch folder (2026-12-12), never in a real first run. The next fresh-machine run is the test; steps in `docs/fresh-machine-test.md`, fallback (pinned `747ca21`) in the README warning.
>
> **Rule for agents:** until a fresh-machine run succeeds, don't describe this flow as tested. When one succeeds, remove this status note, the README warning ("SSH key passphrase: untested on a fresh machine") and the `UNTESTED` comment in `bootstrap.bash`, and record here the date and the OpenSSH version (`ssh -V`) of that run.

One passphrase protects both keys. On a fresh machine it's typed twice in total (enter + confirm), not once per key and once more per `ssh-add`.

- `ask_ssh_passphrase` asks the first time a key has to be created or loaded, never otherwise: a re-run with both keys in the agent asks nothing. It prints one line saying the passphrase is for every key the script creates or loads, reads `/dev/tty` with no echo, asks twice, and asks again on an empty answer or a mismatch. The value lives in an unexported shell variable.
- ssh-keygen and ssh-add get it through an askpass helper: a `mktemp` script, mode 700, that holds no secret and prints `$BOOTSTRAP_SSH_PASSPHRASE`. `SSH_ASKPASS`, `SSH_ASKPASS_REQUIRE=force` and that variable are set on those command lines only, never exported. Never `-N`/`-P` or any other argument, never a file that holds the passphrase.
- The helper prints nothing for ssh-add's `Bad passphrase, try again` prompt, so ssh-add gives up instead of looping. That's the case of an existing key with a different passphrase: the script then runs a plain `ssh-add` on the terminal for that key.
- After the ssh-add step, `ssh_passphrase_forget` unsets the variable and removes the helper. The EXIT trap (the sudo keep-alive's, extended) also removes the helper if the script stops earlier.
- Needs OpenSSH 8.4+ (`SSH_ASKPASS_REQUIRE`; checked from `ssh -V`). Verified on 10.5p1 only. Older: a one-line notice, then each command asks per key on the terminal, and the `ssh-keygen -p` loop refuses an empty passphrase.
- **Known limit:** while each ssh-keygen/ssh-add runs, the passphrase is in that command's environment, readable by other processes of the same user.
- Nothing in the `| tee` log can carry it: the prompts and the answer go only to `/dev/tty`, and the helper's output goes to ssh-keygen/ssh-add, not stdout.

## Safe to re-run on any machine (2026-11-16)

The contract: a re-run on an already-provisioned box changes nothing that's already right, and never does anything destructive. Targets: leoric-ws and leoric-hp (Omarchy 4.x; leoric-ws left 3.x on 2026-11-29, so no box has frozen packages any more), leomba (macOS), predora (Fedora). What enforces it:

- **Packages:** the index is refreshed lazily, only before an install that's actually needed. Arch never does a bare `pacman -Sy` (that's a partial upgrade); installs use `pacman -Syu --needed`. A box with git/curl/sudo/gh already present never touches the package manager.
- **gsettings dark theme** is skipped on Omarchy (either generation); its theme system owns gtk-theme/color-scheme.
- **chezmoi** is installed only when it's missing (`~/.local/bin`); upgrades are `chezmoi upgrade`.
- **Omarchy 4 tools:** `~/.local/share/mise/shims` is appended to PATH, so the gh/claude probes find Omarchy's mise copies and don't install duplicates.
- **SSH keys:** an existing key is never regenerated or changed; a key without a passphrase only gets a warning line. A key already in the agent (matched by fingerprint) isn't re-added, so a re-run with both keys loaded asks nothing. New keys are passphrase-protected, so a run that creates or loads a key needs a terminal (it already did, for `sudo -v`).
- **GitHub key:** the SSH probe comes first; scope and upload run only when GitHub refuses the key.
- **`~/scripts`** (`sync_repo`): it's cloned if missing, otherwise fast-forwarded only. If the checkout is on another branch, has uncommitted changes or has diverged, the script warns and leaves it alone. There's no `reset --hard` and no branch switching.
- **chezmoi apply:**
  - The pull (`chezmoi update --apply=false`) and the apply run as separate steps, and the pending run-scripts are listed in between.
  - If `install-packages` is pending on a box chezmoi has provisioned before (`~/.config/chezmoi/chezmoistate.boltdb` exists), the script asks first, default no. That script runs `pacman -Syu` / brew upgrades, and it's the guard for leoric-ws's freeze.
  - A first provision doesn't ask.
- **First-init branch:** `DOTFILES_BRANCH=<branch>` as an env var; it's ignored once chezmoi is initialized.
- **bash 3.2:** a fresh Mac runs this with `/bin/bash` 3.2. With `set -u`, an empty `"${arr[@]}"` is an unbound-variable error there, so use `${arr[@]+"${arr[@]}"}`.

## OS branches

### Active targets

- **Arch (pacman)** — Omarchy: leoric-ws, leoric-hp
- **Darwin (brew)** — leomba (verified 2026-05-14)
- **Fedora (dnf)** — predora, dormant

### Passive / unmaintained

- **apt** — Debian/Ubuntu/WSL. WSL was the only recent consumer (now EPAM-gone), but keeping the branch is cheap insurance for Ubuntu VMs, Raspberry Pi setups, loaned-laptop scenarios. Don't actively maintain; don't delete.

## Don't

- Don't reorder the SSH + gh + known_hosts dance.
- Don't "modernize" the sudo keepalive without testing on a clean VM.
- Don't add new flags to the arg parser without thinking about curl-pipe UX (parser currently removed; the curl-pipe contract is zero args).
- Don't delete the apt branch.
- Don't merge `bootstrap.bash` and the helper menu (`[+] Running optional helper scripts`: pi-keys, mnt_shared, BitLocker) until the menu has been extracted cleanly to a post-bootstrap script.
- Don't add a step that only works on first run. Every step must be safe to repeat on a provisioned box (see the section above).

## Related repos

- `~/.local/share/chezmoi/` — provisioning destination. `chezmoi apply` runs the `run_onchange_*.sh.tmpl` scripts that replaced the ansible roles (the `~/ansible/` repos are gone).
- `~/scripts/` (`leoric-scripts` repo) — host of helper scripts referenced by the helper menu (Pi/Samba/BitLocker tooling).
