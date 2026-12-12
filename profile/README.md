# jpe-opentofu 🧱

**Plan twice, apply once.** Reusable modules for both OpenTofu and Terraform, one `terraform-<provider>-<name>` repository per module, plus `tf-*` stack repositories.

<p align="center">
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square" alt="Documentation" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square" alt="Apache-2.0" /></a>
  <a href="https://www.conventionalcommits.org"><img src="https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square" alt="Conventional Commits" /></a>
</p>

## What lives here

- Reusable modules: [Proxmox modules](https://github.com/jpe-opentofu/tf-proxmox-modules) and an [AWS static website module](https://github.com/jpe-opentofu/tofu-aws-static-website).
- Stack configurations: [AWS resources](https://github.com/jpe-opentofu/tf-aws-infra), [Proxmox infrastructure](https://github.com/jpe-opentofu/tf-proxmox-infrastructure), and [Servarr](https://github.com/jpe-opentofu/tf-servarr).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day off.)

<!-- org-index:start -->
_The repository list is generated weekly from each repository\'s description and topics._
<!-- org-index:end -->

## How to use it

Use a reusable module with a Git source pinned to `v0`:

```hcl
source = "git::https://github.com/jpe-opentofu/terraform-<provider>-<name>.git?ref=v0"
```

Modules work on both OpenTofu and Terraform. Use `tf-*` repositories for stacks.

Every repository releases with [release-please](https://github.com/googleapis/release-please).
Pin the moving major tag `v0` to get fixes and features as they land; pin an exact
`vX.Y.Z` tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use [Conventional Commits](https://www.conventionalcommits.org),
sign your commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow [`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
instead of opening an issue.

## The family 👪

| Organization | What it holds |
| --- | --- |
| [JacobPEvans](https://github.com/JacobPEvans) | The front door: shared workflows, org defaults, docs. Commit on in. |
| [JacobPEvans-ai](https://github.com/JacobPEvans-ai) | AI coding-agent tooling, plugins and evals. The robots' workshop. |
| [jpe-ansible](https://github.com/jpe-ansible) | Ansible collections. Playbooks, not play-by-ear. |
| [jpe-opentofu](https://github.com/jpe-opentofu) | OpenTofu and Terraform modules and stacks. Plan twice, apply once. |
| [jpe-nix](https://github.com/jpe-nix) | Composable Nix flakes. Upstream defaults, your choices. |
| [jpe-splunk](https://github.com/jpe-splunk) | Splunk apps and configuration. A well-organized dump. |
| [jpe-cribl](https://github.com/jpe-cribl) | Cribl Stream and Edge packs. Nobody gets Cribl'd. |
| [jpe-siem-observability](https://github.com/jpe-siem-observability) | Dashboards, alert rules and wall displays. We watch the watchers. |
| [jpe-openbao-plugin-secrets](https://github.com/jpe-openbao-plugin-secrets) | OpenBao secrets-engine plugins. Keeping secrets is our Bao-nus. |

Architecture, decisions and how the pieces connect: [docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository says otherwise.
