# Macro Relative Value & Catalyst Risk Framework

[![Macro RV CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/macro-rv-discretionary-terminal/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A relative-value research and risk-overlay framework in Python (`core/rv_filter.py`, `main.py`) that evaluates pair and spread z-score divergences alongside fundamental earnings risk, binary event catalysts, and macro regime shifts.

---

## Core Research & Risk Modules

* **Spread & Divergence Screener:** Monitors cointegration residuals and flags spread z-score divergences ($\vert{}Z\vert{} > 2.0$).
* **Fundamental & Macro Overlay:** Screens candidate pairs through event calendars (earnings releases, regulatory or policy catalysts) and macro factor alignment.
* **Risk & Sizing Guardrail Engine:** Maps screened setups into risk-adjusted sizing tiers (Full Allocation, Reduced Allocation, or Reject / Stand Aside when fundamental or regime-break risk is elevated).
* **Automated Validation Suite:** Runs `pytest` checks covering spread filtering, risk scaling logic, and pipeline integrity.

---

## Mathematical Specifications

### 1. Macro-Adjusted Spread Divergence

$$Z_t^{\text{macro}} = \frac{(Y_t - \beta X_t) - \mu_t}{\sigma_t} \, w_{\text{macro}}$$

Where $w_{\text{macro}}$ scales or penalizes risk weight when macro volatility or event/catalyst risk is elevated.

---

## Repository Structure

```text
macro-rv-discretionary-terminal/
├── .devcontainer/                    # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml                    # GitHub Actions automated test workflow
├── core/
│   └── rv_filter.py                  # Macro-conditioned RV & spread filter
├── tests/
│   └── test_macro_rv.py              # Automated pytest suite
├── .gitignore
├── LICENSE
├── main.py                           # Main research pipeline script
├── README.md                         # Framework documentation
├── repo_auditor.py                   # Static AST analysis governance tool
└── requirements.txt                  # Python dependencies
