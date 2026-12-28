# jpe-opentofu

Reusable OpenTofu and Terraform modules, plus OpenTofu stacks.

Documentation: [docs.jacobpevans.com](https://docs.jacobpevans.com).

<!-- org-index:start -->

## Groups

Every repository, state, deployment, secret, dashboard, alert and page belongs to exactly one of these groups.
The list has [one source](https://github.com/jpe-ansible/homelab-contracts/blob/v5/schemas/groups-v1.json).

| Group | What belongs to it | Here |
| --- | --- | --- |
| [Proxmox](https://github.com/topics/group-proxmox) | Proxmox nodes, their hardware, guest images and templates, and remote consoles | 2 |
| [Networking](https://github.com/topics/group-networking) | Switches, access points, routing, name service, web entrances and mail relay | 1 |
| [Security](https://github.com/topics/group-security) | The secret store, sign-in, certificates, and who may read or change what | 0 |
| [Database](https://github.com/topics/group-database) | Shared database clusters, key-value stores and vector stores | 0 |
| [Storage](https://github.com/topics/group-storage) | Pools and drives, object storage, backup servers and archives | 1 |
| [CI/CD](https://github.com/topics/group-cicd) | GitHub settings, shared workflows, runners, deployment tools, registries and caches | 4 |
| [Observability](https://github.com/topics/group-observability) | Logs, metrics, traces, alerts, status pages and dashboards | 1 |
| [Productivity](https://github.com/topics/group-productivity) | Apps that track work, incidents and things, home pages and notifications | 1 |
| [LLM](https://github.com/topics/group-llm) | What runs a language model or leads to one: serving, router, gateways, chat, evals | 2 |
| [Hermes](https://github.com/topics/group-hermes) | Hermes agents, their web page and their memory | 0 |
| [Agents](https://github.com/topics/group-agents) | Coding agents, their sandboxes, instructions, skills and plugins | 2 |
| [Automation](https://github.com/topics/group-automation) | Workflow builders such as n8n, and what reads documents and web pages for them | 0 |
| [Media](https://github.com/topics/group-media) | Film, music, books and photos | 2 |
| [Smart home](https://github.com/topics/group-smarthome) | Home automation, voice, lights and printing | 1 |
| [Business](https://github.com/topics/group-business) | Apps that run a business, such as customer records and trading | 1 |
| [Workstation](https://github.com/topics/group-workstation) | Macs, Windows desktops and their Nix configuration | 0 |

## Repositories

### Proxmox

- [tf-proxmox-infrastructure](https://github.com/jpe-opentofu/tf-proxmox-infrastructure): OpenTofu state unit for a group of Proxmox guests (topics: homelab,
  opentofu, proxmox, terrakube, virtualization)
- [tf-proxmox-modules](https://github.com/jpe-opentofu/tf-proxmox-modules): OpenTofu modules for the Proxmox state units (policy wrappers over bpg/proxmox)
  (topics: homelab, opentofu, proxmox, terrakube, virtualization)

### Networking

- [tf-cloudflare](https://github.com/jpe-opentofu/tf-cloudflare): OpenTofu state stack for Cloudflare tunnels, DNS records, Zero Trust Access and WAF
  rulesets. (topics: cloudflare, cloudflare-tunnel, infrastructure-as-code, networking, opentofu, zero-trust)

### Storage

- [tf-aws-infra](https://github.com/jpe-opentofu/tf-aws-infra): OpenTofu AWS support resources (S3, Route 53, IAM) (topics: homelab, opentofu, storage,
  terrakube)

### CI/CD

- [.github](https://github.com/jpe-opentofu/.github): Organization profile and community defaults for OpenTofu infrastructure projects. (topics: ci-cd, cicd,
  community-health-files, devops, infrastructure-as-code, open-source, opentofu, organization-defaults)
- [tf-terrakube](https://github.com/jpe-opentofu/tf-terrakube): OpenTofu-managed Terrakube organization and workspace governance. (topics: ci-cd, cicd,
  devops, infrastructure-as-code, opentofu, terraform, terrakube, workspace-management)
- [tofu-aws-static-website](https://github.com/jpe-opentofu/tofu-aws-static-website): Terraform module automating secure static website deployment on AWS via
  CloudFront, S3, ACM, Route53. Supports basic sites, SPAs with 404-to-index routing, domain redirects. Enforces AWS security (AES256 encryption, TLS 1.2+,
  versioning, logging). Includes LocalStack integration for local testing and Terratest integration tests. (topics: acm, aws, cdn, ci-cd, cicd, cloudfront,
  devops, infrastructure-as-code, localstack, route53, s3, security, spa, ssl, static-website, terraform, terraform-module, terratest, testing)
- [tofu-static-website](https://github.com/jpe-opentofu/tofu-static-website): Deploys the personal static website to AWS (S3, CloudFront, Route 53, ACM) with
  OpenTofu (topics: acm, aws, cdn, ci-cd, cicd, cloudfront, devops, dns, iac, infrastructure-as-code, personal-website, route53, s3, ssl, state-management,
  static-website, terraform, terraform-modules)

### Observability

- [tf-proxmox-logging](https://github.com/jpe-opentofu/tf-proxmox-logging): OpenTofu state unit for a group of Proxmox guests (topics: homelab, monitoring,
  observability, opentofu, proxmox, terrakube)

### Productivity

- [tf-slack-apps](https://github.com/jpe-opentofu/tf-slack-apps): OpenTofu-managed Slack app manifests and configuration. (topics: infrastructure-as-code,
  opentofu, productivity, slack, slack-apps, terraform)

### LLM

- [tf-litellm](https://github.com/jpe-opentofu/tf-litellm): OpenTofu root for LiteLLM router keys, per-key limits and budgets. (topics: ai, budgets, homelab,
  litellm, llm, opentofu, rate-limiting, router-keys)
- [tf-proxmox-ai](https://github.com/jpe-opentofu/tf-proxmox-ai): OpenTofu state unit for a group of Proxmox guests (topics: ai, homelab, llm, opentofu,
  proxmox, terrakube)

### Agents

- [agent-skills](https://github.com/jpe-opentofu/agent-skills): Agent skills for OpenTofu and Terraform modules, tests and Terrakube runs, for Claude Code and
  Codex. (topics: agent-skills, agents, ai-agents, claude-code, codex, opentofu, terraform, terrakube)
- [tf-agents](https://github.com/jpe-opentofu/tf-agents): OpenTofu root for the agents group: Slack apps of the agents (topics: agents, ai-agents, homelab,
  opentofu, slack, terrakube)

### Media

- [tf-proxmox-media](https://github.com/jpe-opentofu/tf-proxmox-media): OpenTofu state unit for a group of Proxmox guests (topics: homelab, media,
  media-server, opentofu, proxmox, terrakube)
- [tf-servarr](https://github.com/jpe-opentofu/tf-servarr): OpenTofu configuration for the servarr apps (devopsarr providers) (topics: homelab, media,
  media-server, opentofu, terrakube)

### Smart home

- [tf-smarthome](https://github.com/jpe-opentofu/tf-smarthome): OpenTofu root for the home-automation guests and their per-guest settings (topics:
  home-automation, homelab, opentofu, smart-home, smarthome, terrakube)

### Business

- [tf-homelab-apps](https://github.com/jpe-opentofu/tf-homelab-apps): OpenTofu root for homelab application guests and their per-guest settings (topics:
  business, homelab, opentofu, self-hosted, terrakube)

## Archived repositories (7)

### Other (archived)

- [terraform-cloudflare-tunnel-access](https://github.com/jpe-opentofu/terraform-cloudflare-tunnel-access): OpenTofu/Terraform module that publishes services
  through a Cloudflare Tunnel with Cloudflare Access policies and DNS records (topics: cloudflare, cloudflare-tunnel, opentofu, terraform, terraform-module)
- [terraform-github-enterprise-runner-groups](https://github.com/jpe-opentofu/terraform-github-enterprise-runner-groups): OpenTofu/Terraform module that
  manages GitHub Enterprise Actions runner groups (topics: github, github-actions, opentofu, terraform, terraform-module)
- [terraform-proxmox-acme-certificate](https://github.com/jpe-opentofu/terraform-proxmox-acme-certificate): OpenTofu/Terraform module that issues Proxmox VE
  node TLS certificates through the built-in ACME client with DNS challenges (topics: acme, opentofu, proxmox, terraform, terraform-module)
- [terraform-proxmox-firewall](https://github.com/jpe-opentofu/terraform-proxmox-firewall): OpenTofu/Terraform module that manages Proxmox VE cluster, node
  and guest firewall rules, security groups and aliases with the bpg/proxmox provider (topics: firewall, opentofu, proxmox, terraform, terraform-module)
- [terraform-proxmox-pool](https://github.com/jpe-opentofu/terraform-proxmox-pool): OpenTofu/Terraform module that manages Proxmox VE resource pools
  (bpg/proxmox provider) (topics: bpg-proxmox, opentofu, proxmox, terraform, terraform-module)
- [terraform-proxmox-vm](https://github.com/jpe-opentofu/terraform-proxmox-vm): OpenTofu/Terraform module that creates Proxmox VE virtual machines from
  cloud-init templates with the bpg/proxmox provider (topics: bpg-proxmox, opentofu, proxmox, terraform, terraform-module)
- [terraform-unifi-network-config](https://github.com/jpe-opentofu/terraform-unifi-network-config): OpenTofu/Terraform modules that manage UniFi Network
  configuration: networks, firewall, WLAN, VPN, DNS and more (topics: networking, opentofu, terraform, terraform-module, unifi)

<!-- org-index:end -->
