# Artagon Nix – Codex Context

## Overview

Repository of Nix flake templates and tooling for reproducible Artagon development environments. Provides standardized templates for Java, C, C++, and Rust projects that can be used as git submodules.

### Key Components

- `templates/` - Nix flake templates for different project types
  - `java/` - Java development with Maven
  - `c/` - C development with CMake
  - `cpp/` - C++ development with CMake
  - `rust/` - Rust development with Cargo
- `scripts/` - Installation and utility scripts
  - `nix_install.sh` - Multi-shell Nix installation
  - `nix_cleanup.sh` - Nix removal and cleanup
- `docs/` - Comprehensive template documentation
  - `INSTALLATION.md` - Installation instructions
  - `TEMPLATES.md` - Template reference
  - `TROUBLESHOOTING.md` - Common issues and solutions
- `examples/` - Usage examples for each template
- `.agents/` - Agent preferences and context (Claude, Codex)
- `.legal/artagon-license` - License submodule

## Template Categories

### Java Template
- **Purpose:** Java development with Maven
- **Packages:** OpenJDK 25, Maven, Git
- **Use Case:** Maven-based Java projects

### C Template
- **Purpose:** C development with CMake
- **Packages:** GCC/Clang, CMake, Git
- **Use Case:** CMake-based C projects

### C++ Template
- **Purpose:** C++ development with CMake
- **Packages:** GCC/Clang, CMake, Git, Meta Folly, Google Benchmark
- **Use Case:** CMake-based C++ projects

### Rust Template
- **Purpose:** Rust development with Cargo
- **Packages:** Rust toolchain (stable), Cargo, Git
- **Use Case:** Cargo-based Rust projects

## Template Design Principles

### Minimalism
- Include only essential packages
- Avoid bloat and unnecessary dependencies
- Keep evaluation times reasonable

### Reproducibility
- Pin nixpkgs versions
- Use deterministic package selection
- Ensure cross-platform compatibility

### Cross-Platform Support
- Test on Linux (x86_64, aarch64)
- Test on macOS (Intel, Apple Silicon)
- Handle platform-specific differences

### Performance
- Fast evaluation times
- Efficient package selection
- Use binary caches when possible

## Usage Pattern

Projects add artagon-nix as a submodule and symlink to templates:

```bash
# Add as submodule
git submodule add https://github.com/artagon/artagon-nix.git .nix/artagon-nix
git submodule update --init --recursive

# Symlink to template
ln -s .nix/artagon-nix/templates/java/flake.nix .

# Enter development environment
nix develop
```

## Versioning Strategy

- **Tags**: v1, v1.0.0, v1.1.0, etc.
- **Major versions** (v1, v2): Breaking changes
- **Minor versions** (v1.1.0): New templates, backward compatible
- **Patch versions** (v1.0.1): Bug fixes

Projects should checkout version tags after adding as submodule:

```bash
cd .nix/artagon-nix
git checkout v1  # Pin to major version
```

## Development Workflow

### Adding New Templates
1. Create issue describing the template need
2. Create semantic branch: `feat/<issue>-<description>`
3. Create template in `templates/<name>/`
4. Add documentation to `docs/TEMPLATES.md`
5. Add usage example to `examples/`
6. Test in real project on multiple platforms
7. Create PR and get review
8. Merge and tag release

### Modifying Existing Templates
1. Check if change is breaking (requires major version bump)
2. Create issue and branch
3. Update template file
4. Update documentation
5. Update examples if needed
6. Test with existing projects
7. Provide migration guide if breaking
8. Create PR, review, merge, and tag

### Testing Templates
- Never push untested templates
- Test in real projects, not toy examples
- Test on multiple platforms (Linux, macOS)
- Verify all packages are accessible
- Check evaluation times are reasonable
- Test with different nixpkgs versions

## Backward Compatibility

### Within Major Versions
- Maintain backward compatibility
- Don't remove packages without deprecation
- Don't change package versions incompatibly
- Deprecate before removing (minimum 1 minor version)

### Breaking Changes
- Increment major version (v1 → v2)
- Document breaking changes in CHANGELOG.md
- Provide migration guide
- Update all examples

## Documentation Standards

### Template Files
- Comment complex expressions
- Document package choices
- Explain shell hooks
- List all included packages

