### CFM 101 Group Project - Robo Stock Picker | Team 15

## Goal
The objective of this project is to construct a "0 risk" portfolio from a list of stock tickers such that an initial investment of $1,000,000 is preserved as closely as possible over the investment horizon. The goal revolves around risk minimization rather than return maximization, with the target outcome being a final portfolio value near the initial capital while respecting realistic portfolio constraints.

The system must automatically select between 10 and 25 stocks, enforce diversification rules (sector exposure, capitalization requirements, and position limits), and simulate execution costs to produce a practical investment allocation.

## General Strategy
After filtering stocks, the algorithm constructs a portfolio using all of the stock tickers given with a minimum variance and low risk. Next, it implements a ranking system among all the stocks such that stock that contribute most to reducing total variance are ranked highest. This ranking forms the primary optimization signal.

The secondary optimization builds the portfolio with effective weightings after testing various possibilities. The porfolio must follow certain restrictions, including:
- Maximum 15% allocation per stock
- Sector diversification limits
- Inclusion of at least one large-cap and one small-cap stock
- Total allocation summing to 100%

Weightings are adjusted proportionally according to the stability rankings while maintaining compliance with constraints. This is a general idea of how the portfolio is constructed.

## Features
- Automated data retrieval and preprocessing pipeline

- Covariance-based risk modeling across all candidate assets

- Two-stage optimization (global stability ranking + constrained selection)

- Diversification and regulatory-style portfolio constraints

- Trading cost simulation with discrete share purchasing

- Final portfolio analytics and CSV export

- Modular design enabling future extensions (alternative risk models, return targets, or rebalancing strategies)

- Visuals explaining strategies and results

## Results
- A portfolio with a value of $999996.47 was achieved, highlighting the success of the algorithm in minimizing risk through the optimization of financial metrics. 

- By leveraging covariance relationships across the full stock universe before applying selection constraints, the system identifies securities that contribute most strongly to portfolio stability and constructs allocations that balance theoretical optimality with practical investment rules.

- The final output provides a realistic, implementable portfolio with detailed allocation data, enabling evaluation of both risk characteristics and execution feasibility.

## How to Run
- Clone the repository
```bash
git clone <repository-url> cd robo-stock-picker
```
- Install dependencies
```bash
pip install -r requirements.txt
```
- Configure input
    - Provide a list of stock tickers in the designated input file (e.g., tickers.csv or configuration script).

- Run the program
```bash
python main.py
```

# Notes
- The porfolio restrictions and simulated trading fees are hard-coded into the algorithm based on the given assignment restrictions.
- Results may vary depending on market data timing and conditions.

## Authors
Krish Patel, Neil Zhang, Rahim Rehan | Team 15
