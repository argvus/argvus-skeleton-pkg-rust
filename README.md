<!--
  Template repository for ARGVUS Arch Linux packages.

  This repository is a starting point, not a shipped project. When you create
  a new packaging project from this template, adapt it like this:

  - Replace every placeholder below: <OWNER>, <REPO>, <PKGNAME>, <PKGDESC>.
  - Fill in the package metadata in both PKGBUILDs: pkgname, pkgver, url and
    depends.
  - Replace the example crates with the real application crates.
  - Update .github/CODEOWNERS and the package metadata (pkgdesc, license).
  - Remove this comment block.
-->

# skeleton

Rust workspace and Arch Linux package skeleton for ARGVUS projects.

[![CI](https://github.com/argvus/argvus-skeleton-pkg-rust/actions/workflows/ci.yml/badge.svg)](https://github.com/argvus/argvus-skeleton-pkg-rust/actions/workflows/ci.yml)
[![Release](https://github.com/argvus/argvus-skeleton-pkg-rust/actions/workflows/release.yml/badge.svg)](https://github.com/argvus/argvus-skeleton-pkg-rust/actions/workflows/release.yml)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)

The repository contains a small binary crate, a reusable core crate, local
package tooling, and a release workflow for publishing a signed Arch package.
Use it as a starting point: replace the package metadata, application logic,
repository URLs, and maintainer information before creating a derived project.

## Install

From the ARGVUS repository:

```sh
sudo pacman -S skeleton
```

## Build from source

```sh
make build
make install
```

`make build` runs the Rust checks and creates the local package at
`build/dist/`. When nothing changed since the last build, it skips the checks and the build and keeps the package; `make build FORCE=1` builds again. Cargo builds and tests the checkout and reuses compilation
artifacts in `build/cargo-target/` across runs. The builder skips runtime
dependency resolution, checks that declared
`makedepends` and `checkdepends` are already installed, and does not install
dependencies. `make install` uses pacman to install the package and resolve its
runtime dependencies from configured repositories. `make rust-build` only
compiles the workspace in debug mode.

## Workspace

```text
crates/
  core/       reusable application/domain logic
  main/       binary entry point
packaging/
  archlinux/
    pkgbuilds/
      local/   package built from the current working tree
      remote/  package built from a version tag
    src/       Arch Linux filesystem tree for package-owned files
tools/sh/     local source archive and makepkg driver
```

The package installs the compiled Rust binary as `/usr/bin/skeleton`, its
README under `/usr/share/doc/skeleton/`, and the license under
`/usr/share/licenses/skeleton/`.

## Desktop package model

`argvus` is the master package of the ARGVUS desktop. A component package depends on
`argvus`, so installing it pulls in the desktop and no install order is required.
Runtime tools that belong to the desktop are subcommands of `argvus` (for example
`argvus config` and `argvus i18n`), not separate executables.

## Documentation

- [DEVELOPMENT.md](DEVELOPMENT.md) — build, checksums, signing, releases
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to contribute
- [SECURITY.md](SECURITY.md) — reporting vulnerabilities

## License

SPDX: `GPL-3.0-only`. See [LICENSE](LICENSE).
