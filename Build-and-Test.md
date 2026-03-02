# Build and Test

## Prerequisites

- Rust (stable, 1.75+)
- Node.js (20+)
- npm

## Quick Build (Turborepo)

```bash
npm install
npm run build        # Builds all 6 packages
npm run typecheck    # TypeScript type checking
npm test             # All tests
```

## Building from Source

```bash
# Rust workspace (all financial math)
cargo build --workspace --all-features

# Node.js bindings (napi-rs)
cd packages/bindings && npm install && npm run build

# MCP servers
cd packages/mcp-server && npm install && npm run build
cd packages/data-mcp-server && npm install && npm run build
cd packages/vendor-mcp-server && npm install && npm run build

# Agent system
cd packages/agents && npm install && npm run build
```

## Running Tests

```bash
# Rust tests (~5,900 tests)
cargo test --workspace --all-features

# Agent contract tests
cd packages/agents && npm run test:contracts

# Clippy lint
cargo clippy --workspace --all-features -- -D warnings

# Format check
cargo fmt --all --check
```

## CI/CD

| Workflow | Trigger | Description |
|----------|---------|-------------|
| `ci.yml` | Push/PR | Format check, Clippy, tests (Ubuntu + macOS), Cargo audit, napi build, MCP smoke test |
| `publish.yml` | Release tag | Multi-platform napi builds (x86_64/aarch64, Linux/macOS), npm publish with provenance, crates.io publish |
| `release.yml` | Manual | Automated version bumping, changelog generation, tag creation (dry-run by default) |
| Dependabot | Weekly | Cargo, npm, and GitHub Actions dependency updates |
