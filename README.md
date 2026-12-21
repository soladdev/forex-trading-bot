<div align="center">

# Nexus Scalp Engine

**A research-driven quantitative trading engine for MetaTrader 5**

Causal features · Governed models · Invariant risk controls · Deterministic research · Full audit trail

[![CI](https://github.com/soladdev/forex-trading-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/soladdev/forex-trading-bot/actions/workflows/ci.yml)
[![Security](https://github.com/soladdev/forex-trading-bot/actions/workflows/security.yml/badge.svg)](https://github.com/soladdev/forex-trading-bot/actions/workflows/security.yml)
[![Python 3.11](https://img.shields.io/badge/python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.2%2B-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-8957e5)](LICENSE)

[Quickstart](#quickstart) · [Installation](#installation) · [Architecture](#architecture) · [Documentation](#documentation) · [Contributing](#contributing)

**Languages:** English · [فارسی](site/content/fa/index.md) · [Español](site/content/es/index.md) · [العربية](site/content/ar/index.md) · [Deutsch](site/content/de/index.md)

<img src="pics/banner.png" alt="Nexus Scalp Engine" width="100%">

</div>

> [!IMPORTANT]
> **A research and engineering platform, not a promise of profit.** Every status claim in this repository is backed by evidence, negative results are published alongside positive ones, and the engine starts in simulation (PAPER) mode. Leveraged XAUUSD scalping carries a high risk of loss.

## Overview

Nexus Scalp Engine (NSE) combines deep-learning inference, market-microstructure analysis and rule-based execution in one auditable pipeline for XAUUSD (gold) on the M1 timeframe:

**Causal feature engine** → **ScalpNet** (dual-path TCN + self-attention) → **SMC policy matrix** (order blocks, fair value gaps, liquidity sweeps) → **invariant risk engine** → **hard-clamped execution router**

The core follows a hexagonal (ports and adapters) design. It connects to MetaTrader 5 through Win32 IPC, a ZMQ gateway, or a built-in paper simulator.

What sets the project apart is how it treats claims, not a claim of edge: every dataset, model and run carries an identity fingerprint; out-of-sample gates are hard; replays are bit-exact; ledgers are immutable; and rejected model candidates stay published.

## Key features

| Area | What you get |
|:---|:---|
| **Safety first** | PAPER by default, a zero-order SHADOW mode on live data, and LIVE only after explicit confirmation. The live adapter refuses a terminal logged in to a different account than the one configured. |
| **No lookahead** | Strictly causal features and purged, embargoed walk-forward validation (`INV-008`). |
| **Train / replay / live parity** | The same feature semantics in training, replay and live trading, protected by schema hashing. |
| **Governed models** | Out-of-sample failure means rejection. Promotion is always an operator decision; candidates never promote themselves. |
| **Layered isolation** | Research has zero order authority (`INV-002`), and the hot path never waits on the database, training or network (`INV-001`). |
| **Observability** | Structured logs, an incident center, forensic exports and a 19-category `nexus doctor`. |
| **Control Center** | A web dashboard with a live M1 chart, order-block and FVG overlays, risk panels, accounting and model tooling. |

## Quickstart

Requires Python 3.11 and Git.

```bash
git clone https://github.com/soladdev/forex-trading-bot.git NexusTradingForexBot
cd NexusTradingForexBot
python -m venv .venv
# Windows PowerShell:  .\.venv\Scripts\Activate.ps1
# Linux / macOS:       source .venv/bin/activate
pip install -e ".[dev]"

nexus doctor                # read-only diagnostics with suggested fixes
nexus repair --model        # fresh clone only: provision the PAPER starter model bundle
nexus start                 # PAPER mode (safe); opens the Control Center in your browser
nexus start --mode shadow   # live market feed, zero order authority
nexus stop
```

The Control Center opens at `http://127.0.0.1:8080`. For more options and the first-run wizard, see the [installation guide](docs/getting-started/installation.md) and the [quickstart guide](docs/getting-started/quickstart.md).

## Installation

| Path | Best for | How |
|:---|:---|:---|
| **Packaged release** | End users on Windows x64 | Download the installer or portable ZIP from [Releases](https://github.com/soladdev/forex-trading-bot/releases). No Python needed. |
| **PowerShell bootstrap** | One-command setup, no admin rights | See below. Installs to `%LOCALAPPDATA%\Nexus`. |
| **From source** | Developers | Follow the [Quickstart](#quickstart). |

```powershell
# Install
iex (irm https://raw.githubusercontent.com/soladdev/forex-trading-bot/main/installer/install.ps1)

# Preview what it would do, without changing anything
iex (irm https://raw.githubusercontent.com/soladdev/forex-trading-bot/main/installer/install.ps1) -DryRun

# Repair an existing install, or pin it to an exact commit
.\install.ps1 -Repair
.\install.ps1 -Commit <sha>
```

Every path starts in **PAPER** mode and never switches to LIVE silently. Upgrades keep your configuration. The release pipeline ships SHA-256 manifests and an SBOM, and `nexus update verify` and `nexus update rollback` manage installed versions. Details: [Windows install](docs/INSTALL_WINDOWS.md) · [installer architecture](docs/INSTALLER_ARCHITECTURE.md).

> [!NOTE]
> Packaged releases have not yet been published from this repository. Until the first release, install from source or with the PowerShell bootstrap.

## Operating modes

| Mode | Market data | Orders | Use it for |
|:---|:---|:---|:---|
| **PAPER** *(default)* | Simulated | Simulated | First run, development, UI work |
| **SHADOW** | Live | None | Evaluating signals on real data with no risk |
| **LIVE** | Live | **Real** | Real trading, after explicit confirmation |

Recommended path: a **demo MT5 account → SHADOW for several days → small LIVE size**. See the [first-run guide](docs/getting-started/first-run.md).

> [!WARNING]
> **In LIVE mode this engine places real trades with real money.** Hard clamps limit what the strategy can do; they do not protect your capital from market volatility.

## Architecture

```
 Market data  (MT5 · ZMQ gateway · paper)
      ↓
 Causal features ── 50D live contract (scalp_v1) · governed 70D research assembly
      ↓
 Inference validator ── schema hash · scaler dimension · bounds (loud rejection)
      ↓
 ScalpNet  (TCN + self-attention) ── confidence gate → regime guardian
      ↓
 SMC policy matrix ──► Risk engine  (Kelly sizing · margin and tier clamps)
      ↓
 Order manager ── scenario router · position-state machine · hard clamps
      ↓
 MT5 port ──► MetaTrader 5 (live) · paper simulator · zero-order shadow
      ↓
 Accounting  (immutable SQLite WAL ledger) ──► experience and post-trade analysis
      ↓
 Observability  (logs · incidents · forensics)  ↔  Research loop
                                                    (walk-forward → OOS gate → operator promotion)
      ↓
 Control Center  (FastAPI · REST / SSE / WebSocket)
```

Read more: [overview](docs/architecture/overview.md) · [system map](docs/architecture/system-map.md) · [data flow](docs/architecture/data-flow.md) · [model pipeline](docs/architecture/model-pipeline.md) · [runtime invariants](agents/runtime_invariants.md)

## Control Center

`nexus start` serves the Control Center at `http://127.0.0.1:8080`: a live M1 chart with order-block, FVG and liquidity overlays, entry / stop-loss / take-profit lines, plus pages for trading, risk, accounting, research, news and diagnostics. Telemetry streams over SSE, the dashboard updates over WebSocket, and tuning applies without a restart. See [Control Center UI](docs/architecture/control-center-ui.md).

<p align="center">
  <img src="pics/dashboard.png" alt="Dashboard in PAPER (simulation) mode" width="49%">
  <img src="pics/trading.png" alt="Trading page with engine state and mode switch" width="49%">
  <img src="pics/accounting.png" alt="Accounting with simulated balance, equity and drawdown" width="49%">
  <img src="pics/neural-studio.png" alt="Neural Model Studio" width="49%">
</p>
<p align="center"><sub>Screenshots taken in PAPER mode with a simulated account.</sub></p>

## Command line

The `nexus` command is the main control surface (`nse` is a legacy alias; from source, `python -m nexus_scalp.cli.main`).

```text
nexus start [--mode paper|shadow|live] [--port N] [--daemon]   # paper by default; live asks for confirmation
nexus stop / restart                                           # control the background engine
nexus status / health                                          # READY / DEGRADED / NOT READY
nexus doctor                                                   # diagnostics with suggested fixes
nexus setup / install                                          # first-run wizard
nexus logs [--tail N] [--errors]                               # view, filter and export logs
nexus config [--validate path]                                 # inspect and validate config (secrets masked)
nexus test --mode quick|unit|integration                       # run test suites (never against a live broker)
nexus update check|download|install|verify|rollback            # release lifecycle
nexus repair                                                   # non-destructive repair of derived state
nexus version / help
```

Exit codes: `0` success · `1` runtime or validation error · `2` usage · `3` environment blocked · `4` release verification · `5` update. Full list: [CLI reference](docs/reference/cli-reference.md).

<details>
<summary><b>Research, database and forensics commands</b></summary>

```text
nexus model-dataset-build / -experiment-create / -train / -validate / -replay
                                               # artifact-first model factory
nexus db hygiene status|plan|run               # database hygiene (audit-only by default)
nexus forensic --deploy-gate                   # pre-release forensic gate
nexus incidents list|reports|export            # incident center (sanitized exports)
nexus export-diagnostics                       # sanitized diagnostics ZIP (no secrets)
nexus release info                             # installed release metadata
```

</details>

## Docker

```bash
cp .env.example .env       # optional; safe defaults exist
docker compose up -d --build
```

Runs the engine and Control Center in container-safe PAPER mode, with the dashboard at `http://localhost:9090` and a `/health` readiness endpoint. See [Docker guide](docs/docker.md).

A Linux (WSL2) MT5 test environment using Wine and a remote gateway adapter is also available: [Linux / WSL2 guide](docs/linux_wsl2_mt5_platform.md).

## Research and validation

```
DATA → FEATURES → MODEL → STRATEGY → BACKTEST → WALK-FORWARD → OOS GATE
     → ROBUSTNESS → COUNTERFACTUAL → REPLAY → VALIDATION → OPERATOR PROMOTION
```

Research is built on reproducibility, no future leakage, deterministic replay and full dataset and model provenance. See [methodology](docs/research/methodology.md) and [validation](docs/research/validation.md).

Negative results are published, not buried. The flagship 70D research series (`scalp_v3`) failed the hard out-of-sample gate on real-data walk-forward and was **not promoted**; the live contract stays on the governed 50D model. Evidence: [TASK-05](docs/historical/task-reports/TASK-05-70D-SHADOW-FINAL.md) · [TASK-09](docs/historical/task-reports/TASK-09-70D-CANDIDATE-VALIDATION-FINAL.md) · [project status](docs/project/status.md).

## Project status

Current state: [status](docs/project/status.md) · [capabilities](docs/project/capabilities.md) · [roadmap](docs/project/roadmap.md). The version is defined once, in [`pyproject.toml`](pyproject.toml).

**Known limitations**

- The 70D research series is candidate-only, with negative out-of-sample evidence so far. The live contract stays 50D until a candidate passes every gate and an operator promotes it.
- Packaged releases are Windows x64 only.
- The news engine is opt-in and stays off until a `news:` config block exists.
- There is no command-line hot-swap to the PAPER adapter; risk-free validation goes through SHADOW mode or a demo account.

**Current priorities**

- Rebuild 70D candidate evidence under corrected confidence semantics (`CHG-0042`)
- Deepen counterfactual evidence for policy review (`CHG-0041`)
- Break up large files with golden tests in place (`CHG-0032-A1`)
- Decide on 70D promotion (operator-gated) or retire it

## Documentation

Start with the [documentation index](docs/README.md).

| Topic | Guides |
|:---|:---|
| Getting started | [Quickstart](docs/getting-started/quickstart.md) · [Installation](docs/getting-started/installation.md) · [First run](docs/getting-started/first-run.md) |
| Architecture | [Overview](docs/architecture/overview.md) · [System map](docs/architecture/system-map.md) |
| Research | [Methodology](docs/research/methodology.md) · [Validation](docs/research/validation.md) |
| Engineering | [Quality gates](docs/engineering/quality.md) · [Release process](docs/engineering/release-process.md) |
| Guides | [Troubleshooting](docs/guides/troubleshooting.md) · [Common workflows](docs/guides/common-workflows.md) |
| Reference | [CLI reference](docs/reference/cli-reference.md) · [FAQ](docs/reference/faq.md) |

<details>
<summary><b>Repository layout</b></summary>

```text
src/nexus_scalp/   Core engine (domain, ports, adapters, features, models, signals,
                   risk, execution, application, research, shadow, ...)
tests/             Unit, integration, golden, JavaScript and installer suites
frontend/          React console (TypeScript), served at /alt
Web/               Control Center UI (buildless vanilla-JS SPA)
go-api/            Go API layer in front of the Python backend
api/migration/     Python-to-Go route contracts and parity evidence
agents/            Engineering memory: architecture map, bug ledger, contracts, taskboard
docs/              Documentation
site/              Multilingual documentation site source
configs/           base.yaml · live.yaml.example
scripts/           Developer, CI and operator scripts, grouped by purpose
installer/         PowerShell bootstrap installer
docker/            Container entrypoint and health check
pics/              README images
```

</details>

## Contributing

Contributions are welcome in quantitative research, ML and time-series modeling, market microstructure, trading-system engineering, the Control Center, testing, documentation and translation.

1. Read the [contribution guide](docs/contributing/contribution-guide.md) and the [architecture map](agents/skill.md).
2. Pick a task from the [taskboard](agents/taskboard.md) or open an issue tagged `[Research]` or `[Proposal]`.
3. Fork the repository and open a pull request with atomic commits, passing Ruff, strict mypy and pytest.

Run the quality gates locally before pushing:

```bash
pytest tests/unit -q
./beforePush.sh -SkipPush    # ruff · format · mypy · critical suite · forensic deploy gate
```

CI also runs CodeQL, Trivy, OSV and the JavaScript test suite. See [quality gates](docs/engineering/quality.md).

## Support

- **Bugs and feature requests:** [GitHub Issues](https://github.com/soladdev/forex-trading-bot/issues). Never post account numbers, passwords or API keys.
- **Maintainer:** [soladdev](https://github.com/soladdev)

## License and disclaimer

Released under the [MIT License](LICENSE).

Algorithmic trading, and leveraged XAUUSD scalping in particular, carries a high risk of financial loss. This software is provided for education, research and simulation. It does not guarantee profit and is not financial advice. Backtest thoroughly and forward-test in PAPER or SHADOW mode before risking capital. In LIVE mode the engine can place real trades, and you are responsible for them.
