# Template Reference

Comprehensive reference for all Artagon Nix templates, including packages, customization, and best practices.

## Table of Contents

- [Template Overview](#template-overview)
- [Java Template](#java-template)
- [C Template](#c-template)
- [C++ Template](#c-template-1)
- [Rust Template](#rust-template)
- [Customizing Templates](#customizing-templates)
- [Advanced Usage](#advanced-usage)
- [Best Practices](#best-practices)

## Template Overview

All templates follow a consistent structure:

```nix
{
  description = "Description of the template";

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
            # Packages specific to template
          ];

          shellHook = ''
            # Environment setup
          '';
        };
      }
    );
}
```

### Common Features

All templates include:
- **Git** - Version control
- **Cross-platform support** - Works on Linux and macOS
- **Binary caching** - Fast package installation
- **Shell integration** - Automatic environment setup

## Java Template

**Location:** `templates/java/flake.nix`

### Purpose

Provides a complete Java development environment with Maven build tooling.

### Included Packages

- **OpenJDK 25** (`jdk25`) - Latest LTS Java Development Kit
- **Apache Maven** (`maven`) - Project build and dependency management
- **Git** (`git`) - Version control system

### Usage

```bash
# Create symlink
ln -s .nix/artagon-nix/templates/java/flake.nix .

# Enter environment
nix develop

# Verify tools
java --version    # Should show OpenJDK 25
mvn --version     # Should show Maven 3.x
```

### Environment Variables

The template sets:
- `JAVA_HOME` - Points to JDK installation
- `M2_HOME` - Maven installation directory

### Customization Examples

#### Using Different Java Version

```nix
buildInputs = with pkgs; [
  jdk21  # Use Java 21 instead of 25
  maven
  git
];
```

#### Adding Additional Tools

```nix
buildInputs = with pkgs; [
  jdk25
  maven
  git
  gradle        # Add Gradle build tool
  visualvm      # Add Java profiler
  jq            # Add JSON processor
];
```

#### Custom Maven Settings

```nix
shellHook = ''
  export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512m"
  echo "Java development environment ready!"
'';
```

### Best For

- Maven-based Java projects
- Spring Boot applications
- Jakarta EE projects
- General Java development

## C Template

**Location:** `templates/c/flake.nix`

### Purpose

Provides a complete C development environment with CMake build tooling.

### Included Packages

- **GCC/Clang** - C compiler toolchain
- **CMake** - Build system generator
- **Git** - Version control system
- **pkg-config** - Helper tool for compiling
- **gnumake** - Build automation

### Usage

```bash
# Create symlink
ln -s .nix/artagon-nix/templates/c/flake.nix .

# Enter environment
nix develop

# Verify tools
gcc --version     # Should show GCC version
cmake --version   # Should show CMake version
```

### Customization Examples

#### Adding Debugging Tools

```nix
buildInputs = with pkgs; [
  gcc
  cmake
  git
  gdb           # GNU Debugger
  valgrind      # Memory debugger
];
```

#### Adding Libraries

```nix
buildInputs = with pkgs; [
  gcc
  cmake
  git
  openssl       # SSL/TLS library
  zlib          # Compression library
  curl          # HTTP client library
];
```

#### Custom Build Configuration

```nix
shellHook = ''
  export CMAKE_BUILD_TYPE=Debug
  export CC=gcc
  export CXX=g++
  echo "C development environment ready!"
'';
```

### Best For

- CMake-based C projects
- Systems programming
- Embedded development
- Low-level applications

## C++ Template

**Location:** `templates/cpp/flake.nix`

### Purpose

Provides a complete C++ development environment with CMake, modern libraries, and benchmarking tools.

### Included Packages

- **GCC/Clang** - C++ compiler toolchain
- **CMake** - Build system generator
- **Git** - Version control system
- **Meta Folly** - Facebook's C++ library collection
- **Google Benchmark** - Microbenchmarking library
- **pkg-config** - Helper tool for compiling
- **gnumake** - Build automation

### Usage

```bash
# Create symlink
ln -s .nix/artagon-nix/templates/cpp/flake.nix .

# Enter environment
nix develop

# Verify tools
g++ --version     # Should show G++ version
cmake --version   # Should show CMake version
```

### Customization Examples

#### Using Clang Instead of GCC

```nix
shellHook = ''
  export CC=clang
  export CXX=clang++
  echo "C++ development environment (Clang) ready!"
'';
```

#### Adding More Libraries

```nix
buildInputs = with pkgs; [
  gcc
  cmake
  git
  folly
  google-benchmark
  boost         # Boost C++ libraries
  protobuf      # Protocol Buffers
  grpc          # gRPC framework
];
```

#### Adding Testing Framework

```nix
buildInputs = with pkgs; [
  gcc
  cmake
  git
  folly
  google-benchmark
  gtest         # Google Test framework
];
```

### Best For

- CMake-based C++ projects
- High-performance applications
- Projects using Meta Folly
- Benchmarking-focused development

## Rust Template

**Location:** `templates/rust/flake.nix`

### Purpose

Provides a complete Rust development environment with Cargo build tooling.

### Included Packages

- **Rust Toolchain** (stable) - rustc, cargo, rustfmt, clippy
- **Git** - Version control system
- **pkg-config** - Helper for native dependencies
- **openssl** - Common dependency for Rust crates

### Usage

```bash
# Create symlink
ln -s .nix/artagon-nix/templates/rust/flake.nix .

# Enter environment
nix develop

# Verify tools
rustc --version   # Should show Rust version
cargo --version   # Should show Cargo version
```

### Customization Examples

#### Using Rust Nightly

```nix
let
  rust-nightly = pkgs.rust-bin.selectLatestNightlyWith (toolchain: toolchain.default);
in
buildInputs = [
  rust-nightly
  pkgs.git
];
```

#### Adding Development Tools

```nix
buildInputs = with pkgs; [
  rustc
  cargo
  git
  rust-analyzer  # LSP server
  cargo-watch    # Auto-rebuild on changes
  cargo-edit     # Cargo subcommands
];
```

#### Custom Cargo Configuration

```nix
shellHook = ''
  export CARGO_HOME=$PWD/.cargo
  export RUSTFLAGS="-C target-cpu=native"
  echo "Rust development environment ready!"
'';
```

### Best For

- Cargo-based Rust projects
- CLI tools
- Web services
- Systems programming

## Customizing Templates

### Option 1: Copy and Modify (Recommended)

For project-specific customizations:

```bash
# Copy template to project root
cp .nix/artagon-nix/templates/java/flake.nix .

# Edit as needed
vim flake.nix

# Commit to repository
git add flake.nix
git commit -m "Add custom Nix flake"
```

**Pros:**
- Full control over template
- Can commit project-specific changes
- No dependency on artagon-nix for flake

**Cons:**
- Must manually update when artagon-nix updates
- Loses automatic upstream improvements

### Option 2: Symlink with Local Overrides

Keep symlink but override specific attributes:

```bash
# Keep symlink
ln -s .nix/artagon-nix/templates/java/flake.nix .

# Create shell.nix for local overrides
cat > shell.nix <<'EOF'
let
  flake = builtins.getFlake (toString ./.);
  pkgs = import <nixpkgs> {};
in
pkgs.mkShell {
  inputsFrom = [ flake.devShells.${pkgs.system}.default ];
  buildInputs = with pkgs; [
    # Additional packages
    nodejs
  ];
}
EOF
```

**Pros:**
- Keeps upstream updates
- Can add project-specific tools
- Clean separation of concerns

**Cons:**
- More complex setup
- Requires understanding of Nix

## Advanced Usage

### Using Multiple Templates

For polyglot projects:

```bash
# Create custom flake.nix
cat > flake.nix <<'EOF'
{
  description = "Multi-language project";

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
            # Java
            jdk25
            maven
            # Rust
            rustc
            cargo
            # Common
            git
          ];
        };
      }
    );
}
EOF
```

### Platform-Specific Packages

Handle macOS/Linux differences:

```nix
buildInputs = with pkgs; [
  git
  cmake
] ++ lib.optionals stdenv.isDarwin [
  darwin.apple_sdk.frameworks.Security
  darwin.apple_sdk.frameworks.CoreFoundation
] ++ lib.optionals stdenv.isLinux [
  systemd
];
```

### Version Pinning

Pin specific nixpkgs version:

```nix
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";  # Specific release
  flake-utils.url = "github:numtide/flake-utils";
};
```

## Best Practices

### 1. Keep Templates Minimal

Only include packages you actually need:

```nix
# Good - minimal and focused
buildInputs = with pkgs; [ jdk25 maven git ];

# Bad - bloated with unused tools
buildInputs = with pkgs; [ jdk25 maven git gradle ant visualvm jmeter ... ];
```

### 2. Document Customizations

Add comments explaining custom packages:

```nix
buildInputs = with pkgs; [
  jdk25
  maven
  git
  graphviz  # For generating dependency graphs
  jq        # For parsing build output
];
```

### 3. Use Shell Hooks Wisely

Keep shell hooks simple and fast:

```nix
# Good - fast and simple
shellHook = ''
  echo "Development environment ready!"
'';

# Bad - slow and complex
shellHook = ''
  npm install
  mvn dependency:resolve
  ./scripts/long-running-setup.sh
'';
```

### 4. Test on Multiple Platforms

Always test template changes on:
- Linux x86_64
- macOS Intel
- macOS Apple Silicon

### 5. Pin Important Versions

For production projects, pin nixpkgs:

```nix
inputs = {
  nixpkgs.url = "github:NixOS/nixpkgs/nixos-24.05";
};
```

## Getting Help

- **Issues:** https://github.com/artagon/artagon-nix/issues
- **Discussions:** https://github.com/artagon/artagon-nix/discussions
- **Examples:** https://github.com/artagon/artagon-nix/tree/main/examples
- **Troubleshooting:** See [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

## Contributing

Want to add a new template or improve existing ones? See [CONTRIBUTING.md](../CONTRIBUTING.md).
