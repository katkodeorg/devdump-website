# Time-series forecasting: baselines, ARIMA, intervals and ML models

Forecast a monthly series with baselines, exponential smoothing, ETS and ARIMA, quantify uncertainty with intervals, build lag-feature ML models, and evaluate everything honestly with MASE and rolling origins.

Applied AI · Core · 11 lessons · about 170 minutes · https://devdump.katkode.com/courses/time-series-forecasting

Why it matters: Forecasting is supervised learning on lagged data.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md)

## What you will learn

- Explain why random train/test splits leak the future in time series and how rolling-origin evaluation avoids it
- Read ACF and PACF plots, test for stationarity with KPSS and choose the differencing a series needs
- Compute naive, seasonal naive, SES and Holt-Winters forecasts by hand and explain each smoothing parameter
- Fit ETS and seasonal ARIMA models, choose among them by AICc and check residuals with Ljung-Box
- Compute MAE, RMSE, MASE and explain when MAPE breaks
- Build prediction intervals, measure their coverage and score them with pinball loss, Winkler score and CRPS
- Build leak-free lag features and compare recursive, direct and global ML forecasters
- Judge Prophet, ML and foundation models against simple baselines using the M4 and M5 evidence

## Lesson 1: Forecasting is supervised learning where the future is off limits

A **time series** is a sequence of measurements taken at regular intervals: monthly sales, hourly air quality, daily active users. **Forecasting** means predicting future values $y_{T+1}, y_{T+2}, \dots$ from the history $y_1, \dots, y_T$. The number of steps ahead, $h$, is the **horizon**, and the last observed time $T$ is the **forecast origin**.

From the prerequisite course you know the recipe: pick a model, minimize a loss on training data, check for overfitting on held-out data. Forecasting is the same recipe where the inputs are **lagged** values of the series itself, such as last month $y_{t-1}$ or the same month last year $y_{t-12}$, and the label is $y_t$.

This course uses one toy series throughout so every number can be checked. It has 48 months, $t = 1$ to $48$, built as $y_t = 98 + 2t + S_{\text{month}} + \text{noise}$, with a trend of 100 in month 1, a fixed seasonal pattern that peaks in July (+30) and bottoms in February and December (-25), and integer noise between -4 and 4. We stand at the end of month 36 and forecast months 37 to 48. The values of months 37 to 48 are the **test set**: we only look at them to score forecasts.

**Animation: The toy monthly series: trend plus seasonality plus noise**
1. 48 monthly observations. The dashed line marks the forecast origin: months 1 to 36 are training data, months 37 to 48 are the test year we try to predict.
2. The series rises about 2 per month (the trend) and repeats the same shape every 12 months (the seasonality). Both patterns continue into the test year, so a good forecast must carry both forward.

Why not split the 48 months at random into train and test, as you would for independent examples? Because neighboring months are strongly correlated. If month 40 is in the test set and months 39 and 41 are in training, the model can nearly read the answer off its neighbors.

In our series, estimating each of months 37 to 47 as the average of the month before and the month after gives a mean absolute error of only 5.09: the average size of the misses, each miss taken without its sign, in the units of the series. That number says nothing about forecasting: at a real forecast origin you never have the month after.

> **warn:** A random train/test split on a time series leaks the future into training and makes every model look better than it will be in production. Hyndman and Athanasopoulos state the rule plainly: the training set may contain only observations that occurred before the test observations, so no future observations are used to construct the forecast.

Forecasting also differs from ordinary regression in one more way: the target is a whole path. A forecast made at $T$ for $h = 1, \dots, 12$ has errors that typically grow with $h$, so accuracy must always be reported together with the horizon it was measured at.

**Quiz:** A teammate shuffles 5 years of daily demand data, holds out a random 20 percent of days, and reports a test error far below the error the model gets after deployment. What is the most likely cause?
A. The model is underfitting, so it needs more parameters
B. Random holdout days sit between training days, so the model effectively interpolated instead of forecasting
C. Daily data has too much noise to evaluate on 20 percent of days
D. The loss function should have been squared error instead of absolute error

*Answer:* B. Random holdout days sit between training days, so the model effectively interpolated instead of forecasting. Held-out days surrounded by training days on both sides can be predicted from their neighbors, which is interpolation. In production the next day's neighbors are not yet observed. A split by time (train on the past, test on the future) measures the real task.

> **key:** A forecast is a prediction made at an origin $T$ using only data up to $T$, for a stated horizon $h$. Every evaluation in this course respects that constraint.

## Lesson 2: Splitting a series into trend, season and remainder

Before forecasting, look at the structure. An **additive decomposition** writes each observation as a sum of three parts: a **trend-cycle** $T_t$ (the slow movement of the level), a **seasonal component** $S_t$ (a pattern that repeats with period $m$, here $m = 12$ months) and a **remainder** $R_t$ (whatever is left).

$$
y_t = S_t + T_t + R_t
$$
*Additive decomposition. A multiplicative version $y_t = S_t \times T_t \times R_t$ suits series whose seasonal swings grow with the level.*

**Classical decomposition**, a method from the 1920s, estimates the parts in four steps (FPP3 section 3.4; FPP3 is the free textbook *Forecasting: Principles and Practice*, 3rd edition, by Rob Hyndman and George Athanasopoulos, which this course follows closely). A hat on a symbol, as in $\hat T_t$, marks an estimate computed from data rather than the true value:

1. Trend: for even $m$, take a $2 \times m$ moving average (MA), a centered 12-month average where the two end months get half weight.
2. Detrend: compute $y_t - \hat T_t$.
3. Season: average the detrended values of each month across years, then shift the 12 averages so they sum to zero. These 12 numbers, one per calendar month, are the **seasonal indices**: how far that month typically sits above or below the trend.
4. Remainder: $\hat R_t = y_t - \hat T_t - \hat S_t$.

$$
\hat T_t = \frac{1}{12}\left(\tfrac12 y_{t-6} + y_{t-5} + \dots + y_{t+5} + \tfrac12 y_{t+6}\right)
$$
*The 2x12-MA in words: half of the month 6 back, plus the 11 months from 5 back to 5 ahead, plus half of the month 6 ahead, all divided by 12. Each of the 12 months gets equal total weight, so the seasonal pattern cancels and the trend remains.*

Why two averages? A plain 12-month average has no middle month: months $t-6$ to $t+5$ center on $t - 0.5$, and months $t-5$ to $t+6$ center on $t + 0.5$. Averaging those two averages centers the result exactly on month $t$. Months $t-5$ to $t+5$ appear in both, so each gets weight $1/12$, while the end months $t-6$ and $t+6$ appear once, so each gets $1/24$. The weights add up to $2/24 + 11/12 = 1$, and since $t-6$ and $t+6$ are the same calendar month, every calendar month gets a total weight of exactly $1/12$.

**Animation: Classical decomposition of year 2 (months 13 to 24)**
1. Year 2 of the training data. The raw values mix a rising level with a summer peak, so neither pattern can be read off directly.
2. Step 1: the centered 2x12 moving average. It climbs smoothly from 123.2 to 145.0, about 2 per month, matching the trend we built in.
3. Step 2: subtract the trend. What is left swings from -28.0 in December to +34.8 in July: mostly season, plus noise.
4. Step 3: average each month's detrended values over the years where the MA exists, then center them to sum to zero. July becomes +31.5, December -28.0.
5. Step 4: remainder = y - trend - seasonal. All twelve values lie within plus or minus 3.3, consistent with the noise of plus or minus 4 we added. The structure has been captured.

**Animation: Estimated seasonal component vs the pattern we built in**
1. Top row: the seasonal indices from 36 months of training data. Bottom row: the pattern used to generate the series. They agree within about 3 in every month.
2. The largest misses are December (-28.0 vs -25), September (7.1 vs 10) and April (-2.6 vs 0): with only 2 detrended values per month, noise of plus or minus 4 still leaks into the averages.

**Predict:** The 2x12-MA needs 6 months on each side. Over the 36 training months, for how many months can classical decomposition estimate the trend?

*Answer:* Only 24: months 7 to 30. The first 6 and the last 6 months have no trend estimate and therefore no remainder either. FPP3 lists this as a weakness of classical decomposition, together with over-smoothing of sharp rises and falls, a seasonal pattern forced to repeat identically every year, and no robustness to unusual values.

For real work FPP3 recommends better methods, such as **STL** (Seasonal and Trend decomposition using Loess, Cleveland et al. 1990; Loess is a smoother that fits a small weighted regression around each point, giving nearby points more weight than distant ones), which lets the seasonal pattern change over time, lets you control trend smoothness, and can be made robust to outliers. In Python, the statistics library statsmodels provides it as `statsmodels.tsa.seasonal.STL`. Decomposition itself is descriptive; the next lessons turn these ideas into forecasts.

**Quiz:** A city's electricity demand used to peak in winter (heating) and now peaks in summer (air conditioning). Which decomposition choice handles this best?
A. Classical decomposition, because it averages each month over all years
B. A larger moving-average window for the trend
C. STL with a seasonal component allowed to change over time
D. Multiplicative classical decomposition

*Answer:* C. STL with a seasonal component allowed to change over time. Classical decomposition assumes the same seasonal pattern every year, so it would average the old winter peak with the new summer peak. STL lets the seasonal component evolve, which is exactly what this series needs. FPP3 uses this electricity example to illustrate the limitation.

## Lesson 3: Autocorrelation, stationarity and differencing

Pair each month with the month before it: (81, 75), (75, 96), (96, 102) and so on. If high months tend to follow high months, the pairs line up along a rising line. **Correlation** measures how well two variables line up on a straight line, from -1 (perfectly opposite) through 0 (no linear relationship) to 1. **Autocorrelation** is the correlation of a series with a shifted copy of itself, and the shift $k$ is the **lag**.

FPP3 (section 2.8) defines the lag-$k$ autocorrelation $r_k$ below, with $\bar y$ the mean of the series. The list $r_1, r_2, \dots$ is the **autocorrelation function** (ACF). It tells you what is predictable from the past, which is the whole basis of forecasting.

$$
r_k = \frac{\sum_{t=k+1}^{T} (y_t - \bar y)(y_{t-k} - \bar y)}{\sum_{t=1}^{T} (y_t - \bar y)^2}
$$
*In words: multiply each deviation from the mean by the deviation k steps earlier, add up the T - k products, and divide by the total squared deviation. The denominator always has T terms, so long lags with few pairs shrink toward 0.*

A series with no autocorrelation at all is **white noise**: each value is unrelated to the others. Even white noise gives sample $r_k$ that are not exactly 0, so FPP3 (section 2.9) uses bounds: for white noise about 95 percent of the spikes lie within $\pm 1.96/\sqrt{T}$. With our $T = 36$ training months that is $\pm 0.33$. A spike outside the bounds says there is structure left to model.

FPP3 also explains how trend and season show up. With a trend, nearby months have similar values, so small lags are large and positive and decay slowly. With a season, lags at multiples of the period $m$ are larger than their neighbors.

**Animation: ACF of the 36 training months, before and after differencing**
1. Raw series, bounds plus or minus 0.33. r_1 = 0.86 and the ACF decays slowly: the trend. A second hump at lags 11 and 12 (0.36, 0.35): the season. Red cells lie outside the white-noise bounds.
2. First differences (35 values, bounds 0.33). The trend is gone, but lag 12 jumps to 0.57 and lags 5 to 8 are strongly negative: the yearly pattern is still there.
3. Seasonal differences y_t - y_(t-12) (24 values, bounds 0.40). Every autocorrelation is inside the bounds: one seasonal difference removed both the season and the trend.
4. Seasonal then first differences (23 values). Lag 1 drops to -0.52, outside the bounds. That spike was not in the data; FPP3 warns that differencing more than needed creates false autocorrelation.

Notice what the raw ACF does not show: lag 24 is -0.06, not a spike. With 36 months there are only 12 pairs 24 months apart, and the denominator still sums over all 36, so long lags are pulled toward 0. Read the ACF of a short series mainly at small lags and the first seasonal lag.

