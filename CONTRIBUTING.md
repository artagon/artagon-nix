# Contributing to Artagon Nix

Thank you for your interest in contributing to Artagon Nix! This document provides guidelines for contributing template improvements, bug fixes, and new templates.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Testing Templates](#testing-templates)
- [Documentation](#documentation)
- [Versioning and Releases](#versioning-and-releases)
- [Template Best Practices](#template-best-practices)

## Code of Conduct

This project follows professional open-source development practices. Be respectful, constructive, and collaborative.

## Getting Started

### Prerequisites

- Nix package manager installed
- GitHub account with access to Artagon organization
- Understanding of Nix flakes
- Test project for template testing

### Repository Structure

```
artagon-nix/
├── .agents/              # Agent preferences
├── .legal/               # License files and submodule
├── templates/            # Nix flake templates
│   ├── java/
│   ├── c/
│   ├── cpp/
│   └── rust/
├── scripts/              # Installation and utility scripts
│   ├── nix_install.sh
│   └── nix_cleanup.sh
├── docs/                 # Documentation
├── examples/             # Usage examples
└── LICENSE               # License information
```

## Development Workflow

**ALL development must follow the issue-driven workflow.**

### 1. Create Issue

Every change starts with a GitHub issue:

```bash
gh issue create \
  --title "Add Python template support" \
  --label "enhancement" \
  --body "Description of the change..."
```

### 2. Create Semantic Branch

Create a branch following the semantic format:

```bash
# Format: <type>/<issue>-<description>
# Examples:
git checkout -b feat/42-add-python-template
git checkout -b fix/38-java-version-issue
git checkout -b docs/45-update-installation-guide
```

**Branch Types:**
- `feat` - New template or feature
- `fix` - Bug fix
- `docs` - Documentation only
- `refactor` - Template refactoring
- `perf` - Performance improvement
- `test` - Testing improvements
- `chore` - Maintenance tasks

### 3. Make Changes

Edit template files, scripts, or documentation as needed.

**Important:** Test templates in real projects before submitting.

### 4. Test Thoroughly

See [Testing Templates](#testing-templates) section below.

### 5. Commit with Semantic Format

```bash
git commit -m "feat(templates): add Python template support

Add Python template with standard tooling.
Update documentation and examples.

Closes #42"
```

**Commit Message Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:** feat, fix, docs, style, refactor, perf, test, build, ci, chore

**Scopes:** templates, scripts, java, c, cpp, rust, python, docs, examples

### 6. Push and Create PR

```bash
git push -u origin feat/42-add-python-template

# Create PR
gh pr create \
  --title "feat(templates): add Python template support" \
  --body "Closes #42"
```

### 7. Code Review

- Address reviewer feedback
- Update documentation if requested
- Ensure all checks pass
- Get approval from maintainers

### 8. Merge

After approval, maintainers will merge the PR and create a release tag if appropriate.

## Testing Templates

**CRITICAL:** Test all template changes in real projects before submitting.

### Testing Process

1. **Create Test Project**
   ```bash
   mkdir test-nix-template
   cd test-nix-template
   git init
   ```

2. **Add artagon-nix as Submodule**
   ```bash
   # Use your branch for testing
   git submodule add -b your-branch https://github.com/your-username/artagon-nix.git .nix/artagon-nix
   git submodule update --init --recursive
   ```

3. **Create Symlink to Template**
   ```bash
   ln -s .nix/artagon-nix/templates/java/flake.nix .
   ```

4. **Test Development Environment**
   ```bash
   nix develop
   # Verify all tools are available
   java --version
   mvn --version
   git --version
   ```

5. **Test Build Process**
   ```bash
   # Test with a real project build
   mvn clean install
   ```

6. **Test on Multiple Platforms**
   - Test on Linux (x86_64 and aarch64)
   - Test on macOS (Intel and Apple Silicon)
   - Verify cross-platform compatibility

### Test Checklist

- [ ] Template creates valid Nix environment
- [ ] All required tools are available
- [ ] Tool versions match expectations
- [ ] Build process completes successfully
- [ ] Environment activates quickly (reasonable evaluation time)
- [ ] No errors or warnings during `nix develop`
- [ ] Documentation matches actual behavior
- [ ] Examples work without modification
- [ ] Works on multiple platforms

## Documentation

### Required Documentation Updates

When adding or modifying templates, update:

1. **Template Comments**
   - Document purpose at top of flake.nix
   - Explain custom packages
   - Document shell hooks

2. **README.md**
   - Add new templates to the list
   - Update quick start if needed
   - Update version information

3. **TEMPLATES.md**
   - Add template reference
   - Document all packages included
   - Provide customization examples

4. **Examples**
   - Add usage examples
   - Include common customizations
   - Test examples work

### Documentation Format

**Template Documentation Template:**

```markdown
## template-name

**Purpose:** Brief description

**Included Packages:**
- package-1 (version) - Description
- package-2 (version) - Description

**Usage:**
\`\`\`bash
ln -s .nix/artagon-nix/templates/template-name/flake.nix .
nix develop
\`\`\`

**Customization:** How to customize

**Example:** Link to examples directory
```

## Versioning and Releases

### Semantic Versioning

Templates follow semantic versioning:
- **Major (v1 → v2):** Breaking changes
- **Minor (v1.0 → v1.1):** New templates, backward compatible
- **Patch (v1.0.0 → v1.0.1):** Bug fixes

### Breaking Changes

A change is breaking if it:
- Removes packages previously included
- Changes package versions in incompatible ways
- Requires different usage pattern
- Changes environment variables or shell hooks

**For Breaking Changes:**
1. Increment major version
2. Document in CHANGELOG.md
3. Provide migration guide
4. Update all examples
5. Announce to users

### Release Process

After merging a PR, maintainers will:

1. Update CHANGELOG.md
2. Create git tag: `git tag v1.1.0`
3. Push tag: `git push origin v1.1.0`
4. Create GitHub release with notes

## Template Best Practices

### Design Principles

1. **Minimal and Focused**
   - Include only essential packages
   - Avoid bloat
   - Keep evaluation times reasonable

2. **Reproducible**
   - Pin package versions
   - Use nixpkgs pinning
   - Document versions clearly

3. **Cross-Platform**
   - Test on Linux and macOS
   - Handle platform differences
   - Use platform-agnostic packages when possible

4. **Well-Documented**
   - Comment complex expressions
   - Document package choices
   - Explain shell hooks

5. **Performant**
   - Minimize evaluation time
   - Use binary caches when possible
   - Avoid unnecessary builds

### Common Patterns

**Basic Template Structure:**
```nix
{
  description = "Project description";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in
      {
        devShells.default = pkgs.mkShell {
          buildInputs = with pkgs; [
            # List packages here
          ];

          shellHook = ''
            # Shell initialization
          '';
        };
      }
    );
}
```

**Platform-Specific Packages:**
```nix
buildInputs = with pkgs; [
  git
] ++ lib.optionals stdenv.isDarwin [
  darwin.apple_sdk.frameworks.Security
];
```

**Custom Package Versions:**
```nix
let
  jdk = pkgs.jdk25;
in
buildInputs = [ jdk pkgs.maven ];
```

### Code Style

- Use 2-space indentation
- Keep lines under 100 characters when possible
- Use descriptive variable names
- Add comments for non-obvious logic
- Group related packages together

## Questions or Problems?

- **Issues:** https://github.com/artagon/artagon-nix/issues
- **Discussions:** https://github.com/artagon/artagon-nix/discussions
- **Documentation:** https://github.com/artagon/artagon-nix/tree/main/docs

## Related Resources

- [Nix Flakes Documentation](https://nixos.wiki/wiki/Flakes)
- [nixpkgs Manual](https://nixos.org/manual/nixpkgs/stable/)
- [artagon-common Repository](https://github.com/artagon/artagon-common)
- [artagon-workflows Repository](https://github.com/artagon/artagon-workflows)

Thank you for contributing to Artagon Nix!
