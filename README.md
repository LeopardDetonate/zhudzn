> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# QuantFactra

**Our five-factor portfolio achieved a cumulative net return of +33.09% in backtesting.** We use a multi-Agent workflow to advance factor research through to portfolio backtesting; now we are opening this general research framework to you.

[Showcase](https://yanxxzz.github.io/quantfactra/) · [Quick Start](docs/quickstart.md) · [Architecture](docs/architecture.md) · [English](README_EN.md)

## Our In-House Result: Five-Factor Portfolio Backtest

**Cumulative net return +33.09% · Maximum drawdown 19.82%**

2025-08-15 — 2026-09-03, with 50 bp one-way simulated trading fees deducted.

![Historical net value and drawdown of our in-house five-factor portfolio: 50 bp one-way fees, cumulative net return 33.09%, maximum drawdown 19.82%; not live trading and not independently validated out of sample](website/assets/portfolio-performance.png)

Historical data was used in research selection; independent out-of-sample validation and full point-in-time data certification have not yet been completed. This chart is not live-trading or official competition performance and does not represent future returns. Only this approved public results chart is shown; the strategy, daily data, and research process remain private.

## Scope of the Public Project

This project publishes a general framework and interface capabilities: role collaboration, structured messages, independent review, task status, durable recovery, model protocols, and backtest adapters. Personal research strategies, real research records, accounts, and runtime environments belong to their respective private applications and are not released with the framework. The framework does not include a built-in factor library; strategies and data are provided by users through private plugins.

## First Run

Supports Python 3.11 / 3.12. We recommend using the current source in a dedicated virtual environment:

```bash
git clone https://github.com/Yanxxzz/quantfactra.git
cd quantfactra
python -m venv .venv
# Linux / macOS: source .venv/bin/activate
# PowerShell 可直接用 .venv\Scripts\python.exe 代替 python
python -m pip install -e .
python -m quantfactra demo --output research_runs/quickstart
python -m quantfactra team host-demo --output research_runs/team_demo
```

The first command generates a local `report.html` for the adapter demo; the second runs through three scripted Agent collaboration rounds and interruption recovery. Both use clearly labeled synthetic inputs and do not access real accounts or models.

## Connect Your Own Tools

```bash
python -m quantfactra init --output research_runs/my_agent
python research_runs/my_agent/run_adapter.py
python research_runs/my_agent/run_ai.py
```

Edit the generated `my_backtest.py`, `my_planner.py`, and `worker.py` to connect your own platform, planner, or existing Agent. The generated directory is a local run area and is ignored by Git by default.

- [Backtest platforms](docs/backends.md): persistent Runs, explicit billing, and platform identity binding. PandaAI retains the formula CLI adapter; bt provides real local execution; connect your own platform through `module:factory`.
- [Models and Agents](docs/model-providers.md): Responses, Chat Completions, Anthropic Messages; supports command-line Workers and file messages.
- [Collaboration and recovery](docs/ai-integration.md): stable `work_id`, role contracts, cached replies, task board, limited budgets, and explicit terminal states.
- [Publication and privacy](docs/publication.md): a separate public source area, file-by-file approval, Git history, and release package checks.

## Reproducible Public Examples

The examples are only for understanding the reproduction features and do not contain the maintainer's personal research strategies.

```bash
python -m pip install -e ".[bt]"
python -m quantfactra case --output research_runs/fx_case
python -m quantfactra case --output research_runs/fx_case --resume
python -m quantfactra factor-case --download --output research_runs/french_momentum
```

The [ECB four-currency example](docs/public-research-case.md) uses public reference exchange rates and simple momentum; the [French classic momentum example](docs/published-momentum-case.md) replays published portfolio returns. The two examples differ in markets, exposures, costs, and execution scope; all risks and limitations remain documented in the examples.

## Development

```bash
python -m pip install -e ".[dev,bt]"
python -B scripts/verify_public_research.py
python -m pytest tests -q
python scripts/check_publication.py --all-refs
```

Read [CONTRIBUTING](CONTRIBUTING.md) before contributing. Submissions should discuss only general capabilities or synthetic reproductions; do not upload personal research files in issues, PRs, screenshots, or logs.

MIT License. Parts of the framework code are derived from the general execution and collaboration implementations in QUANTAXIS / Panda Alpha, with upstream copyright retained; third-party public example data is subject to its own terms.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
