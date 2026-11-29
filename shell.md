# Shell scripts

- **Fail fast:** bash scripts start with `set -euo pipefail` (POSIX sh: `set -eu`). Flag scripts that carry on after a
  failed command, and pipelines whose failure is hidden.
- **Quote expansions** (`"$var"`, `"$@"`, `"$(cmd)"`). Unquoted variables in paths, `rm`, `[ ]` tests and loops are
  bugs waiting for a space or glob character.
- **No `curl | sh`** or downloading and running code without checking it: pin a version and verify a checksum or
  signature before using what was downloaded.
- **Temporary files** come from `mktemp`, are cleaned up with a `trap`, and are never fixed names in `/tmp`.
- **Destructive commands** (`rm -rf`, `dd`, overwriting config) never take a path that could be empty or unexpanded
  (`rm -rf "$DIR/"` with `DIR` unset). Check the variable first or use `${DIR:?}`.
- **Running as root in a path someone else controls** (a user's home folder, `/tmp`) is flagged: a symlink can point
  the command at system files. Do that work as the owning user.
- **Secrets** never go on the command line (visible in `ps`) or into logs; read them from a file or stdin.
- **Portability:** say which shell the script needs in its shebang, and don't use bash features under `#!/bin/sh`.
- `shellcheck` should pass; a deliberate exception carries a `# shellcheck disable=SCxxxx` comment saying why.
