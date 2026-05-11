# ESG Market Simulation

This repository contains two notebooks that use `Portfolios.xlsx` to analyze electricity market bidding, dispatch, profits, and emissions.

## Notebooks

- `sim.ipynb`: Runs a portfolio-level market power simulation. It computes residual demand, updates bids through repeated convergence iterations, and evaluates dispatch outcomes using plant capacity and variable cost data.
- `cap_and_trade.ipynb`: Adds carbon policy analysis to the market simulation. It incorporates permit prices and allocations, tracks CO2 emissions, and compares portfolio profits after cap-and-trade adjustments.
