# Claude Preferences for Artagon Nix

## Attribution

- Do NOT include Claude Code or other AI attribution in commits or PRs.
- All commits must list the human author only (no "Co-Authored-By" AI metadata).

## Issue-Driven Development Workflow

**MANDATORY:** ALL development follows the issue-driven workflow with semantic commits.

### Workflow Overview

1. **Issue First**: Every change requires a GitHub issue
2. **Semantic Branch**: Create branch with format `<type>/<issue>-<description>`
3. **Semantic Commits**: Format `<type>(<scope>): <subject>` with issue reference
4. **Pull Request**: Create PR with proper template
5. **Review & Merge**: All changes via PR, never direct to main

### Semantic Commit Format

```
<type>(<scope>): <subject>

<body>

Closes #<issue>
```

**Types:** feat, fix, docs, style, refactor, perf, test, build, ci, chore

**Scopes:** templates, scripts, java, c, cpp, rust, python, docs, examples

**Branch Format:** `<type>/<issue>-<description>`

### Template Development Guidelines

- Test templates in real projects before submitting
- Ensure cross-platform compatibility (Linux, macOS)
- Keep templates minimal and focused
- Document all packages and customizations
- Verify reproducibility across systems

## Change Hygiene

- Update documentation when template behavior changes
- Keep examples current with template changes
- Update version information after releases
- Maintain CHANGELOG.md for significant changes
- Test templates with real projects before releasing

## Coding Style

- Follow Nix best practices and conventions
- Use clear, descriptive package names
- Provide comments for complex expressions
- Keep evaluation times reasonable
- Use nixpkgs pinning for reproducibility

## Tooling Expectations

- Test template changes in test projects
- Validate Nix syntax before committing
- Update documentation alongside template changes
- Create examples for new templates or significant changes

## Context Memory

- Record template changes and patterns in project-context.md
- Note breaking changes and migration requirements
- Document new template features and capabilities

## Quality Standards

- **Templates**: Cross-platform, minimal, well-documented, reproducible
- **Documentation**: Include examples, package lists, usage instructions
- **Scripts**: Handle errors gracefully, support multiple shells
- **Performance**: Fast evaluation times, efficient package selection

## Guiding Principle

Treat artagon-nix as a professional template library used by multiple projects. Changes must be well-tested, documented, and maintain stability.

**All development must follow the issue-driven workflow.** This ensures traceability, proper review process, and maintains library quality standards.
