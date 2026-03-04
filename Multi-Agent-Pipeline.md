# Multi-Agent Pipeline

The `packages/agents` module provides a 6-stage AI analysis pipeline powered by [agentic-flow](https://github.com/ruvnet/agentic-flow).

## Pipeline Flow

```
User Query → SemanticRouter → Memory Search → Agent Spawning → Attention Coordination → Synthesis → Response
                (HNSW)         (vector DB)     (parallel)       (flash attention)        (chief)
```

## 9 Specialist Analysts

| Agent | Domain | Example Queries |
|-------|--------|-----------------|
| Chief Analyst | Orchestration & synthesis | Complex multi-domain requests |
| Equity Analyst | DCF, comps, earnings quality | "Value AAPL using a 3-stage DCF" |
| Credit Analyst | Ratings, spreads, default risk | "Assess credit quality: D/E 0.6, ICR 5x" |
| Fixed Income Analyst | Bonds, curves, duration | "Bootstrap a spot curve from par rates" |
| Derivatives Analyst | Options, Greeks, vol surface | "Price a 6M call, strike 110, vol 25%" |
| Quant Risk Analyst | VaR, factor models, portfolio opt | "Run mean-variance optimization" |
| Macro Analyst | Monetary policy, FX, sovereign | "Taylor Rule rate for 3% inflation" |
| ESG Analyst | ESG scoring, carbon, green bonds | "Score ESG for a mining company" |
| Private Markets Analyst | PE, VC, real assets, restructuring, institutional RE | "Model a 5-year LBO with 4x leverage" |

## Pipeline Features

- **HNSW intent routing** — SemanticRouter with all-MiniLM-L6-v2 embeddings (384-dim, local ONNX, no API calls) matches queries to the best specialist(s)
- **Multi-intent detection** — Cross-domain queries automatically spawn multiple agents in parallel
- **Attention-based coordination** — Flash attention (8 heads) with 4 swarm topologies (mesh, hierarchical, ring, star) for multi-agent consensus
- **Vector memory** — Prior analyses and successful tool sequences stored via SONA learning for pattern retrieval
- **3 memory backends** — `postgres` (ruvector-postgres with pgvector HNSW), `sqlite` (default, AgentDB), or `local` (in-memory)
- **Skill injection** — Each agent receives domain-specific CFA skills (valuation, markets, risk, regulatory) as system prompt context

## 25 Slash Commands

Available as `/cfa:<command>` in Claude Code:

**Equity Research:** `initiate-coverage`, `earnings`, `morning-note`, `thesis`, `screen`, `sector`

**Investment Banking:** `cim`, `teaser`, `buyer-list`, `pitch-deck`

**Private Equity:** `screen-deal`, `ic-memo`, `dd-checklist`, `value-creation`

**Wealth Management:** `financial-plan`, `client-review`

**Credit & Fixed Income:** `credit-analysis`, `bond-analysis`, `derivatives-valuation`

**Real Estate:** `property-valuation`, `acquisition-model`

**Geopolitical:** `conflict-risk`, `disaster-monitor`, `trade-policy`, `alt-data`

## Workflow Skills (6)

| Skill | Workflows | Routed To |
|-------|-----------|-----------|
| Equity Research | 9 (initiating coverage, earnings, morning note, thesis, screening, sector, model update, preview, catalyst) | Equity Analyst |
| Investment Banking | 8 (CIM, teaser, buyer list, merger model, process letter, pitch deck, strip profile, deal tracker) | Private Markets Analyst |
| Private Equity | 9 (deal screening, IC memo, DD checklist, DD meeting prep, returns, unit economics, VCP, portfolio monitoring, sourcing) | Private Markets Analyst |
| Wealth Management | 6 (client review, financial plan, rebalance, TLH, client report, proposal) | Quant Risk Analyst |
| Financial Analysis | 3 (model audit, deck review, competitive analysis) | Chief Analyst |
| Deal Documents | Cross-cutting document standards (formatting, citations, confidentiality, quality checklist) | Chief Analyst |
