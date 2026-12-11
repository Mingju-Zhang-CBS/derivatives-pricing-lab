# Derivatives Pricing Lab

**How do numerical pricing error, discrete hedging risk and trading costs differ in a transparent option model?**

The analytical prices agree with an independent QuantLib benchmark. On shared simulated paths, more frequent delta hedging reduces P&L dispersion and raises trading costs.

**Evidence.** The repository includes a deterministic options grid, simulated stock paths and an SPX quote-validation fixture. The licensed SPX analysis has its own data scope.

[QuantLib benchmark](reports/quantlib/REPORT.md) · [Simulation results](reports/demo/REPORT.md) · [Reproduce](#reproduce-the-study) · [Research directory](https://github.com/Mingju-Zhang-CBS/Quant)

## Numerical reference and quote diagnostics

The independent comparison uses **1,296 fixed European call and put cases** with QuantLib 1.44. The maximum absolute price difference is **4.263 × 10⁻¹⁴** in grid price units. The report lists errors for delta, gamma, vega, theta and rho in their native sensitivity units. [Benchmark and conventions](reports/quantlib/REPORT.md)

## The hedging tradeoff

![Rebalancing, cost and hedging risk](reports/demo/hedging_tradeoff.png)

| Rebalances in one year | P&L standard deviation, zero cost | Mean P&L at 5 bps |
| --- | ---: | ---: |
| 12 | 1.9222 | -0.0875 |
| 63 | 0.8614 | -0.1985 |
| 252 | 0.4430 | -0.3156 |

Amounts are currency units per short option. Finer hedging reduces ideal-model discretization risk in this experiment, while repeated trading lowers mean P&L when costs apply. The [worked walkthrough](docs/WALKTHROUGH.md) derives the initial cash position, a one-step hedge and the terminal settlement.

## Read the result first

For a one-year ATM option with `S = K = 100`, continuously compounded `r = 3%`, `sigma = 20%` and zero dividends, the analytical call price is **9.413403** and put price is **6.457957**.

| 200,000 terminal paths | Estimate | Standard error | Absolute error in this run |
| --- | ---: | ---: | ---: |
| Plain Monte Carlo | 9.428070 | 0.031761 | 0.014666 |
| Antithetic pairs | 9.437465 | 0.023705 | 0.024062 |

**Research interpretation:** antithetic sampling reduces estimated standard error by **25.4%** at the same terminal-path count, but its point estimate happens to be farther from the analytical price for this seed. Lower sampling variance does not guarantee lower realized error in every run.

[Monte Carlo convergence figure](reports/demo/mc_convergence.png)

## Reproduce the study

```text
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in Windows PowerShell, or `source .venv/bin/activate` on macOS/Linux. Then:

```text
python -m pip install -r requirements.lock.txt
python -m pip install --no-deps -e .
python -m pytest
python -m pricing_lab --output local-runs/demo
```

Use Python 3.12 and a new or empty output directory. After dependencies are installed, the synthetic demonstration needs no network access. The checked-in run is in `reports/demo/`; new runs go to ignored `local-runs/`.

### Use the Python interface

```python
from pricing_lab.core import price, greeks, monte_carlo

call = price(100, 100, 0.03, 0.20, 1.0)
sensitivities = greeks(100, 100, 0.03, 0.20, 1.0)
estimate = monte_carlo(100, 100, 0.03, 0.20, 1.0,
                       paths=200_000, seed=42, antithetic=True)
```

Vega and rho are per unit decimal change; divide by 100 for a one-percentage-point change. Theta is per year of calendar-time passage. Prices support expiry and zero volatility; Greeks deliberately require strictly positive maturity and volatility.

For the independent benchmark, install the optional QuantLib dependency and run the same fixed grid.

```bash
python -m pip install ".[test,benchmark]"
python -m pricing_lab.diagnostics --benchmark --output local-runs/quantlib
```

## SPX quote study

The quote workflow matches security, date, expiry and settlement before comparing lagged-volatility model marks with bid and ask intervals. The public fixture exercises quote alignment and units on synthetic observations. Licensed SPX inputs and derived results stay private under the project's publication rules. [Quote methods](docs/QUOTE_RESEARCH.md) · [Synthetic quote fixture](reports/quote-fixture/REPORT.md)

## The complete research workflow

![Derivatives pricing workflow](assets/workflow.svg)

1. **State the model and units.** Prices accept spot, strike, annual continuous rates, volatility, maturity and continuous dividend yield.
2. **Compute a reference.** Evaluate vectorized analytical call/put prices and Greeks; check parity, known prices and boundary behavior.
3. **Sample terminal payoffs.** Generate risk-neutral terminal GBM values, discount payoffs and combine batch moments without storing every payoff.
4. **Respect the sampling unit.** In antithetic mode, average the `Z` and `-Z` payoff legs first; each pair is one independent observation.
5. **Run a discrete hedge.** Sell one option, buy delta stock, fund the difference in cash and update only at observed grid times.
6. **Compare fixed cases.** Use the same 6,000 underlying paths for 12, 63 or 252 rebalances and 0, 5 or 10 bps costs.

### Why pair-based uncertainty matters

```text
Pair observation = [discounted payoff(Z) + discounted payoff(-Z)] / 2
Standard error   = standard deviation(pair observations) / sqrt(number of pairs)
```

At 200,000 terminal paths, antithetic mode has **100,000 independent pair observations**. The test suite reconstructs those pair payoffs independently and checks the reported mean and standard error.

## What this project demonstrates

| Skill | Concrete evidence |
| --- | --- |
| Mathematical finance | Risk-neutral valuation, continuous dividend yield, put-call parity and analytical sensitivities. |
| Numerical methods | Vectorized formulas, limiting cases, finite differences and online centered moments. |
| Statistical simulation | Independent antithetic pair means, standard errors and uncertainty intervals. |
| Risk and hedging | Self-financing stock/cash evolution with inception, rebalance and liquidation costs. |
| Experimental design | Common underlying paths across nine rebalancing/cost configurations. |
| Performance engineering | A declared 10,000-option batch workload, seven warm measurements and sampled process memory. |

## Engineering map and verification

| Implementation | Responsibility |
| --- | --- |
| [`core.py`](pricing_lab/core.py) | Prices, Greeks, Monte Carlo, GBM paths and self-financing hedge P&L. |
| [`__main__.py`](pricing_lab/__main__.py) | Fixed simulation study, timing workload, CSV artifacts, figures and report. |
| [`test_pricing.py`](tests/test_pricing.py) | Independent numerical identities, pair variance, cash-flow checks and invalid simulation inputs. |

Tests cover call/put parity, a known reference value, central-difference Greeks, scalar simulation contracts, valid rebalance grids and the effect of costs on identical paths. Each run saves `monte_carlo.csv`, `hedging.csv`, `metrics.json`, `manifest.json` and `REPORT.md`.

The benchmark prices a fixed vectorized batch of 10,000 options after warmup, using the median of seven timings. The recorded environment and elapsed times are in [metrics](reports/demo/metrics.json) and the [manifest](reports/demo/manifest.json). This is a local numerical workload, not exchange latency or a production SLA.

## Assumptions and limits

- Simulations follow a constant-volatility GBM model; numerical agreement does not validate the model against market quotes.
- Pricing supports continuous dividend yield, while the hedging experiment assumes zero dividends.
- There are no jumps, stochastic volatility, margin constraints, financing spreads or market impact.
- Monte Carlo intervals are approximate sampling intervals for a fixed configuration; individual realizations can miss the reference.
- A single seed is illustrative. Hedging P&L and timing are conditional on the declared paths, model and machine.

## Explore the evidence

| Read | Purpose |
| --- | --- |
| [Worked walkthrough](docs/WALKTHROUGH.md) | Follow the research logic and a numerical example. |
| [Methods and input contract](docs/METHODS.md) | Check assumptions, conventions and supported interfaces. |
| [Executed research report](reports/demo/REPORT.md) | Inspect the recorded results and limitations. |
| [Technical discussion](docs/DISCUSSION.md) | Practice explaining decisions and failure modes. |
| [Provenance](docs/PROVENANCE.md) | Understand attribution, AI assistance and data rights. |

The implementation and documentation were developed with AI assistance from public mathematical methods. No classroom solution files, company code or market-data snapshots are included. [MIT license](LICENSE).

[Tests, benchmark and simulation runs](https://github.com/Mingju-Zhang-CBS/derivatives-pricing-lab/actions/workflows/checks.yml)
