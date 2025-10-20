# Artagon Nix

Nix flake templates and tooling for reproducible Artagon development environments.

## Overview

This repository provides standardized Nix flake templates for Artagon projects, enabling reproducible development environments across all platforms. Templates are available for Java, C, C++, and Rust projects.

## Quick Start

### Using as a Git Submodule

Add artagon-nix as a submodule to your project:

```bash
git submodule add https://github.com/artagon/artagon-nix.git .nix/artagon-nix
git submodule update --init --recursive
```

### Creating Symlinks to Templates

Link the appropriate template to your project root:

```bash
# For Java projects
ln -s .nix/artagon-nix/templates/java/flake.nix .

# For C projects
ln -s .nix/artagon-nix/templates/c/flake.nix .

# For C++ projects
ln -s .nix/artagon-nix/templates/cpp/flake.nix .

# For Rust projects
ln -s .nix/artagon-nix/templates/rust/flake.nix .
```

### Entering the Development Environment

```bash
nix develop
```

## Available Templates

### Java Template (`templates/java/`)
- **Purpose:** Java development with Maven
- **Includes:**
  - OpenJDK 25
  - Maven 3.x
  - Git
  - Common Java development tools

### C Template (`templates/c/`)
- **Purpose:** C development with CMake
- **Includes:**
  - GCC/Clang
  - CMake
  - Git
  - Common C development tools

### C++ Template (`templates/cpp/`)
- **Purpose:** C++ development with CMake
- **Includes:**
  - GCC/Clang
  - CMake
  - Git
  - Common C++ development tools
  - Meta Folly
  - Google Benchmark

### Rust Template (`templates/rust/`)
- **Purpose:** Rust development with Cargo
- **Includes:**
  - Rust toolchain (stable)
  - Cargo
  - Git
  - Common Rust development tools

## Installation Scripts

### `scripts/nix_install.sh`
Multi-shell Nix installation script supporting bash, zsh, and fish.

**Usage:**
```bash
./scripts/nix_install.sh
```

**Features:**
- Detects current shell
- Installs Nix package manager
- Configures for multiple shells
- Enables flakes and nix-command

### `scripts/nix_cleanup.sh`
Cleanup script to remove Nix installation and related files.

**Usage:**
```bash
./scripts/nix_cleanup.sh
```

**Features:**
- Removes Nix installation
- Cleans up configuration files
- Removes shell integration

## Integration with artagon-common

The `repo_setup.sh` script in artagon-common automatically sets up artagon-nix as a submodule and creates symlinks to the appropriate template based on project type.

**Example from repo_setup.sh:**
```bash
if [[ "${WITH_NIX}" == "true" ]]; then
    git submodule add https://github.com/artagon/artagon-nix.git .nix/artagon-nix
    git submodule update --init --recursive
    ln -s .nix/artagon-nix/templates/${PROJECT_TYPE}/flake.nix .
fi
```

## Documentation

- [INSTALLATION.md](docs/INSTALLATION.md) - Detailed installation instructions
- [TEMPLATES.md](docs/TEMPLATES.md) - Template reference and customization
- [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) - Common issues and solutions

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our development workflow, testing requirements, and how to submit contributions.

## Versioning

This project uses [Semantic Versioning](https://semver.org/). Use version tags to pin to specific versions:

```bash
# Pin to major version (recommended)
git submodule add https://github.com/artagon/artagon-nix.git .nix/artagon-nix
cd .nix/artagon-nix
git checkout v1

# Pin to specific version
git checkout v1.0.0
```

## License

This project is dual-licensed under:
- GNU Affero General Public License v3.0 (AGPL-3.0)
- Commercial License

See [LICENSE](LICENSE) for details.

For commercial licensing, contact: gtrump001c@cable.comcast.com

## Related Repositories

- [artagon-common](https://github.com/artagon/artagon-common) - Project templates, configs, and scripts
- [artagon-workflows](https://github.com/artagon/artagon-workflows) - Reusable GitHub Actions workflows
- [artagon-license](https://github.com/artagon/artagon-license) - License management

## Support

- **Issues:** https://github.com/artagon/artagon-nix/issues
- **Discussions:** https://github.com/artagon/artagon-nix/discussions
- **Documentation:** https://github.com/artagon/artagon-nix/tree/main/docs
