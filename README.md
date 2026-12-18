# Daloopa Plugin for Codex and ChatGPT Skills

Financial analysis skills powered by [Daloopa](https://daloopa.com) institutional-grade financial data. This repo packages the Daloopa analyst workflows for Codex plugin use and ChatGPT skill uploads.

## What This Includes

- 40 reusable financial analysis skills
- Daloopa MCP configuration for Codex in `.mcp.json`
- Codex plugin manifest in `.codex-plugin/plugin.json`
- OpenAI skill UI metadata in each skill's `agents/openai.yaml`
- ChatGPT packaging script that creates one uploadable skill zip per workflow

## Prerequisites

- Codex or ChatGPT with skills enabled
- A Daloopa account
- For Codex: access to the Daloopa MCP servers configured in `.mcp.json`
- For ChatGPT: Daloopa MCP connector or equivalent Daloopa tool access enabled in the target workspace

## Codex Usage

Validate the plugin locally with the validator that ships with Codex's plugin-creator skill, run from a checkout of this repo:

```bash
python3 ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py .
```

Validate all source skills:

```bash
find skills -mindepth 1 -maxdepth 1 -type d -exec python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py {} \;
```

This repo is ready to be added to a Codex marketplace or installed through the local Codex plugin workflow. The public plugin name is `daloopa`.

Start with:

```text
Verify my Daloopa setup.
Create a tearsheet for AAPL.
Review MSFT earnings and guidance.
Build a DCF valuation for NVDA.
```

## ChatGPT Skill Packages

Build one uploadable zip per skill:

```bash
python3 scripts/package_chatgpt_skills.py
```

The generated packages are written to:

```text
dist/chatgpt-skills/
```

Each zip contains a self-contained skill folder with `SKILL.md`, `agents/openai.yaml`, and the shared reference files copied into `references/`.

## Available Skills

| Skill | Description | Example prompt |
|---|---|---|
| `setup` | Verify Daloopa MCP connection and available workflows | Verify my Daloopa setup. |

### Company and earnings

| Skill | Description | Example prompt |
|---|---|---|
| `tearsheet` | Quick one-page company overview | Create a tearsheet for MSFT. |
| `earnings-review` | Full earnings analysis of the latest reported quarter | Review AAPL earnings and guidance. |
| `earnings-prep` | Pre-earnings preparation note | Prepare me for NVDA earnings. |
| `earnings-flash` | Rapid first-read earnings flash | Draft an earnings flash for AAPL. |
| `guidance-tracker` | Management guidance accuracy and the guidance-implied bar | Track NVDA guidance accuracy. |
| `call-diff` | Quarter-over-quarter diff of management language and tone, checked against the numbers | Diff AAPL's last two earnings calls. |
| `read-across` | Read-across from a company's results to suppliers, customers and peers | Run a read-across from TSM's latest results. |
| `expert-synthesis` | Expert call transcripts triangulated against management commentary and reported numbers | Synthesize expert calls on NVDA. |
| `inflection` | Largest accelerations and decelerations across P&L, segment and KPI series | Find AAPL's biggest inflections. |
| `bull-bear` | Bull/bear/base scenario framework | Create a bull-bear analysis for TSLA. |
| `thesis-tracker` | An investment thesis as testable pillars, scored against reported KPIs each quarter | Track my thesis on AMZN. |
| `screen` | Idea-generation screen across a universe for long and short candidates | Screen AAPL, MSFT, GOOG and AMZN for long and short ideas. |
| `industry` | Cross-company industry comparison | Compare AAPL, MSFT and GOOG. |

### Financial deep dives

| Skill | Description | Example prompt |
|---|---|---|
| `capital-allocation` | Capital deployment, buybacks, dividends and shareholder yield | Analyze MSFT capital allocation. |
| `unit-economics` | Bottoms-up unit economics decomposition | Analyze NFLX unit economics. |
| `working-capital` | Cash conversion cycle and working capital deep dive | Analyze AAPL working capital. |
| `credit` | Debt stack, maturity wall, leverage, coverage and refinancing risk | Run a credit analysis on T. |
| `forensic` | Forensic accounting review and red-flag screen | Run a forensic accounting review of TSLA. |
| `supply-chain` | Interactive supplier and customer dependency dashboard | Map AAPL's supply chain. |
| `bom` | Interactive product bill-of-materials dashboard with unit costs and margin sensitivity | Build a bill of materials for the AAPL iPhone. |

### Valuation and M&A

| Skill | Description | Example prompt |
|---|---|---|
| `dcf` | DCF valuation with sensitivity analysis | Build a DCF for AAPL. |
| `reverse-dcf` | The growth, margins and duration the current stock price implies | Run a reverse DCF on NVDA. |
| `comps` | Trading comparables with peer multiples and implied valuation | Run comps for AAPL. |
| `precedent-transactions` | Precedent M&A transactions with deal multiples | Analyze precedent transactions for AAPL. |
| `sotp` | Sum-of-the-parts valuation with segment multiples and conglomerate discount | Build a sum-of-the-parts valuation for GOOG. |
| `lbo` | Leveraged buyout analysis with sponsor returns and LBO floor valuation | Run an LBO analysis on HAS. |
| `merger-model` | Accretion/dilution merger model for two public companies | Build a merger model for CRM acquiring NOW. |
| `football-field` | Valuation summary combining DCF, comps, precedents, SOTP, LBO and trading range | Build a football field valuation for AAPL. |
| `buyer-universe` | Potential acquirer screen with capacity to pay, strategic fit and likelihood tiers | Screen potential acquirers for ETSY. |
| `activism` | Activist vulnerability assessment and defense analysis | Assess DIS for activist vulnerability. |

### Deliverables

| Skill | Description | Example prompt |
|---|---|---|
| `research-note` | Professional research note (HTML) | Generate a research note for AAPL. |
| `build-model` | Multi-tab Excel financial model | Build an Excel model for AAPL. |
| `comp-sheet` | Industry comp sheet Excel model with operating KPIs | Build a comp sheet for AAPL. |
| `initiate` | Coverage initiation: research note plus Excel model | Initiate coverage on AAPL. |
| `ib-deck` | Investment banking pitch deck | Create an IB deck for AAPL. |
| `profile` | Pitch-book company profile pages, one landscape slide per company | Create company profile pages for AAPL and MSFT. |

### Your existing models and memory

| Skill | Description | Example prompt |
|---|---|---|
| `port-replicate-model` | Replicate an existing Excel model or template for a new company | Replicate my attached model for HGV. |
| `fix-debug-audit` | Diagnose and fix an existing Excel model: balance breaks, audits, targeted edits | Audit my attached model and fix what is broken. |
| `knowledge-base` | Build or refresh a persistent markdown knowledge base for a company, industry or theme | Build a knowledge base for NVDA. |

## Data Sources

- **Daloopa MCP** - Institutional-grade financial data from company filings, including income statements, balance sheets, cash flow, KPIs, guidance, segment breakdowns, peer metrics on a common basis, full filing text and stock prices.
- **Expert call transcripts** - Used by skills such as `expert-synthesis` when your firm has access. Skills never block on them.
- **Market data** - Skills use Daloopa stock price data first, then other available tools or web search when needed.
- **Consensus estimates** - Included when available; skipped or clearly labeled when unavailable.

Every Daloopa-sourced financial figure should include a citation link back to the original source.

## Privacy

The plugin sends requests to Daloopa's MCP servers under your Daloopa account. See the [Daloopa Privacy Policy](https://daloopa.com/privacy-policy) and the [privacy and data collection disclosure for MCP access](https://docs.daloopa.com/docs/daloopa-privacy-and-data-collection-disclosure-for-mcp-access).

## Related Repos

- This repo is the Codex and ChatGPT skills distribution.
- The Claude distribution lives in the sibling [`daloopa-plugin-claude`](https://github.com/daloopa/daloopa-plugin-claude) repo.
- The skills are maintained in [github.com/daloopa/investing2](https://github.com/daloopa/investing2), which also carries the optional Python infrastructure.