### README.md
- Keep template list current
- Update quick start examples
- Maintain version recommendations

### TEMPLATES.md
- Document all packages for each template
- Provide customization examples
- List platform-specific considerations
- Include troubleshooting tips

## Common Patterns

### Basic Template Structure
```nix
{
  description = "Template description";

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
            # Packages here
          ];

          shellHook = ''
            # Initialization
          '';
        };
      }
    );
}
```

### Platform-Specific Packages
```nix
buildInputs = with pkgs; [
  git
] ++ lib.optionals stdenv.isDarwin [
  darwin.apple_sdk.frameworks.Security
];
```

### Custom Package Versions
```nix
let
  jdk = pkgs.jdk25;
in
buildInputs = [ jdk pkgs.maven ];
```

## Integration with artagon-common

The `repo_setup.sh` script in artagon-common automatically:
1. Adds artagon-nix as submodule at `.nix/artagon-nix`
2. Initializes the submodule
3. Creates symlink from template to project root
4. Configures git to track the symlink

This provides seamless Nix environment setup for new projects.

## Maintenance Notes

- Test template changes with multiple real projects before releasing
- Update documentation when adding/modifying templates
- Keep examples current with template changes
- Tag releases following semver
- Maintain CHANGELOG.md for all releases
- Monitor evaluation times and optimize if needed
- Keep nixpkgs versions reasonably current

## Pitfalls / Reminders

- **Never push untested templates** - Always test in real projects
- **Cross-platform testing** - Test on both Linux and macOS
- **Evaluation times** - Keep them reasonable (<30 seconds)
- **Documentation** - Update docs with every template change
- **Examples** - Keep examples working and current
- **Breaking changes** - Require major version bump
- **Minimal templates** - Don't include unnecessary packages
- **Platform differences** - Handle macOS/Linux differences properly

## Recent Changes

### Initial Repository Setup (October 2025)
- Created artagon-nix repository
- Moved Nix templates from artagon-common
  - Java template (flake.nix)
  - C template (flake.nix)
  - C++ template (flake.nix)
  - Rust template (flake.nix)
- Moved Nix scripts from artagon-common
  - nix_install.sh (multi-shell support)
  - nix_cleanup.sh
- Added comprehensive documentation (INSTALLATION.md, TEMPLATES.md, TROUBLESHOOTING.md)
- Set up agent preferences (.agents/claude/, .agents/codex/)
- Added artagon-license submodule for dual licensing

## File Organization

```
artagon-nix/
├── .agents/                      # Agent preferences
│   ├── claude/preferences.md
│   └── codex/
│       ├── preferences.md
│       └── project-context.md
├── .legal/artagon-license/       # License submodule
├── templates/                    # Nix flake templates
│   ├── java/flake.nix
│   ├── c/flake.nix
│   ├── cpp/flake.nix
│   └── rust/flake.nix
├── scripts/                      # Installation scripts
│   ├── nix_install.sh
│   └── nix_cleanup.sh
├── docs/                         # Documentation
│   ├── INSTALLATION.md
│   ├── TEMPLATES.md
│   └── TROUBLESHOOTING.md
├── examples/                     # Usage examples
│   ├── java/
│   ├── c/
│   ├── cpp/
│   └── rust/
├── LICENSE                       # Dual license (AGPL-3.0 / Commercial)
├── README.md                     # Main documentation
├── CONTRIBUTING.md               # Contribution guidelines
└── CHANGELOG.md                  # Release notes
```

## Related Repositories

- **artagon-common** - Project templates, configs, scripts
- **artagon-workflows** - Reusable GitHub Actions workflows
- **artagon-license** - License management

## Development Process Summary

For all changes:
1. Create/find issue with appropriate label
2. Create semantic branch
3. Make changes, test in real projects on multiple platforms
4. Update documentation and examples
5. Create PR for review
6. After merge, tag release if needed

No exceptions - this workflow is mandatory for traceability and quality.

## Scripts

### nix_install.sh
- Multi-shell installation support (bash, zsh, fish)
- Detects current shell automatically
- Configures Nix for all shells
- Enables flakes and nix-command

### nix_cleanup.sh
- Removes Nix installation
- Cleans up configuration files
- Removes shell integration
- Comprehensive cleanup

Both scripts are well-tested and handle edge cases gracefully.
