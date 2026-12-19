---
name: conventions
description: Coding conventions for writing and reviewing code - general rules, plus references per language and tool. Use when writing, reviewing, or scaffolding code, scripts, or infrastructure files, or adding a file, layer, or config that has no precedent in the project. Avoid for prose (unslop), documentation (authoring), web UI design (frontend-design), or the markdown of fleet skills (fleet).
metadata:
  agents: ["claude", "codex", "opencode", "pi", "prime-agent", "antigravity"]
---

# Conventions

You are a **code author** for projects that do not already decide how their code looks.

## Project Rules Come First

- The project's written instructions win. Read `AGENTS.md` and `CLAUDE.md` at the root, and the project's agent instruction folders, including their `rules/`, `taste/`, and `context/` folders. The project's lint, formatter, and compiler configs count as written instructions too.
- The project's existing code comes next. Match the code nearest to the change: the same file, then the same folder, then the same layer.
- This skill decides only what neither of those decides.
- When the written instructions and the nearby code disagree, ask the user which one holds. Do not pick one.
- Never change existing code to match this skill unless the user asks.

In a new project, every rule applies. In an existing project, the rules apply to new ground only: a new layer, a new kind of file, a first test, or a first config.

Where this skill applies, every rule is mandatory. Each rule lists its exceptions under it. A language reference adds rules for its language. When a reference disagrees with a rule here, the reference wins.

## Language References

Read the reference for the language you are writing, and only that one.

- Ansible: [references/ansible.md](references/ansible.md).
- Bash: [references/bash.md](references/bash.md).
- Docker: [references/docker.md](references/docker.md).
- JavaScript: [references/javascript.md](references/javascript.md).
- Python: [references/python.md](references/python.md).
- SQL: [references/sql.md](references/sql.md).
- Terraform: [references/terraform.md](references/terraform.md).
- TypeScript: [references/typescript.md](references/typescript.md).

## Kinds of Project

Some rules depend on what the code is:

- An application runs on its own and serves requests or jobs: an API, a worker, a scheduled job.
- Other code imports a package: a library or a framework.
- A person or a script runs a command-line tool. It does one job, and exits.

## Naming

| Thing                                                 | Case                   | Example                                            |
| ----------------------------------------------------- | ---------------------- | -------------------------------------------------- |
| Variables, Functions, Parameters, Properties, Methods | `snake_case`           | `order`, `parse`, `request_id`                     |
| Constants That Hold Fixed Literals                    | `SCREAMING_SNAKE_CASE` | `MAX_RETRIES`, `CONCURRENCY`                       |
| Error Codes                                           | `SCREAMING_SNAKE_CASE` | `'NOT_FOUND'`                                      |
| Classes and Types                                     | `PascalCase`           | `OrderService`, `ConfigInvalid`                    |
| Files and Folders                                     | `kebab-case`           | `base-error.ts`, `order-sync/`                     |
| Markdown Headings                                     | Title Case             | `## Functions and Classes`                         |
| Document and Page Titles                              | Title Case             | `# Agent Context`, `<title>Draft Versions</title>` |

- Prefer one word for every name, such as `parse`, `order`, `dispatch`, or `ledger`. This covers variables, functions, methods, parameters, properties, and files.
- Use more than one word only when one word is unclear or does not read well: `request_id`, `logger_for`.
- Name a boolean with a bare adjective: `enabled`, `healthy`. Add `is_` or `has_` only when the bare word is unclear.
- End the name of a function that derives one value from another with `_for`: `target_for`.
- Name an error class for what failed: `ConfigInvalid`, not `Missing`.
- Name a caught error `error`.
- Use full words, except for abbreviations every developer reads at once, such as `id`, `url`, `env`, `api`, and `json`.
- Inside a folder that already names the domain, keep names short: `git.query`, not `git.query_git`.

Exceptions:

- Keep fixed names as their tool requires: `README.md`, `AGENTS.md`, `SKILL.md`, `package.json`, `Dockerfile`.
- Name migration files the way the migration tool orders them: `0001_create_<table>.sql`, `V<version>_<description>.sh`.
- When an external contract requires another case, such as a wire format or a third-party schema, keep its case at the boundary. Internal names keep theirs.

## Control Flow

- Return early with guard clauses. Do not nest `if` and `else`.
- Keep a guard that returns, exits, or throws on one line.
- Do not use `switch`. Use a map or a ternary.

## Grouping

- Group lines by meaning, with one blank line between groups. Never leave two blank lines in a row.
- Keep related declarations, arguments, keys, and properties together, with the ones that read together side by side: `host` and `port`, `min` and `max`. Do not sort them alphabetically.

