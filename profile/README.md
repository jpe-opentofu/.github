# jpe-opentofu

Reusable OpenTofu and Terraform modules, plus OpenTofu stacks.

Documentation: [docs.jacobpevans.com](https://docs.jacobpevans.com).

<!-- org-index:start -->

## Repositories

### Other

- [tf-homelab-apps](https://github.com/jpe-opentofu/tf-homelab-apps): OpenTofu root for homelab application guests and their per-guest settings (topics:
  homelab, opentofu, self-hosted, terrakube)
- [tf-smarthome](https://github.com/jpe-opentofu/tf-smarthome): OpenTofu root for the home-automation guests and their per-guest settings (topics: homelab,
  opentofu, smart-home, terrakube)

### cloud

- [tf-aws-infra](https://github.com/jpe-opentofu/tf-aws-infra): OpenTofu AWS support resources (S3, Route 53, IAM) (topics: homelab, opentofu, terrakube)
- [tf-cloudflare](https://github.com/jpe-opentofu/tf-cloudflare): OpenTofu state stack for Cloudflare tunnels, DNS records, Zero Trust Access and WAF
  rulesets. (topics: cloudflare, cloudflare-tunnel, infrastructure-as-code, opentofu, zero-trust)
- [tofu-aws-static-website](https://github.com/jpe-opentofu/tofu-aws-static-website): Terraform module automating secure static website deployment on AWS via
  CloudFront, S3, ACM, Route53. Supports basic sites, SPAs with 404-to-index routing, domain redirects. Enforces AWS security (AES256 encryption, TLS 1.2+,
  versioning, logging). Includes LocalStack integration for local testing and Terratest integration tests. (topics: acm, aws, cdn, ci-cd, cloudfront, devops,
  infrastructure-as-code, localstack, route53, s3, security, spa, ssl, static-website, terraform, terraform-module, terratest, testing)
- [tofu-static-website](https://github.com/jpe-opentofu/tofu-static-website): Deploys the personal static website to AWS (S3, CloudFront, Route 53, ACM) with
  OpenTofu (topics: acm, aws, cdn, cloudfront, dns, iac, infrastructure-as-code, personal-website, route53, s3, ssl, state-management, static-website,
  terraform, terraform-modules)

### governance

- [tf-slack-apps](https://github.com/jpe-opentofu/tf-slack-apps): OpenTofu-managed Slack app manifests and configuration. (topics: infrastructure-as-code,
  opentofu, slack, slack-apps, terraform)
- [tf-terrakube](https://github.com/jpe-opentofu/tf-terrakube): OpenTofu-managed Terrakube organization and workspace governance. (topics:
  infrastructure-as-code, opentofu, terraform, terrakube, workspace-management)

### homelab

- [tf-proxmox-ai](https://github.com/jpe-opentofu/tf-proxmox-ai): OpenTofu state unit for a group of Proxmox guests (topics: homelab, opentofu, proxmox,
  terrakube)
- [tf-proxmox-infrastructure](https://github.com/jpe-opentofu/tf-proxmox-infrastructure): OpenTofu state unit for a group of Proxmox guests (topics: homelab,
  opentofu, proxmox, terrakube)
- [tf-proxmox-logging](https://github.com/jpe-opentofu/tf-proxmox-logging): OpenTofu state unit for a group of Proxmox guests (topics: homelab, opentofu,
  proxmox, terrakube)
- [tf-proxmox-media](https://github.com/jpe-opentofu/tf-proxmox-media): OpenTofu state unit for a group of Proxmox guests (topics: homelab, opentofu, proxmox,
  terrakube)
- [tf-proxmox-modules](https://github.com/jpe-opentofu/tf-proxmox-modules): OpenTofu modules for the Proxmox state units (policy wrappers over bpg/proxmox)
  (topics: homelab, opentofu, proxmox, terrakube)
- [tf-servarr](https://github.com/jpe-opentofu/tf-servarr): OpenTofu configuration for the servarr apps (devopsarr providers) (topics: homelab, opentofu,
  terrakube)

### profile

- [.agents](https://github.com/jpe-opentofu/.agents): Agent skills and plugins for OpenTofu infrastructure projects. (topics: agent-skills, ai-agents,
  markdown, opentofu)
- [.github](https://github.com/jpe-opentofu/.github): Organization profile and community defaults for OpenTofu infrastructure projects. (topics:
  community-health-files, infrastructure-as-code, open-source, opentofu, organization-defaults)

## Archived repositories (7)

### Other (archived)

- [terraform-cloudflare-tunnel-access](https://github.com/jpe-opentofu/terraform-cloudflare-tunnel-access): OpenTofu/Terraform module that publishes services
  through a Cloudflare Tunnel with Cloudflare Access policies and DNS records (topics: cloudflare, cloudflare-tunnel, opentofu, terraform, terraform-module)
- [terraform-proxmox-acme-certificate](https://github.com/jpe-opentofu/terraform-proxmox-acme-certificate): OpenTofu/Terraform module that issues Proxmox VE
  node TLS certificates through the built-in ACME client with DNS challenges (topics: acme, opentofu, proxmox, terraform, terraform-module)
- [terraform-proxmox-firewall](https://github.com/jpe-opentofu/terraform-proxmox-firewall): OpenTofu/Terraform module that manages Proxmox VE cluster, node
  and guest firewall rules, security groups and aliases with the bpg/proxmox provider (topics: firewall, opentofu, proxmox, terraform, terraform-module)
- [terraform-proxmox-vm](https://github.com/jpe-opentofu/terraform-proxmox-vm): OpenTofu/Terraform module that creates Proxmox VE virtual machines from
  cloud-init templates with the bpg/proxmox provider (topics: bpg-proxmox, opentofu, proxmox, terraform, terraform-module)

### governance (archived)

- [terraform-github-enterprise-runner-groups](https://github.com/jpe-opentofu/terraform-github-enterprise-runner-groups): OpenTofu/Terraform module that
  manages GitHub Enterprise Actions runner groups (topics: github, github-actions, opentofu, terraform, terraform-module)

### homelab (archived)

- [terraform-proxmox-pool](https://github.com/jpe-opentofu/terraform-proxmox-pool): OpenTofu/Terraform module that manages Proxmox VE resource pools
  (bpg/proxmox provider) (topics: bpg-proxmox, opentofu, proxmox, terraform, terraform-module)
- [terraform-unifi-network-config](https://github.com/jpe-opentofu/terraform-unifi-network-config): OpenTofu/Terraform modules that manage UniFi Network
  configuration: networks, firewall, WLAN, VPN, DNS and more (topics: networking, opentofu, terraform, terraform-module, unifi)

<!-- org-index:end -->
