Simple linear regression predicting close from open
Rows used: 497472
Coefficient: 1.0000 (one unit increase in open links to about 1.0000 units change in close)
Intercept: 0.0221
R^2 train: 0.9997, R^2 test: 0.9997
RMSE train: 1.7584, RMSE test: 1.6254
The strong R^2 is expected since OHLC fields move together on a trading day. Residuals are roughly centered near zero, with heavier tails from price spikes.
