# AGENTS.md

## Project overview

**z** is a shell directory jumper (rupa/matrixj fork). It tracks visited directories in a plain-text database (`~/.z` by default) and jumps to the best frecency match via the `z` command.

There is no build step, package manager, test suite, or long-running service. Development and testing happen in an interactive **bash** (or **zsh**) shell after sourcing `z.sh`.

## Key files

| File | Purpose |
|------|---------|
| `z.sh` | Main script — `_z` function, alias, tab completion, PROMPT_COMMAND/precmd hooks |
| `README` | User documentation (install, usage, frecency algorithm) |
| `z.1` | Groff man page source |

## Standard commands

There are no `make`, `npm`, or CI targets in this repository.

**Load z in the current shell session:**

```bash
source /workspace/z.sh
```

**Persistent install (optional):** add `. /workspace/z.sh` to `~/.bashrc` or `~/.zshrc`.

**Manual end-to-end smoke test** (uses an isolated data file):

```bash
export _Z_DATA="/tmp/z-test.z"
rm -f "$_Z_DATA"
source /workspace/z.sh
mkdir -p /tmp/z-demo-foo /tmp/z-demo-bar
_z --add /tmp/z-demo-foo
_z --add /tmp/z-demo-bar
_z --add /tmp/z-demo-foo
cd /
z -l foo    # list matches
z foo       # jump to /tmp/z-demo-foo
pwd
```

## Cursor Cloud specific instructions

- **No dependency install step.** The repo is three files; the VM only needs standard Unix tools (`bash`, `awk`, `date`, `mktemp`, `sort`, `grep`, `mv`, `rm`) which are present on the base image.
- **Shell:** Use **bash** for development and testing. **zsh** is not installed on the default Cloud VM image; install it only if you need to verify zsh-specific paths (`precmd_functions`, `compctl`).
- **No services to start.** Nothing listens on a port. Testing is interactive shell usage after `source z.sh`.
- **Isolated test data:** Set `_Z_DATA` to a temp path (see smoke test above) so agent sessions do not overwrite a developer's real `~/.z`.
- **First-run noise:** The first `_z --add` before the data file exists may print a harmless "No such file or directory" message while creating the database; subsequent calls work normally.
- **Man page:** `man -l z.1` may fail on minimized Ubuntu images without `man-db` / `unminimize`; the README covers the same content.
- **Lint / tests / build:** Not applicable — there is no linter config, test runner, or compile step for this project.
