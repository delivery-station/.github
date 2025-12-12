# Delivery Station 📦

Delivery Station (DS) is a **cloud-native, application-centric**, plugin-based CLI that makes **storing and delivering artifacts from OCI registries** comfortable and repeatable.

DS provides the infrastructure (plugin management, configuration, caching, registry access, and inter-plugin coordination). **Plugins** provide the actual artifact operations (fetch, deliver, upload, etc.).

DS itself is a **wrapper/manager**: it standardizes the experience and delegates the work.

## Why Delivery Station

- **Plugin-first**: extend capabilities without changing the core CLI.
- **OCI-native distribution**: ship plugins and payloads through OCI registries.
- **Unified configuration**: one config model shared across the ecosystem.
- **Shared cache**: plugins reuse pulled artifacts efficiently.
- **Security-conscious**: explicit plugin installation + optional signing/verification workflows.

## Start Here

### Install the DS CLI

#### macOS / Linux (Homebrew tap):
```bash
brew tap delivery-station/ds
brew install delivery-station
```

#### Windows (winget):
```powerhell
winget install DeliveryStation.ds
```

#### GitHub Actions:
```yaml
- name: Install Delivery Station CLI with Porter plugin
    uses: delivery-station/setup-ds-action@v1
    with:
      plugins: ds-porter, ds-s3
      token: ${{ secrets.GITHUB_TOKEN }}
```

#### Or download a release binary from:
- https://github.com/delivery-station/ds/releases

### Install plugins

DS manages plugins and runs them as subprocesses:

```bash
ds plugin list
ds plugin install ds-porter
ds plugin install ds-s3
```

### Try an end-to-end local demo

For a complete local walkthrough (local OCI registry + S3-compatible storage + sample artifacts), use the dedicated demo repo:

- https://github.com/delivery-station/delivery-station-example
