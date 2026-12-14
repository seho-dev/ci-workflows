# ci-workflows

Self-hosted reusable GitHub Actions CI workflows (`workflow_call`), designed for both **GitHub-hosted runners** and **self-hosted runners**, so external repositories can call standardized build pipelines without duplicating YAML.

> Usage: `uses: seho-dev/ci-workflows/.github/workflows/<workflow>.yml@master` (pin to a release tag such as `@v1` or a commit SHA for production stability).

## Available Workflows

| Workflow | Purpose | Supported Platforms |
| --- | --- | --- |
| [`.github/workflows/tauri-build.yml`](./.github/workflows/tauri-build.yml) | Multi-platform Tauri desktop build, artifact upload, and optional GitHub Release publishing | `macos`, `windows`, `linux` |
| [`.github/workflows/rust-binary-build.yml`](./.github/workflows/rust-binary-build.yml) | Multi-platform standalone Rust binary/CLI build, archiving (`.tar.gz`/`.zip` + `.sha256`), and upload | `macos`, `windows`, `linux` |

---

## Self-Hosted Runner Configuration

The `macos-runner`, `windows-runner`, and `linux-runner` inputs in both workflows accept three formats:

- Single GitHub-hosted label: `'macos-latest'`, `'windows-latest'`, `'ubuntu-24.04'`
- Comma-separated self-hosted labels: `'self-hosted,macOS,ARM64'`, `'self-hosted,Windows,X64'`, `'self-hosted,Linux,X64'`
- JSON label array: `'["self-hosted","macOS","ARM64"]'`

*(For `prepare-runner`, pass either a single label like `'ubuntu-latest'` or a JSON array like `'["self-hosted","Linux"]'`.)*

Useful options for self-hosted environments:
- `enable-cache: false`: Skip remote GitHub Actions Rust cache when your self-hosted runner already keeps a warm local Cargo/target cache.
- `skip-linux-deps: true` (Tauri only): Skip `sudo apt-get` installation when your self-hosted Linux runner already has WebKit/GTK dependencies preinstalled.

---

## 1. Tauri Multi-Platform Build (`tauri-build.yml`)

### Basic Example (Select Platforms + Self-Hosted Runners)

```yaml
name: Build Tauri

on:
  workflow_dispatch:
    inputs:
      platforms:
        type: string
        default: 'macos,windows,linux'

jobs:
  tauri:
    uses: seho-dev/ci-workflows/.github/workflows/tauri-build.yml@master
    with:
      platforms: ${{ inputs.platforms }}
      macos-targets: 'aarch64-apple-darwin,x86_64-apple-darwin'
      macos-runner: 'self-hosted,macOS,ARM64'
      windows-runner: 'self-hosted,Windows,X64'
      linux-runner: 'self-hosted,Linux,X64'
      skip-linux-deps: true
      upload-artifacts: true
```

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `platforms` | `'macos,windows,linux'` | Comma-separated target platforms (`macos`, `windows`, `linux`) |
| `macos-targets` | `'aarch64-apple-darwin,x86_64-apple-darwin'` | macOS Rust targets (also supports `universal-apple-darwin`) |
| `windows-targets` / `linux-targets` | `''` | Optional Rust targets (empty uses runner default) |
| `macos-runner` / `windows-runner` / `linux-runner` | `macos-latest` / `windows-latest` / `ubuntu-22.04` | Runner labels per platform (supports comma-separated or JSON array) |
| `prepare-runner` | `'ubuntu-latest'` | Runner for the lightweight matrix-prepare job (single label or JSON array) |
| `ref` | `''` | Git ref or commit SHA to checkout (empty uses caller default) |
| `project-path` | `'.'` | Path to the Tauri project relative to repository root |
| `node-version` / `rust-toolchain` | `'22'` / `'stable'` | Node.js and Rust toolchain versions |
| `package-manager` | `'auto'` | Frontend package manager: `auto`, `pnpm`, `npm`, `yarn`, `bun`, `none` |
| `enable-cache` | `true` | Enable GitHub Actions Rust cache |
| `skip-linux-deps` / `linux-extra-deps` | `false` / `''` | Skip `apt-get` or install additional Linux packages |
| `frontend-artifact-name` / `frontend-artifact-path` | `''` / `'build'` | Optional: download prebuilt frontend assets from an earlier job in the same run |
| `before-build-command` | `''` | Optional bash hook run before `tauri build` (`$TARGET` and `$PLATFORM_OS` are available) |
| `tauri-script` / `tauri-args` | `''` / `''` | Custom Tauri CLI script and extra arguments for `tauri build` |
| `upload-artifacts` / `artifact-name-pattern` | `true` / `''` | Upload workflow artifacts and optional naming pattern |
| `tag-name` / `release-name` / `release-draft` | `''` / `''` / `true` | Provide `tag-name` (e.g. `v__VERSION__`) to create/upload a GitHub Release (requires `contents: write`); leave empty to skip Release publishing |

> Optional Secrets (pass via `secrets: inherit`): `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`, `APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`.

---

## 2. Rust Binary Multi-Platform Build (`rust-binary-build.yml`)

Compiles a standalone Rust binary across selected platforms, packages it as `.tar.gz` (macOS/Linux) or `.zip` (Windows), generates a `.sha256` checksum and `<target>.sha` commit record, and uploads artifacts or release assets.

