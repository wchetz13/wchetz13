# William Hetzinger

Quantitative finance and software engineering: derivatives pricing, volatility modelling, risk, and the systems that run them. Every project here is tested against analytic limits, published benchmarks or independent methods, and runs in CI.

Portfolio site: [willhetzinger.github.io](https://willhetzinger.github.io)

## Featured

### [quant-lab](https://github.com/wchetz13/quant-lab): quantitative finance projects, one per folder

| Project | Highlights |
|---|---|
| [Heston stochastic volatility](https://github.com/wchetz13/quant-lab/tree/main/heston) | Fourier pricing with the "little Heston trap" characteristic function; Andersen QE Monte Carlo agrees within 1 s.e. when the Feller condition is violated; calibration with identifiability diagnostics |
| [SVI volatility smiles](https://github.com/wchetz13/quant-lab/tree/main/svi) | Quasi-explicit calibration, Durrleman's butterfly condition, calendar checks, and the implied risk-neutral density |
| [Dupire local volatility](https://github.com/wchetz13/quant-lab/tree/main/dupire) | Local vol extracted from an arbitrage-free SVI surface; the local-vol Monte Carlo reprices the input smile and confirms Gatheral's 2x skew rule |
| [SABR](https://github.com/wchetz13/quant-lab/tree/main/sabr) | Hagan's implied vol expansion checked against Monte Carlo, with calibration and the negative-density failure at long expiries |
| [American options](https://github.com/wchetz13/quant-lab/tree/main/american-options) | Longstaff–Schwartz regression Monte Carlo as an out-of-sample lower bound; a Bermudan tree reproduces the original paper's Table 1 |
| [Yield curves](https://github.com/wchetz13/quant-lab/tree/main/yield-curve) | Bootstrapping discount curves from deposits and par swaps; Nelson–Siegel–Svensson fitting by variable projection |
| [VaR and Expected Shortfall](https://github.com/wchetz13/quant-lab/tree/main/var-backtest) | Historical, Gaussian, EWMA and filtered historical simulation forecasters, scored with Kupiec, Christoffersen, Basel traffic-light and Acerbi–Székely backtests |
| [Portfolio optimisation](https://github.com/wchetz13/quant-lab/tree/main/portfolio-opt) | Mean-variance, Spinu risk parity and Black–Litterman; a 1000-trial estimation-error study scores weights against the true parameters, where the estimated tangency portfolio (mean Sharpe 0.24) falls well below the oracle 0.39 and risk parity holds at 0.34 |
| [Binomial and trinomial trees](https://github.com/wchetz13/quant-lab/tree/main/trees) | CRR, Jarrow–Rudd, Leisen–Reimer, Boyle trinomial and BBS/BBSR lattices measured against Black–Scholes; Leisen–Reimer is smooth and over 1000x more accurate than CRR at n=400 |
| [GARCH volatility forecasting](https://github.com/wchetz13/quant-lab/tree/main/garch) | GARCH and GJR-GARCH maximum likelihood with t innovations; out-of-sample QLIKE and Diebold–Mariano tests rank GJR-t above EWMA and rolling windows, and indistinguishable from the true conditional variance |
| [Purged cross-validation (ML)](https://github.com/wchetz13/quant-lab/tree/main/purged-cv) | Purged k-fold with embargo for financial machine learning; shuffled k-fold finds AUC 0.70 in pure noise, purged CV correctly reports chance |

### Engineering

| Repository | Highlights |
|---|---|
| [order-matching-engine](https://github.com/wchetz13/order-matching-engine) | TypeScript limit order book: price-time priority, IOC/FOK/market orders, amendments with exchange priority rules, event-sourced deterministic replay, HTTP API, ~2.3M orders/s |
| [derivatives-pricing-engine](https://github.com/wchetz13/derivatives-pricing-engine) | Typed Python pricing engine: Black–Scholes, binomial and Monte Carlo, with Greeks for every model; CLI, FastAPI service, Docker, CI |

### Earlier work

- [options-payoff-greeks](https://github.com/wchetz13/options-payoff-greeks): Black–Scholes Greeks surfaces (including vanna and volga), multi-leg strategies, and a safeguarded Newton implied volatility solver
- [monte-carlo-options-pricing](https://github.com/wchetz13/monte-carlo-options-pricing): Monte Carlo pricing with antithetic and control variates, and pathwise, likelihood-ratio and bump-and-revalue Greeks
- [margin-returns-forecasting](https://github.com/wchetz13/margin-returns-forecasting): ARIMA, Prophet and GARCH forecasting with walk-forward validation and Diebold–Mariano tests

## Toolkit

**Python:** NumPy, SciPy, pandas, scikit-learn, pytest, Hypothesis, FastAPI · **TypeScript:** Node, Vitest, zod · **Practice:** strict typing, property-based tests, CI on every PR, reproducible results
