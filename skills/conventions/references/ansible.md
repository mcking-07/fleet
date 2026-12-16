# Ansible

Ansible conventions keep a run safe to repeat. Every play converges hosts to a declared state, fails early on bad input, and reports a change only when something changed.

## Layout

- Keep the project at the repository root: `ansible.cfg`, `requirements.yml`, `inventories/`, `playbooks/`, and `roles/`.
- Put one playbook per concern under `playbooks/`, named with one word: `<concern>.yml`.
- Compose the concerns in `playbooks/site.yml` with `import_playbook` only. Keep role inputs in the concern playbooks, not in `site.yml`.
- Keep a tracked `playbooks/playbook.yml` that lists every role under a lowercase section comment, for a run that crosses concerns.
- Keep playbooks product-agnostic. Target capability groups, such as `<concern>-hosts`, not product names.
- Keep reusable logic in roles. A play calls roles and holds no tasks of its own.
- Name each role with one word for what it manages: `<role>`.
- Give each role a `README.md` with a usage block and the supported versions.

## Files and YAML

- Use the `.yml` extension. Never `.yaml`.
- Start every YAML file with `---`.
- Indent with 2 spaces. Indent a list under its key.
- Write booleans as `true` and `false`. Never `yes`, `no`, `True`, or `False`.
- Wrap a value in double quotes when it starts with Jinja: `"{{ item }}"`.
- Quote a version so YAML keeps it a string: `version: "<major>.<minor>"`.
- Write a file mode as a quoted four-digit string: `mode: '0644'`.
- Use single quotes for regexps and for literals that contain double quotes: `regexp: '^<key>='`.
- Write a package list as a block list under `name`, not as a loop.

## Inventories

- Keep one inventory per environment: `inventories/<env>/hosts.ini`. The path names the environment, so do not add a `prod` or `qa` group, and do not define an `all` group.
- Write inventories in INI.
- Name groups in kebab-case and end them in `-hosts`: `<product>-<service>-hosts`.
- Build larger groups with `:children`: `<product>-hosts` holds its service groups, and `playbook-hosts` holds the products a run targets.
- Give each concern playbook its own target group, `<concern>-hosts`, as a child of `playbook-hosts`. Narrow a run with `-l <group>`, not by editing a playbook.
- Group the file with `;` section comments: `; <product> hosts`.
- Add only host variables that a role or playbook reads: `<variable>=<value>`.
- Read a kebab-case group in Jinja with brackets: `groups['<group>']`.

## Playbooks

- Name every play for what it does.
- Write one play per playbook, with its keys in this order: `name`, `hosts`, `become`, `serial`, `vars`, `roles`.
- Set `become: true` on the play, not on tasks.
- Use `serial: 1` for a rolling change across a cluster.
- Write a role with only simple inputs as a one-line mapping: `- { role: <role>, version: "<version>" }`. Use the block form when an input is a list.

```yaml
---
- name: <what the play does>
  hosts: <concern>-hosts
  become: true
  roles:
    - { role: <role>, version: "<version>" }
    - role: <role>
      <input>:
        - <value>
```

## Roles

- Split a role's tasks by step: `tasks/main.yml` validates input and calls step files such as `install.yml` and `configure.yml` with `ansible.builtin.include_tasks`.
- Start `main.yml` with `ansible.builtin.assert` tasks that check every required input. Fail with a message that names the input: `fail_msg: '<input> is required'`.
- Never pick a software version silently. Take a required `version` input, and keep the supported versions in a `releases` map in `vars/main.yml`.
- Look the version up in the map, and pass the exact release into the step file through `vars`.
- After an install, read the installed version with a command and assert that it matches the release.
- Keep static files in `files/` and copy them with `ansible.builtin.copy`. Use `templates/` and `.j2` only when the file needs Jinja.

```yaml
- name: validate <role> version
  ansible.builtin.assert:
    that:
      - version is defined
      - version is string
      - version in releases
    fail_msg: version must be one of {{ releases.keys() | list | join(', ') }}

- name: install <role> release
  ansible.builtin.include_tasks: install.yml
  vars:
    release: "{{ releases[version].release }}"
```

## Tasks

- Name every task.
- Write task names in lowercase, starting with an imperative verb: `install <package>`, `create <thing> directory`, `ensure <service> is running`.
- Use the verbs consistently: `validate` for input asserts, `check` for a read-only command, `confirm` for the assert after it, `ensure` for a desired state.
- Order task keys: `name`, the module and its arguments, then `register`, `loop`, `loop_control`, `when`, `failed_when`, `changed_when`, `environment`, and `notify`.
- Use `loop`, never `with_items`. Set `loop_control.label` when the item is a mapping or long.

## Modules and Idempotency

- Write every module with its fully qualified name: `ansible.builtin.<module>`, `<namespace>.<collection>.<module>`.
- Prefer a module over `command`. Never use `shell` unless the command needs a pipe or a redirect.
- Give every `command` task a `changed_when`. Use `changed_when: false` for reads, and a condition on the output for writes.
- Set `state` on every package, service, file, user, and group task, even when it is the default.
- When a role takes a `version`, pin its apt packages to the exact release from the `releases` map: `name: "<package>={{ package_version }}"`.
- Edit one line of a system file with `ansible.builtin.lineinfile` and an anchored `regexp`.

## Variables

- Name variables in `snake_case`.
- Pass role inputs from the playbook. Name them for what they are, without a role prefix: `version`, `<input>`.
- Keep fixed data that a role owns in `vars/main.yml`. Do not add `defaults/main.yml`.
- Give an optional input its default where it is read: `configure | default(false) | bool`.
- Keep host facts, such as addresses, in the inventory, not in roles.

## Handlers

- Keep handlers in the role's `handlers/main.yml`.
- Name a handler `<action> <service>`, and make the action match the module state: `restart <service>` for `state: restarted`, `reload <service>` for `state: reloaded`.
- Notify the handler from each task that changes the service's config.

## Secrets

- Never commit a secret in plain text, in a playbook, a role, or an inventory.
- When secrets must live in the repository, encrypt them with `ansible-vault` in a file per environment, `group_vars/<env>/<topic>_secrets.yml`, and run with `--ask-vault-pass`. Otherwise, pass them at run time.
- Set `no_log: true` on every task whose arguments or output hold a secret.
- Keep vault password files, `*.retry`, and private keys out of git with `.gitignore`.

## Configuration

- Set `roles_path = ./roles`, `retry_files_enabled = false`, and `interpreter_python = auto_silent` in `ansible.cfg`.
- Pin every collection in `requirements.yml` to an exact version: `version: "<version>"`.

## Comments

- Do not comment tasks. The task name says what it does.
- In a playbook that lists many roles, a lowercase section comment may head each group: `# <section>`.

## Checks

- Run `ansible-playbook --syntax-check` on every changed playbook.
- Run `ansible-inventory -i inventories/<env>/hosts.ini --graph` after an inventory change.
- Run against one group with `-l <group>` before the full inventory.
