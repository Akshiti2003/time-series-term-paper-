# Dynamics of US Interest Rates and Balance of Payments Growth

Term paper for Time Series Analysis (EC403), M.A. Economics, Delhi School of Economics (2025).

Authors: Akshiti Rai, Harsh Sahu, Nivedita Verma, Ramdinthar, Vyom Verma. Supervised by Dr. Reetika Garg.

📄 Full paper (93 pages): [`Dynamics of US Interest Rates and Balance of Payments Growth Term paper.pdf`](./Dynamics%20of%20US%20Interest%20Rates%20and%20Balance%20of%20Payments%20Growth%20Term%20paper.pdf)

## Literature

The paper reviews eight empirical studies of interest rates and the balance of payments (Sierra Leone, Algeria, Namibia, China, the Philippines, Yemen and Nigeria), which use ARDL bounds tests, Johansen cointegration, VAR/VECM and Granger causality.

## Question

Are US interest rates (LIBOR) and Balance of Payments (BoP) growth stationary? Do they have structural breaks? Which ARIMA models describe them best?

## Data

Monthly US series from the IMF via FRED: LIBOR interest rate and Balance of Payments growth (321 monthly observations for the interest rate series).

## Method

1. **Unit root testing:** Dickey-Pantula (for more than one unit root), Augmented Dickey-Fuller, Phillips-Perron, DF-GLS and KPSS. Lag length was chosen by adding lags until the Breusch-Godfrey LM test showed no serial correlation, and deterministic terms (trend, intercept) were tested with φ statistics
2. **Structural breaks:** Quandt-Andrews test and Perron's unit root test with a break
3. **Box-Jenkins modelling:** identification with ACF/PACF, estimation, and residual diagnostics

## Findings

- Both series are **I(1)**: non-stationary in levels and stationary after first differencing. For BoP growth, the ADF statistic on first differences is −14.32 (p = 0.000).
- Interest rates have a **structural break in June 2008**, linked to the global financial crisis. No break was found in BoP growth.
- Interest rates are best fitted by an **ARIMA(2,1,7)** model with a break dummy. This captures strong persistence.
- BoP growth is volatile and short-memory, and quickly reverts to its mean, so a simple differenced ARIMA works best.

## Tools

EViews
