# NFL Rushing Yards Forecast (1980-2008)

Can a simple time series model predict how much NFL teams will run the ball next season?

This project looks at average rushing yards per game in the NFL from 1980 to 2008,
describes how the league's running game changed over that period, and compares four
forecasting methods to predict the 2009 season. Everything is built in Excel with
live formulas, so you can open the workbook, change a parameter, and watch the
forecasts and error metrics update.

---

## Background

People often say the NFL goes through cycles: some eras lean on the run, others on
the pass. Rushing yards per game is a simple way to check whether that's true and
whether the pattern is predictable enough to forecast.

## Data

| | |
|---|---|
| Variable | Average rushing yards per team per game |
| Period | 1980-2008 NFL regular seasons (29 observations) |
| Source | Moore, McCabe, Alwan, Craig & Duckworth, *The Practice of Statistics for Business and Economics*, 3rd ed. |

## What the data shows

Rushing fell sharply from about 130 yards per game in the early 80s to a low of about
104 in 1994. After that it partly recovered and settled into a range of roughly
111-118 yards per game through the 2000s. So there isn't one long-run trend. It's more
of a decline followed by a leveling off, which fits the idea that offensive
strategy shifts over time.

## Models

**1. AR(1) regression**
Regresses each season's rushing yards on the previous season's value.

    y(t) = 37.91 + 0.669 * y(t-1)      R² = 0.50, p < 0.001

The 0.669 coefficient means about two-thirds of a season's deviation carries over
into the next season, so the series has strong year-to-year persistence.

**2 & 3. Exponential smoothing (alpha = 0.2 and alpha = 0.8)**

    F(t+1) = alpha * y(t) + (1 - alpha) * F(t)

A low alpha (0.2) smooths heavily and reacts slowly; a high alpha (0.8) follows
recent seasons closely. (Excel's "damping factor" is 1 - alpha.)

**4. Moving average (k = 5)**
Each season's forecast is the average of the five seasons before it.

### How the models were compared
Each model makes a one-step-ahead forecast (predicting a season using only the data
before it). I scored all four on the same seasons, 1985-2008, using:
- **MAE** (mean absolute error): the average miss, in yards per game
- **RMSE** (root mean squared error): like MAE but penalizes big misses more

## Results

| Rank | Model | 2009 Forecast | MAE | RMSE |
|:---:|---|:---:|:---:|:---:|
| 1 | AR(1) regression | 114.6 | 3.03 | 3.71 |
| 2 | Exp. smoothing (alpha = 0.8) | 114.1 | 3.31 | 3.94 |
| 3 | Moving average (k = 5) | 114.4 | 3.97 | 4.74 |
| 4 | Exp. smoothing (alpha = 0.2) | 113.9 | 4.47 | 5.55 |

**Takeaways**
- **AR(1) fit best.** Its forecasts missed by about 3 yards per game on average.
- **Responsiveness matters.** The two models that react quickly to recent seasons
  (AR(1) and alpha = 0.8) beat the slower ones.
- **The alpha = 0.2 model lagged badly** around the 1994 turnaround. It kept predicting
  a decline for years after rushing had started to recover.
- **The forecasts agree.** All four models put 2009 at about 114 yards per game
  (113.9-114.6), which makes the estimate fairly reliable.

## Limitations

- **In-sample advantage for AR(1):** the regression was fit on the full series, so
  its errors are slightly optimistic compared with the other methods.
- **Small sample:** 29 seasons isn't much, and there's no separate holdout period.
- **No explanatory variables:** rule changes, roster trends and play-calling data
  aren't included. The models only use past rushing yards.

## Ideas for future work

- Hold out the last few seasons and test true out-of-sample accuracy
- Try Holt's method or ARIMA to handle the trend more directly
- Extend the data past 2008 and check how the 2009 forecast held up
- Add passing yards to look at the run/pass balance directly

## Workbook structure

| Sheet | What's in it |
|---|---|
| Overview | Project summary, model comparison table, takeaways |
| AR(1) Model | Lagged data, ToolPak regression output, fitted values, 2009 forecast, errors |
| Exp Smoothing | Forecasts at two alpha values (editable in cells D3:E3), charts |
| Moving Avg | 5-season moving-average forecasts, chart |
| Data | Raw series and time series plot |

## How to use

1. Download  and open it in Excel.
2. Start on the **Overview** sheet for the summary.
3. To experiment, change the alpha values on the **Exp Smoothing** sheet. The
   forecasts, errors and rankings on the Overview update automatically.

> Note: the AR(1) regression output is a static Analysis ToolPak result. If you
> change the data, re-run Data → Data Analysis → Regression to refresh it.

## Tools

Microsoft Excel: formulas, Analysis ToolPak (regression), charts
Data Source: The Practice of Statistics for Business and Economics 3rd edition, Moore, McCabe, Alwan, Craig, Duckworth
