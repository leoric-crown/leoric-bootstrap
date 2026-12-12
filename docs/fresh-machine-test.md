# Fresh-machine test: SSH key passphrase (asked once)

The passphrase flow changed on 2026-12-12 and has been tested only with throwaway keys in a
scratch folder. The first real run on a fresh machine is its test. Run the bootstrap the
README's way, from a real terminal (the console, or `ssh -t` from another machine), and check
the steps below as it goes.

If it fails, use the pinned previous version from the README's warning, then add a passphrase to
each key with `ssh-keygen -p -f <key>`.

## First run

| At | Do | Expect |
|---|---|---|
| `[+] Generating new SSH key at ~/.ssh/id_leoric_ed25519_github` | — | One line: `One passphrase protects every SSH key this script creates or loads. It's asked once.`, then `SSH key passphrase:` |
| `SSH key passphrase:` | Press Enter (empty) | `An empty passphrase is not accepted.`, asked again |
| same | A passphrase, then a different one at `Same passphrase again:` | `The passphrases don't match; try again.`, asked again |
| same | The real passphrase, twice | GitHub key made; nothing you type is shown |
| `[+] Generating personal SSH key at ~/.ssh/id_ed25519` | — | Made with the same passphrase, **no prompt** |
| `[+] Adding SSH key to agent` / `personal SSH key` | — | `Identity added` twice, **no prompt** |
| `[+] Checking GitHub SSH access` | — | Refused (new key), then gh login in the browser, upload, `GitHub now accepts` |
| chezmoi init and the `~/scripts` clone | — | No passphrase prompt (the agent holds the key) |
| `chezmoi apply` | — | The two keys are already there. Any other key chezmoi's own generator creates asks for its passphrase separately (not part of this flow) |

The prompt pair you answer for real is the only one in the SSH section: two entries in total.

## After the first run

- `ssh-keygen -y -f ~/.ssh/id_ed25519 >/dev/null`, then the same for
  `~/.ssh/id_leoric_ed25519_github`: each asks for a passphrase, and the one you chose opens both.
- `grep -c -e 'SSH key passphrase' -e 'Same passphrase again' /tmp/bootstrap.log` → `0`. The
  prompts went to the terminal, not through `tee`. Search the log for the passphrase itself
  too: no match.
- `ls "${TMPDIR:-/tmp}"/bootstrap-askpass.* 2>/dev/null` → nothing. The helper is gone.
- `ssh -V`: note the OpenSSH version.

## Second run (same command, same login session)

Both keys "already exists", no warning; `SSH key already loaded in agent` and
`Personal SSH key already loaded in agent`; **no passphrase prompt**; GitHub accepts the key; no
browser step.

After a reboot or in a new login (agent empty): one prompt pair, then both keys load.

## When it passes

Remove the warning from README.md and the status note in CLAUDE.md ("SSH key passphrase, asked
once"), and the `UNTESTED` comment in bootstrap.bash. Record the date and the OpenSSH version in
CLAUDE.md.

## Cleanup, if the machine was only a test

Delete its key from GitHub: `gh ssh-key list`, then `gh ssh-key delete <id>` for the one titled
`<hostname> bootstrap <date>`.
