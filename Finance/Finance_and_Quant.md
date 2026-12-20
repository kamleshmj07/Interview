# Finance & Quant Questions

Asked mainly by investment firms. Background on the firms: [Target Companies](../Target%20Companies.md). Dynamic programming and other coding questions from the same interviews: [Coding_Problems.md](../DSA/Coding_Problems.md).

---

## 1. Valuation

### Q: How do you value a stock? What strategies are there?
*Asked at: Versor*

| Approach | Idea | Best for | Weakness |
|---|---|---|---|
| **Discounted cash flow (DCF)** | Value today of all future free cash flows | Stable, predictable companies | Very sensitive to growth and discount rate |
| **Dividend discount (Gordon growth)** | Next dividend ÷ (required return − growth) | Mature dividend payers, e.g. utilities | Useless without steady dividends |
| **Relative valuation (multiples)** | Compare P/E, EV/EBITDA, P/B with similar companies | Quick check, any listed company | The whole sector may be mispriced |
| **Asset-based** | Assets minus liabilities | Banks, holding companies, liquidation | Ignores future growth |

- In practice, combine a DCF with multiples and give a **range**, not one number.
- Buy only with a **margin of safety**: a price clearly below the estimated value.

**DCF steps:** forecast free cash flow → choose a discount rate (WACC) → add a terminal value → discount to today → subtract net debt → divide by the number of shares.
```python
def enterprise_value(cash_flow, growth, discount, terminal_growth, years=5):
    value = 0
    for year in range(1, years + 1):
        cash_flow *= 1 + growth
        value += cash_flow / (1 + discount) ** year
    terminal = cash_flow * (1 + terminal_growth) / (discount - terminal_growth)
    return value + terminal / (1 + discount) ** years

print(round(enterprise_value(100, 0.05, 0.10, 0.02)))  # 1446
print(round(enterprise_value(100, 0.05, 0.09, 0.02)))  # 1656
```
One point less on the discount rate raises the value by about 15%, which is why a range is better.

---

## 2. Options

### Q: What are the Greeks, and why are they important in trading?
*Asked at: AQR Capital*

They measure how an option's price reacts to each risk factor:

| Greek | Sensitivity to | Use |
|---|---|---|
| **Delta** | Price of the underlying | Hedge ratio: how many shares offset the option |
| **Gamma** | Change of delta as the price moves | How often the hedge must be adjusted |
| **Vega** | Implied volatility | Exposure to volatility |
| **Theta** | Passing of time | Daily cost of holding the option (time decay) |
| **Rho** | Interest rates | Matters mostly for long-dated options |

- Why they matter: they split the risk of a portfolio into parts that can be **measured, limited and hedged**. A *delta-neutral* book, for example, is protected against small price moves but still carries gamma and vega risk.
- Example: a call with delta 0.6 gains about 0.60 when the stock rises by 1.

Greeks of a European call in the Black–Scholes model (no dividends):
```python
from math import erf, exp, log, pi, sqrt

def call_greeks(spot, strike, years, rate, vol):
    cdf = lambda x: (1 + erf(x / sqrt(2))) / 2
    pdf = lambda x: exp(-x * x / 2) / sqrt(2 * pi)
    d1 = (log(spot / strike) + (rate + vol ** 2 / 2) * years) / (vol * sqrt(years))
    d2 = d1 - vol * sqrt(years)
    discounted = strike * exp(-rate * years)
    return {
        "price": spot * cdf(d1) - discounted * cdf(d2),
        "delta": cdf(d1),
        "gamma": pdf(d1) / (spot * vol * sqrt(years)),
        "vega": spot * pdf(d1) * sqrt(years) / 100,                  # per 1 point of volatility
        "theta": (-spot * pdf(d1) * vol / (2 * sqrt(years))
                  - rate * discounted * cdf(d2)) / 365,              # per day
        "rho": discounted * years * cdf(d2) / 100,                   # per 1 point of rates
    }

greeks = call_greeks(spot=100, strike=100, years=1, rate=0.05, vol=0.20)
print({name: round(value, 3) for name, value in greeks.items()})
# {'price': 10.451, 'delta': 0.637, 'gamma': 0.019, 'vega': 0.375, 'theta': -0.018, 'rho': 0.532}
```

---

## 3. Trading Systems

### Q: How would you design a system that matches orders automatically on an exchange?
*Asked at: AQR Capital*

- **Order book** per security: buy orders (bids) sorted from the highest price, sell orders (asks) from the lowest.
- **Price-time priority**: the best price trades first; at the same price, the earliest order.
- A trade happens while best bid ≥ best ask, at the price of the order that was already waiting. Any remainder stays in the book.
- **Architecture**: gateway (validates) → risk checks → sequencer (gives every order a number) → matching engine → trade and market data feeds.
- **Key design choices**:
  - One single-threaded, in-memory engine per security: no locks, and the result is always the same.
  - Scale by splitting securities across engines.
  - Write every order to a log **before** matching, so a standby can replay it and take over.
  - Orders carry a unique ID, so a resend is not processed twice.

