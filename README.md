# Macro Relative Value Discretionary Terminal

[![Macro RV Discretionary Terminal CI](https://img.shields.io/badge/CI-passing-brightgreen.svg)](https://github.com/stefan931025-sys/macro-rv-discretionary-terminal/actions)
[![Python 3.10](https://img.shields.io/badge/Python-3.10-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A discretionary relative-value decision-support tool that evaluates pair and spread z-score divergences alongside fundamental earnings risk, binary event catalysts, and macro regime shifts.

---

## Core Strategy & Architecture

* **Spread & Divergence Screener:** Monitors cointegration residuals and flags spread z-score divergences ($\vert{}Z\vert{} > 2.0$).
* **Fundamental & Macro Overlay:** Filters candidate setups through event calendars (earnings releases, regulatory/policy catalysts) and macro factor alignment.
* **Risk & Sizing Decision Engine:** Maps filtered signals into risk-disciplined sizing tiers (`Full Position`, `Half Position`, or `No Trade / Reject` when fundamental or regime-break risk is elevated).

---

## Mathematical Specifications

### 1. Macro-Adjusted Spread Divergence

$$Z_t^{\text{macro}} = \frac{(Y_t - \beta X_t) - \mu_t}{\sigma_t} \cdot w_{\text{macro}}$$

Where $w_{\text{macro}}$ scales or penalizes position sizing when macro volatility or catalyst risk is elevated.

---

## Repository Structure

```text
macro-rv-discretionary-terminal/
├── .devcontainer/          # Devcontainer configuration for Codespaces
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions automated test workflow
├── core/
│   └── rv_filter.py        # Macro-conditioned RV & spread filter
├── tests/
│   └── test_macro_rv.py    # Automated pytest suite
├── .gitignore
├── LICENSE                 # MIT License
├── main.py                 # Main execution pipeline script
├── README.md               # System documentation
├── repo_auditor.py         # Static AST analysis governance tool
└── requirements.txt        # Python dependencies
