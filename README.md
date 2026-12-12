# Hi, I'm Tianyi Jia

Statistics at the University of Illinois Urbana-Champaign. I build small, carefully tested projects in quantitative trading and statistical machine learning, and I try to show where a model stops matching real data.

### Projects

- **[market-making-sim](https://github.com/Y1zzy6657/market-making-sim)**: an Avellaneda–Stoikov market maker with adverse selection and a tabular RL agent, calibrated on 14.8 million Binance trades over eight days. In a simulation with BTC-calibrated parameters and no adverse selection, inventory-aware quoting lifts Sharpe from 0.74 to 7.48; in the trade data, fills lose about 1.2 bps each whatever the quote distance.
- **[orderflow_ml](https://github.com/Y1zzy6657/orderflow_ml)**: order-flow features predict the BTCUSDT mid-price 1–60 s ahead (out-of-sample R² 6.1% at 1 s); skewing a market maker's quotes with the forecast cuts adverse selection by 22%, but the strategy still loses money.
- **[prediction_markets](https://github.com/Y1zzy6657/prediction_markets)**: are Kalshi and Polymarket prices probabilities? On a stratified sample of 19,500 markets drawn from 1.2 million that settled in November 2026, the calibration slope one hour before close is 1.06 and 1.03, indistinguishable from 1. The two platforms agree to about 1¢, and after fees only 6% of real trades left more than 1¢ of cross-platform margin.
- **[factor_lab](https://github.com/Y1zzy6657/factor_lab)**: weekly S&P 500 stock selection with walk-forward validation, placebos and a frozen final specification run once on the holdout. Survivorship bias explained most of the apparent alpha (+8.0% → +0.6% a year); the frozen strategy has been paper-traded forward since November 2026.
- **[qt_trainer](https://github.com/Y1zzy6657/qt_trainer)** ([live](https://y1zzy6657.github.io/qt_trainer/)): a browser trainer I use daily for quant interviews: mental arithmetic, a spaced-repetition probability bank, and a market-making game that splits PnL into spread earned from noise traders and losses to informed ones. Plain JavaScript, with the game and scoring logic unit-tested.
- **[options_hedging](https://github.com/Y1zzy6657/options_hedging)**: Black-Scholes, binomial-tree and Monte Carlo pricers and an implied-vol solver from scratch; hedging simulations and a 2010–2026 SPY replay showing that hedged PnL is roughly Vega × (implied − realised vol).

### Now

- Sequential change detection and prediction-powered inference on manufacturing quality data.
- Preparing for IMC Prosperity.

### Tools

Python (NumPy, pandas, scikit-learn, LightGBM), Java, Git.
