# Quantum-Assisted Risk and Greeks Engine for Indian Index Option Portfolios

A notebook-only research project that uses non-Hermitian Hamiltonian simulation of the Black-Scholes equation to price NIFTY 50 and Bank NIFTY index options, and then goes past single-option pricing to the numbers a risk desk actually looks at: portfolio Greeks, stress P&L, VaR and Expected Shortfall.

It is framed as a feasibility and benchmarking study. It does not claim quantum advantage and it is not a trading system.

## How it works

With `S = exp(x)` and time reversal, Black-Scholes becomes a non-Hermitian Hamiltonian in momentum space. The notebooks diagonalise it with a QFT-style transform, handle the non-unitary part with a one-ancilla unitary dilation and post-selection, and then rebuild price curves and Greeks from the result. Every quantum number is checked against classical Black-Scholes and a finite-difference PDE solver.

## What's inside

All code lives in [`quantum_indian_option_risk_engine_notebooks/`](quantum_indian_option_risk_engine_notebooks/). The notebooks run in order:

- **00 to 05:** setup, classical Black-Scholes validation, NSE-style data pipeline, synthetic NIFTY and Bank NIFTY option chains, portfolio construction, stress testing and risk metrics
- **06 to 12:** finite-difference benchmark, quantum grid and payoff encoding, the non-Hermitian Hamiltonian, unitary dilation, single-option pricing, Greeks reconstruction, portfolio risk engine
- **13 to 17:** boundary duplication, post-selection probability, scaling up to 40 grid qubits (estimated, not allocated), volatility surface and local volatility
- **18 to 20:** an industry-style risk report, paper figures and tables, and a final research summary

The market data in this repo is synthetic and labelled as such. You can drop your own NSE-style option-chain CSVs into `data/raw` instead.

The folder has its own [detailed README](quantum_indian_option_risk_engine_notebooks/README.md) with the maths, data formats and the full list of outputs.

## Run it

```bash
cd quantum_indian_option_risk_engine_notebooks
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Start with `notebooks/00_project_setup_and_shared_functions.ipynb`. Qiskit is only needed for a small optional circuit prototype.

## Limitations

Constant-volatility Black-Scholes is only a baseline. State preparation can dominate the cost, and real hardware is limited by circuit depth and noise. See the detailed README for the full list.
