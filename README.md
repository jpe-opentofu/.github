# .github

Organization profile and community defaults for OpenTofu infrastructure projects.

See [STANDARD.md](STANDARD.md) for state-unit and shared-code requirements.

## State-unit CI

State-unit repositories call the shared gate with the `tofu` profile:

```yaml
jobs:
  gate:
    uses: JacobPEvans/.github/.github/workflows/_ci-gate.yml@v1
    with:
      profile: tofu
```
