# GitLab CI / CD Workflow

This document describes the continuous integration and delivery pipeline for `rouser`, defined in [`.gitlab-ci.yml`](https://gitlab.com/owaindjones/rouser/-/blob/main/.gitlab-ci.yml) at the repository root. Packaging helper scripts live in `.github/scripts/` and are shared by every packaging job.

## Triggers

Pipeline creation is controlled by top-level `workflow:` rules:

| Event | Pipelines Created | Purpose |
|-------|-------------------|---------|
| Merge request (any source branch) | MR pipeline | Gate merges behind lint/test/build checks |
| Push to `main` | Branch pipeline | Validate every commit; produce CI backup builds |
| Version tag push (`v*`) | Tag pipeline | Full release pipeline: packages, notes, release, docs |
| Scheduled pipeline (e.g. weekly) | Renovate-only | Dependency-update MRs via Mend Renovate; all other jobs exclude schedules |

Branch pushes are skipped when the branch already has an open merge request — the MR pipeline covers them, avoiding duplicate runs.

## Job Groups

### 1. `lint-test` — Quality Gate

Runs on every pipeline (MR, `main`, and tags). All steps must pass; failure blocks merges and releases.

| Step | Command | What It Checks |
|------|---------|----------------|
| Format check | `cargo fmt --check` | Code is consistently formatted |
| Clippy lint | `cargo clippy --all-targets -- -D warnings` | Zero lint warnings allowed (strict mode, includes test targets) |
| Unit tests | `cargo test --all-targets` | All unit and integration tests pass |
| Security audit | `cargo audit` | No known vulnerabilities in the dependency tree |

**Image**: `rust:latest`, with `libsystemd-dev`, `libdbus-1-dev`, and `pkg-config` installed (required to link `libdbus-1`). The cargo registry is cached under a project-local `CARGO_HOME`.

### 2. `ci-build` — Backup Builds (`main` only)

Builds release binaries for both architectures on every push to the default branch and uploads them as job artifacts (7-day retention). These are **not** release assets — they're CI backups useful for ad-hoc testing of `main`.

| Matrix | Target Triple | Archive Name |
|--------|--------------|---------------|
| x86_64 | `x86_64-unknown-linux-gnu` | `rouser-x86_64-linux.tar.gz` |
| aarch64 | `aarch64-unknown-linux-gnu` | `rouser-aarch64-linux.tar.gz` |

### 3. `release-build` — Release Tarballs (tags only)

Produces versioned tarballs for both architectures via `.github/scripts/packaging.sh package`, which bundles the binary, default config, and systemd service file. The version is derived from the tag (`${CI_COMMIT_TAG#v}`). Artifacts are retained for a month and attached to the GitLab release by `create-release`.

| Matrix | Archive Name |
|--------|--------------|
| x86_64 | `rouser-v{VERSION}-linux-x86_64.tar.gz` |
| aarch64 | `rouser-v{VERSION}-linux-aarch64.tar.gz` |

**Cross-compilation**: shared runners have no privileged docker, so the GitHub workflows' `cross-rs` approach is replaced with the native multiarch toolchain — `rustup target add`, `gcc-aarch64-linux-gnu`, and arm64 dev libraries (`libdbus-1-dev:arm64`, `libsystemd-dev:arm64`), plus `CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_LINKER` and a cross `PKG_CONFIG_PATH`.

### 4. `package-deb` — DEB Packages (tags only)

Depends on `release-build`. For each architecture, extracts the tarball into a staging directory (`packaging.sh extract`) and runs `.github/scripts/deb.sh build`, which constructs a minimal Debian control tree and runs `dpkg-deb --build`. The control file declares dependencies on `systemd, libdbus-1-0`; the package installs the binary to `/usr/local/bin/`, config to `/etc/rouser/config.toml`, and service files under the systemd unit directory.

| Arch | deb_arch | Output File |
|------|----------|-------------|
| x86_64 | `amd64` | `rouser-{VERSION}-x86_64.deb` |
| aarch64 | `arm64` | `rouser-{VERSION}-aarch64.deb` |

### 5. `package-rpm` — RPM Packages (tags only)

Depends on `release-build`. Runs inside the digest-pinned `fedora:45` container (see [Security](security.md) for the pinning policy), installs `rpm-build`, `gcc`, `make`, `tar`, `gzip`, and `qemu-user-static`, then runs `.github/scripts/rpm.sh build`, which generates an RPM spec inline and builds with `rpmbuild`.

| Arch | Output File Pattern |
|------|---------------------|
| x86_64 | `rouser-{VERSION}-x86_64.rpm` |
| aarch64 | `rouser-{VERSION}-aarch64.rpm` |

### 6. `package-pkgbuild` — Arch PKGBUILD (tags only)

Depends on `release-build`. Runs `.github/scripts/pkgbuild.sh generate` against both architecture tarballs (for source checksums), then archives the result as `rouser-pkgbuild-v{VERSION}.tar.gz` for manual `makepkg` builds.

### 7. `release-notes` — Changelog Generation (tags only)

Installs [git-cliff](https://gitcliff.com/) (prebuilt binary with a `cargo install` fallback) and generates `RELEASE_NOTES.md` from `cliff.toml`. The commit range spans the previous tag to HEAD (`git describe --tags --abbrev=0 $(git rev-list --tags --skip=1 --max-count=1)`), so notes never accumulate across releases. This job requires full clone history (`GIT_DEPTH: 0`).

### 8. `create-release` — Release Creation (tags only)

Depends on every packaging and notes job. Uses the [glab CLI](https://docs.gitlab.com/cli/) image to create the GitLab release for `$CI_COMMIT_TAG` with the git-cliff notes as description, then uploads all built assets (tarballs, DEBs, RPMs, PKGBUILD archive) via `glab release upload`.

Authentication uses a **project access token** stored as the masked `RELEASE_TOKEN` CI/CD variable — not `CI_JOB_TOKEN`, which GitLab rejects with 403 on `POST /releases` under its fine-grained job-token defaults (and whose allowlist excludes the upload endpoints `glab release upload` needs).

**One-time maintainer setup:**

1. *Settings → Access tokens* → create a project access token, role **Developer**, scope **api**.
2. *Settings → CI/CD → Variables* → add key `RELEASE_TOKEN`, type *Variable*, flag **Masked**.

The job fails fast with a pointer to this section if the variable is missing.

### 9. `pages` — Documentation Site (`main` and tags)

Builds the MkDocs Material site from `docs/` (root `AGENTS.md` and `CONTRIBUTING.md` are copied in first, matching what ships in tarballs) and publishes it to **GitLab Pages** at:

```
https://owaindjones.gitlab.io/rouser/
```

The job runs on every default-branch push and tag pipeline, so published docs always reflect the latest `main`. MkDocs is configured with `use_directory_urls: false`, producing stable `.html` URLs suitable for Pages.

### 10. `renovate` — Dependency Automation (scheduled pipelines only)

Dependency updates are handled by [Mend Renovate](https://docs.renovatebot.com/), running as a scheduled CI job through the [renovate-runner](https://gitlab.com/renovate-bot/renovate-runner) project template. The hosted GitLab.com Renovate app only supports group-level installation and this project lives under a user namespace, so the in-pipeline runner is used instead; the include is pinned to an immutable commit SHA per [Security](security.md).

| Aspect | Behavior |
|--------|----------|
| Trigger | Pipeline schedules only (`$CI_PIPELINE_SOURCE == "schedule"`), additionally gated on the `RENOVATE_TOKEN` variable being set |
| Scope | Cargo dependencies from `Cargo.toml`/`Cargo.lock`, grouped into a single MR per update wave (see `renovate.json`) |
| Excluded | The `gitlabci` manager is disabled — container image pins in `.gitlab-ci.yml` stay manually reviewed per [Security](security.md) |
| Merge policy | No automerge — update MRs are reviewed and merged manually, like Dependabot PRs were on GitHub |

**One-time maintainer setup** (GitLab UI; the job stays inert until all steps are done):

1. **Create a project access token**: *Settings → Access tokens*, role **Developer**, scope **api**. Copy the value — it is shown once.
2. **Add it as a CI/CD variable**: *Settings → CI/CD → Variables* → key `RENOVATE_TOKEN`, type *Variable*, flag **Masked** (protection not required). The renovate job's rule checks this variable, so scheduled pipelines remain empty until it exists.
3. **Create a schedule**: *Build → Pipeline schedules* → interval on `main` — e.g. `0 5 * * 1` for weekly Monday runs (Renovate suggests hourly; weekly is plenty for a single-crate daemon).

Optional: add a GitHub.com read-only PAT as `RENOVATE_GITHUB_COM_TOKEN` to raise rate limits when Renovate fetches changelogs from GitHub-hosted sources.

## Artifacts Summary

| Artifact Type | Retention | Where It Ends Up |
|--------------|-----------|------------------|
| CI tarballs (`ci-build`) | 7 days | Job artifacts only — not release assets |
| Release tarballs (.tar.gz) | 1 month (job) + permanent | GitLab release assets |
| DEB packages (.deb) | 1 month (job) + permanent | GitLab release assets |
| RPM packages (.rpm) | 1 month (job) + permanent | GitLab release assets |
| Arch PKGBUILD archive | 1 month (job) + permanent | GitLab release assets |
| RELEASE_NOTES.md | 1 month | Release description via `create-release` |

## Build Matrix Summary

| Job | Triggers On | Image | Cross-Compile? | Outputs |
|-----|-----------|-------|----------------|---------|
| `lint-test` | MR / main / tag | rust:latest | No | Pass/fail gate |
| `ci-build` | main only | rust:latest | Yes (aarch64 multiarch) | CI tarball artifacts |
| `release-build` | tags only | rust:latest | Yes (aarch64 multiarch) | Versioned tarballs |
| `package-deb` | tags only | debian:stable | No (native per arch from extracted binary) | DEB assets |
| `package-rpm` | tags only | fedora:45 (digest-pinned) | No (native per arch from extracted binary) | RPM assets |
| `package-pkgbuild` | tags only | debian:stable | N/A (source archive, not compiled) | PKGBUILD tarball |
| `release-notes` | tags only | rust:latest | N/A | RELEASE_NOTES.md |
| `create-release` | tags only | gitlab-org/cli (glab) | N/A | GitLab release + assets |
| `pages` | main / tag | python:3.12 | N/A | MkDocs site on Pages |
| `renovate` | schedules only | ghcr.io/renovatebot/renovate (via renovate-runner) | N/A | Dependency-update MRs |

## Script Reference

Three helper scripts in `.github/scripts/`:

| Script | Purpose | Functions |
|--------|---------|-----------|
| `packaging.sh` | Tarball packaging and extraction | `package <binary> <output.tar.gz>` — bundles binary + config + service; `extract <tarball> [dest]` — unpacks for DEB/RPM building |
| `deb.sh` | Native DEB package construction | `build <source-dir> <output.deb> <version> <arch>` — builds a minimal Debian control tree and runs dpkg-deb |
| `rpm.sh` | RPM spec generation and build | `build <source-dir> <version> <arch>` — creates an inline .spec file, populates the rpmbuild directory structure, runs rpmbuild |

## Checking Pipeline Status

The project is public, so pipeline state can be inspected without authentication:

```bash
# Recent pipelines for main
curl -s "https://gitlab.com/api/v4/projects/owaindjones%2Frouser/pipelines?ref=main&per_page=5" | jq '.[] | "\(.id) \(.status) \(.sha[0:7])"'

# Jobs within a pipeline
curl -s "https://gitlab.com/api/v4/projects/owaindjones%2Frouser/pipelines/<PIPELINE_ID>/jobs" | jq '.[] | "\(.status)\t\(.name)"'
```

## Failure Modes

- **Lint/test failure**: The MR or branch pipeline fails and merges/releases are blocked. Fix formatting (`cargo fmt`), resolve clippy warnings, and make tests pass; the next push re-runs the pipeline.
- **aarch64 cross-compilation failure**: Check that the multiarch setup in `.rust-job.before_script` matches the installed toolchain packages (`gcc-aarch64-linux-gnu`, `libdbus-1-dev:arm64`) and that `PKG_CONFIG_PATH` points at `/usr/lib/aarch64-linux-gnu/pkgconfig`.
- **RPM artifact glob empty**: `rpmbuild` may nest outputs under architecture subdirectories; inspect the job log for the actual `.rpm` location and adjust the `package-rpm` artifacts `paths` if needed.
- **Release creation failure (auth)**: `create-release` authenticates with the `RELEASE_TOKEN` project access token (see section 8 for setup). A 403 on `POST /releases` means the token is missing, expired, or lacks the `api` scope; recreate it per the setup steps. Note that `CI_JOB_TOKEN` cannot be used here — GitLab's fine-grained job-token defaults reject release creation and asset-upload endpoints.