A **stationary** series is one whose statistical properties do not depend on when you look at it (FPP3 section 9.1). White noise is stationary; anything with a trend or a season is not, because the time of observation changes the expected value. A **random walk**, where each value is the last one plus a random step, is not stationary either: it wanders without returning. In a simulation of 200 steps, a random walk had $r_1 = 0.97$ while white noise had $r_1 = 0.09$.

**Differencing** turns many non-stationary series into stationary ones: the first difference $y_t - y_{t-1}$ removes a changing level, and the seasonal difference $y_t - y_{t-m}$ removes a stable season. For strongly seasonal data FPP3 recommends taking the seasonal difference first, because it sometimes makes a further first difference unnecessary, as the second and third scenes above show.

Our 24 seasonal differences are all positive, between 17 and 31, with mean 24.21. The reason is in how the series was built: $y_t - y_{t-12}$ cancels the seasonal pattern and leaves 12 months of trend, $12 \times 2 = 24$, plus the difference of two noise values. A constant mean is fine for stationarity. Keep the number 24.21 in mind: it returns as the MASE scale in lesson 8.

Looking at plots involves judgment, so FPP3 uses a formal **unit-root test** (a **unit root** is random-walk behavior: $\phi = 1$ in $y_t = \phi y_{t-1} + \varepsilon_t$), the KPSS test (Kwiatkowski, Phillips, Schmidt and Shin, 1992). A test starts from a **null hypothesis**, here that the series is stationary; its **p-value** is the chance of data at least this extreme if the null were true, so a small p-value (below 0.05) says to difference. On our training months the KPSS p-value is 0.018: difference. On the seasonal differences it is reported as 0.1, the top of the lookup table, so the true value is at least 0.1: no further difference needed.

For seasonal differencing FPP3 uses a different check, the **strength of seasonality** from an STL decomposition (lesson 2): $F_S = \max(0, 1 - \text{Var}(R_t)/\text{Var}(S_t + R_t))$, where $R$ is the remainder and $S$ the seasonal part. One seasonal difference is suggested when $F_S \ge 0.64$. For our series STL gives $F_S = 0.99$.

```
import numpy as np
from statsmodels.tsa.stattools import acf, kpss
y = np.array([81, 75, 96, 102, 115, 134, 139, 140, 122, 122, 104, 93,
              101, 103, 120, 127, 141, 151, 170, 165, 146, 139, 128, 117,
              130, 121, 141, 150, 170, 176, 190, 189, 172, 170, 150, 145])
r = acf(y, nlags=12, fft=False)
print(r[1].round(3), r[12].round(3))
w = y[12:] - y[:-12]                # 24 seasonal differences
print(w.mean().round(2))
print(kpss(y, nlags="auto")[1].round(3))
print(kpss(w, nlags="auto")[1])     # capped at 0.1 by the lookup table
# output:
# 0.858 0.35
# 24.21
# 0.018
# 0.1
```
*acf with fft=False uses the formula above; kpss returns (statistic, p-value, lags, critical values), with the p-value capped at 0.01 and 0.1.*

The ACF has a blind spot. If $y_t$ depends on $y_{t-1}$, then $y_{t-1}$ depends on $y_{t-2}$, so $y_t$ and $y_{t-2}$ are correlated even if $y_{t-2}$ adds nothing new. The **partial autocorrelation** (PACF) at lag $k$ measures the relationship between $y_t$ and $y_{t-k}$ after removing the effects of lags 1 to $k-1$. FPP3 gives a concrete way to compute it: the lag-$k$ partial autocorrelation equals the last coefficient $\phi_k$ of an autoregression on $k$ lags.

Take an **AR(1)** series, $y_t = 0.7\, y_{t-1} + \varepsilon_t$ with white-noise $\varepsilon_t$. Its ACF is $0.7^k$: 0.7, 0.49, 0.343. Its PACF is 0.7 at lag 1 and 0 beyond, because once $y_{t-1}$ is known, older values carry no extra information. Lesson 7 uses these two patterns to choose ARIMA terms.

**Animation: AR(1) with phi = 0.7: ACF decays, PACF cuts off**
1. Theory, ACF: r_k = 0.7 to the power k, so 0.7, 0.49, 0.343, 0.240, 0.168. Lag 2 is correlated only because both lags connect through lag 1.
2. Theory, PACF: 0.7 at lag 1, then exactly 0. Once lag 1 is accounted for, older values add nothing. A cutoff after lag p is the signature of AR(p).
3. Simulated: 200 values from that AR(1). Sample ACF 0.669, 0.447, 0.273, 0.151, 0.066, close to theory.
4. Sample PACF of the same 200 values: 0.673, then -0.002, -0.047, -0.027, -0.024, all inside the bounds of plus or minus 0.139 (1.96 / sqrt 200).

A good model leaves **residuals** (one-step errors on the training data) that look like white noise. Checking each ACF spike against the bounds is many tests at once, and some will fail by chance, so FPP3 (section 5.4) tests the first $\ell$ autocorrelations together with the **Ljung-Box** statistic $Q^*$ below. If the residuals are white noise, $Q^*$ follows a chi-squared distribution (a standard reference distribution from which the p-value is read) with $\ell - K$ degrees of freedom, where $K$ is the number of AR and MA parameters of the model (0 for the benchmark methods). FPP3 suggests $\ell = 10$ for non-seasonal data and $\ell = 2m$ for seasonal data, but at most $T/5$.

