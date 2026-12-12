# jpe-opentofu 🧱

**Plan twice, apply once.** Reusable OpenTofu and Terraform modules, with
`tf-*` stacks.

<p align="center">
  <a href="https://docs.jacobpevans.com"><img src="https://img.shields.io/badge/docs-docs.jacobpevans.com-4FB3A9?style=flat-square" alt="Documentation" /></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/license-Apache--2.0-2F7E78?style=flat-square" alt="Apache-2.0" /></a>
  <a href="https://www.conventionalcommits.org"><img src="https://img.shields.io/badge/commits-Conventional-E06B4A?style=flat-square" alt="Conventional Commits" /></a>
</p>

## What lives here

- Reusable modules:
[`modules`](https://github.com/jpe-opentofu/tf-proxmox-modules) and
[`website module`](https://github.com/jpe-opentofu/tofu-aws-static-website).

- Stack configurations:
  [`infrastructure`](https://github.com/jpe-opentofu/tf-proxmox-infrastructure),
  [`AI stack`](https://github.com/jpe-opentofu/tf-proxmox-ai), and
  [`Servarr`](https://github.com/jpe-opentofu/tf-servarr).

The full table below is regenerated every week from each repository's own
description and topics, so it never goes stale. (It also never takes a day
off.)

<!-- org-index:start -->
## Repositories

### Other

| Repository | Description |
| --- | --- |
| [tf-aws-infra](https://github.com/jpe-opentofu/tf-aws-infra) | OpenTofu AWS support resources (S3, Route 53, IAM) |
| [tf-proxmox-ai](https://github.com/jpe-opentofu/tf-proxmox-ai) | OpenTofu state unit: AI-tier Proxmox guests |
| [tf-proxmox-infrastructure](https://github.com/jpe-opentofu/tf-proxmox-infrastructure) | OpenTofu state unit: infrastructure-tier Proxmox guests |
| [tf-proxmox-logging](https://github.com/jpe-opentofu/tf-proxmox-logging) | OpenTofu state unit: logging-tier Proxmox guests |
| [tf-proxmox-media](https://github.com/jpe-opentofu/tf-proxmox-media) | OpenTofu state unit: media-tier Proxmox guests |
| [tf-proxmox-modules](https://github.com/jpe-opentofu/tf-proxmox-modules) | OpenTofu modules for the Proxmox state units (policy wrappers over bpg/proxmox) |
| [tf-servarr](https://github.com/jpe-opentofu/tf-servarr) | OpenTofu configuration for the servarr apps (devopsarr providers) |
| [tofu-aws-static-website](https://github.com/jpe-opentofu/tofu-aws-static-website) | Terraform module automating secure static website deployment on AWS via CloudFront, S3, ACM, Route53. Supports basic sites, SPAs with 404-to-index routing, domain redirects. Enforces AWS security (AES256 encryption, TLS 1.2+, versioning, logging). Includes LocalStack integration for local testing and Terratest integration tests. |
| [tofu-static-website](https://github.com/jpe-opentofu/tofu-static-website) | Terraform IaC deploying a static website to AWS. Provisions S3 (hosting), CloudFront (CDN), Route 53 (DNS), ACM SSL/TLS certificates for HTTPS security. Encrypted S3 backend state management. Uses community Terraform modules. |

### profile

| Repository | Description |
| --- | --- |
| [.agents](https://github.com/jpe-opentofu/.agents) | Agent skills and plugins for OpenTofu infrastructure projects. |
| [.github](https://github.com/jpe-opentofu/.github) | Organization profile and community defaults for OpenTofu infrastructure projects. |

## Archived repositories (0)

_No archived repositories._ <!-- org-index:end -->

## How to use it

Use a reusable module with a Git source pinned to `v0` :

| Example | Source |
| --- | --- |
| Module source | `source = "git::https://github.com/jpe-opentofu/terraform-<provider>-<name>.git?ref=v0"` |

Modules work with both OpenTofu and Terraform. Use `tf-*` repositories for
stacks.

Every repository releases with
[release-please](https://github.com/googleapis/release-please). Pin the moving
major tag `v0` to get fixes and features as they land; pin an exact `vX.Y.Z`
tag when you need the same bytes forever.

## Contributing

Issues and pull requests are welcome. Use
[Conventional Commits](https://www.conventionalcommits.org), sign your
commits, and let CI finish before asking for review: every pull request is
linted, tested and reviewed by more than one model before a human signs off.
Found a security problem? Follow
[`SECURITY.md`](https://github.com/JacobPEvans/.github/blob/main/SECURITY.md)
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

Architecture, decisions and how the pieces connect:
[docs.jacobpevans.com](https://docs.jacobpevans.com).

## License

[Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a repository
says otherwise.
