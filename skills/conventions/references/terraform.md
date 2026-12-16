# Terraform

A Terraform stack keeps generic resources in modules and composes them in one workspace, so a plan shows only the change you meant.

## Layout

- Keep the root stack in `workspace/` and reusable modules in `modules/`. Run every command from `workspace/`.
- Give each module three files: `main.tf`, `variables.tf`, and `outputs.tf`.
- In `workspace/`, keep the shared files `provider.tf`, `variables.tf`, `locals.tf`, `outputs.tf`, and `terraform.tfvars`. Do not write a `main.tf`.
- Put each concern in its own workspace file, named for the domain, service, or place its resources belong to: `<concern>.tf`.
- Give each target environment or account its own repository or root folder with its own `workspace/`. Do not switch environments with `terraform workspace`.

## Modules

- Keep modules generic. A module wraps one resource type and its companion resources, such as a queue and its dead-letter queue. Never put service-specific values in a module.
- Never write a provider resource directly in `workspace/`. Add or extend a module instead.
- Name a module folder for the resource it wraps, with one word when it reads well: `modules/<resource>/`. Use `snake_case` when it needs two words, to match the provider's type name: `modules/<resource_kind>/`.
- Start a module's `main.tf` with a `terraform` block that declares the provider source: `source = "<namespace>/<provider>"`.
- Call a local module by relative path: `source = "../modules/<resource>"`.
- Give every module a `name` input for the resource's name or display name, and a `tags` input.

## Terraform and Providers

- Declare the provider once, in `workspace/provider.tf`, with the `terraform` block above the `provider` block.
- Set a minimum provider version with `>=` in `required_providers`: `version = ">= <version>"`. Commit `.terraform.lock.hcl` so the exact version is pinned.
- Read every provider setting from a variable: region, profile, auth method, endpoint.
- Authenticate through a named profile in the tool's own config, not through keys in variables.

## State

- Keep state out of git. Ignore `*.tfstate`, `*.tfstate.*`, and `*.tfplan`.
- Use a remote backend for any stack that more than one person or machine applies. Local state is fine for a personal stack.
- Write backend settings as literals in the `backend` block, since it cannot read variables.

## Naming

- Name every Terraform identifier in `snake_case`: resources, data sources, modules, variables, locals, and outputs.
- Label a module's main resource with the module's name: `resource "<provider>_<resource>" "<resource>"`. Label a companion resource `<resource>_<part>`: `<resource>_attachment`, `<resource>_subscription`.
- Label a data source with the last part of its type: `data "<provider>_<things>" "<things>"`.
- Label a module call `<owner>_<resource>`, where the owner is the concern, place, or server: `module "<owner>_<resource>"`.
- Name cloud resources in kebab-case, `<owner>-<resource>`, unless the provider or the consuming code requires another form. Keep that form at the boundary.
- Name a module output `<resource>_<attribute>`: `<resource>_id`, `<resource>_arn`, `<resource>_name`.

## Variables

- Give every variable a `description` and a `type`, in that order.
- Write descriptions in lowercase, without a trailing period: `"name of the <resource>"`, `"id of the parent for the <resource>"`.
- Use precise types: `number`, `bool`, `map(string)`, `list(object({ ... }))`. Mark optional object fields with `optional(<type>, <default>)`.
- Do not give a module variable a default. The caller passes every input.
- Do not give a workspace variable a default. Set every value in `terraform.tfvars`.
- Prefix a workspace variable that holds a shared setting with `default_`: `default_<setting>`. Pass it to every module call that uses the standard value, and override it with a literal only where the concern needs another value.
- Group `variables.tf` and `terraform.tfvars` in the same order, with a blank line between groups: provider and identity first, then the environment, then shared defaults by resource.

## Locals and Tags

- Keep shared tags in one local in `workspace/locals.tf`: `default_tags = { environment = var.environment }`.
- Pass tags to every module call as `tags = merge(local.default_tags, {})`. Put per-resource tags in the second map.
- Inside a module, set the provider's tag argument from `var.tags` on every resource that supports tags.

## Outputs

- Expose module outputs through one workspace output per concern file, named after the file: the output for `<concern>.tf` is `<concern>`.
- Group the output value by module call, and wrap each group in `try()`: `try({ ... }, null)` for one object, `try([ ... ], [null])` for a list.
- Write one plain `value` per module output. Add `sensitive = true` only to an output that carries a secret.

## Block Layout

- Order a resource: `count` or `for_each`, then the name argument, then the parent IDs such as the compartment or the bucket, then the remaining arguments, then nested blocks, then tags, then `lifecycle`, then `depends_on`.
- Order a module call: `source`, a blank line, `name` with the inputs that name the resource, a blank line, the other inputs in groups, a blank line, `tags`, then `depends_on`.
- Group the other inputs by what they control, one blank line between groups. Keep inputs that read together side by side: `min` and `max`, `delay` and `timeout`, `retention` and `wait`.
- Let `terraform fmt` align the `=` signs. Do not align by hand.

```hcl
module "<owner>_<resource>" {
  source = "../modules/<resource>"

  name = "<owner>-<resource>"

  <input_a> = var.default_<setting>
  <input_b> = module.<owner>_<parent>.<parent>_id
  <input_c> = <literal>

  tags = merge(local.default_tags, {})
}
```

## Dependencies

- Let references create the dependency graph. Write `depends_on` only for a dependency that no argument expresses.

## Iteration

- Use `for_each` for a set of similar resources, keyed by a stable name or label: `for_each = { for <item> in var.<items> : <item>.name => <item> }`. Never key by list index.
- Use `count` only to switch one resource on or off: `count = var.<feature>_enabled ? 1 : 0`.
- Build a repeated nested block with `dynamic`. Build an optional nested block with `for_each = <value> == null ? [] : [<value>]`.

## Lifecycle and Imports

- Add `lifecycle.ignore_changes` only for an argument that would force a replacement you do not want, such as an image lookup that returns a newer image.
- Import a resource created outside Terraform into its module address. Never destroy and recreate it to bring it under management. After the import, `terraform plan` must show only in-place changes.

## Secrets and Variable Files

- Commit `terraform.tfvars` with the non-secret values of the stack.
- Never put a secret in `terraform.tfvars` or any committed file. Pass it with a `TF_VAR_<name>` environment variable, or read it from the provider's own profile.
- Mark every variable that holds a credential `sensitive = true`.
- Pass a key file by path, and read it in the workspace: `trimspace(file(pathexpand(var.<key>_path)))`.

## Comments

- Do not comment arguments. The names and descriptions say what they hold.
- A short trailing comment may decode a magic value the provider requires: `protocol = "6" # tcp`.
- A trailing comment in `terraform.tfvars` may give a unit or a limit: `<amount> = 1 # <currency>, whole number only`.

## Checks

- Run `terraform fmt -recursive` and `terraform validate` from `workspace/` before every commit.
- Run `terraform plan` and read it before every `terraform apply`.

## Automation

- In a script, call Terraform with `-chdir=<workspace>`, `-input=false`, and `-no-color`.
- Save the plan with `-out=<name>.tfplan`, check its summary, and apply only that plan file. Delete the plan file after the apply.
- Refuse to apply a plan that changes or destroys resources when the script exists only to create them.

## Ignore Rules

Ship a `.gitignore` with lowercase section headers:

```gitignore
# terraform artifacts
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
```
