# .github

Organization profile and community defaults for OpenTofu infrastructure projects.

See [STANDARD.md](STANDARD.md) for state-unit and shared-code requirements.

## State-unit CI

State-unit repositories call the shared workflow:

```yaml
jobs:
  gate:
    uses: jpe-opentofu/.github/.github/workflows/_state-unit-ci.yml@main
```

- `working_directories` (string JSON list, default `["."]`): directories to initialize, validate, and lint.
- `engines` (string JSON list, default `["tofu", "terraform"]`): engines whose checks run.
- `test` (boolean, default `true`): run the engine test command in each working directory.
- `security_scan` (boolean, default `true`): run Trivy and Checkov scans.
- `docs_check` (boolean, default `true`): check generated Terraform documentation.