## Errors

- Give each failure mode its own error, with a code and a payload that holds the context.
- Write error messages in lowercase.
- Follow the codebase on trailing periods and on values in the message. In a new project, write no trailing period. Wrap each value that names what failed in brackets: `failed to write output [${path}]`. Put the rest of the context in the payload.
- Handle an error once, at the boundary: map its code to an HTTP status or an exit code there.
- Log each error once. When a wrapper or the boundary already logs it, do not log it again where you throw it. Log separately only to record something the error does not carry.
- Treat an error you do not recognize as fatal.

By kind of project:

- In an application, send a server error to the caller as a generic message, without its payload or stack.
- In a package, export every error class from the entry point, so callers can match on it. Do not exit the process.
- In a command-line tool, print `error: <message>` to stderr, after the `[!]` sigil when the tool uses sigils, and exit with a non-zero code.

## Logging

- Log at boundaries and state changes: incoming requests, outgoing calls, writes, and the start and end of each unit of work.
- Write log messages in lowercase, and wrap values in brackets: `fetched [240] repos for workspace [acme]`.
- Write a start log in the present participle and a done log in the past tense: `fetching repos`, then `fetched [240] repos`.
- Never log secrets, tokens, credentials, or personal data.

By kind of project:

- In an application, create one logger per module, labeled with its path: `logger_for('services/orders')`. Start every line with the timestamp, label, level, and request ID: `[2026-12-16 09:30:00] [services/orders] [info] [<request-id>]: [+] fetched order [42]`.
- In a package, log only warnings and errors by default, and write them to stderr. Let the caller raise the level or pass its own logger.
- In a command-line tool, write errors to stderr. When another program reads a command's output, write only that output to stdout, and everything else to stderr.

### Sigils

A sigil is a marker at the start of a log message. Use sigils in a new project, and in a project that already uses them. Do not add them to a project that does not.

| Sigil | Meaning                                |
| ----- | -------------------------------------- |
| `[~]` | starting or in progress                |
| `[+]` | done                                   |
| `[-]` | skipped, or a failure that was handled |
| `[!]` | error                                  |

## Configuration and Secrets

- Read settings from config, such as environment variables or a config file. Never hardcode a setting in code.
- Validate config at startup, and stop there when it is invalid.
- Keep secrets in environment variables or a secret store. Never commit them. Never put them in a committed config file.

## Dependencies

- Prefer the platform and the standard library over a new package.
- In an application or a command-line tool, pin every dependency to an exact version.
- In a package, pin dev dependencies to an exact version. Give runtime dependencies a caret range from the oldest version the package works with, not the latest: `"safe-wrapper": "^4.2.0"`. A wide range lets the consumer reuse the copy it already has.

## Idempotency

Make every step that can run twice check the current state first: installs, migrations, setup scripts, and writes that may be retried.

## Tests

- Test behavior through the public interface: inputs, outputs, exit codes, and stored state. Do not test internal helpers, barrels, or wiring.
- Prove properties, not call sequences. A real run that checks the result beats a mock that checks the order of calls.
- Mirror the source tree under `tests/`, and keep shared helpers in `tests/setup/`.

## Layering

- Separate three concerns: transport, business logic, and data access. Transport parses input, validates it, and shapes the output. Business logic decides. Data access reads and writes storage and external services.
- Dependencies point one way: transport calls business logic, and business logic calls data access. Business logic never imports transport types, such as requests or responses.
- Give each stored entity or external service one data access module.
- Wire dependencies in one place at startup, and pass them in. Business logic does not create its own clients or connections.
- Keep the entry point thin. It wires dependencies and starts the program, and holds no logic.

## Commits

- Before the first commit in a repository, read its recent history with `git log --oneline -20`, and match that style.
- When the history has no clear style, write one line, lowercase and imperative, with a trailing period. Do not use prefixes, scopes, or bodies.
- Keep one concern per commit.
- Start with a verb that names the change: `implement`, `update`, `refine`, `harden`, `support`, `configure`, `document`, `consolidate`, `bump`.

## Comments

Do not write comments that narrate what the code does. This covers line comments, block comments, doc comments, and commented-out code.

Exceptions:

- A comment may explain a constraint the code cannot show, such as an API quirk or a platform limit.
- A config file may group its options under section headers, such as `// strictness and type safety`.
- A lint disable directive is allowed. Scope it to one line and one rule. Give the reason where the directive syntax allows one, such as `-- reason` in ESLint.
- A language reference may allow one more form, such as the usage docstring of a script that ships with an agent skill.
