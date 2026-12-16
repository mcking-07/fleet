# Bash

## Shebang and Strict Mode

- Start every executable script with `#!/usr/bin/env bash`.
- Leave one blank line after the shebang, then write `set -euo pipefail`.
- Do not set strict mode in a file that is only sourced. The caller sets it.
- Write for bash 3.2, so one script runs unchanged on Linux and on macOS, where `/bin/bash` is still 3.2. Do not use `declare -A`, `mapfile`, `readarray`, `${var,,}`, or `&>>`.
- Use only flags that work the same in the GNU tools on Linux and the BSD tools on macOS. When a command differs, such as `sed -i` or `stat`, check `uname` once and branch.

## Files

- Name a command that runs from `PATH` with no extension: `nolid`, `sign`.
- Use `.sh` for a file that is sourced, and for a script that runs by path inside a project, such as `entrypoint.sh`.
- Set the executable bit on every script that is not sourced.
- Ship a command-line tool with `install` and `uninstall` scripts. Install into `~/.local/bin`. Make both safe to run twice.

## Layout

This section overrides the shared rule against `switch`. Bash 3.2 has no associative arrays, so `case` is the dispatch.

- Put the work in functions. Keep top-level code to constants and the entry logic.
- Order the file: shebang, strict mode, constants, functions, then the entry logic at the bottom.
- Call functions from the entry logic with their arguments: `prune "${2:-7}"`.
- Indent with 2 spaces. Do not use tabs.
- Indent `case` labels one level inside the `case` line.
- Separate functions and logical steps with one blank line.

## Kinds of Script

- A command, run from `PATH` with subcommands, has one function per subcommand. The entry logic is a `case` on `${1:-status}` that calls them: `on) start ;;`, `prune) prune "${2:-7}" ;;`.
- A command that parses flags puts the parsing in a `main` function, and calls it as `main "$@"` on the last line.
- A process, which runs steps in order such as a setup or a deploy, has one function per step, named `step_<name>`. The entry logic runs the steps named in the arguments, or every step in order when there are none, so one step can run again alone.
- A library, which other scripts source, holds only functions. It has no strict mode and no top-level code.
- A wrapper, which sets up the environment for one program, has no functions. It exports its settings and ends with `exec <program> "$@"`.
- An entrypoint, which a container runs, prepares the environment and ends with `exec "$@"`, so the program becomes the container's main process. When the image has no bash, write it for `sh`: `#!/bin/sh`, `set -eu`, and `[ ]` for tests.
- A short script with one job and no branches, such as a signing step or a migration, may run top to bottom without functions.

## Naming

This section overrides the shared naming table for globals.

- Name every global variable in SCREAMING_SNAKE_CASE. Declare a global that never changes with `readonly`.
- Name local variables in snake_case.
- Name functions in snake_case, with one word where it reads well: `port`, `prune`, `resolve`.
- Name a function that answers a yes or no question with a bare adjective: `healthy`, `stale`. It returns a status and prints nothing.
- Name the script folder variable `SCRIPT_DIR`, and set it with `SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"`.

## Variables and Quoting

- Declare every function variable with `local`.
- Declare a local on its own line before you assign command output to it: `local battery`, then `battery=$(percent)`.
- Double-quote every expansion.
- Expand an array that can be empty as `${args[@]+"${args[@]}"}`, because bash 3.2 treats an empty array as unbound under `set -u`.
- Write `"$VAR"`. Add braces only when text follows the name: `"${NAME}.pub"`.
- Use `$(...)`. Never use backticks.
- Read a required input with `${1:?usage: <tool> <arg>}` or `${VAR:?set VAR}`. Read an optional input with `${VAR:-default}`.
- Hold lists in arrays, and expand them as `"${list[@]}"`.

## Conditions

- Use `[[ ]]` for tests. Do not use `[ ]` or `test`.
- Use `==` and `=~` inside `[[ ]]`.
- Use `(( ))` for numeric comparisons and `$(( ))` for arithmetic.
- Write a guard on one line with `||` or `&&`: `[[ -f "$DB_FILE" ]] || return 0`.
- Check that a command exists with `command -v <name> &>/dev/null`.
- Silence a command with `&>/dev/null`.

## Arguments and Usage

- Take one or two inputs as positional arguments.
- Give a tool with subcommands a `status` default.
- Parse flags with a `while [[ $# -gt 0 ]]` loop around a `case`. Do not use `getopts`.
- On an unknown subcommand or flag, print `usage: <tool> [a|b|c]` to stderr, and exit 1.
- On `-h` or `--help`, print the usage to stdout, and exit 0.
- Write long usage text in a quoted heredoc: `cat <<'EOF'`.

## Errors and Exit Codes

- Write every error to stderr with `>&2`.
- Start an error with `error:` and one space, after the `[!]` sigil when the script uses sigils. Do not end it with a period.
- When a script has more than two error exits, define one helper, and use it in one-line guards: `fail() { printf '[!] error: %s\n' "$*" >&2; exit 1; }`.
- Exit 1 on every failure. Exit 0 when there is nothing to do. Use no other exit codes.
- Remove temporary files and secrets in a cleanup function registered with `trap <function> EXIT`.

## Output

- Write status lines to stdout.
- When another program reads a command's output, print only the value to stdout, and no status lines: `echo "$CERT_FILE"`.
- Write status lines in lowercase, and name the subject first: `[+] nolid enabled.`
- End an action line with a period, and an in-progress line with `...`.
- Print a `status` command as one line of fields split by ` | `: `[+] p0: on | healthy | port [3000]`.
- Do not use colors or `echo -e`.

## Wrappers

Export each setting as `export VAR="${VAR:-default}"`, so the caller can override it.

## Checks

When `shellcheck` is installed, run it on every script you write, and fix what it reports. When a finding is wrong, disable it on that line with `# shellcheck disable=SC<code> # <reason>`.