### Basic Example

```yaml
name: Build Rust CLI

on:
  push:
    tags: ['v*']

permissions:
  contents: write

jobs:
  cli:
    uses: seho-dev/ci-workflows/.github/workflows/rust-binary-build.yml@master
    with:
      binary-name: 'my-cli'
      manifest-path: 'Cargo.toml'
      platforms: 'macos,windows,linux'
      version: ${{ github.ref_name }}
      upload-artifacts: true
      tag-name: ${{ github.ref_name }}
```

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `binary-name` | **required** | Compiled binary name without `.exe` suffix |
| `platforms` | `'macos,windows,linux'` | Comma-separated target platforms (`macos`, `windows`, `linux`) |
| `macos-targets` | `'aarch64-apple-darwin,x86_64-apple-darwin'` | macOS Rust targets |
| `windows-targets` | `'x86_64-pc-windows-msvc'` | Windows Rust targets |
| `linux-targets` | `'x86_64-unknown-linux-gnu'` | Linux Rust targets |
| `macos-runner` / `windows-runner` / `linux-runner` | `macos-latest` / `windows-latest` / `ubuntu-24.04` | Runner labels per platform (supports self-hosted multi-label) |
| `prepare-runner` | `'ubuntu-latest'` | Runner for the lightweight matrix-prepare job (single label or JSON array) |
| `ref` | `''` | Git ref or commit SHA to checkout |
| `manifest-path` / `package` | `'Cargo.toml'` / `''` | Path to `Cargo.toml` and optional `-p <package>` |
| `rust-toolchain` / `cargo-args` | `'stable'` / `'--locked'` | Rust toolchain version and extra `cargo build --release` flags |
| `enable-cache` | `true` | Enable GitHub Actions Rust cache |
| `frontend-artifact-name` / `frontend-artifact-path` | `''` / `'build'` | Optional: download prebuilt static/frontend assets before compiling |
| `before-build-command` | `''` | Optional bash hook run before `cargo build` |
| `version` | `''` | Optional version included in archive filenames (`<binary>_<version>_<target>`) |
| `artifact-prefix` / `upload-artifacts` | `'binary'` / `true` | Workflow artifact prefix (`<prefix>-<target>`) and upload toggle |
| `tag-name` | `''` | Optional Git tag to upload archives to a GitHub Release (requires `contents: write`); leave empty to skip Release publishing |

---

## Real-World Example: Calling from `opencode-mom` (Self-Hosted Runners)

In `opencode-mom`'s release workflow, you can keep your own release trigger, version preparation, and final atomic `publish` job while delegating cross-platform Tauri and CLI builds to these reusable workflows:

```yaml
jobs:
  # 1. Tauri desktop build (reuses prebuilt frontend artifact and fetches macos-helper deps on macOS)
  build-tauri:
    needs: [prepare, validation]
    uses: seho-dev/ci-workflows/.github/workflows/tauri-build.yml@master
    with:
      ref: ${{ needs.prepare.outputs.sha }}
      platforms: 'macos,windows'
      macos-targets: 'aarch64-apple-darwin,x86_64-apple-darwin'
      macos-runner: 'self-hosted,macOS'
      windows-runner: 'self-hosted,Windows'
      node-version: '22.23.0'
      rust-toolchain: '1.96.0'
      frontend-artifact-name: frontend-${{ github.run_id }}
      frontend-artifact-path: build
      before-build-command: |
        if [ "$PLATFORM_OS" = "macos" ]; then
          cargo fetch --manifest-path src-tauri/native/macos-helper/Cargo.toml --locked --target "$TARGET"
        fi
      tauri-args: '--config "{\"build\":{\"beforeBuildCommand\":null}}" -- --locked'
      upload-artifacts: true

  # 2. Standalone opencode-mom-cli build across all three platforms
  build-cli:
    needs: [prepare, validation]
    uses: seho-dev/ci-workflows/.github/workflows/rust-binary-build.yml@master
    with:
      ref: ${{ needs.prepare.outputs.sha }}
      binary-name: 'opencode-mom-cli'
      manifest-path: 'crates/mom-cli/Cargo.toml'
      platforms: 'macos,windows,linux'
      macos-runner: 'self-hosted,macOS'
      windows-runner: 'self-hosted,Windows'
      linux-runner: 'self-hosted,Linux'
      rust-toolchain: '1.96.0'
      frontend-artifact-name: frontend-${{ github.run_id }}
      frontend-artifact-path: build
      version: ${{ needs.prepare.outputs.version }}
      artifact-prefix: 'cli'
      upload-artifacts: true
```

---

## Notes

1. **No opinionated release flow**: Both workflows only expose `workflow_call` and default to `tag-name: ''` (artifact upload only). Triggering rules (tags, `workflow_dispatch`, dry runs, version bumps, changelogs, atomic publishing) remain completely under the caller repository's control.
2. **Release permissions**: Default permissions are sufficient when only uploading workflow artifacts. When setting `tag-name` to publish to GitHub Releases, the calling workflow must grant `permissions: contents: write`.
3. **Private repository access**: If this repository is private, enable cross-repository access under `Settings -> Actions -> General -> Access` so other repositories under your account/organization can call these workflows.
