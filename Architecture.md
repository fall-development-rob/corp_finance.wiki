# Architecture

## System Overview

```
crates/corp-finance-core    Rust library — all financial math (128-bit Decimal)
crates/corp-finance-cli     Rust CLI — command-line interface
packages/bindings           napi-rs — Node.js native bindings (JSON string boundary)
packages/mcp-server         TypeScript MCP server — 206 tools with Zod schema validation
packages/data-mcp-server    TypeScript MCP server — 121 external data tools (FRED, EDGAR, FIGI, Yahoo Finance, World Bank, geopolitical)
packages/vendor-mcp-server  TypeScript MCP server — 87 vendor integration tools (LSEG, S&P, FactSet, Morningstar, Moody's, PitchBook)
packages/agents             Multi-agent CFA analyst system (pipeline, routing, coordination)
```

## Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Decimal precision** | All financial math uses `rust_decimal::Decimal` (128-bit). Discount factors use iterative multiplication, never `powd()`. |
| **Feature-gated modules** | Each domain is behind a Cargo feature flag. Use `--all-features` or pick what you need. |
| **JSON boundary** | napi bindings use `String -> String` (JSON in, JSON out). Zod schemas validate on the TypeScript side. |
| **Computation metadata** | Every tool returns a `ComputationOutput<T>` envelope with methodology, assumptions, warnings, version, computation time, and precision indicator. |

## Key Implementation Notes

| Topic | Approach |
|-------|----------|
| NPV / discount factors | Iterative multiplication (`df *= 1/(1+r)`), never `powd()` |
| Square root | Newton's method, 20 iterations |
| exp / ln | Taylor series, 40 iterations |
| Normal CDF | Abramowitz & Stegun polynomial approximation |
| Matrix inverse | Gauss-Jordan with partial pivoting (all in Decimal) |
| American options | CRR binomial tree |
| Implied volatility | Newton-Raphson (50 iterations) |
| Monte Carlo | f64 with `rand`/`statrs` for performance (exception to Decimal rule) |
| Interest expense circularity | 5-iteration convergence (three-statement model) |
| Debt sculpting | Level, sculpted (target DSCR), or bullet |

## Project Structure

```
.
├── Cargo.toml                    # Workspace root
├── crates/
│   ├── corp-finance-core/        # Rust library (all financial math)
│   │   └── src/                  # 72 domain modules
│   └── corp-finance-cli/         # CLI binary
├── packages/
│   ├── bindings/                 # napi-rs Node.js bindings
│   ├── mcp-server/               # Corp finance MCP server (200 tools)
│   ├── data-mcp-server/          # External data MCP server (121 tools)
│   ├── vendor-mcp-server/        # Vendor data MCP server (87 tools)
│   └── agents/                   # Multi-agent CFA analyst system
├── docs/
│   ├── adr/                      # Architecture Decision Records
│   ├── prd/                      # Product Requirements Documents
│   ├── ddd/                      # Domain-Driven Design documents
│   └── contracts/                # Executable spec contracts (YAML)
├── .claude/
│   ├── agents/cfa/               # Agent definition files (9 analysts)
│   ├── skills/                   # 36 skill files
│   └── commands/cfa/             # 25 slash commands
└── .github/workflows/            # CI, publish, release
```