Treat the seasonal differences as the residuals of the simplest seasonal model (last year's value plus a constant 24.21) and subtract their mean. With $T = 24$, $\ell = 4$: $Q^* = 8.08$, p-value 0.089, so no evidence against white noise at the 5 percent level. The test is near the edge here (with $\ell = 5$, p is 0.048), a reminder that 24 points carry little evidence either way.

$$
Q^* = T(T+2) \sum_{k=1}^{\ell} \frac{r_k^2}{T-k}
$$
*Ljung-Box statistic: a weighted sum of the first l squared autocorrelations of the residuals. Large values mean the residuals still contain autocorrelation the model has not used.*

> **key:** The ACF shows what is still predictable. Slow decay means difference first; spikes at multiples of m mean a season; a clean ACF of the residuals (and a large Ljung-Box p-value) means the model has used the information it can see.

**Quiz:** The ACF of a monthly series starts at 0.95 and falls slowly, still at 0.6 by lag 10. What should you do before fitting a model that assumes a stationary series, such as an autoregression on its lags?
A. Nothing, a high ACF means the series is easy to forecast
B. Difference it, and confirm with a KPSS test, because slow decay signals a trend or other non-stationarity
C. Take logarithms, because slow decay means the variance is growing
D. Remove the first 10 observations, which are dominating the correlation

*Answer:* B. Difference it, and confirm with a KPSS test, because slow decay signals a trend or other non-stationarity. FPP3: the ACF of a stationary series drops to zero quickly, while non-stationary data give a slowly decaying ACF with a large positive r_1. Differencing (checked with KPSS, whose null is stationarity) addresses it. Logs stabilize variance, which is a different problem.

**Quiz:** A once-differenced series has an ACF that decays gradually and PACF spikes at lags 1 and 2 only. Which model fits? (MA(q) regresses on the last q one-step errors; ARIMA(p,d,q) is AR(p) plus MA(q) on data differenced d times, lesson 7.)
A. MA(2) on the differenced data
B. White noise
C. A seasonal model with period 2
D. AR(2) on the differenced data, that is ARIMA(2,1,0)

*Answer:* D. AR(2) on the differenced data, that is ARIMA(2,1,0). FPP3: an AR(p) pattern is a decaying ACF with the last significant PACF spike at lag p. An MA(q) pattern is the reverse: the last significant ACF spike at lag q with a decaying PACF. One difference was taken, so d = 1.

## Lesson 4: Naive, seasonal naive and simple exponential smoothing

Every forecasting project starts with **benchmark methods** that need no fitting. FPP3 defines them precisely. The notation $\hat y_{T+h|T}$ reads: the forecast of $y_{T+h}$ made with data up to $T$.

- **Naive**: every future value equals the last observation, $\hat y_{T+h|T} = y_T$. It is optimal when the data follow a random walk (lesson 3), because then the last value is the best guess for every future one. It works remarkably well for many economic and financial series.
- **Seasonal naive**: every future value equals the last observed value from the same season, for example next March equals last March.

$$
\hat y_{T+h|T} = y_{T+h-m(k+1)}, \quad k = \left\lfloor \frac{h-1}{m} \right\rfloor
$$
*Seasonal naive: copy the value from the same season of the last observed year. k counts the complete years in the horizon before $T+h$. With $m = 12$ and $h \le 12$, $k = 0$, so the forecast for month $T+h$ is simply $y_{T+h-12}$.*

**Animation: Test year: actual values vs two baselines**
1. The 12 test months we try to forecast from the origin at month 36 (December of year 3, value 145).
2. Naive: all 12 forecasts equal 145, the last value. Errors range from 2 in February to 73 in July because the naive method ignores both the summer peak and the upward trend. MAE = 455 / 12 = 37.92.
3. Seasonal naive: copy year 3 month by month. The shape now matches, and every error is between 19 and 30. MAE = 291 / 12 = 24.25.
4. All seasonal naive errors are positive: the forecasts are about a year of trend (12 x 2 = 24) too low. Seasonal naive captures the season but not the growth, which is its systematic bias here.

**Simple exponential smoothing** (SES) sits between two extremes: the naive method puts all weight on the last observation, while the **mean method** forecasts every future value as the average of all past observations, so it weights all history equally. SES uses a weighted average where weights decay geometrically with age, controlled by a **smoothing parameter** $0 \le \alpha \le 1$. FPP3 writes it in **component form**, as an update rule for each internal quantity the method tracks, called a state. SES keeps just one state, the **level** $\ell_t$, its current estimate of the series' underlying value.

$$
\hat y_{t+h|t} = \ell_t, \qquad \ell_t = \alpha y_t + (1-\alpha)\,\ell_{t-1}
$$
*In words: the forecast is the latest level, and the new level is alpha times the new observation plus 1 minus alpha times the old level. Unrolled, the weight on $y_{T-j}$ is $\alpha(1-\alpha)^j$.*

Each month the level moves a fraction $\alpha$ of the way toward the new observation. To see the weights, substitute the same rule for $\ell_{T-1}$, then for $\ell_{T-2}$: $\ell_T$ becomes $\alpha y_T$, plus $\alpha(1-\alpha) y_{T-1}$, plus $\alpha(1-\alpha)^2 y_{T-2}$, and so on. Each month further back multiplies the weight by $1-\alpha$, so an observation $j$ months old gets $\alpha(1-\alpha)^j$. Shrinking by a constant factor is exponential (geometric) decay, which gives the method its name. The leftover weight, $1-\alpha$ raised to the power $T$, stays on the starting level $\ell_0$, the value the level holds before the first observation.

**Animation: SES weight on an observation j months old**
1. alpha = 0.2: the newest value gets 0.2, then 0.16, 0.128, 0.102... Weight spreads over many months, so the level is smooth and slow to react.
2. alpha = 0.5: weights halve each month (0.5, 0.25, 0.125). The last 3 months carry 87.5 percent of the total weight.
3. alpha = 0.9: 0.9 on the last value, 0.09 on the one before, then almost nothing. SES has become nearly the naive method. Drag the slider to explore.

**Animation: SES by hand on the first 5 months, alpha = 0.3**
1. Start with level = 81 (a common simple choice; statsmodels can also estimate l0).
2. Month 1: forecast 81, actual 81, error 0, level stays 81.
3. Month 2: forecast 81, actual 75, error -6. Level moves 30 percent of the way: 0.3 x 75 + 0.7 x 81 = 79.2.
4. Month 3: forecast 79.2, actual 96, error 16.8, new level 84.24.
5. Months 4 and 5: errors 17.76 and 25.43, all positive. The level lags behind a rising series, which is what a model with no trend term does.

Like regression, $\alpha$ (and $\ell_0$) can be chosen by minimizing the **in-sample** (measured on the same training data used to fit) sum of squared one-step errors, $\text{SSE} = \sum_t (y_t - \hat y_{t|t-1})^2$. In statsmodels this is `SimpleExpSmoothing(y).fit()`, or `fit(smoothing_level=0.3)` to fix the value.

**Animation: Choosing alpha on the 36 training months (l0 = 81)**
1. In-sample one-step SSE (in thousands) for alpha 0.1, 0.2, 0.3, 0.5, 0.7, 0.9 and 1.0: 28.1, 18.4, 15.0, 10.6, 7.7, 6.1, 5.7. A grid search over 0.01 to 1.00 picks alpha = 1.0, the naive method.
2. Test MAE over the 12-month horizon for the same alphas: 32.19, 26.06, 26.26, 30.53, 34.68, 37.21, 37.92. The alpha that best predicts one step ahead is the worst here.

**Predict:** Why does the SSE-optimal alpha on this series go all the way to 1?

*Answer:* With a strong trend and season, last month is the best single guess for this month, so one-step error falls as SES copies the last value more closely. SES has no trend or season term, so it cannot do better than chase the data. FPP3 notes its forecasts are flat ($\hat y_{T+h|T} = \ell_T$) and suitable only for series without trend or seasonality. A small alpha happened to help over 12 steps because averaging over a full year lands near the yearly mean, which is closer to next year's values than the December low of 145.

> **warn:** A parameter fitted to minimize one-step in-sample error is not automatically good at the horizon you care about. Always evaluate at the real horizon on data the fit never saw.

**Quiz:** On the test year, seasonal naive has MAE 24.25 and naive has MAE 37.92. What would most directly remove seasonal naive's remaining error on this series?
A. Use a smaller alpha
B. Switch from MAE to RMSE
C. Use only the last 12 months of training data
D. Add a trend term, since all its errors are positive by roughly one year of growth

*Answer:* D. Add a trend term, since all its errors are positive by roughly one year of growth. Every seasonal naive error is positive, between 19 and 30, close to 12 months x 2 per month = 24. That is a systematic bias from ignoring the trend. A method with both trend and season terms (Holt-Winters, next lesson) addresses it. Changing the metric changes the score, not the forecast.

## Lesson 5: Holt-Winters: smoothing with trend and season

Exponential smoothing was proposed in the late 1950s (Brown 1959, Holt 1957, Winters 1960). Holt extended SES with a **trend** state $b_t$ (the slope), and Holt and Winters extended that with a **seasonal** state $s_t$. The resulting **Holt-Winters additive method** has three smoothing equations with smoothing parameters $\alpha$ for the level, $\beta^*$ for the slope and $\gamma$ for the season, each between 0 and 1. The star on beta follows FPP3, which keeps plain beta for a rescaled version, alpha times beta star, used in the ETS models of lesson 6. Each update is a weighted average between a new estimate and the old one, exactly like SES.

$$
\begin{aligned}\hat y_{t+h|t} &= \ell_t + h b_t + s_{t+h-m(k+1)} \\ \ell_t &= \alpha(y_t - s_{t-m}) + (1-\alpha)(\ell_{t-1} + b_{t-1}) \\ b_t &= \beta^*(\ell_t - \ell_{t-1}) + (1-\beta^*) b_{t-1} \\ s_t &= \gamma(y_t - \ell_{t-1} - b_{t-1}) + (1-\gamma) s_{t-m}\end{aligned}
$$
*Holt-Winters additive method (FPP3 section 8.3). The level update uses the seasonally adjusted observation; the season update compares the observation with the level plus trend.*

Read each line as a smoothing step. The level blends the deseasonalized observation with where last period's level and slope pointed. The slope blends the newest level change with the old slope. The seasonal index for this month blends this year's deviation with last year's index. The forecast adds the level, $h$ steps of slope, and the most recent index for the target month. Use the **additive** form when seasonal swings stay roughly constant, and the **multiplicative** form when they grow with the level.

**Animation: Holt-Winters additive vs seasonal naive on the test year**
1. Seasonal naive, from the previous lesson: correct shape, every month about 24 too low. MAE 24.25.
2. Holt-Winters additive (alpha 0.7, beta* 0, gamma 0.55): the slope lifts every month, and the July forecast is 206.1 vs actual 218. MAE drops to 7.49.
3. Simplified model: initial states from the first two years, parameters from a 0.05-step grid on one-step SSE, without FPP3's usual limit gamma at most 1 - alpha. statsmodels also estimates initial states, so its parameters and MAE differ.

The caption above calls this a simplified model; here is exactly what was simplified. The method needs starting values for the level, the slope and all 12 seasonal indices before the first update. This version takes them from the data by hand: the level and seasonal indices from year 1, the slope from the gap between the year 1 and year 2 means. It then runs the three update equations over months 13 to 36 and keeps the parameter triple (here alpha 0.7, beta* 0, gamma 0.55) with the smallest sum of squared one-step errors, 1302.9. statsmodels and FPP3 instead estimate the initial states together with the parameters, which lesson 6 shows gives a better fit on this series.

**Animation: How the simplified Holt-Winters starts and takes its first steps**
1. Year 1 sets the starting states. The level is the mean of months 1 to 12, 110.25.
2. The slope is (year 2 mean - year 1 mean) / 12 = (134.0 - 110.25) / 12 = 1.98 per month. With beta* = 0 it never changes again.
3. Seasonal indices: each year-1 value minus 110.25. January -29.25, February -35.25, July 28.75. Crude, because they still contain half a year of trend, but the smoothing corrects them.
4. Month 13 (January, year 2): forecast 110.25 + 1.98 - 29.25 = 82.98. Actual 101, error 18.0: the starting level lags the series by about half a year of trend.
5. Updates with alpha 0.7, gamma 0.55: level 0.7 x (101 + 29.25) + 0.3 x 112.23 = 124.84; January index 0.55 x (101 - 112.23) + 0.45 x (-29.25) = -19.34.
6. Month 14: forecast 124.84 + 1.98 - 35.25 = 91.57, actual 103, error 11.43. The recursion runs to month 36; a grid over 0, 0.05, ..., 1 for each parameter picks the triple with the lowest one-step SSE.

```
from statsmodels.tsa.holtwinters import ExponentialSmoothing

# y: pandas Series of the 36 training months
fit = ExponentialSmoothing(
    y, trend="add", seasonal="add", seasonal_periods=12
).fit()                      # estimates alpha, beta, gamma and initial states
print(fit.params["smoothing_level"])
forecast = fit.forecast(12)  # months 37 to 48
```
*Holt-Winters in statsmodels. trend and seasonal accept "add" or "mul"; damped_trend=True damps the slope: by step h the slope has been added with weights phi, phi squared, and so on up to phi to the power h, where phi, the damping factor, is below 1, so long-range forecasts level off. See lesson 6.*

**Predict:** The fitted Holt-Winters model chose beta* = 0. Does that mean the model has no trend?

*Answer:* No. $\beta^*$ = 0 means the slope is never updated after initialization, so the model keeps a fixed slope, here the initial estimate (year 2 mean minus year 1 mean) / 12 = 1.98 per month. Because the true trend in this series really is constant (2 per month), never changing the slope is a sensible choice. A nonzero $\beta^*$ lets the slope drift when growth speeds up or slows down.

**Quiz:** A product's monthly seasonal swing is about 10 units when sales are 100, and about 50 units when sales are 500. Which Holt-Winters variant fits best?
A. Additive seasonality
B. No seasonal component, with a damped trend
C. Multiplicative seasonality
D. Seasonal naive with a 6-month period

*Answer:* C. Multiplicative seasonality. The seasonal swing scales with the level (10 percent of sales), which is the case FPP3 gives for the multiplicative method. Additive seasonality assumes a constant swing in absolute units.

**Quiz:** In the simplified Holt-Winters above, the month-13 forecast misses by +18 even though the slope is right. Why?
A. Alpha 0.7 is too large
B. The starting level 110.25 is the year 1 mean, centered around month 6.5, so it sits about six months of trend below where the series is at month 12
C. The seasonal indices sum to more than zero
D. Holt-Winters cannot forecast January

*Answer:* B. The starting level 110.25 is the year 1 mean, centered around month 6.5, so it sits about six months of trend below where the series is at month 12. The mean of months 1 to 12 describes the middle of year 1, not its end. At 2 per month, being about 6 months behind is about 12 too low, and the seasonal indices from raw year-1 values add their own offset. The large first errors pull the level up quickly because alpha is high. Estimating the initial states, as statsmodels does, avoids this.

## Lesson 6: ETS models: damped trend, likelihood and choosing a model by AICc

Holt's method adds the same slope $b$ every step forever: with $b = 2$ the forecast 12 months out is 24 above the level, and 120 months out it is 240 above. FPP3 (section 8.2) notes that such constant trends tend to over-forecast, especially at long horizons. Gardner and McKenzie (1985) added a **damping parameter** $0 < \phi < 1$ that shrinks each future slope step by a factor $\phi$. FPP3 calls methods with a damped trend very successful and arguably the most popular individual methods when forecasts are needed automatically for many series; damped exponential smoothing is also one of the three members of the M4 combination benchmark (lesson 11).

$$
\begin{aligned}\hat y_{t+h|t} &= \ell_t + (\phi + \phi^2 + \dots + \phi^h)\, b_t \\ \ell_t &= \alpha y_t + (1-\alpha)(\ell_{t-1} + \phi b_{t-1}) \\ b_t &= \beta^*(\ell_t - \ell_{t-1}) + (1-\beta^*)\,\phi b_{t-1}\end{aligned}
$$
*Damped trend method (FPP3 8.2). With phi = 1 it is Holt's linear method. For 0 < phi < 1 the forecasts converge to l_T + phi b_T / (1 - phi): trended in the short run, flat in the long run.*

**Animation: Trend added to the level after h steps, slope b = 2**
1. phi = 0.9: after 12 months the damped trend has added 2 x 6.46 = 12.9 instead of Holt's 24, and it can never exceed 2 x 0.9 / 0.1 = 18.
2. phi = 0.98, the top of FPP3's usual range: close to Holt for a year (12 steps add 21.1), still flattening later. Values near 1 are hard to tell apart from no damping.
3. phi = 0.8, the bottom of the range: 12 steps add only 7.45 and the limit is 8. FPP3 says phi is rarely below 0.8 because damping is very strong there, so it restricts phi to 0.8 to 0.98.

So far exponential smoothing has been a set of update rules that produce point forecasts. FPP3 (section 8.5) turns each method into a **statistical model**, a random process that could have generated the data, so it also gives a full forecast distribution. Write SES with its one-step error: $y_t = \ell_{t-1} + \varepsilon_t$ and $\ell_t = \ell_{t-1} + \alpha\varepsilon_t$, and assume the errors $\varepsilon_t$ are independent normal with mean 0 and variance $\sigma^2$. The first line is the **measurement equation** (how observations relate to the hidden state), the second the **state equation** (how the state moves). Because one error drives both, this is called an **innovations state space model**.

$$
\begin{aligned} y_t &= \ell_{t-1} + \varepsilon_t \\ \ell_t &= \ell_{t-1} + \alpha\,\varepsilon_t, \qquad \varepsilon_t \sim \text{NID}(0, \sigma^2)\end{aligned}
$$
*ETS(A,N,N), the model behind SES. NID means normally and independently distributed. With alpha = 1 it becomes the random walk y_t = y_(t-1) + e_t, whose forecasts are the naive method.*

Each model is labelled ETS(Error, Trend, Seasonal). Error is A (additive) or M (multiplicative, errors proportional to the level); Trend is N (none), A or Ad (additive damped); Seasonal is N, A or M. SES is ETS(A,N,N), Holt-Winters additive with additive errors is ETS(A,A,A). The point forecasts of an A and an M error model are identical for the same parameters; only their intervals differ.

FPP3 sets aside some combinations. ETS(A,N,M), ETS(A,A,M) and ETS(A,Ad,M) can divide by values close to zero and are normally not considered. Multiplicative-error models are numerically unstable when the data contain zeros or negative values, so for such series only the six fully additive models are used.

A model with a distribution has a **likelihood**: the probability (density) of the observed data under given parameter values. **Maximum likelihood estimation** (MLE) picks the parameters and initial states that make the data most probable. For additive-error ETS models with normal errors, maximizing the likelihood gives the same estimates as minimizing the sum of squared errors; for multiplicative errors the results differ.

The likelihood also lets us compare different models with **Akaike's Information Criterion**, $\text{AIC} = -2\log L + 2k$, where $L$ is the maximized likelihood and $k$ counts every estimated parameter and initial state, including the residual variance. The second term is a penalty for flexibility. FPP3 prefers the small-sample correction **AICc**; lower is better.

$$
\text{AIC}_c = \text{AIC} + \frac{2k(k+1)}{T-k-1}
$$
*AICc (FPP3 8.6). With T = 36 months and k = 18, as in ETS(A,A,A) with 12 seasonal states, the correction is 2 x 18 x 19 / 17 = 40.2, a heavy price for each extra parameter on a short series.*

```
import numpy as np, pandas as pd
from statsmodels.tsa.exponential_smoothing.ets import ETSModel
y = pd.Series([81, 75, 96, 102, 115, 134, 139, 140, 122, 122, 104, 93,
               101, 103, 120, 127, 141, 151, 170, 165, 146, 139, 128, 117,
               130, 121, 141, 150, 170, 176, 190, 189, 172, 170, 150, 145],
              index=pd.date_range("2001-01", periods=36, freq="MS"), dtype=float)
specs = {"ANN": {}, "AAN": dict(trend="add"),
         "AAdN": dict(trend="add", damped_trend=True),
         "AAA": dict(trend="add", seasonal="add", seasonal_periods=12),
         "AAdA": dict(trend="add", damped_trend=True, seasonal="add", seasonal_periods=12)}
for name, kw in specs.items():
    fit = ETSModel(y, error="add", **kw).fit(disp=False, maxiter=2000)
    print(name, round(fit.aicc, 2))
# output:
# ANN 290.99
# AAN 293.46
# AAdN 291.95
# AAA 233.64
# AAdA 260.62
```
*statsmodels ETSModel fits by maximum likelihood, estimating initial states too. In statsmodels the damping parameter's upper bound stopped ETS(A,Ad,A) at phi = 0.98.*

**Animation: Five ETS models on the 36 training months**
1. AICc, lower is better: 290.99, 293.46, 291.95, 233.64, 260.62. The two seasonal models win by about 30 to 60 points despite carrying 12 to 16 more parameters and states.
2. Test-year MASE (test MAE / 24.21, seasonal naive's training MAE; lesson 8): 1.566, 4.270, 2.701, 0.131, 0.244. Here AICc, from training data only, picked the test-year winner: one short series, not a rule.

**Predict:** ETS(A,A,N), Holt's trend with no season, scores MASE 4.27 on the test year, far worse than the no-trend ETS(A,N,N) at 1.566. What do you expect its 12 forecasts to look like?

*Answer:* They fall steeply: 132.9, 123.2, 113.5 and on down to 26.2 in December. Its level parameter is alpha = 0.73 and its slope parameter $\beta^*$ is 1 (statsmodels reports $\beta = \alpha \beta^*$ = 0.73), so the slope is reset to each month's level change, and the training data end with the autumn decline (172, 170, 150, 145). Without a seasonal state, the seasonal fall is mistaken for a trend and extrapolated for a year. A model that cannot represent the season does not just miss it; it can turn it into a wrong trend.

ETS(A,A,A) chose $\alpha = \beta = \gamma = 0$: the level, slope and seasonal states never update, so it is a fixed line plus a fixed seasonal pattern, which is exactly how the toy series was generated. Its MASE of 0.131 beats the hand-initialized Holt-Winters of lesson 5 (MAE 7.49, MASE 0.310) with the same equations: the difference is that maximum likelihood estimated the 14 initial states instead of taking them from year 1. Real series rarely have a perfectly fixed pattern, which is why smoothing parameters are usually above 0.

When the seasonal swings grow with the level, a **transformation** can make them roughly constant first. FPP3 (section 3.1) uses the Box-Cox family below, which includes the natural logarithm ($\lambda = 0$) and power transformations. A good $\lambda$ makes the seasonal variation about the same size across the whole series. You forecast the transformed series $w_t$ and back-transform the forecasts. Our toy series has a constant seasonal swing, so it needs none.

$$
w_t = \begin{cases} \log(y_t) & \lambda = 0 \\ (\text{sign}(y_t)\,|y_t|^{\lambda} - 1)/\lambda & \text{otherwise} \end{cases}
$$
*Box-Cox transformation as modified by Bickel and Doksum (FPP3 3.1). With lambda = 1 the series is only shifted down by 1, so its shape does not change.*

> **warn:** A back-transformed point forecast is usually the median of the forecast distribution, not its mean (FPP3 5.6). Medians do not add up across regions or products. For the log transform the mean is about $\exp(\hat w)(1 + \sigma_h^2/2)$, where $\sigma_h^2$ is the forecast variance on the log scale: the wider the uncertainty, the larger this bias adjustment.

> **key:** ETS models are exponential smoothing methods with an error distribution. The distribution gives a likelihood, the likelihood gives parameter estimates and AICc, and AICc lets you choose among trend, damping and season options on training data alone.

**Quiz:** A product's weekly sales contain many zero weeks. Following FPP3, which ETS models should automatic selection consider?
A. All 18 combinations of error, trend and season
B. Only the multiplicative-error models, since sales cannot be negative
C. Only the six fully additive models, because multiplicative-error models are unstable when the data contain zeros
D. Only ETS(M,N,N)

*Answer:* C. Only the six fully additive models, because multiplicative-error models are unstable when the data contain zeros. FPP3: models with multiplicative errors are useful for strictly positive data but numerically unstable with zeros or negative values, so they are not considered for such a series. That leaves the six fully additive models (error A; trend N, A or Ad; season N or A).

**Quiz:** A damped-trend model has slope 2 and phi = 0.9. Roughly how far above the current level do its forecasts settle at very long horizons?
A. About 18, since phi b / (1 - phi) = 1.8 / 0.1
B. About 2, one slope step
C. About 24, one year of slope
D. They never settle; the trend keeps growing

*Answer:* A. About 18, since phi b / (1 - phi) = 1.8 / 0.1. The damped trend adds b (phi + phi^2 + ...), a geometric series whose sum is phi / (1 - phi) = 9 for phi = 0.9, so the forecasts converge to the level plus 18. FPP3 gives the limit l_T + phi b_T / (1 - phi).

## Lesson 7: ARIMA end to end: identify, fit, check, forecast

ETS describes a series by its level, slope and season. ARIMA describes it by its autocorrelation: how each (differenced) value relates to past values and past errors. Two tiny examples show the building blocks. An AR(1) (lesson 3) with mean 50 and $\phi_1 = 0.7$ whose last value is 60 forecasts $50 + 0.7^h \times 10$: 57, 54.9, 53.43, decaying back to the mean. An MA(1), $y_t = 50 + \varepsilon_t + 0.8\,\varepsilon_{t-1}$, whose last residual was 5, forecasts $50 + 0.8 \times 5 = 54$ one step ahead and then 50 forever: an MA($q$) model has no memory beyond $q$ steps, because future errors are forecast as zero.

**Animation: AR(1) forecasts decay to the mean; MA(1) forecasts stop after one step**
1. phi_1 = 0.7: 57, 54.9, 53.43 and on toward 50. The points show the MA(1): 54 at h = 1, then exactly the mean.
2. phi_1 = 0.95: the pull toward the mean is slow, so the forecast still sits 5.4 above it after 12 steps. As phi_1 approaches 1 the model approaches a random walk, which never returns.
3. phi_1 = 0.3: the forecast is back at the mean within a few steps. Stationary ARIMA forecasts always converge to the mean; only differencing makes them trend.

**ARIMA** is short for AutoRegressive Integrated Moving Average; each part of the name is explained below. Lesson 3 showed how differencing makes a series stationary. ARIMA models the differenced series with an **autoregression** (AR, a regression on its own lags) plus a **moving average** term (MA, a regression on past one-step errors $\varepsilon$, the part of each value that could not be predicted from the past; not the moving-average smoother of lesson 2). In the formula below, $c$ is a constant, $\phi_1$ to $\phi_p$ are the AR weights (a different $\phi$ from the damping parameter of lesson 6) and $\theta_1$ to $\theta_q$ are the MA weights. **Integrated** names the last step: forecasts of the differences are summed back up, the reverse of differencing, to give forecasts of the series itself.

$$
y'_t = c + \phi_1 y'_{t-1} + \dots + \phi_p y'_{t-p} + \theta_1 \varepsilon_{t-1} + \dots + \theta_q \varepsilon_{t-q} + \varepsilon_t
$$
*In words: the differenced value is a constant plus p weighted past differenced values, q weighted past errors and a new error. ARIMA(p, d, q): p AR lags, d rounds of differencing, q MA lags.*

Seasonal ARIMA adds the same three ingredients at the seasonal lag, written in uppercase: ARIMA$(p,d,q)(P,D,Q)_m$, where $D$ counts seasonal differences and $P$, $Q$ are AR and MA terms at lags $m, 2m, \dots$ (FPP3 9.9). The equation is easiest to write with the **backshift** operator $B$, which shifts back one step: $B y_t = y_{t-1}$, so $B^{12} y_t = y_{t-12}$ and $(1 - B^{12}) y_t$ is the seasonal difference. Seasonal factors multiply the non-seasonal ones.

$$
(1 - \Phi_1 B^{12})(1 - B^{12})\, y_t = c + \varepsilon_t
$$
*ARIMA(0,0,0)(1,1,0)12 with a constant: seasonally difference once (D = 1), then let each seasonal difference depend on the one 12 months earlier with weight Phi_1. This is the model we will end up choosing.*

How is the order chosen? FPP3's `ARIMA()` uses a variation of the **Hyndman-Khandakar** algorithm (2008): $D$ from the seasonal strength $F_S$ (one seasonal difference if $F_S \ge 0.64$), $d$ from repeated KPSS tests ($0 \le d \le 2$), then $p, q, P, Q$ by a stepwise search that moves to a neighboring order whenever it lowers the AICc. AICc can rank $p$ and $q$ but not $d$ or $D$: differencing changes the data the likelihood is computed on, so AICc values of models with different differencing are not comparable.

On our series lesson 3 already did the first two steps: $F_S = 0.99$, so $D = 1$, and KPSS on the seasonal differences gives $p \ge 0.1$, so $d = 0$. Their ACF has no spike outside $\pm 0.40$. We fit candidates by maximum likelihood on the 24 seasonal differences.

**Animation: Candidate models with d = 0, D = 1 and a constant**
1. AICc on the 24 seasonal differences: 138.33, 139.34, 138.01, 135.04, 134.47. The two models with a seasonal term are lowest.
2. The seasonal MA model estimated Theta_1 = -0.999. At -1 the model is not invertible: its errors cannot be rebuilt from past data. FPP3's ARIMA() never returns a fit that close to non-invertible (next block), so it is rejected; ARIMA(0,0,0)(1,1,0)12 wins.
3. Test-year MASE: 0.134, 0.136, 0.141, 0.131, 0.114. All five are far better than the hand-initialized Holt-Winters of lesson 5 (0.310), because seasonal differencing plus a constant captures a fixed season and fixed trend.

Why did the seasonal MA hit $-1$? Because we know how the series was made: $y_t = 98 + 2t + S_{\text{month}} + e_t$. Its seasonal difference is $y_t - y_{t-12} = 24 + e_t - e_{t-12}$, an MA term at lag 12 with coefficient exactly $-1$. FPP3's invertibility condition is that the roots of the MA polynomial, here the $z$ with $1 + \Theta_1 z^{12} = 0$, lie outside the **unit circle** $|z| = 1$, which holds exactly when $|\Theta_1| < 1$; $\Theta_1 = -1$ puts them on it. Such a unit MA root after differencing is the signature of a pattern that is fixed rather than evolving: the seasonal difference removed it, then the model tried to add it back. The chosen model has $c = 39.85$, $\Phi_1 = -0.646$ and residual variance 8.98.

**Check**: Ljung-Box on its residuals with $\ell = 4$ (at most $T/5$) and $K = 1$ parameter gives $Q^* = 6.26$, p-value 0.0996. No evidence of leftover autocorrelation at the 5 percent level, so it passes FPP3's residual check.

**Animation: The Integrated step: from forecast differences back to forecasts**
1. The model forecasts the seasonal differences, not the series. Last year's values are the starting point.
2. Forecast differences: 21.11, 28.22, 26.28 and so on, each 39.85 - 0.646 x (the observed difference 12 months earlier). Their average is close to 24, one year of trend.
3. Undo the difference: forecast = last year's value + forecast difference. January 130 + 21.11 = 151.1, February 121 + 28.22 = 149.2, March 141 + 26.28 = 167.3. Test MAE 2.76, MASE 0.114.

```
import numpy as np
from statsmodels.tsa.arima.model import ARIMA
y = np.array([81, 75, 96, 102, 115, 134, 139, 140, 122, 122, 104, 93,
              101, 103, 120, 127, 141, 151, 170, 165, 146, 139, 128, 117,
              130, 121, 141, 150, 170, 176, 190, 189, 172, 170, 150, 145], float)
# ARIMA(0,0,0)(1,1,0)12; with D = 1, trend="t" is the constant of the differenced model
fit = ARIMA(y, order=(0, 0, 0), seasonal_order=(1, 1, 0, 12), trend="t").fit()
print(fit.params.round(3))
print(fit.forecast(12)[:3].round(1))
# output:
# [ 2.017 -0.646  8.979]
# [151.1 149.2 167.3]
```
*statsmodels fits the same model on the original series. Its trend coefficient is the drift per month: the mean seasonal difference c / (1 - Phi_1) = 39.85 / 1.646 = 24.21, divided by 12, is 2.017. The forecasts match the hand calculation above.*

What about the classic ARIMA$(0,1,1)(0,1,1)_{12}$, with one first and one seasonal difference? On our data both of its MA coefficients go to the boundary ($\theta_1 = -1.000$, $\Theta_1 = -0.999$), its forecasts (152.4, 148.1, 167.4, ...) coincide with ETS(A,A,A)'s from lesson 6, and its MASE is 0.131. Its AICc (134.49) cannot be compared with the models above, since it differences the data one more time. KPSS said that extra difference was not needed, and the unit MA root confirms it.

The two families overlap. FPP3 lists exact equivalences: the naive method is ARIMA(0,1,0), and SES with additive errors is ARIMA(0,1,1) with $\theta_1 = \alpha - 1$. FPP3 calls it a myth that ARIMA is more general: linear exponential smoothing models are special cases of ARIMA, but nonlinear (multiplicative) exponential smoothing models have no ARIMA counterpart, and some ARIMA models have no smoothing counterpart. In Python, `statsmodels.tsa.arima.model.ARIMA(y, order=(p, d, q), seasonal_order=(P, D, Q, m))` fits one.

Where does $\theta_1 = \alpha - 1$ come from? Start from ETS(A,N,N) of lesson 6: $y_t = \ell_{t-1} + \varepsilon_t$ and $\ell_t = \ell_{t-1} + \alpha\varepsilon_t$. Subtract $y_{t-1} = \ell_{t-2} + \varepsilon_{t-1}$ from $y_t$: the difference is $\ell_{t-1} - \ell_{t-2} + \varepsilon_t - \varepsilon_{t-1}$, and $\ell_{t-1} - \ell_{t-2} = \alpha\varepsilon_{t-1}$. So $y_t - y_{t-1} = \varepsilon_t + (\alpha - 1)\varepsilon_{t-1}$: one difference ($d = 1$), no AR term and one MA term with weight $\alpha - 1$, which is ARIMA(0,1,1).

**Predict:** You fit ARIMA(1,1,0) and ARIMA(1,0,0) to the same series and the first has a much lower AICc. Can you conclude that one difference is better?

*Answer:* No. FPP3: information criteria are not a good guide to the order of differencing, because differencing changes the data on which the likelihood is computed, so AIC values between models with different d are not comparable. Choose d with unit-root tests (KPSS) and plots first, then use AICc to choose p and q among models with the same differencing, and check the residuals.

**Quiz:** Which statement about ARIMA and exponential smoothing is correct according to FPP3?
A. SES is equivalent to ARIMA(0,1,1), but multiplicative exponential smoothing models have no ARIMA equivalent
B. ARIMA strictly contains every exponential smoothing model
C. ARIMA cannot model seasonality
D. Exponential smoothing models are all stationary

*Answer:* A. SES is equivalent to ARIMA(0,1,1), but multiplicative exponential smoothing models have no ARIMA equivalent. Linear (additive) ETS models map to ARIMA forms, for example ETS(A,N,N) to ARIMA(0,1,1). Nonlinear ETS models have no ARIMA counterpart, and all ETS models are nonstationary while some ARIMA models are stationary. Seasonal ARIMA handles seasonality with seasonal lags and differencing.

**Quiz:** After seasonal differencing, a fitted seasonal MA coefficient comes out at -0.999. What does that most likely tell you?
A. The model fits perfectly and should be used as is
B. The seasonal pattern is close to fixed, so the seasonal difference over-differenced it; a model with a deterministic season (or fewer differences) fits the data better
C. The series needs a second seasonal difference
D. MA coefficients near -1 mean the series is white noise

*Answer:* B. The seasonal pattern is close to fixed, so the seasonal difference over-differenced it; a model with a deterministic season (or fewer differences) fits the data better. Differencing a fixed pattern y = trend + fixed season + noise gives 24 + e_t - e_(t-12): an MA root exactly on the unit circle. FPP3 rejects such non-invertible fits. The fix is fewer differences or a model with a fixed season, for example ETS with gamma = 0 or a regression on season dummies.

## Lesson 8: Honest evaluation: error metrics, MASE and rolling origins

A forecast **error** is $e_{T+h} = y_{T+h} - \hat y_{T+h|T}$, computed on test data. It differs from a **residual**, which is a one-step error on the training data. Four common summaries (FPP3 section 5.8):

- **MAE** (mean absolute error), the mean of the absolute errors $|e_t|$: in the units of the data. Minimizing it leads to forecasts of the median, because raising a forecast adds error for every value below it and removes error for every value above it, which balances when half the values lie on each side.
- **RMSE**, $\sqrt{\text{mean}(e_t^2)}$: also in data units, punishes large errors more, and leads to forecasts of the mean, where the slope of the squared error, twice the sum of forecast minus value, is zero.
- **MAPE** (mean absolute percentage error), mean of $|100\, e_t / y_t|$: unit free, but with pitfalls.
- **MASE** (mean absolute scaled error): errors scaled by a naive benchmark's in-sample error.

**Animation: Test-year accuracy of five forecasts**
1. MAE: 37.92, 24.25, 37.92, 26.26, 7.49. SES with its fitted alpha = 1 is identical to naive.
2. RMSE: 42.96, 24.51, 42.96, 31.12, 8.57. Naive's RMSE is far above its MAE because its errors are uneven (2 to 73). Seasonal naive's errors are nearly constant, so its RMSE is close to its MAE.
3. MAPE in percent: 19.72, 13.49, 19.72, 13.58, 4.12. Same ranking here, but percentages hide a trap shown below.
4. MASE: 1.566, 1.002, 1.566, 1.085, 0.310. Below 1 means better than the in-sample seasonal naive. Only Holt-Winters is clearly below 1.

**MAPE pitfalls**. It is infinite or undefined when any $y_t = 0$ and explodes when $y_t$ is near zero: actual 1, forecast 3 gives 200 percent. It assumes the unit has a meaningful zero, so it is meaningless for temperature in Celsius. And it penalizes over-forecasts more than under-forecasts, since an under-forecast can miss by at most 100 percent while an over-forecast has no limit: actual 50, forecast 100 is 100 percent, while actual 100, forecast 50 is 50 percent. The so-called symmetric MAPE (sMAPE) was meant to fix that imbalance by dividing by the average of actual and forecast instead of the actual alone: FPP3 defines it as the mean of $200\,|y_t - \hat y_t| / (y_t + \hat y_t)$: 200 times the absolute error, divided by actual plus forecast. With actual 50 and forecast 100 that gives 200 times 50 divided by 150, about 66.7 percent, and the swapped case gives the same. But when the actual is near zero the forecast usually is too, so it is still unstable near zero, and when actual plus forecast is negative it can even be negative; Hyndman and Koehler (2006) recommend not using it.

**MASE** (Hyndman and Koehler 2006) fixes the scale problem differently: divide each test error by the training-set MAE of a one-step benchmark. For seasonal data the benchmark is seasonal naive, so the scale $Q$ is the average of $|y_t - y_{t-m}|$ over the training data.

$$
q_j = \frac{e_j}{\frac{1}{T-m}\sum_{t=m+1}^{T} |y_t - y_{t-m}|}, \qquad \text{MASE} = \text{mean}(|q_j|)
$$
*In words: divide each test error by the average absolute seasonal difference over the T minus m training months that have one; MASE is the mean of the absolute scaled errors. With $m = 1$ the denominator is the naive one-step MAE, used for nonseasonal series.*

**Animation: MASE by hand: the scale from 24 seasonal differences**
1. T = 36 and m = 12, so there are 36 - 12 = 24 seasonal differences in the training data. Year 2 vs year 1 sums to 285; year 3 vs year 2 sums to 296.
2. Scale Q = (285 + 296) / 24 = 581 / 24 = 24.21. On average, last year's same month missed by 24.21 inside the training data.
3. Seasonal naive test errors sum to 291, so MAE = 24.25 and MASE = 24.25 / 24.21 = 1.002: as good out of sample as it was in sample.
4. The same scale serves every method: naive MASE = 37.92 / 24.21 = 1.566, Holt-Winters MASE = 7.49 / 24.21 = 0.310. Because Q is in the same units as the errors, MASE is unit free and compares across series.

One test year is one sample. **Time series cross-validation**, also called **rolling-origin evaluation**, repeats the forecast from several origins. Each round of fitting, forecasting and scoring is called a **fold**. Each training set contains only data before its test window, and successive training sets grow (scikit-learn's `TimeSeriesSplit` produces the same pattern: each training set is a superset of the previous one). Below, origins are months 24, 30, 36 and 42, each with a 6-month horizon, and every model is refitted at each origin.

**Animation: Rolling-origin evaluation: 4 origins, horizon 6**
1. Fold 1: train on months 1 to 24, forecast months 25 to 30.
2. Fold 2: the origin moves to month 30. The training window grows; months 25 to 30, the previous test window, are now training data.
3. Folds 3 and 4 complete the pattern. Every test window lies strictly after its training data, and together they cover months 25 to 48.

**Animation: MASE per origin (horizon 6), each fold scaled by its own training data**
1. Origin 24 (Dec): naive 1.305, seasonal naive 1.018, Holt-Winters 0.689.
2. Origin 30 (Jun): naive 0.656 beats seasonal naive 1.053. From June the next 6 months start high and fall, so holding June's value is a lucky fit this time.
3. Origin 36 (Dec): naive 1.122, seasonal naive 0.998, Holt-Winters 0.402.
4. Origin 42 (Jun): naive 0.606 again beats seasonal naive 1.006.
5. Average over 4 origins: naive 0.922, seasonal naive 1.019, Holt-Winters 0.438. The naive vs seasonal naive ranking depends on where the origin falls; only Holt-Winters wins at every origin.

The folds above use an **expanding window**: every training set starts at month 1. A **sliding window** instead keeps a fixed length, dropping the oldest data as the origin moves. Expanding windows use all the evidence and suit series whose behavior is stable. Sliding windows suit series with **structural change** (a new product, a pricing change, a pandemic), where old data describe a different process and would bias the fit. scikit-learn's `TimeSeriesSplit` gives an expanding window by default and a sliding one with `max_train_size`.

One more parameter matters when the horizon is longer than one step. `TimeSeriesSplit(gap=g)` removes $g$ samples from the end of each training set before the test set. Use it when features or labels near the boundary would only be known later, for example when lag features skip the most recent months, so a fold cannot use data the real forecast will not have.

**Animation: Expanding vs sliding training windows (24-month window)**
1. Origin 24: both windows are months 1 to 24, and both forecast months 25 to 30.
2. Origin 36: the expanding window now holds 36 months, while the sliding window has dropped months 1 to 12 and still holds 24.
3. Origin 42: the sliding window covers months 19 to 42. If the process changed at month 18, only the sliding window has forgotten the old regime.

> **key:** Report a forecast's accuracy as an average over many origins, at the horizon you will use in production, with a scaled metric such as MASE next to seasonal naive. A single train/test split can rank two methods either way by luck.

**Quiz:** Sales of a niche product are 0 in some weeks. A dashboard compares models by MAPE. What goes wrong, and what is a better choice?
A. Nothing, MAPE handles zeros by skipping them
B. MAPE becomes negative, so use sMAPE instead
C. MAPE overweights large values, so use RMSE on percentages
D. MAPE is undefined when actuals are 0 and explodes near 0, so use a scaled metric such as MASE

*Answer:* D. MAPE is undefined when actuals are 0 and explodes near 0, so use a scaled metric such as MASE. Percentage errors divide by $y_t$, so a zero actual makes the error infinite or undefined and small actuals dominate the average. MASE divides by the in-sample naive or seasonal naive MAE instead, which is nonzero unless the training series is constant (or, for the seasonal scale, repeats exactly every season). sMAPE is not recommended either.

**Quiz:** A model has MASE 0.8 on a monthly test set, scaled by the in-sample seasonal naive MAE. What does that mean?
A. Its errors are 20 percent smaller on average than the seasonal naive one-step errors measured on the training data
B. Its MAPE is 80 percent
C. It is correct 80 percent of the time
D. It is 0.8 units off on average

*Answer:* A. Its errors are 20 percent smaller on average than the seasonal naive one-step errors measured on the training data. MASE is the test MAE divided by the training MAE of seasonal naive one-step forecasts. Below 1 means smaller average errors than that benchmark achieved in sample; above 1 means larger.

## Lesson 9: Prediction intervals and probabilistic forecasts

A shop forecasts 150 umbrellas for next week. How many should it stock? If it wants to run out only one week in ten, it needs the value that demand stays below 90 percent of the time, the **0.9 quantile** of the forecast distribution, and a point forecast does not say what that is. FPP3 (section 5.5) puts it bluntly: point forecasts can be of almost no value without prediction intervals.

A **prediction interval** is a range expected to contain the future value with a stated probability. If the forecast distribution is normal with standard deviation $\hat\sigma_h$ at horizon $h$, the interval is $\hat y_{T+h|T} \pm c\,\hat\sigma_h$, where $c = 1.28$ for 80 percent and $c = 1.96$ for 95 percent.

For one step ahead, FPP3 estimates $\sigma$ from the residuals with the formula below, where $K$ is the number of estimated parameters and $M$ the number of residuals that cannot be computed (1 for naive, $m$ for seasonal naive). Further ahead the uncertainty usually grows. For the benchmark methods FPP3 derives $\hat\sigma_h$ exactly, assuming uncorrelated residuals: for naive $\hat\sigma\sqrt h$, because each step adds an independent random step of a random walk; for seasonal naive $\hat\sigma\sqrt{k+1}$, where $k$ counts the complete years before $T+h$, so within the first year the width stays constant.

$$
\hat\sigma = \sqrt{\frac{1}{T-K-M}\sum_{t=1}^{T} e_t^2}, \qquad \hat\sigma_h^{\text{naive}} = \hat\sigma\sqrt{h}, \qquad \hat\sigma_h^{\text{snaive}} = \hat\sigma\sqrt{k+1}
$$
*Residual standard deviation (FPP3 eq. 5.1) and two rows of FPP3 Table 5.2.*

**Animation: Half-width of 80 and 95 percent intervals on the test year**
1. Naive: 35 residuals give sigma = 12.72, so the 95 percent half-width grows from 24.9 at h = 1 to 86.3 at h = 12. It covers 11 of the 12 test months; the 80 percent interval covers 7.
2. Seasonal naive: 24 residuals give sigma = 24.52 and flat half-widths of 48.1 and 31.4 within the year. Both intervals cover all 12 test months. That looks like success; the next block shows why it is not.

The seasonal naive residuals are the 24 seasonal differences of lesson 3: all positive, mean 24.21. The formula above squares them without subtracting the mean, so $\hat\sigma = 24.52$ is almost all **bias**; their spread around their mean is only 4.01. The interval is centered about 24 too low and made wide enough by the bias to reach the actual values. FPP3's interval formulas assume residuals that are uncorrelated with mean zero (lesson 3's checks). When the mean is not zero, fix the forecasts first; FPP3 notes that adding the residual mean to the forecasts removes the bias.

A model gives intervals directly. ETS(A,A,A) from lesson 6, with $\alpha = \beta = \gamma = 0$, has $\hat\sigma_h = 2.15$ at every horizon, so its 80 and 95 percent intervals are its forecasts $\pm 2.76$ and $\pm 4.22$. On the test year only 4 of 12 months fall inside the 80 percent interval and 8 inside the 95 percent one. One year is a small sample, so repeat it over rolling origins (lesson 8): refit at each of the 19 origins from month 24 to 42 and forecast up to 6 months ahead, 114 forecasts in all.

**Animation: Empirical coverage vs the nominal level**
1. Test year (12 forecasts): seasonal naive covers 100 and 100 percent, ETS(A,A,A) 33 and 67 percent. Nominal levels are 80 and 95.
2. 19 rolling origins, 114 forecasts: seasonal naive 95.6 and 100 percent (too wide), ETS(A,A,A) 47.4 and 80.7 percent (too narrow). Neither interval means what its label says.

> **warn:** FPP3: model-based intervals tend to be too narrow, because only the variation in the errors is counted. The uncertainty in the estimated parameters and in the choice of model is ignored. ETS(A,A,A) estimated 18 parameters and initial states from 36 months, so it looks surer than it is. Measure coverage over rolling origins; do not trust the nominal level.

When residuals are not normal, FPP3 **bootstraps** them: simulate a future path by adding a randomly drawn past residual to each step, repeat thousands of times, and read the interval off the percentiles of the simulated values at each horizon. For seasonal naive a path is $y^*_{T+h} = y_{T+h-12} + e^*$. With 5000 paths the January 80 percent interval is [148, 159] and covers 11 of 12 test months; the 95 percent interval [147, 161] covers all 12. Because the resampled residuals average +24.2, the bootstrap carries the trend into the paths: the intervals are centered near 154, not 130. Resampling only assumes uncorrelated residuals with constant variance, and it reproduces whatever bias they contain.

How should a distribution be scored? For a quantile forecast $f_p$ with probability $p$, FPP3 (section 5.9) uses the **quantile score**, also called the **pinball loss**, below. It is an asymmetric absolute error: for $p = 0.9$, an actual above the forecast costs 9 times more than one below, which pushes the optimal forecast up to the 0.9 quantile. FPP3 includes a factor 2 so that $p = 0.5$ gives the absolute error; scikit-learn's `mean_pinball_loss` and the M5 competition omit it.

Worked example: ETS(A,A,A)'s 0.9 quantile for January is $152.42 + 2.76 = 155.18$ (2.76 is $1.28 \times 2.15$), and the actual is 156. The actual is above, so $Q = 2 \times 0.9 \times 0.82 = 1.48$ (0.74 without the 2).

$$
Q_{p,t} = \begin{cases} 2(1-p)\,(f_{p,t} - y_t) & \text{if } y_t < f_{p,t} \\ 2p\,(y_t - f_{p,t}) & \text{if } y_t \ge f_{p,t} \end{cases}
$$
*Quantile (pinball) score, FPP3 5.9. Low values mean a better estimate of that quantile.*

**Predict:** Over the test year, compare the average 0.9-quantile score of ETS(A,A,A) (sharp but too narrow) with seasonal naive (centered 24 too low, sigma 24.52). Which scores better at this one quantile?

*Answer:* Seasonal naive, 1.44 against 1.56. Its center is about 24 too low, but its 0.9 quantile is that center plus 1.28 x 24.52 = 31.4, which lands close to the actual values. One quantile can reward the wrong model for the wrong reason. Scores that cover the whole interval or the whole distribution (next) do not let it off: there ETS wins by a factor of 4 to 7.

The **Winkler score** scores an interval $[\ell, u]$ with level $100(1-\alpha)$ percent: its width, plus $2/\alpha$ times the distance by which the actual falls outside. Narrow intervals score well only if they contain the actual. ETS(A,A,A)'s January 80 percent interval is [149.66, 155.18] and the actual 156 is 0.823 above it: $W = 5.52 + (2/0.2) \times 0.823 = 13.75$. Averaged over the test year: ETS(A,A,A) 14.62, seasonal naive 62.86.

To score the whole distribution, FPP3 averages the quantile score over all $p$ to get the **CRPS** (continuous ranked probability score), which behaves like an absolute error that accounts for the spread. Test-year CRPS: ETS(A,A,A) 2.27 (its MAE is 3.17), seasonal naive 14.71. A sharp distribution near the truth beats a wide one, even when the sharp one under-covers.

$$
W_{\alpha,t} = (u_{\alpha,t} - \ell_{\alpha,t}) + \tfrac{2}{\alpha}(\ell_{\alpha,t} - y_t)\,\mathbf{1}[y_t < \ell_{\alpha,t}] + \tfrac{2}{\alpha}(y_t - u_{\alpha,t})\,\mathbf{1}[y_t > u_{\alpha,t}]
$$
*Winkler score (Winkler 1972, FPP3 5.9). The bold 1 is 1 when its condition holds and 0 otherwise.*

These scores are why the M4 organizers could rank 95 percent intervals (lesson 11), and why the M5 Uncertainty competition asked for nine quantiles (0.005, 0.025, 0.165, 0.25, 0.5, 0.75, 0.835, 0.975, 0.995) scored by a scaled pinball loss. Foundation models such as Chronos output samples or quantiles, so they must be scored this way too; MASE only checks the center.

> **key:** Ship intervals, not just points, and check them: measure empirical coverage over rolling origins, and compare methods with a proper score (pinball for one quantile, Winkler for an interval, CRPS for the whole distribution).

**Quiz:** A 90 percent interval is [100, 120] (so alpha = 0.1) and the actual value is 125. What is the Winkler score?
A. 25
B. 70
C. 20
D. 120

*Answer:* D. 120. The width is 120 - 100 = 20. The actual is 5 above the upper limit, and the penalty multiplier is 2 / alpha = 20, so the penalty is 100 and W = 120. Answering 20 forgets the penalty; 25 adds the miss without the multiplier. The large multiplier is what stops a forecaster from winning with intervals that are too narrow.

**Quiz:** Over 200 rolling-origin forecasts, a model's nominal 95 percent intervals contain the actual value 78 percent of the time. What is the most useful conclusion?
A. The model is fine, because 78 percent is close to 95 percent
B. The intervals are too narrow: likely parameter and model uncertainty is ignored or the residuals are not normal; widen them, for example by bootstrapping or by calibrating on backtest errors
C. The point forecasts must be biased, since coverage only depends on bias
D. Switch from 95 to 80 percent intervals so the numbers match

*Answer:* B. The intervals are too narrow: likely parameter and model uncertainty is ignored or the residuals are not normal; widen them, for example by bootstrapping or by calibrating on backtest errors. Coverage of 78 percent when 95 is promised means the intervals understate uncertainty, which FPP3 says is typical of model-based intervals. Bias can also reduce coverage, so check the residual mean, but the remedy is to widen or recalibrate the intervals, not to relabel them.

## Lesson 10: Lag features, multi-step strategies and global ML models

Lesson 1 promised that forecasting is supervised learning on lagged data. Here is the literal version. Turn the series into a table: one row per month, the label is that month's value, and the features are things known before it, such as last month's value. Then any regression model from the prerequisite course can be trained on the rows. The skforecast documentation describes exactly this: a **lag** with respect to step $t$ is the series value at an earlier step ($\text{lag}_1 = y_{t-1}$, $\text{lag}_m = y_{t-m}$), and each row of lags predicts the value that follows.

**Animation: The toy series as a supervised learning table**
1. Each row is one training example and y_t is its label. The first 12 months cannot be rows, because lag_12 needs a full year of history.
2. Lags: lag_1 is last month (93, 101, 103) and lag_12 is the same month last year (81, 75, 96).
3. roll3 averages months t-3 to t-1 only, so it never includes the label: (122 + 104 + 93) / 3 = 106.33 for month 13.
4. Calendar: month-of-year as a sine and cosine pair (January is 0 and 1), so December and January end up close together. The trend index is the month number minus 1 (12 for month 13). These are known in advance for any future month.

Each feature encodes one kind of structure. Lags carry autocorrelation (lesson 3). A **rolling mean** summarizes recent level, and must be computed only from values before $t$. Month-of-year enters as a sine and cosine pair, $\sin(2\pi \cdot \text{month}/12)$ and $\cos(2\pi \cdot \text{month}/12)$ with months numbered 0 (January) to 11; the scikit-learn time-related feature example shows that raw month numbers jump from 12 to 1 at the year boundary while the pair does not. A **trend index** lets linear models extrapolate growth. Calendar features are known for any future date; lags of the series are not, which is what the multi-step strategies below are about.

Building features is where most forecasting leaks happen, because one wrong index silently lets the label in:

- A rolling window that includes the current month (or a centered one, which includes future months).
- Scaling or normalizing with statistics of the whole series, so the training rows know the test period's mean and range.
- A feature derived from the target after the origin, such as a decomposition trend computed on all 48 months.

The same rule from lesson 1 applies: every feature value for month $t$ must be computable at the forecast origin.

```
import numpy as np, pandas as pd
from sklearn.linear_model import LinearRegression
y = pd.Series([81, 75, 96, 102, 115, 134, 139, 140, 122, 122, 104, 93,
               101, 103, 120, 127, 141, 151, 170, 165, 146, 139, 128, 117,
               130, 121, 141, 150, 170, 176, 190, 189, 172, 170, 150, 145,
               156, 147, 163, 177, 191, 199, 218, 208, 194, 189, 180, 173.],
              index=range(1, 49))
X = pd.DataFrame({"lag1": y.shift(1), "lag2": y.shift(2), "lag12": y.shift(12)})
for name, roll in [("bug", y.rolling(3).mean()),           # includes y_t itself
                   ("ok", y.shift(1).rolling(3).mean())]:  # months t-3 to t-1
    X["roll3"] = roll
    m = LinearRegression().fit(X.loc[13:36], y.loc[13:36])
    err = (y.loc[37:48] - m.predict(X.loc[37:48])).abs().mean()
    print(name, round(err, 2), m.coef_.round(2))
# output:
# bug 0.0 [-1. -1. -0.  3.]
# ok 3.68 [ 0.19  0.24  0.89 -0.35]
```
*A one-character bug: rolling(3) without shift(1) includes y_t. Linear regression finds y_t = 3 roll3 - lag1 - lag2 and scores a perfect 0.00 on the test year. The honest feature gives 3.68. Both are one-step backtests, the best case for any model.*

> **warn:** A suspiciously good backtest usually means a leak, not a breakthrough. Recompute every feature as it would exist at the forecast origin; if a feature needs a value from after the origin, it cannot be used.

A one-step model must be extended to a 12-month horizon. skforecast describes three strategies:

1. **Recursive**: one model predicts one step; its prediction is fed back as $\text{lag}_1$ for the next step. Errors can compound.
2. **Direct**: a separate model for each horizon $h$, trained to predict $y_{t}$ from features known $h$ steps earlier. The forecasts are independent of each other, at the cost of training $h$ models.
3. **Multi-output** (one-shot): a single model outputs the whole horizon at once, as some neural networks do.

**Animation: Recursive forecasting, 3 steps from the origin at month 36**
1. One model, fitted once on 24 rows, predicts one step ahead. To go further, each prediction is appended to the history and used as a lag.
2. h = 1 (month 37): lag_1 = 145 (month 36), lag_12 = 130 (month 25). Prediction 154.81; actual 156.
3. h = 2: lag_1 is now the prediction 154.81, not data. lag_12 = 121. Prediction 146.64; actual 147. Any error in step 1 is now an input to step 2.
4. h = 3: lag_1 = 146.64 (a prediction), lag_12 = 141. Prediction 165.54; actual 163. With a lag_1 weight of only 0.037, errors barely compound here; with a weight near 1 they would accumulate.

On our series a linear model with $\text{lag}_1$, $\text{lag}_{12}$ and the trend index scores MASE 0.129 recursively; the direct strategy, 12 linear models each using the latest value available $h$ months back, scores 0.142. Both beat Holt-Winters (0.310) because the model is close to how the data were generated: last year's value plus a constant.

Gradient-boosted trees (an ensemble of small decision trees, each fitted to the errors of the ones before it) are the most common ML forecaster. A **decision tree** splits the training rows by feature thresholds into groups called **leaves** and predicts the average label of the rows in a leaf. So trees **cannot extrapolate**: past the largest training value of a feature, every split sends a row the same way and the forecast goes flat. One tree never leaves the range of training labels and a boosted sum stays at or near it, which is fatal for a trending series. The usual fix is to model something that stays in range, such as the difference from a baseline, and add the baseline back.

**Animation: Gradient boosting (50 stumps): levels vs seasonal differences**
1. Test year. The training data never exceed 190 (month 31), but May to October of year 4 are 189 to 218. Each of the 50 trees is a stump, a tree with one split (scikit-learn GradientBoostingRegressor, learning rate 0.1).
2. Trees on levels (features lag_12, month, trend index): May to October are all 185.1, below the training maximum 190. Raising the trend index from 35 to 100 changes no forecast: past the last split, trees go flat. MASE 0.393.
3. Same model on the seasonal differences y_t - y_(t-12) (month, trend index), plus last year's value: July 216.2, MASE 0.142. Over six settings, levels never passed 190.2 (MASE 0.28 to 0.39); differences reached 214 to 220 (MASE 0.14 to 0.29).

A **global model** is one model trained on many series at once, sharing what they have in common; skforecast notes it is cheaper to maintain and often generalizes better across series. To make series of different sizes comparable, scale each one (here by its own MASE scale) and optionally add a series identifier as a feature.

A small experiment: 40 synthetic monthly series with random levels (20 to 2000), trends, seasonal amplitudes and AR(1) noise, 36 training months each. One `HistGradientBoostingRegressor` predicts the scaled seasonal difference at horizon $h$ from the last 12 scaled seasonal differences and $h$ (a direct strategy with the horizon as a feature), trained on 3,120 rows pooled across series. It is one run of one synthetic design: each series is a straight trend plus a fixed sine season plus noise, close to what ETS(A,A,A) assumes.

**Animation: Mean test-year MASE over 40 synthetic series**
1. Seasonal naive 0.997, the global model 0.786, ETS(A,A,A) fitted to each series 0.686. The global model beats the baseline but not the local statistical model; it beats ETS on 14 of the 40 series.

Global models do win when the data suit them. The M5 competition used Walmart unit sales: 3,049 products in 10 stores, 30,490 bottom-level series and 42,840 with all aggregation levels, about 5.4 years of daily history, a 28-day horizon, and calendar and price information. The first-place accuracy solution, whose code is in the M5-methods repository, is an ensemble of LightGBM (a gradient-boosted trees library) models, both recursive and non-recursive (220 model files), trained per store, per store and category, and per store and department. Contrast M4 (lesson 11), where pure ML methods did poorly. One plausible reason: M5's series are thousands of related products sharing stores, calendar and prices, which gives a global model much more to learn from. Evidence from one competition does not transfer automatically; the backtest on your data decides.

**Hierarchies.** M5's 42,840 series are not independent: products add up through departments and stores to the total, and forecasts should add up the same way. FPP3 chapter 11 calls such forecasts **coherent** and gives three routes. **Bottom-up** forecasts each bottom series and sums them; nothing is lost to aggregation, but bottom-level data are the noisiest. **Top-down** forecasts the total and splits it by proportions, such as average historical shares; FPP3 notes that no top-down method keeps unbiased base forecasts unbiased. **Reconciliation** forecasts every series in the hierarchy separately, then adjusts all of them to be coherent. Wickramasuriya, Athanasopoulos and Hyndman (2019) derived the adjustment that minimises the sum (trace) of the coherent forecast error variances, called **MinT**. It needs the covariance of the base forecast errors, which FPP3 approximates in steps from OLS (identical variances) through variance scaling to a shrinkage estimate of the full matrix. In R's fable these are `bottom_up()`, `top_down()` and `min_trace()` inside `reconcile()`.

**Intermittent demand.** Slow-moving products sell nothing in many periods, the case where lesson 6 dropped multiplicative ETS and lesson 8 dropped MAPE. [Croston's method](https://otexts.com/fpp3/counts.html) (FPP3 13.2) splits the series in two: the non-zero quantities $q_i$ and the inter-arrival times $a_i$ between them. It smooths each with SES and forecasts their ratio $\hat q / \hat a$, a flat demand rate per period. There is no underlying statistical model, so no algebraic prediction intervals, and the forecasts are biased (Syntetos and Boylan, 2001). The **Syntetos-Boylan approximation (SBA)** multiplies the forecast by $1 - \alpha/2$, where $\alpha$ smooths the inter-arrival series ([forecast package docs](https://pkg.robjhyndman.com/forecast/reference/croston_model.html)). statsforecast's [`CrostonSBA`](https://nixtlaverse.nixtla.io/statsforecast/src/core/models.html) uses a fixed 0.95, the factor at $\alpha = 0.1$, the value Croston himself used. Score them with a scaled metric such as MASE, not MAPE.

Many series depend on outside information: holidays, promotions, prices, weather. These **exogenous regressors** enter an ML model as extra columns. skforecast's rule: their future values must be known when you predict, so a holiday calendar works, while next month's weather must itself be forecast, adding its error to yours.

The statistical counterpart is **dynamic regression** (FPP3 chapter 10): a regression on the predictors whose error $\eta_t$ follows an ARIMA model. Ignoring that autocorrelation and fitting ordinary least squares gives p-values that are too small, so useless predictors look important (spurious regression). FPP3 requires stationary variables, so if any variable needs differencing, difference all of them.

$$
y_t = \beta_0 + \beta_1 x_{1,t} + \dots + \beta_k x_{k,t} + \eta_t, \qquad \eta_t \sim \text{ARIMA}(p,d,q)
$$
*Regression with ARIMA errors. Only the ARIMA model's own errors are assumed to be white noise; the regression error eta_t may be autocorrelated.*

> **tip:** Bergmeir, Hyndman and Koo show that for purely autoregressive lag models whose errors are uncorrelated, ordinary K-fold cross-validation on the rows of the lag table is valid, and in their experiments it compared favourably with out-of-sample evaluation. That helps when tuning ML models. It does not cover trends or other non-stationarity; keep a rolling-origin backtest as the final check.

**Quiz:** A gradient-boosted model trained on 3 years of steadily growing sales forecasts a flat line at the highest training value for next year's peak season. What is the best fix?
A. Train more trees so the model can reach higher values
B. Have the trees predict a quantity that stays in range, such as the change from last year's value or a ratio to a baseline, then add the baseline back
C. Remove the trend index feature
D. Switch to a recursive strategy

*Answer:* B. Have the trees predict a quantity that stays in range, such as the change from last year's value or a ratio to a baseline, then add the baseline back. Past the last split on each feature, every tree gives the same answer, so the forecast stops growing: it stays at or near the highest values seen in training, however many trees you add. Modeling the seasonal difference (or the ratio to seasonal naive) keeps the target within the range seen in training, and the baseline carries the level forward, as the 50-stump example showed (MASE 0.393 to 0.142 with those settings; the size of the gain depends on settings, the ceiling on levels does not).

**Quiz:** Which statement about multi-step strategies is correct?
A. Direct forecasting feeds each prediction back as an input
B. Recursive forecasting trains one model per horizon
C. Direct forecasting trains a separate model per horizon, so its forecasts do not depend on earlier predictions
D. Both strategies always give identical forecasts for linear models

*Answer:* C. Direct forecasting trains a separate model per horizon, so its forecasts do not depend on earlier predictions. skforecast: recursive uses one model and feeds predictions back as lags; direct trains one model per step, making predictions independent of each other. On our series they differ: MASE 0.129 recursive, 0.142 direct.

**Quiz:** Your demand model uses next week's temperature as a feature and backtests very well using the observed temperatures. What must change before you trust it?
A. Nothing, temperature is exogenous so it cannot leak
B. Drop all calendar features
C. Use MAPE instead of MASE
D. Backtest with the temperature forecasts that would have been available at each origin, because future exogenous values must be known or forecast

*Answer:* D. Backtest with the temperature forecasts that would have been available at each origin, because future exogenous values must be known or forecast. Exogenous regressors need known future values. Weather is not known ahead, so production uses a weather forecast, and the backtest must use the forecast available at each origin, not the observed value, or it overstates accuracy.

## Lesson 11: Prophet, the M4 competition and foundation models

**Prophet** was introduced by Sean Taylor and Ben Letham at Facebook in the paper *Forecasting at Scale*, aimed at many business series and analysts without deep time-series expertise. FPP3 describes it as a nonlinear regression $y_t = g(t) + s(t) + h(t) + \varepsilon_t$: a piecewise-linear trend $g$, seasonal terms $s$, holiday effects $h$ and an error $\varepsilon_t$.

Each part in plain words. The trend is made of straight segments, and a **changepoint** is a date where the slope may change; Prophet picks them automatically. Optionally a logistic curve replaces the lines so the trend levels off at a cap you set. The seasonal terms are **Fourier terms**: sine and cosine pairs with periods of a year, half a year, a third of a year and so on; the order is how many pairs are used (10 by default for yearly seasonality, 3 for weekly), and more pairs allow a sharper seasonal shape. Holidays enter as **dummy variables**, columns that are 1 on the holiday and 0 otherwise, so each holiday gets its own fitted bump. FPP3 says the model is estimated with a Bayesian approach, which lets the fit choose the changepoints and other settings automatically.

Bayesian means each parameter starts from a **prior**, a probability distribution over the values considered plausible before seeing data, which the data then update. Prophet places many candidate changepoints and gives each slope change a Laplace prior, sharply peaked at zero, so only the changes the data clearly support end up with a real size.

The Prophet documentation says it works best with strong seasonal effects and several seasons of history, and is robust to missing data and trend shifts. FPP3's own comparisons are more cautious: on quarterly cement production, Prophet was worse than both ETS and ARIMA, and the authors conclude that it is fast and fully automated but rarely gives better accuracy than the alternatives in their examples. Treat it like any other candidate: run it through the same rolling-origin evaluation against seasonal naive.

The **M competitions**, organized by Spyros Makridakis, test methods on large collections of real series. M4 (2018) used 100,000 series and 61 methods, scored **point forecasts** (one number per future period, as opposed to a range) with sMAPE and MASE. Its **combination benchmark** is the plain average of three exponential smoothing forecasts: SES, Holt (SES plus a trend) and damped exponential smoothing (Holt with a damped slope). The organizers reported five major findings:

1. Of the 17 most accurate methods, 12 were combinations of mostly statistical approaches.
2. The biggest surprise was a hybrid of statistical and machine learning features (Slawek Smyl's ES-RNN, shown next: exponential smoothing joined to a recurrent neural network, a network that reads a series one step at a time while carrying a memory), close to 10 percent more accurate (sMAPE) than the combination benchmark.
3. The second best combined seven statistical methods and one ML method, with weights learned by an ML model.
4. The two best methods also produced accurate 95 percent **prediction intervals**, ranges that should contain the actual value 95 percent of the time (lesson 9).
5. The six pure ML methods performed poorly: none beat the combination benchmark, and only one beat Naive2 (naive applied to seasonally adjusted data).

**Animation: The M4 winner: exponential smoothing inside a neural network**
1. Slawek Smyl's winning M4 entry (ES-RNN) is hybrid: per-series smoothing parameters and seasonality, inspired by multiplicative Holt-Winters, plus one neural network shared by all series.
2. Simplified view: the smoothing level and seasonality divide out of each input window, so the network sees deseasonalized, normalized windows from every series. An LSTM (long short-term memory) is a recurrent network with gated memory.
3. The network predicts the whole horizon, which is multiplied by the level and seasonality. All parameters, per-series and global, are fitted together by gradient descent.

**Foundation models** are the newest entry: one large model pretrained on many series, then applied to new ones. **Chronos** (Ansari et al., 2024) treats forecasting like language modeling, where a model reads a sequence of tokens (word pieces) and predicts a probability for each possible next token. It scales each series by dividing by the mean absolute value of its history, so series of any size look alike, then quantizes: each scaled value is rounded to the nearest of 4094 evenly spaced bin centers, and the bin's number becomes a token.

It trains T5-family language models (T5 is Google's Text-to-Text Transfer Transformer; here 20M to 710M parameters) with cross-entropy: the model gives a probability to every bin for the next value, and the loss is minus the log of the probability it gave the true bin. A **transformer** is the network design behind modern language models: its **attention** layers let each position compute a weighted mix of the other positions it may see, with weights computed from how relevant each one is. T5 is **encoder-decoder**: the encoder reads the whole history, and the decoder produces the forecast tokens one at a time while consulting the encoder's output.

The training data are public series plus synthetic Gaussian-process series, random curves whose shape (smooth, trending or periodic) comes from randomly combined kernel functions. A **kernel** here says how strongly the values at two times move together: a periodic kernel makes points one period apart nearly equal, so the curve repeats, and a smooth kernel makes nearby points similar.

On 42 datasets it beat other methods on datasets seen in training and was comparable, occasionally better, **zero-shot** (no training on the target data) on new ones. **TimesFM** (Das et al., 2023) is a decoder-only attention model over patches of the series. The series is cut into contiguous chunks called patches, each patch acts as one token, and decoder-only means each position may look only at earlier patches when predicting the next chunk, as GPT does with words. Its zero-shot accuracy approaches supervised models trained per dataset. These are useful when you have many series and little time to tune, but the evaluation rules do not change.

```
# Usage sketch, not run in this course: this lesson downloads no model weights.
# API as shown in the chronos-forecasting README (pip install chronos-forecasting).
import pandas as pd
from chronos import Chronos2Pipeline

pipeline = Chronos2Pipeline.from_pretrained("amazon/chronos-2", device_map="cpu")
context_df = pd.DataFrame({
    "id": "toy",
    "timestamp": pd.date_range("2001-01-01", periods=36, freq="MS"),
    "target": y_train,                       # the 36 training months
})
pred_df = pipeline.predict_df(
    context_df, prediction_length=12, quantile_levels=[0.1, 0.5, 0.9],
    id_column="id", timestamp_column="timestamp", target="target",
)
# Score exactly like any other method: MASE of the 0.5 column against
# months 37 to 48, and the pinball loss (lesson 9) of the 0.1 and 0.9 columns.
```
*Zero-shot use of a foundation model, labelled not run: no numbers are reported for it here. The README now lists Chronos-Bolt (patch-based, outputs quantiles directly) and Chronos-2 (adds multivariate and covariate inputs) besides the original T5 models.*

The M4 finding that combinations win has a long history: FPP3 (section 13.4) cites Bates and Granger (1969), and notes that a simple average has proven hard to beat. On our test year, the average of ETS(A,A,A) and the chosen ARIMA scores MAE 2.95, between its members (3.17 and 2.76); their errors are highly correlated (0.94), so averaging cancels little. Averaging ETS(A,A,A), ARIMA and seasonal naive scores 8.26, worse than either good member, because seasonal naive is biased by about 24 and drags the average down. Combine methods of comparable accuracy whose errors differ, and test the combination by rolling origin like any single method.

> **warn:** Misconception: a bigger or newer model will beat simple methods. On the M4 data pure ML lost to simple combinations, and in lesson 10's small 40-series experiment the global gradient-boosting model did not beat per-series ETS. Any model, from Prophet to a foundation model, has to beat seasonal naive under rolling-origin evaluation before it ships.

**Animation: A practical forecasting workflow**
1. Start by looking: plot the series and decompose it to see trend, season and outliers. Then compute the free baselines.
2. Add classic statistical models next. They are fast, well understood and often hard to beat.
3. Only then try heavier models. Every candidate goes through the same rolling-origin evaluation, and the winner or a combination of the top few ships.

**Quiz:** An ML team's global gradient-boosting model (lesson 10) beats ARIMA on a single holdout month, but loses to seasonal naive on average across 12 rolling origins. What should ship?
A. The ML model, because it won the most recent month
B. ARIMA, because it is a statistical model
C. Seasonal naive, or a combination tested the same way, because it is best across origins
D. Nothing, because the metrics disagree

*Answer:* C. Seasonal naive, or a combination tested the same way, because it is best across origins. One month is one sample; the average over 12 origins is the stronger evidence. If a cheap baseline wins under rolling-origin evaluation, ship it, or test a combination of methods, which M4 found to be consistently strong.

**Quiz:** What does zero-shot forecasting with Chronos mean?
A. Forecasting with zero horizon
B. Forecasting a series the model was not trained on, without fitting to it
C. Training on zero-valued series only
D. Using no seasonal component

*Answer:* B. Forecasting a series the model was not trained on, without fitting to it. Chronos is pretrained on a large corpus. Zero-shot means applying it directly to a new series with no training on that dataset. The Chronos paper reports comparable and occasionally better accuracy than models trained on those datasets.

## Sources

- [Hyndman and Athanasopoulos, Forecasting: Principles and Practice 3rd ed., 5.2: Simple forecasting methods](https://otexts.com/fpp3/simple-methods.html)
- [FPP3 3.4: Classical decomposition](https://otexts.com/fpp3/classical-decomposition.html)
- [FPP3 8: exponential smoothing (SES, damped trend, Holt-Winters, ETS state space models, AICc)](https://otexts.com/fpp3/holt-winters.html)
- [FPP3 9: ARIMA models (stationarity, KPSS, AR, MA, estimation, Hyndman-Khandakar, seasonal ARIMA, 9.10 ARIMA vs ETS)](https://otexts.com/fpp3/arima-ets.html)
- [FPP3 5: residual diagnostics, prediction intervals, point and distributional accuracy, time series cross-validation](https://otexts.com/fpp3/tscv.html)
- [statsmodels ExponentialSmoothing](https://www.statsmodels.org/stable/generated/statsmodels.tsa.holtwinters.ExponentialSmoothing.html)
- [Prophet documentation (Taylor and Letham, Forecasting at Scale)](https://facebook.github.io/prophet/)
- [Makridakis et al., The M4 Competition: Results, findings, conclusion and way forward](https://doi.org/10.1016/j.ijforecast.2018.06.001)
- [Makridakis et al., The M4 Competition: 100,000 time series and 61 forecasting methods](https://doi.org/10.1016/j.ijforecast.2019.04.014)
- [Smyl, ES-RNN method description (M4 submission 118)](https://github.com/Mcompetitions/M4-methods/blob/master/118%20-%20slaweks17/ES_RNN_SlawekSmyl.pdf)
- [Ansari et al., Chronos: Learning the Language of Time Series](https://arxiv.org/abs/2403.07815)
- [Das et al., A decoder-only foundation model for time-series forecasting (TimesFM)](https://arxiv.org/abs/2310.10688)
- [FPP3 2.8 and 2.9: Autocorrelation and white noise](https://otexts.com/fpp3/acf.html)
- [FPP3 4.3: STL features and strength of seasonality](https://otexts.com/fpp3/stlfeatures.html)
- [FPP3 3.1: Transformations (Box-Cox)](https://otexts.com/fpp3/transformations.html)
- [FPP3 10: Dynamic regression models](https://otexts.com/fpp3/regarima.html)
- [FPP3 13.4: Forecast combinations](https://otexts.com/fpp3/combinations.html)
- [skforecast: Introduction to forecasting (lags, recursive and direct, global models)](https://skforecast.org/latest/introduction-forecasting/introduction-forecasting.html)
- [scikit-learn: Time-related feature engineering](https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html)
- [scikit-learn TimeSeriesSplit (max_train_size, gap)](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html)
- [M5 competition: competitors' guide and winning methods (Mcompetitions/M5-methods)](https://github.com/Mcompetitions/M5-methods)
- [Bergmeir, Hyndman and Koo, A note on the validity of cross-validation for evaluating autoregressive time series prediction](https://robjhyndman.com/papers/cv-wp.pdf)
- [chronos-forecasting README (Chronos, Chronos-Bolt, Chronos-2)](https://github.com/amazon-science/chronos-forecasting)
- [FPP3 11: Forecasting hierarchical and grouped time series (bottom-up, top-down, MinT reconciliation)](https://otexts.com/fpp3/hierarchical.html)
