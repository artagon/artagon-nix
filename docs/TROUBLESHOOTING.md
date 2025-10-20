# Troubleshooting Guide

Common issues and solutions when using Artagon Nix templates.

## Table of Contents

- [Installation Issues](#installation-issues)
- [Flake Issues](#flake-issues)
- [Development Environment Issues](#development-environment-issues)
- [Build Issues](#build-issues)
- [Platform-Specific Issues](#platform-specific-issues)
- [Performance Issues](#performance-issues)
- [Getting More Help](#getting-more-help)

## Installation Issues

### "experimental-features" Error

**Symptom:**
```
error: experimental Nix feature 'nix-command' is disabled
error: experimental Nix feature 'flakes' is disabled
```

**Solution:**

Enable experimental features:

```bash
mkdir -p ~/.config/nix
echo "experimental-features = nix-command flakes" >> ~/.config/nix/nix.conf
```

Restart your shell or source your configuration:

```bash
source ~/.bashrc  # or ~/.zshrc, ~/.config/fish/config.fish
```

### Permission Denied During Installation

**Symptom:**
```
error: creating directory '/nix': Permission denied
```

**Solution:**

Nix installation requires sudo access:

```bash
# Re-run installation with proper permissions
curl -L https://raw.githubusercontent.com/artagon/artagon-nix/main/scripts/nix_install.sh | bash
```

For multi-user installation, the installer will request sudo when needed.

### Daemon Not Starting

**Symptom:**
```
error: could not connect to Nix daemon
```

**Solution:**

Restart the Nix daemon:

```bash
# On macOS
sudo launchctl kickstart -k system/org.nixos.nix-daemon

# On Linux with systemd
sudo systemctl restart nix-daemon
```

## Flake Issues

### Submodule Not Initialized

**Symptom:**
```
.nix/artagon-nix directory exists but is empty
```

**Solution:**

Initialize the submodule:

```bash
git submodule update --init --recursive
```

### Symlink Broken or Missing

**Symptom:**
```
error: getting status of '/path/to/project/flake.nix': No such file or directory
```

**Solution:**

Verify and recreate the symlink:

```bash
# Check current symlink
ls -la flake.nix

# Remove if broken
rm flake.nix

# Recreate for your project type
ln -s .nix/artagon-nix/templates/java/flake.nix .  # For Java
```

### Cannot Find Flake

**Symptom:**
```
error: cannot find flake 'flake:my-project'
```

**Solution:**

Ensure you're in the project root directory where `flake.nix` exists:

```bash
# Check you're in the right directory
pwd
ls -la flake.nix

# If not, cd to project root
cd /path/to/project
```

### Git Not Clean Error

**Symptom:**
```
error: Git tree '/path/to/project' is dirty
```

**Solution:**

Either commit your changes or use `--impure`:

```bash
# Option 1: Commit changes (recommended)
git add .
git commit -m "Work in progress"

# Option 2: Use --impure flag
nix develop --impure
```

## Development Environment Issues

### Environment Variables Not Set

**Symptom:**
```
JAVA_HOME not set
M2_HOME not set
```

**Solution:**

Verify you're inside the Nix development environment:

```bash
# Enter the environment
nix develop

# Verify environment variables
echo $JAVA_HOME
echo $M2_HOME
```

If variables still not set, check the template's `shellHook`.

### Tools Not Found in PATH

**Symptom:**
```
command not found: java
command not found: mvn
```

**Solution:**

Ensure you've entered the development environment:

```bash
# You should see your shell prompt change
nix develop

# Verify tools are available
which java
which mvn
```

Exit and re-enter if needed:

```bash
exit
nix develop
```

### Wrong Tool Versions

**Symptom:**
```
java version "17.0.0"  # Expected 25.x.x
```

**Solution:**

You may be using system tools instead of Nix tools:

```bash
# Inside nix develop, check which binary is being used
which java  # Should point to /nix/store/...

# If it points to /usr/bin, your PATH is wrong
# Exit and re-enter the environment
exit
nix develop
```

## Build Issues

### Build Fails with Missing Dependencies

**Symptom:**
```
error: Package 'libssl.so.1.1' not found
error: Cannot find -lz
```

**Solution:**

Add missing libraries to your flake.nix:

```nix
buildInputs = with pkgs; [
  jdk25
  maven
  git
  openssl   # Add missing dependency
  zlib      # Add missing dependency
];
```

### CMake Cannot Find Packages

**Symptom:**
```
CMake Error: Could not find a package configuration file provided by "OpenSSL"
```

**Solution:**

Add `pkg-config` and the required library:

```nix
buildInputs = with pkgs; [
  cmake
  git
  pkg-config  # Required for CMake to find packages
  openssl
];
```

### Cargo Build Fails on Native Dependencies

**Symptom:**
```
error: linking with `cc` failed
note: ld: library not found for -lssl
```

**Solution:**

Add native dependencies to your Rust flake:

```nix
buildInputs = with pkgs; [
  rustc
  cargo
  git
  pkg-config
  openssl
] ++ lib.optionals stdenv.isDarwin [
  darwin.apple_sdk.frameworks.Security
];
```

## Platform-Specific Issues

### macOS: Volume Creation Failed

**Symptom:**
```
error: could not create Nix volume
```

**Solution:**

1. You may need to disable SIP temporarily
2. Follow the official Nix installer instructions
3. The installer will guide you through volume creation

### macOS: rosetta Required (Apple Silicon)

**Symptom:**
```
error: package is not available on aarch64-darwin
```

**Solution:**

Some packages aren't available for Apple Silicon yet. Options:

1. Use Rosetta:
   ```nix
   # Run under Rosetta
   system = "x86_64-darwin";
   ```

2. Find alternative package:
   ```nix
   # Use native ARM package if available
   buildInputs = [ pkgs.package-arm ];
   ```

### Linux: systemd Required

**Symptom:**
```
error: systemd is required for multi-user installation
```

**Solution:**

Either:
1. Use single-user installation (not recommended)
2. Install on a system with systemd
3. Use NixOS (recommended for servers)

### WSL2: systemd Not Enabled

**Symptom:**
```
error: systemd is not running
```

**Solution:**

Enable systemd in WSL2:

```bash
# Add to /etc/wsl.conf
[boot]
systemd=true

# Restart WSL
wsl --shutdown
wsl
```

## Performance Issues

### First `nix develop` is Very Slow

**Symptom:**
First run takes 5-15 minutes

**Explanation:**
This is expected behavior. Nix is:
1. Downloading nixpkgs
2. Downloading packages from binary cache
3. Building derivations if needed
4. Setting up the environment

**Solution:**
Be patient. Subsequent runs will be much faster (seconds, not minutes) due to caching.

### `nix develop` Always Slow

**Symptom:**
Every run takes several minutes

**Possible Causes:**

1. **No Binary Cache Access**
   ```bash
   # Check if binary cache is working
   nix-store -qR $(nix-build '<nixpkgs>' -A hello) --include-outputs
   ```

   **Solution:** Ensure internet connection and check `~/.config/nix/nix.conf`:
   ```
   substituters = https://cache.nixos.org
   trusted-public-keys = cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY=
   ```

2. **Rebuilding from Source**

   **Solution:** Check if binary cache has the package:
   ```bash
   nix-store -r <derivation-path> --dry-run
   ```

3. **Complex shellHook**

   **Solution:** Simplify your `shellHook` - avoid running long-running commands:
   ```nix
   # Bad - runs every time
   shellHook = ''
     npm install
     mvn dependency:resolve
   '';

   # Good - just message
   shellHook = ''
     echo "Run 'mvn dependency:resolve' if dependencies are missing"
   '';
   ```

### Disk Space Issues

**Symptom:**
```
error: No space left on device
```

**Solution:**

Clean up old Nix generations:

```bash
# Remove old generations
nix-collect-garbage -d

# For more aggressive cleanup
nix-store --gc

# Check disk usage
du -sh /nix/store
```

## Debugging Tips

### Enable Verbose Output

```bash
# See what Nix is doing
nix develop --print-build-logs --verbose
```

### Check Flake Evaluation

```bash
# Evaluate flake without building
nix flake show

# Check what would be built
nix flake check
```

### Inspect Development Shell

```bash
# See all packages in the shell
nix develop --command bash -c 'echo $buildInputs'

# See PATH
nix develop --command bash -c 'echo $PATH'
```

### Verify Submodule State

```bash
# Check submodule status
git submodule status

# Expected output:
# <commit-hash> .nix/artagon-nix (v1.0.0)

# Update if needed
git submodule update --remote
```

## Common Workflow Issues

### Changes Not Taking Effect

**Symptom:**
Modified flake.nix but environment unchanged

**Solution:**

1. Exit and re-enter the environment:
   ```bash
   exit
   nix develop
   ```

2. If that doesn't work, update flake inputs:
   ```bash
   nix flake update
   nix develop
   ```

### Template Updates Not Appearing

**Symptom:**
artagon-nix was updated but changes not visible

**Solution:**

Update the submodule:

```bash
cd .nix/artagon-nix
git fetch origin
git checkout v1  # or specific version
cd ../..
nix develop  # Changes should now be visible
```

## Error Message Reference

### Common Error Messages

| Error | Meaning | Solution |
|-------|---------|----------|
| `experimental Nix feature 'flakes' is disabled` | Flakes not enabled | Add to `~/.config/nix/nix.conf` |
| `Git tree is dirty` | Uncommitted changes | Commit or use `--impure` |
| `cannot find flake` | Not in project root | `cd` to directory with `flake.nix` |
| `command not found` | Not in nix develop | Run `nix develop` |
| `Package not available for system` | Platform incompatibility | Check platform-specific solutions |

## Getting More Help

### Before Asking for Help

1. Check this troubleshooting guide
2. Search existing issues: https://github.com/artagon/artagon-nix/issues
3. Review template documentation: [TEMPLATES.md](TEMPLATES.md)

### When Asking for Help

Include:

1. **Operating System and Architecture**
   ```bash
   uname -a
   ```

2. **Nix Version**
   ```bash
   nix --version
   ```

3. **Error Messages**
   Full error output, not just summary

4. **Template Being Used**
   Which template (java, c, cpp, rust)?

5. **Reproduction Steps**
   What commands did you run?

6. **Flake Contents**
   Your `flake.nix` if customized

### Support Channels

- **GitHub Issues:** https://github.com/artagon/artagon-nix/issues (for bugs)
- **GitHub Discussions:** https://github.com/artagon/artagon-nix/discussions (for questions)
- **Documentation:** https://github.com/artagon/artagon-nix/tree/main/docs

### Related Resources

- [Nix Manual](https://nixos.org/manual/nix/stable/)
- [Nix Pills](https://nixos.org/guides/nix-pills/)
- [NixOS Wiki](https://nixos.wiki/)
- [Nix Flakes Documentation](https://nixos.wiki/wiki/Flakes)

## Contributing Improvements

Found a solution not listed here? Please contribute!

1. Create an issue describing the problem and solution
2. Submit a PR updating this guide
3. Help others with similar issues in Discussions

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.
