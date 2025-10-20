# Installation Guide

Complete installation instructions for using Artagon Nix templates in your projects.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installing Nix](#installing-nix)
- [Adding artagon-nix to Your Project](#adding-artagon-nix-to-your-project)
- [Selecting and Using Templates](#selecting-and-using-templates)
- [Verifying Installation](#verifying-installation)
- [Updating artagon-nix](#updating-artagon-nix)
- [Troubleshooting](#troubleshooting)

## Prerequisites

### System Requirements

- **Operating System:** Linux (x86_64, aarch64) or macOS (Intel, Apple Silicon)
- **Disk Space:** At least 2GB free for Nix installation
- **Git:** Version 2.x or higher
- **Network:** Internet connection for downloading packages

### User Permissions

- Sudo access (for initial Nix installation only)
- Ability to create symlinks in your project directory

## Installing Nix

### Quick Installation (Recommended)

Use the artagon-nix installation script for multi-shell support:

```bash
curl -L https://raw.githubusercontent.com/artagon/artagon-nix/main/scripts/nix_install.sh | bash
```

This script:
- Detects your current shell (bash, zsh, or fish)
- Installs Nix package manager
- Configures Nix for your shell
- Enables flakes and nix-command features

### Manual Installation

If you prefer manual installation:

```bash
sh <(curl -L https://nixos.org/nix/install) --daemon

# Enable flakes (add to ~/.config/nix/nix.conf)
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

### Post-Installation

Restart your shell or source your shell configuration:

```bash
# For bash
source ~/.bashrc

# For zsh
source ~/.zshrc

# For fish
source ~/.config/fish/config.fish
```

Verify Nix installation:

```bash
nix --version
```

## Adding artagon-nix to Your Project

### Method 1: Using repo_setup.sh (Recommended for New Projects)

If you're creating a new project with artagon-common templates:

```bash
# The repo_setup.sh script will prompt you about Nix support
./repo_setup.sh

# Answer "yes" when asked about Nix support
# The script will automatically:
# - Add artagon-nix as a submodule
# - Create symlink to appropriate template
# - Initialize the development environment
```

### Method 2: Manual Setup (Existing Projects)

For existing projects, add artagon-nix manually:

```bash
# 1. Add as submodule
git submodule add https://github.com/artagon/artagon-nix.git .nix/artagon-nix

# 2. Initialize submodule
git submodule update --init --recursive

# 3. Pin to specific version (recommended)
cd .nix/artagon-nix
git checkout v1  # or specific version like v1.0.0
cd ../..

# 4. Commit the submodule
git add .gitmodules .nix/artagon-nix
git commit -m "Add artagon-nix submodule"
```

## Selecting and Using Templates

### Available Templates

- **java** - Java development with Maven
- **c** - C development with CMake
- **cpp** - C++ development with CMake
- **rust** - Rust development with Cargo

### Creating Symlink to Template

Choose the template that matches your project type:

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

### Committing the Symlink

```bash
git add flake.nix
git commit -m "Add Nix flake symlink"
```

### Entering the Development Environment

```bash
nix develop
```

This will:
1. Download and install all required packages
2. Set up your development environment
3. Drop you into a shell with all tools available

### First Run

The first time you run `nix develop`, it may take a few minutes to:
- Download nixpkgs
- Build or download packages from binary cache
- Set up the environment

Subsequent runs will be much faster due to caching.

## Verifying Installation

### Check Nix Environment

```bash
# Enter development environment
nix develop

# Verify tools are available (example for Java)
java --version
mvn --version
git --version

# Exit environment
exit
```

### Expected Output

For Java template:
```
openjdk 25.X.X
Apache Maven 3.X.X
git version 2.X.X
```

## Updating artagon-nix

### Update to Latest Version in Current Major Version

```bash
cd .nix/artagon-nix
git fetch origin
git checkout v1  # Updates to latest v1.x.x
cd ../..
git add .nix/artagon-nix
git commit -m "Update artagon-nix to latest v1"
```

### Update to Specific Version

```bash
cd .nix/artagon-nix
git fetch origin
git checkout v1.2.0  # Specific version
cd ../..
git add .nix/artagon-nix
git commit -m "Update artagon-nix to v1.2.0"
```

### Check for Breaking Changes

Before updating to a new major version (v1 → v2), check:
1. CHANGELOG.md in artagon-nix
2. Migration guides
3. Breaking changes documentation

## Uninstalling

### Remove artagon-nix from Project

```bash
# Remove submodule
git submodule deinit -f .nix/artagon-nix
git rm -f .nix/artagon-nix
rm -rf .git/modules/.nix/artagon-nix

# Remove symlink
rm flake.nix

# Commit changes
git commit -m "Remove artagon-nix"
```

### Uninstall Nix Completely

Use the cleanup script:

```bash
curl -L https://raw.githubusercontent.com/artagon/artagon-nix/main/scripts/nix_cleanup.sh | bash
```

Or manually:

```bash
sudo rm -rf /nix
sudo rm /etc/bashrc.backup-before-nix
sudo rm /etc/zshrc.backup-before-nix
rm -rf ~/.nix-*
rm -rf ~/.config/nix
```

## Troubleshooting

### Common Issues

#### "experimental-features" Error

**Error:** `error: experimental Nix feature 'nix-command' is disabled`

**Solution:**
```bash
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

#### Submodule Not Initialized

**Error:** Empty .nix/artagon-nix directory

**Solution:**
```bash
git submodule update --init --recursive
```

#### Symlink Not Working

**Error:** `flake.nix` not found

**Solution:**
```bash
# Verify symlink
ls -la flake.nix

# Recreate if broken
rm flake.nix
ln -s .nix/artagon-nix/templates/java/flake.nix .
```

#### Slow First Run

**Expected:** First `nix develop` may take 5-15 minutes

**Solution:** Be patient. Subsequent runs will be much faster.

#### Permission Denied

**Error:** Permission denied errors during Nix installation

**Solution:** Ensure you have sudo access and run installation script with appropriate permissions.

### Getting Help

- **Issues:** https://github.com/artagon/artagon-nix/issues
- **Discussions:** https://github.com/artagon/artagon-nix/discussions
- **Documentation:** See [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

## Best Practices

### Version Pinning

Always pin to a specific version or major version tag:

```bash
cd .nix/artagon-nix
git checkout v1  # Recommended: pin to major version
```

### Gitignore Configuration

Add to your `.gitignore`:

```gitignore
# Nix build artifacts
result
result-*
.direnv/
```

### CI/CD Integration

For GitHub Actions, ensure Nix is installed:

```yaml
- uses: cachix/install-nix-action@v20
  with:
    extra_nix_config: |
      experimental-features = nix-command flakes
```

### Team Setup

Document Nix setup in your project README:

```markdown
## Development Setup

This project uses Nix for reproducible development environments.

1. Install Nix: `curl -L https://raw.githubusercontent.com/artagon/artagon-nix/main/scripts/nix_install.sh | bash`
2. Enter environment: `nix develop`
3. Start developing!
```

## Next Steps

- Read [TEMPLATES.md](TEMPLATES.md) to customize templates
- Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues
- Review [CONTRIBUTING.md](../CONTRIBUTING.md) to contribute improvements

## Platform-Specific Notes

### macOS

- Nix installation requires creation of `/nix` volume
- May require disabling SIP temporarily (installer will guide you)
- Works on both Intel and Apple Silicon

### Linux

- Requires systemd for daemon mode (recommended)
- Multi-user installation recommended
- Single-user installation available for restricted environments

### WSL2 (Windows Subsystem for Linux)

- Supported on WSL2 with systemd enabled
- Single-user installation may be required
- Some features may have limited support