### Q: Implement a trading system with certain constraints
*Asked at: AQR Capital (the constraints were not recorded; a maximum order size and a position limit are used here)*
```python
import heapq
from collections import defaultdict
from itertools import count

class Exchange:
    """One security. Prices are whole cents, to avoid float errors."""

    def __init__(self, max_order=1000, max_position=1500):
        self.max_order, self.max_position = max_order, max_position
        self.books = {"buy": [], "sell": []}     # heaps of [sort key, sequence, price, quantity, trader]
        self.sequence = count()
        self.position = defaultdict(int)

    def _open_quantity(self, trader, side):
        return sum(order[3] for order in self.books[side] if order[4] == trader)

    def submit(self, trader, side, price, quantity):
        if not 0 < quantity <= self.max_order:
            raise ValueError("order size not allowed")
        sign = 1 if side == "buy" else -1
        # worst case: every open order on this side is filled as well
        if sign * self.position[trader] + self._open_quantity(trader, side) + quantity > self.max_position:
            raise ValueError("position limit exceeded")

        other = self.books["sell" if side == "buy" else "buy"]
        trades = []
        while quantity and other and sign * (price - other[0][2]) >= 0:
            best = other[0]
            traded = min(quantity, best[3])
            self.position[trader] += sign * traded
            self.position[best[4]] -= sign * traded
            trades.append((best[4], best[2], traded))
            quantity -= traded
            best[3] -= traded
            if best[3] == 0:
                heapq.heappop(other)
        if quantity:
            heapq.heappush(self.books[side], [-sign * price, next(self.sequence), price, quantity, trader])
        return trades

ex = Exchange()
ex.submit("A", "sell", 10100, 100)
ex.submit("B", "sell", 10000, 100)
ex.submit("C", "sell", 10000, 100)
print(ex.submit("D", "buy", 10100, 250))  # [('B', 10000, 100), ('C', 10000, 100), ('A', 10100, 50)]
print(ex.position["D"], ex.position["A"])  # 250 -50
try:
    ex.submit("D", "buy", 9900, 5000)
except ValueError as error:
    print(error)  # order size not allowed
```
Adding an order costs O(log n). `_open_quantity` scans the book to keep the example short; a real system keeps a running total per trader. This version also lets a trader match their own orders, which exchanges usually prevent.

---

## 4. Models and Prediction

### Q: How do you use historical data to predict the future?
*Asked at: AQR Capital*
1. **Start with a hypothesis** that has an economic reason, e.g. momentum or value.
2. **Prepare the data**: point-in-time values, adjusted for splits and dividends, including companies that no longer exist (avoids **survivorship bias**).
3. **Build features**, using only what was known at that moment (avoids **look-ahead bias**). See [point-in-time correctness](../Data%20Engineering/Data%20Engineering%20-%20Intermediate%20&%20Advanced%20Concepts.md#27-feature-stores--point-in-time-correctness).
4. **Predict returns, not prices**: prices trend, so a model can look good without any skill.
5. **Split by time**, never randomly: train on the past, test on later data (walk-forward).
6. **Backtest with costs**: commission, slippage and market impact.
7. **Monitor live**: markets change, and models lose their edge.

Be ready to say that past results don't guarantee future ones: the aim is a small edge, with controlled risk.

### Q: Explain the linear regression model
*Asked at: Versor*
- Predicts a number as a weighted sum of inputs: `y = b0 + b1·x1 + … + error`. **Ordinary least squares** picks the weights with the smallest sum of squared errors.
- **Assumptions**: linear relationship, independent errors, constant error variance, no strong correlation between the inputs; normally distributed errors for the usual significance tests.
- **Evaluate** with R² (share of variance explained), RMSE, p-values and a plot of the residuals.
- **Overfitting or correlated inputs**: use Ridge (shrinks weights) or Lasso (can set them to zero).
- **In finance**: a stock's **beta** is the slope of its returns against the market's returns; factor models add more inputs.
```python
from statistics import linear_regression

market = [0.01, -0.02, 0.03, 0.00, 0.02]
stock = [0.016, -0.029, 0.046, 0.001, 0.031]
beta, alpha = linear_regression(market, stock)
print(round(beta, 2), round(alpha, 4))  # 1.5 0.001
```

### Q: Which models have you used?
*Asked at: AQR Capital*

Mention only the ones you can explain in depth. The usual ones:

| Goal | Models |
|---|---|
| Predict a number | Linear, Ridge and Lasso regression |
| Predict a class | Logistic regression, random forest, gradient boosting |
| Time series | ARIMA; GARCH for volatility |
| Explain returns | CAPM, Fama–French factor models |
| Price options | Black–Scholes, binomial tree, Monte Carlo |
| Build a portfolio | Mean-variance optimisation, risk parity |

For each, be ready to say why you chose it, how you tested it and where it fails.
