# Startup Valuation Engine

**80+ valuation formulas. Scientific rigor. Open source.**

A production-grade Python library implementing every formula from the *Startup Valuation* textbook. Designed for analysts, developers, students, and AI agents who need auditable, transparent valuation computations.

---

## Who are you?

| If you want to... | Start here |
|---|---|
| **Learn how startup valuation works** | [Start Here](https://github.com/simonmak-ascent/startup-valuation/blob/main/README.md) — installation, 5-minute example |
| **Understand a specific valuation method** | [Methods](#methods) — pick a method below |
| **Value a real startup** | [How to Value a Startup](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/examples/valuing-pre-revenue-saas.md) — step-by-step workflow |
| **Use the Python library** | [API Reference](https://simonmak-ascent.github.io/startup-valuation/) — auto-generated docs |
| **Use the MCP server with AI agents** | [MCP Server](https://github.com/simonmak-ascent/startup-valuation/tree/main/mcp_server) — 60+ tools |
| **Contribute a new method** | [Contributing](https://github.com/simonmak-ascent/startup-valuation/blob/main/CONTRIBUTING.md) |

## Methods

### Foundation
- [Probability & Time Value](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/probability.md) — Expected value, NPV, Poisson, annuities
- [CAPM](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/capm.md) — Capital Asset Pricing Model, startup-adjusted beta

### Core Valuation
- [Core Methods](Core-Methods) — Scorecard, Berkus, Risk Factor Summation, VC Method

### Advanced
- [Advanced Methods](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/advanced.md) — Black-Scholes, Binomial Trees, Monte Carlo, Scenario Analysis
- [Comparables](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/comparables.md) — P/E, P/S, EV/EBITDA, regression-adjusted multiples

### Industry-Specific
- [SaaS Metrics](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/saas.md) — LTV, CAC, NRR, Magic Number, Rule of 40
- [Biotech](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/biotech.md) — rNPV, decision trees, peak sales, pipeline valuation
- [Fintech](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/fintech.md) — Payment revenue, lending, neobank, network effects
- [Marketplace](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/marketplace.md) — GMV, take rate, liquidity, network density
- [Hardware](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/hardware.md) — TRL-adjusted, break-even, probability-weighted DCF

### Cross-Cutting
- [International](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/international.md) — PPP, CRP, currency-adjusted DCF
- [Stakeholders](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/stakeholders.md) — Dilution, OPM, PWERM, liquidation preferences
- [Emerging](https://github.com/simonmak-ascent/startup-valuation/blob/main/docs/api/emerging.md) — SAFE, MV=PQ (crypto), ESG, Metcalfe's Law

## Resources

| Resource | Link |
|---|---|
| 📦 PyPI | [pypi.org/project/startup-valuation](https://pypi.org/project/startup-valuation/) |
| 📖 API Docs | [simonmak-ascent.github.io/startup-valuation](https://simonmak-ascent.github.io/startup-valuation/) |
| 💻 Source Code | [github.com/simonmak-ascent/startup-valuation](https://github.com/simonmak-ascent/startup-valuation) |
| 📚 Textbook | [Startup Valuation on Amazon](https://www.amazon.com/Startup-Valuation-Comprehensive-Fast-Growing-Pre-Revenue-ebook/dp/B0FYTGNVWS/) |
| 🛠️ MCP Server | [`mcp_server/server.py`](https://github.com/simonmak-ascent/startup-valuation/blob/main/mcp_server/server.py) |
| 📝 Changelog | [CHANGELOG.md](https://github.com/simonmak-ascent/startup-valuation/blob/main/CHANGELOG.md) |

## Notation

See the [Glossary](Glossary) for the canonical symbol table mapping mathematical notation to code variables.

---

*Last verified: 2026-08-11 | Version: 1.0.2*
