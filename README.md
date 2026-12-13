# Financial Literacy Simulation

A Python simulation comparing the wealth of a financially literate person with that of a financially illiterate one. Both start with the same money, debt and salary, but make different financial choices.

## Requirements

- Python 3.6+
- matplotlib (`pip install matplotlib`)

## Usage

Replace `simulation.py` with your filename:

```bash
python simulation.py
```

This runs the built-in tests, simulates both people, saves a chart to `wealth_over_time.png` and prints a one-line `RESULT` summary.

## Starting conditions

| Item | Value |
|---|---|
| Savings | $5,000 |
| Checking | $0 |
| Debt | $30,100 at 20% yearly interest |
| Salary | $61,000 (30% to checking, 20% to savings) |
| Rent | $850/month |
| House price | $175,000 |

## Differences between the two people

| Behavior | Literate | Illiterate |
|---|---|---|
| Yearly savings return | 7% | 1% |
| Monthly debt payment | 3% of balance + $15 | 3% of balance + $1 |
| Down payment | 20% ($35,000) | 5% ($8,750) |
| Mortgage rate (30-year) | 4.5% | 5% |

## What happens each year

1. Salary is deposited.
2. For 12 months, rent (if no house), debt and mortgage are paid.
3. A house is bought if checking covers the down payment.
4. A dog is bought once there is a house. It costs $500 a year, plus $1,000 every third year starting with the first, for 12 years.
5. Debt and savings interest are applied.

## Code structure

- `Person`: holds one person's finances and yearly actions. `get_wealth()` returns savings + checking − debt − loan.
- `Simulation`: runs a `Person` over time. `run()` returns yearly wealth, and `summary()` returns final wealth, years in debt, totals paid and final debt.
- `plot_wealth()`: saves the comparison chart.
- `run_tests()`: assert-based tests.

The settings are constants at the top of the file. The tests expect the current values, so changing them may stop the script at a failed assertion.

## Limitations

- `Simulation(years=40)` runs **41** years.
- The whole mortgage payment is subtracted from the loan balance, so interest doesn't slow the payoff.
- After the simulation's 31st year, mortgage money stops leaving the accounts, but the loan balance still falls and the total paid still rises. This can inflate final wealth.
- The house's value isn't counted in wealth.
- Account balances can go negative without penalty.
- `dog_cost` is never charged.
