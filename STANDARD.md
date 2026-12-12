# jpe-opentofu State Unit Standard

> **AI agents:** This document records organization decisions that keep each repository from re-deciding state,
> module, CI, and release policy. Changing it changes the contract for every state unit. Do not edit it casually;
> propose a change in a reviewed PR and proceed only with the operator's agreement.

This standard applies to state-unit repositories and internal modules in `jpe-opentofu`. It defines their layout,
engine compatibility, testing, state changes, CI, releases, and shared-code sourcing.

## State unit layout

- A state unit is one repository named `tf-<name>` and one Terrakube workspace with the same name.
- Keep the only configuration root at the repository root. Document operator use in the repository README.
- Use an empty cloud block and select the workspace through the CLI:

  ```hcl
  terraform {
    cloud {}
  }
  ```

- Set `TF_CLOUD_HOSTNAME` and `TF_CLOUD_ORGANIZATION` in the run environment. Do not commit their values,
  credentials, or deployment topology.
- Commit the root `.terraform.lock.hcl`; review provider changes as code and include checksums for supported platforms.

## Engines and versions

- Keep state units and shared modules compatible with both Terraform and OpenTofu. Declare `required_version`
  constraints that cover every syntax feature in use.
- Use portable `.tf` configuration and `.tftest.hcl` tests. Do not use OpenTofu-only syntax, `.tofu` files, or
  `.tofutest.hcl` tests.
- Engine versions and version-related CI inputs are owned by `_state-unit-ci.yml`; state units must not maintain
  competing engine pins in their caller workflows.

## Testing across both engines

- Store tests in `*.tftest.hcl`, using `run` blocks with `command = plan` and assertions for input, output, and
  resource contracts.
- Use `expect_failures` for intentionally invalid input or preconditions.
- Basic test language requires Terraform 1.6 or later and OpenTofu 1.6 or later. For credential-free provider tests,
  use mocks and resource overrides, which require Terraform 1.7 or later and OpenTofu 1.8 or later.
- Run the same portable tests with both engines. Keep module and resource tests free of provider credentials and
  remote API calls.

## State changes

- Change resource or module addresses only with reviewed `moved`, `import`, or `removed` blocks. Do not use CLI state
  moves or edit state files to change addresses.
- Keep historical `moved` blocks so existing state can follow refactors. Use `import` blocks to adopt existing
  objects. For ownership handoff, import at the destination and use a source `removed` block with
  `lifecycle { destroy = false }` after reviewing both plans.
- Set `required_version` floors for each block used. For the supported ownership changes, use Terraform 1.7 or later
  and OpenTofu 1.10 or later; the `removed` lifecycle form is the OpenTofu 1.10 floor.

## CI

Every state unit uses a thin caller for `_state-unit-ci.yml`. Keep workflow inputs and their definitions in that
file. CI must not run a credentialed plan or apply. Plans and applies run in Terrakube and require its approval.

## Releases

- Use trunk-based development with `main` as the default branch and squash merges.
- Use conventional commits and release-please on `main`.
- Agents must not create or select a major release. A major release requires the operator's decision.

## Shared code

- Use a maintained community module or a provider resource directly before writing an internal module.
- Never consume an archived module repository. Write an internal module only when maintained community code and
  provider resources do not meet the need.
- Keep shared modules in a `jpe-opentofu` repository and source them as
  `git::https://github.com/jpe-opentofu/<repo>.git//<path>?ref=v0`. Treat `v0` as a moving major tag.
- Nothing is published to any registry.

## Deviations

| Rule | Deviation | Reference |
| --- | --- | --- |
| Module distribution | Internal Git sources only. | Organization ruling 1 |
| Module selection | Prefer maintained community code; never consume archived modules. | Organization rulings 2-3 |
| Workspace binding | One `tf-<name>` root and CLI-selected workspace with empty `cloud {}`. | [State unit layout](#state-unit-layout) |
| State ownership | Address changes use reviewed `moved`, `import`, or `removed` blocks. | [State changes](#state-changes) |
| CI execution | Terrakube owns approved plans and applies; CI does not run either. | [Terrakube](https://terrakube.io/) |
| Workflow reuse | State units use the shared thin caller and its owned inputs. | [CI source](#sources) |
| Branches and releases | Trunk on `main`, squash merges, release-please, no agent-selected major. | Organization ruling 5 |

## Sources

- [Terraform cloud block and environment variables](https://developer.hashicorp.com/terraform/language/block/terraform)
- [OpenTofu cloud settings](https://opentofu.org/docs/v1.8/language/settings/tf-cloud/)
- [Terraform standard module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [Terraform module source and `ref`](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Terraform test language](https://developer.hashicorp.com/terraform/language/tests)
- [Terraform test mocks and overrides](https://developer.hashicorp.com/terraform/language/tests/mocking)
- [OpenTofu test command](https://opentofu.org/docs/cli/commands/test/)
- [OpenTofu 1.8 test mocking notes](https://opentofu.org/docs/v1.8/intro/whats-new/)
- [OpenTofu files and directories](https://opentofu.org/docs/language/files/)
- [Terraform moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [Terraform declarative import](https://developer.hashicorp.com/terraform/tutorials/state/state-import)
- [Terraform removed block behavior](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [OpenTofu removed block syntax](https://opentofu.org/docs/v1.10/language/resources/syntax/)
- [Terraform provider lock command](https://developer.hashicorp.com/terraform/cli/commands/providers/lock)
- [Terraform dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock)
- [Terrakube overview](https://terrakube.io/)
- [release-please release types](https://github.com/googleapis/release-please-action)
- [Shared workflow design PR #384](https://github.com/JacobPEvans/.github/pull/384)
