# Python

## Tooling

- Pin the interpreter in `.python-version` for pyenv.
- Create the virtual environment as `.pyenv` in the folder that needs it, and add `.pyenv/` to `.gitignore`.
- Pin every dependency in `requirements.txt` with `==`.
- Use the standard library first: `argparse`, `pathlib`, `json`, `subprocess`, `urllib.request`. Add a third-party package only when the standard library cannot do the job.
- Format and lint with ruff, using the config below. When the project has extensionless Python commands, add their folder to `extend-include`.
- A project `ruff.toml` does not merge with a user-level ruff config. When a project needs its own `ruff.toml`, copy every setting from the config below into it, then add the project's changes.

## Formatting

- Indent with 2 spaces.
- Use double quotes.
- Keep a call on one line until it passes the line length. Do not add trailing commas to force a break.

## Naming

The `_` prefix overrides the shared naming rules for module-private names.

- Prefix module-private helpers, constants, and caches with `_`: `_upload_bytes`, `_TOOLS`.
- Name a script that runs but is never imported in kebab-case: `pdf-merger.py`, or no extension for a command on `PATH`.
- Name a module that is imported in snake_case, because Python cannot import a kebab-case name.

## Scripts

- Start every executable script with `#!/usr/bin/env python3`, and set the executable bit.
- Describe the script and its arguments through argparse: `description=` on the parser, and `help=` on each argument.
- Order the file: shebang, imports, constants, helpers, `main()`, then `if __name__ == "__main__":`.
- Put all the work in `main()`, and keep the `__main__` block to one call.
- Find files relative to the script with `Path(__file__).resolve().parent`.

## Grouping

This section overrides the shared rule for one-line guards. Write every guard as a block on two lines, because `ruff format` splits `if not path: return` onto two lines anyway.

- Leave a blank line before and after each `if`, `for`, `try`, and `with` block. A setup line that feeds the block stays attached above it: `matches = []` directly above its loop.
- Keep a run of guard clauses together, with a blank line after the run.
- A function of 6 lines or fewer needs no blank lines.

## Imports

- Import standard library modules on one line: `import argparse, json, os, re, sys`.
- Use `from module import Name` for single classes and functions: `from pathlib import Path`.
- Keep imports at the top of the file.

## Types and Data

- Do not add type hints to scripts.
- Type every signature in a module the project type-checks, such as one that must pass `mypy --strict`. Use `TypeAlias`, `TypedDict`, `Literal`, and `Protocol` for domain shapes.
- Hold data in plain dicts, lists, and sets.
- Use `typing.NamedTuple` for a small fixed record. Do not use dataclasses or pydantic.
- Write functions, not classes. Use a class only for an exception, a `NamedTuple`, a test case, or a framework base class.

## Errors and Exit Codes

This section overrides the shared rule of one error per failure mode. A script needs one exception class at most.

- When helpers raise errors, define one exception class for the tool, and catch it once in `main()`: `class FleetError(Exception): pass`.
- Raise `ValueError` for a caller mistake, such as an unknown name or a bad argument, before any network call. Say what to pass instead.
- Print errors to stderr as `error: <message>`, and exit with a non-zero code.
- Print an HTTP failure as `error: <Service> API error <code>: <message>`.
- Do not end error messages with a period.
- Do not stop a batch for one failed item. Report the item, and go on.
- Chain a re-raised exception with `raise ... from error`.
- Do not catch `Exception`.
- Exit 0 on success, 1 on any failure, and 2 on a usage error.
- Check required environment variables before any work. When some are missing, print `error: <NAME>, <NAME> not set` to stderr, and exit 1.

## Output

- Write results to stdout. Write errors and warnings to stderr with `print(..., file=sys.stderr)`.
- Prefix stderr messages with `error:` or `warning:`.
- Print machine-readable results with `json.dumps(result, indent=2)`.
- Use `print` in scripts. Use `logging` only where a framework provides the logger.

## Command-Line Arguments

- Parse arguments with argparse, not `sys.argv`.
- Use subcommands with `add_subparsers(dest="command", required=True)`.
- Use `action="store_true"` for flags.

## Subprocess

- Call `subprocess.run([...], capture_output=True, text=True, check=False)` with a list, then check `returncode`.
- Never pass `shell=True`.
- When the external tool can hang, pass `timeout=`.

## Files

- Use `pathlib.Path` for paths, and `read_text()` and `write_text()` for whole files.
- Open CSV files with `newline=""` and `encoding="utf-8-sig"`.

## Docstrings

Do not write docstrings.

Exception: a script that ships with an agent skill opens with a module docstring, because the agent reads it before it runs the script. Write a one-line summary, then `Requires:` for environment variables and `Usage:` with one example per line. Add `Exit codes:` when the script exits with 2. Pass it to argparse: `argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)`.

## Tests

Test with `unittest` from the standard library. For a script, run it in a temporary folder with `subprocess.run`, and assert on the exit code and the output.

## Ruff Config

Save as `ruff.toml`.

```toml
include = ["*.py", "*.pyi", "*.ipynb", "**/pyproject.toml"]
extend-exclude = [".pyenv", ".venv"]
indent-width = 2
line-length = 200

[format]
docstring-code-format = true
docstring-code-line-length = 80
quote-style = "double"
skip-magic-trailing-comma = true

[lint]
ignore = ["E401", "I001"]
```
