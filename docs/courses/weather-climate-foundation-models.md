# Weather and climate foundation models: GraphCast to Aurora

How ML models learn the global atmosphere from ERA5 reanalysis: state tensors, 6-hour autoregressive rollouts, multimesh GNNs and 3D transformers, latitude-weighted scores, diffusion ensembles and CRPS.

Applied AI · Advanced · 6 lessons · about 84 minutes · https://devdump.katkode.com/courses/weather-climate-foundation-models

Why it matters: Weather models are transformers that forecast atmospheric time series.

Prerequisites: [Attention and the Transformer](https://devdump.katkode.com/courses/study-attention-and-the-transformer.md), [Time-series forecasting: baselines, ARIMA, intervals and ML models](https://devdump.katkode.com/courses/time-series-forecasting.md)

## What you will learn

- Compute the size of a 0.25 degree ERA5 state and explain what reanalysis provides and what it does not
- Explain how autoregressive rollout turns a 6-hour step into a 10-day forecast and why errors grow
- Compare GraphCast's multimesh GNN, Pangu-Weather's 3D Earth-specific transformer and Aurora's pretrain-then-fine-tune design
- Compute latitude-weighted RMSE on a small grid and explain what ACC adds
- Compute CRPS for a small ensemble and explain why diffusion ensembles like GenCast beat deterministic models on it

## Lesson 1: Why learn the weather from 80 years of reanalysis

**Numerical weather prediction (NWP)** forecasts the atmosphere by solving the equations of fluid dynamics and thermodynamics on a 3D grid, stepping forward in time. It works, and it is expensive: the GraphCast paper notes that ECMWF's HRES model produces a 0.1 degree, 10-day forecast in about an hour of compute on an 11,664-core cluster. ECMWF is the European Centre for Medium-Range Weather Forecasts, and HRES is its high-resolution single forecast. GraphCast is Google DeepMind's learned weather model; Pangu-Weather from Huawei and GenCast, also from Google DeepMind, are two more that this course takes apart.

But NWP has a second limit. Its equations and tuned approximations do not get better just because more historical weather has piled up. **Machine learning weather prediction (MLWP)** flips this around: learn the map from today's global state to the state a few hours later directly from decades of past weather.

To learn from past weather you need a complete, gridded record of it. Raw observations (weather stations, balloons, satellites, aircraft) are scattered and gappy. **Reanalysis** fills the gaps: a fixed version of an NWP model is combined with all available observations by **data assimilation**, producing a best estimate of the full atmospheric state at every hour. Data assimilation starts from a short forecast (the first guess) and nudges it toward every observation, trusting each one according to its expected error. Its result for a given moment is called the **analysis**, and analyses are also what operational forecasts start from.

**ERA5**, produced by ECMWF for the Copernicus Climate Change Service, is the reanalysis nearly every model in this course trains on. Its documentation says it covers January 1940 to the present, uses 4D-Var assimilation with IFS cycle 41r2 on 137 model levels, and is interpolated to **37 pressure levels**. IFS, the Integrated Forecasting System, is ECMWF's NWP model, and cycle 41r2 is the version frozen for ERA5. 4D-Var (four-dimensional variational assimilation) searches for the starting state whose short model run best fits all the observations spread over a time window: three dimensions of space plus time. The model's own 137 levels follow the terrain near the ground, so for users they are interpolated to surfaces of constant pressure. The Climate Data Store copy is hourly on a regular 0.25 degree latitude-longitude grid.

**Animation: Where the training data comes from, and where forecasts start**
1. Data assimilation blends scattered observations with a short physics-model forecast (the first guess) into one consistent global state.
2. Run that over decades and you get a reanalysis archive like ERA5: one gridded state per hour, every hour.
3. Training pairs come straight from the archive: the state at time t is the input, the state 6 hours later is the target.
4. At forecast time the learned model still needs a starting state, and that analysis comes from the same physics-plus-assimilation pipeline. MLWP replaces the forecast model, not data assimilation.

Now make the data concrete. A 0.25 degree grid runs from 90N to 90S including both poles, so it has $180/0.25+1 = 721$ latitude rows and $360/0.25 = 1440$ longitude columns: $1{,}038{,}240$ points, about 28 km apart at the equator.

GraphCast stores 5 **surface variables** (2 m temperature, 10 m u and v wind, mean sea-level pressure, total precipitation) and 6 **atmospheric variables** (temperature, u and v wind, geopotential, specific humidity, vertical wind) on all 37 pressure levels. The 2 m and 10 m are heights above the ground, u is the eastward and v the northward component of the wind. **Geopotential** is the gravitational potential energy per kilogram of air at that level, which in effect gives the height of the pressure surface. **Specific humidity** is the mass of water vapor per kilogram of air.

A **pressure level**, such as 500 hPa, is one of those constant-pressure surfaces, used as the vertical coordinate instead of height. hPa is the hectopascal, 100 pascals: pressure at sea level averages about 1013 hPa, and the 500 hPa surface sits roughly 5.5 km up, with about half the atmosphere's mass below it.

$$
\underbrace{721\times 1440}_{1{,}038{,}240\ \text{points}}\times\underbrace{(5+6\times 37)}_{227\ \text{channels}} = 235{,}680{,}480\ \text{values}
$$
*One GraphCast state. In float32, 4 bytes per value, that is 942.7 MB, and the model takes two of them as input.*

**Animation: Values in one global 0.25 degree state (millions)**
1. GraphCast: 5 surface variables plus 6 variables at 37 levels gives 227 channels per point, 235.7 million values per state.
2. GenCast keeps 6 atmospheric variables but only 13 pressure levels, plus 6 surface variables: 84 channels, 87.2 million values.
3. Pangu-Weather uses 5 upper-air variables on 13 levels plus 4 surface variables: 69 channels, 71.6 million values. Same grid, different vertical detail.

**Predict:** GraphCast trained on 1979 to 2017, subsampled to 6-hour steps. How much float32 data is that, for the 227 channels alone?

*Answer:* 1979 through 2017 is 14,245 days, so 56,980 states at 4 per day. At 942.7 MB each that is about **53.7 TB**. Keeping every hour instead would be about 322 TB. This is why papers subsample to 6 hours and why data loading is a real engineering problem, not an afterthought.

> **warn:** A common misconception is that these models learn from raw observations. They learn to imitate ERA5, so they inherit its biases (GraphCast excludes precipitation from its headline evaluation because ERA5 precipitation has known biases), and they start each forecast from an NWP analysis.

> **key:** An MLWP model learns one function: global state now (a tensor of about 10^8 numbers) to global state a few hours later, supervised by reanalysis.

**Quiz:** A 0.25 degree latitude-longitude grid covers 90N to 90S. Why does it have 721 rows instead of 720?
A. Because ERA5 adds one row of padding for convolutions
B. Because both poles are grid rows, so there are 720 intervals and 721 edges
C. Because the equator is stored twice, once per hemisphere
D. Because 721 is required to make the grid divisible by 4

*Answer:* B. Because both poles are grid rows, so there are 720 intervals and 721 edges. 180 degrees divided by 0.25 gives 720 intervals; counting the endpoints 90N and 90S gives 721 rows. Longitude wraps around, so 0 and 360 are the same column and there are exactly 1440.

**Quiz:** A startup says its MLWP model removes the need for any physics-based system in operations. What is the strongest objection?
A. MLWP models cannot run on GPUs
B. MLWP models need more compute than NWP per forecast
C. Each forecast starts from an analysis produced by NWP-based data assimilation, and training targets are NWP-based reanalysis
D. Reanalysis data is only available at 1 degree resolution

*Answer:* C. Each forecast starts from an analysis produced by NWP-based data assimilation, and training targets are NWP-based reanalysis. The learned model replaces the forecast step, but both the initial state and the training data come from physics-based data assimilation. Inference is far cheaper than NWP, and ERA5 is available at 0.25 degrees. Even ECMWF's own learned model, the Artificial Intelligence Forecasting System (AIFS), operational alongside its physics model since February 2025, starts each forecast from that physics-based analysis.

## Lesson 2: Rolling a 6-hour step out to 10 days

GraphCast takes the two most recent states, now and 6 hours ago, and predicts the state 6 hours ahead. It predicts the **residual** (the change) rather than the full state, and adds it to the current state. This is the time-series idea from the prerequisite course scaled up: lagged inputs, one-step-ahead target.

To forecast further you **roll out**: feed the prediction back in as the newest input and step again. 10 days is 240 hours, so a 10-day GraphCast forecast is 40 calls of the same network. On a single Cloud TPU v4 this takes under a minute.

$$
\hat X_{t+1} = X_t + f_\theta(X_t,\,X_{t-1}),\qquad \hat X_{t+2} = \hat X_{t+1} + f_\theta(\hat X_{t+1},\,X_t),\ \dots
$$
*Each step adds the network's predicted change (f, with weights theta) to the latest state; a hat marks a prediction. From the second step on, the inputs are the model's own predictions, not reanalysis.*

```
def rollout(f, x_prev, x_now, steps=40):   # 40 x 6 h = 240 h
    out = []
    for _ in range(steps):
        x_next = x_now + f(x_now, x_prev)   # residual update
        out.append(x_next)
        x_prev, x_now = x_now, x_next       # feed prediction back
    return out
```
*Autoregressive rollout. Any error in x_next becomes part of the input to every later step.*

Two forces make error grow with **lead time**, how far past the starting time a forecast is valid. First, the model's own small mistakes become its inputs, and it was trained mostly on clean reanalysis inputs. Second, the atmosphere is **chaotic**: tiny differences in the starting state grow until two forecasts are as different as two random days of the same season.

The figure uses a simplified logistic error-growth model to show the shape: error $e$ grows at rate $a$ per day while small and saturates at a ceiling $E$. It is a toy (units are arbitrary), not fitted to any real model. The rule behind it: the error grows in proportion to itself while it is small, and the growth slows to zero as it nears the ceiling. Written as an equation, the error's rate of change is a times e times one minus e over E: close to a times e while e is small, and zero at the ceiling. Solving that equation gives the curve below.

$$
\frac{de}{dt} = a\,e\left(1-\frac{e}{E}\right),\qquad e(t)=\frac{E}{1+(E/e_0-1)\,e^{-at}},\qquad e=\tfrac{E}{2}\ \text{at}\ t=\frac{\ln(E/e_0-1)}{a}
$$
*Logistic error growth from a starting error e0. The error reaches half the ceiling when the exponential term cancels the factor E over e0 minus 1, at the natural log of that factor divided by a.*

With the figure's starting error 0.3, ceiling 5 and rate 0.5 per day: 5 over 0.3 minus 1 is 15.67, its natural log is 2.75, and divided by 0.5 that is 5.5 days, or 132 hours. Halving the starting error to 0.15 gives the log of 32.33 divided by 0.5, which is 6.95 days, or 167 hours. Because the starting error sits inside a logarithm, halving it buys a fixed amount of time, close to ln 2 divided by a, rather than halving the error at day 10.

**Animation: Toy error growth over a 40-step rollout**
1. Starting error 0.3, growth 0.5 per day, ceiling 5. Dots are the error after every 4th step (each day). By step 40 the error is 4.52, close to the ceiling.
2. Halving the initial error does not halve the 10-day error. It shifts the curve right: half the ceiling is reached at 167 h instead of 132 h, about 1.45 days of extra useful lead time.
3. With faster growth (0.8 per day) both curves saturate within about a week. Better models buy days, but chaos sets a horizon no model escapes.

GraphCast trains on the rollout itself. Its loss is MSE averaged over $N$ autoregressive steps, weighted by pressure level and grid-cell area, and $N$ grows from 1 to 12 (6 hours to 3 days) during training. Gradients flow back through all $N$ steps, so the model learns to make predictions that stay good when fed back in. Training took about four weeks on 32 Cloud TPU v4 devices.

The paper reports a side effect: more rollout steps in the loss improve long lead times but make forecasts **blurrier**. When the future is uncertain, the prediction that minimizes squared error is the average of the possible futures, which is smooth.

> **warn:** Blurry long-range output from an MSE-trained model is not a bug in the network. It is exactly what MSE asks for under uncertainty. Lesson 5 shows how ensembles and CRPS avoid it.

Pangu-Weather attacks error accumulation differently, with **hierarchical temporal aggregation**. It trains four separate models with lead times of 1, 3, 6 and 24 hours. To reach a target lead time it greedily uses the longest model first, minimizing the number of calls. The paper shows that running a 1-hour model 168 times for a 7-day forecast degrades sharply, while running a 24-hour model 7 times largely avoids it.

**Animation: Pangu-Weather's greedy schedule**
1. Target 23 hours. The 24-hour model is too long, so it is skipped.
2. The 6-hour model fits three times: 23 to 17 to 11 to 5.
3. Then one 3-hour call and two 1-hour calls. Six calls total, matching the example in the Pangu paper.
4. Ten days is ten calls of the 24-hour model, versus 40 calls for a 6-hour model like GraphCast.

**Quiz:** Using Pangu-Weather's greedy schedule with 24, 6, 3 and 1 hour models, how many model calls produce a 100-hour forecast?
A. 6 calls: four 24 h, one 3 h, one 1 h
B. 5 calls: four 24 h and one 4 h
C. 17 calls: all 6 h steps
D. 100 calls: all 1 h steps

*Answer:* A. 6 calls: four 24 h, one 3 h, one 1 h. 100 = 4 x 24 + 4. The 6-hour model does not fit into the remaining 4 hours, so the greedy loop uses one 3-hour and one 1-hour call: 4 + 1 + 1 = 6. There is no 4-hour model.

**Quiz:** A team trains a 6-hour model only on single-step targets and finds its 10-day rollouts drift badly. Which fix is GraphCast's approach?
A. Train on 1-hour steps so each step is easier
B. Add more layers so the single-step error goes to zero
C. Use an L1 loss instead of MSE
D. Backpropagate a loss over several autoregressive steps, growing the number of steps during training

*Answer:* D. Backpropagate a loss over several autoregressive steps, growing the number of steps during training. GraphCast's loss covers N rollout steps, increased from 1 to 12, so the model sees its own outputs as inputs during training. Shorter steps mean more calls and more accumulated error (Pangu's finding), and no network reaches zero one-step error.

## Lesson 3: Inside the models: a multimesh GNN and a 3D Earth transformer

A latitude-longitude grid is awkward on a sphere. Columns crowd together toward the poles, so east-west neighbors in the row next to a pole are about 120 meters apart while neighbors at the equator are about 28 km apart. Every architecture in this field has to deal with that geometry and with the need to move information thousands of kilometers in one step.

**GraphCast** (Lam et al., Science 2023) is a graph neural network (GNN) with 36.7 million parameters in an **encode-process-decode** layout. The encoder is one GNN layer that maps the 1,038,240 grid points onto an internal mesh. The processor is 16 unshared GNN layers (each layer has its own weights) of **message passing**: each mesh node updates its features from its neighbors' features along graph edges. The decoder is one GNN layer back to the grid, producing the residual that is added to the current state.

**Animation: Refining an icosahedron into GraphCast's mesh**
1. Start from a regular icosahedron: 12 nodes, 20 triangular faces, near-uniform on the sphere.
2. Each refinement splits every triangle into four and projects new nodes onto the sphere. Nodes follow 10 x 4^r + 2.
3. After 6 refinements, M6 has 40,962 nodes, spaced evenly over the globe, unlike the lat-lon grid.
4. The multimesh keeps M6's nodes but the edges of all levels M0 to M6. Coarse-level edges are long shortcuts, so 16 layers can carry information across the planet.

Where does $10\times4^r+2$ come from? Each refinement turns every triangle into four, so after $r$ refinements there are $20\times4^r$ faces. Every face has 3 edges and every edge is shared by 2 faces, so there are $30\times4^r$ edges. Euler's formula for any closed surface shaped like a sphere says nodes minus edges plus faces equals 2, so nodes $= 2 + 30\times4^r - 20\times4^r = 10\times4^r+2$: 12 for $r=0$ and 40,962 for $r=6$.

**Animation: GraphCast: grid to multimesh and back**
1. The encoder pools nearby grid points onto mesh nodes, turning a lopsided lat-lon grid into an even graph.
2. The processor does all the heavy work on 40,962 mesh nodes: 16 rounds of message passing over short and long edges.
3. The decoder maps back to the grid and outputs a change, which is added to the current state (the dashed skip path).
4. The output becomes the next input. Repeat 40 times for 10 days.

**Pangu-Weather** (Bi et al., Nature 2023) is a transformer, the architecture from the attention prerequisite, adapted to a 3D atmosphere. Its **3D Earth-Specific Transformer (3DEST)** treats pressure as a third spatial axis. It uses 13 pressure levels with 5 upper-air variables, plus 4 surface variables and 3 constant masks (topography, land-sea, soil type).

**Patch embedding** groups $2\times4\times4$ (level, lat, lon) cells of upper-air data and $4\times4$ cells of surface data into tokens: each block's numbers are flattened into one vector and multiplied by a learned matrix, giving one token. The 13 levels are zero-padded to 14 so they split into 7 pairs, and the surface adds one more layer: 8. Longitude gives 1440 divided by 4, or 360, and latitude is padded from 721 to 724 so it divides by 4, giving 181. So the token cube is $8\times360\times181$.

$$
8\times360\times181 = 521{,}280\ \text{tokens},\quad 521{,}280^2 \approx 2.7\times10^{11}\ \text{pairs (full)}\quad\text{vs}\quad 521{,}280\times144 \approx 7.5\times10^{7}\ \text{(windows)}
$$
*Full attention pairs every token with every token: 521,280 squared pairs. Window attention pairs each token only with its window of up to 2 x 12 x 6 = 144 tokens, so the work falls by 521,280 divided by 144, about 3620 times.*

Pangu borrows **shifted-window attention** from the Swin Transformer: attention runs inside fixed windows, and the window grid shifts by half a window every other layer so information crosses window borders. One more change is Earth-specific. Standard Swin adds a **relative positional bias** to each attention score: a learned number looked up by the offset between the two tokens inside the window (say, one row up and two columns left), so attention can favor some offsets over others. Swin shares one such table across all windows, which assumes the image looks the same everywhere. On Earth a window near the pole covers different physical distances and different weather than one at the equator, so Pangu learns a separate bias per window latitude and pressure position.

Pangu also **down-samples** in the middle of the network: after the first blocks it merges neighboring tokens, shrinking $8\times360\times181$ to $8\times180\times91$, so each window there covers four times the area and information travels further per layer. A matching up-sampling step restores full resolution before the output.

The four Pangu models total about 256 million parameters. Each trained for 100 epochs, taking 16 days on 192 NVIDIA V100 GPUs.

> **tip:** Both designs solve the same two problems: uneven grid spacing on a sphere (GraphCast: an icosahedral mesh; Pangu: latitude-specific positional bias) and long-range interaction at affordable cost (GraphCast: multi-scale edges; Pangu: windows plus down-sampling).

**Quiz:** Why does GraphCast run its 16 processor layers on a multimesh instead of directly on the 721 x 1440 grid with nearest-neighbor edges?
A. Because GNNs cannot represent grids
B. Because the multimesh has more nodes than the grid, giving higher resolution
C. With only local edges, 16 layers move information only about 16 cells, and the lat-lon grid is very uneven near the poles
D. Because the multimesh lets the model skip the decoder

*Answer:* C. With only local edges, 16 layers move information only about 16 cells, and the lat-lon grid is very uneven near the poles. Each message-passing layer moves information one edge. Long coarse-level edges let a few layers reach across the globe, and the icosahedral mesh is near-uniform. The mesh has fewer nodes (40,962) than the grid (about 1 million).

**Quiz:** Pangu-Weather learns a different positional bias for windows at different latitudes. What assumption of a standard vision transformer does this remove?
A. That tokens must be square
B. That the same relative offset means the same thing everywhere in the image
C. That attention must be causal
D. That the number of channels is fixed

*Answer:* B. That the same relative offset means the same thing everywhere in the image. Swin shares one relative-position bias across all windows, which suits translation-invariant images. On a lat-lon grid, one cell step spans a different distance and climate regime depending on latitude, so the bias is made position-specific.

## Lesson 4: Scoring a forecast: latitude-weighted RMSE and ACC

Before trusting any claim like "beats HRES", you need to know how forecasts are scored. **WeatherBench 2** (Rasp et al. 2023), a public benchmark with shared data (ERA5 and model forecasts as cloud Zarr files), open Python evaluation code built on xarray, and baseline scores, standardizes this, following practice at operational centers. The first rule: on a lat-lon grid, a cell near the pole covers far less area than one at the equator, so every average is **area-weighted**. Weighting cells equally would give the small polar cells an outsized vote.

$$
w_i = \frac{\cos\varphi_i}{\frac{1}{I}\sum_{k}\cos\varphi_k},\qquad \mathrm{RMSE} = \sqrt{\frac{1}{IJ}\sum_{i=1}^{I}\sum_{j=1}^{J} w_i\,(f_{ij}-o_{ij})^2}
$$
*Row i has latitude phi_i, J longitudes per row. WeatherBench 2 computes the exact cell area (sin of upper minus sin of lower bound), which is proportional to cos(latitude) for thin cells.*

Why the cosine: a circle of latitude has a radius proportional to the cosine of its latitude, so a thin band of rows near the pole wraps a much shorter circle, and its area shrinks by that same factor. A toy 3 x 4 grid makes this concrete. Rows sit at 60N, the equator and 60S. The cosine of 60 degrees is 0.5 and the cosine of 0 is 1, so the raw weights are 0.5, 1 and 0.5. Dividing by their mean, two thirds, normalizes them to 0.75, 1.5 and 0.75: an equator cell counts twice as much as a 60 degree cell.

Truth temperatures, in kelvin (K, the Celsius scale shifted by 273.15, so a 1 K error is a 1 degree Celsius error), are 262, 265, 260, 258 at 60N; 300, 301, 299, 302 at the equator; 255, 250, 252, 257 at 60S. The forecast is off by the errors shown in the figure: large near the poles, small at the equator.

**Animation: Latitude-weighted RMSE on a 3 x 4 toy grid**
1. Forecast minus truth, in K. Errors are 3 to 5 K at 60N and 60S and at most 2 K at the equator.
2. Square each error. Row means are 16.5 (60N), 1.5 (equator) and 12.5 (60S). The plain mean of all 12 cells is 10.17, so unweighted RMSE is 3.19 K.
3. Multiply each row by its weight: 0.75, 1.5, 0.75. The equator row grows by half, the polar rows shrink by a quarter.
4. The weighted mean of these 12 cells is exactly 8.0, so latitude-weighted RMSE is sqrt(8) = 2.83 K, lower than the unweighted 3.19 K because the big errors sit in small polar cells.

**Predict:** Suppose instead the 5 K errors were at the equator and the 1 K errors at 60N and 60S. Would latitude weighting raise or lower RMSE relative to the unweighted number?

*Answer:* It would **raise** it. Weighting doubles the equator row's contribution relative to the 60 degree rows, so errors concentrated in the tropics count more than an unweighted average admits. The weighting is not a correction toward a lower number; it simply counts each square kilometer once.

RMSE has a blind spot: it does not tell you whether the forecast got the **pattern** right. The **anomaly correlation coefficient (ACC)** does. Subtract a **climatology** $c$ (WeatherBench 2 uses the 1990 to 2019 ERA5 mean for each day of year and time of day) from both forecast and truth, then take the area-weighted correlation of those anomalies. In words: in every cell multiply the forecast anomaly by the true anomaly, sum with the area weights, and divide by the sizes of the two anomaly maps (the square roots of their weighted sums of squares). That is the cosine of the angle between the two anomaly maps seen as long vectors.

$$
\mathrm{ACC} = \frac{\sum_{i,j} w_i\, f'_{ij}\, o'_{ij}}{\sqrt{\sum_{i,j} w_i\, f'^2_{ij}\,\sum_{i,j} w_i\, o'^2_{ij}}},\qquad f' = f-c,\quad o' = o-c
$$
*ACC is 1 for a perfect pattern and 0 for a climatology forecast. ECMWF treats ACC below 0.6 as the point where synoptic features (weather systems about 1000 km across, such as highs, lows and fronts) stop being useful.*

Two further conventions matter when reading papers. Each model is scored against its own starting analysis: GraphCast against ERA5, HRES against its own analysis (HRES-fc0, its forecast at lead time zero), so neither is penalized for differences between the two. And GraphCast's comparison covered 1380 targets (variable, level and lead time combinations): it significantly beat HRES on 90% of them, and on 96.9% when the 50 hPa level, where its loss weight was low, is excluded.

> **warn:** RMSE rewards hedging. A smooth forecast that predicts the average of possible futures can beat a sharp, realistic one on RMSE while looking nothing like real weather. Read RMSE wins alongside ACC, spectra (how much variation a field has at each spatial scale; a blurry forecast is missing the small scales) or probabilistic scores.

> **key:** Every global score is an area-weighted average. Weights proportional to cos(latitude) count each unit of Earth's surface once.

**Quiz:** A paper reports unweighted RMSE over a lat-lon grid for a model that is accurate in the tropics but poor at high latitudes. Compared with the area-weighted RMSE, the unweighted number is likely:
A. Too pessimistic, because polar cells are over-counted
B. Too optimistic, because polar cells are over-counted
C. Identical, because weights are normalized to mean 1
D. Undefined, because RMSE needs a climatology

*Answer:* A. Too pessimistic, because polar cells are over-counted. Unweighted averages give each tiny polar cell the same vote as a large equatorial cell. Here the polar cells carry the large errors, so the unweighted number is inflated, just like 3.19 K versus 2.83 K in the toy grid.

**Quiz:** What ACC does a forecast that always predicts climatology get?
A. 1, because climatology is unbiased
B. 0.6, the usefulness threshold
C. 0, because its anomalies are all zero
D. It depends on the RMSE

*Answer:* C. 0, because its anomalies are all zero. ACC correlates anomalies from climatology. A climatology forecast has zero anomaly everywhere, so it carries no pattern information and scores 0 by definition (WeatherBench 2 states this).

## Lesson 5: Uncertainty: GenCast's diffusion ensembles and CRPS

Because the atmosphere is chaotic, a single forecast is one possible future. Operational centers run **ensembles**: many forecasts from slightly perturbed starting states. ECMWF's ensemble forecast, ENS, has 50 perturbed members. The spread of the members says how confident the forecast is; their mean is usually a better guess than any single run at long lead times.

An MSE-trained model like GraphCast cannot do this on its own: it outputs the smooth average. Perturbing its inputs helps a little, but GenCast's paper finds such ensembles (GraphCast-Perturbed) consistently overconfident.

**GenCast** (Price et al. 2023) is a **conditional diffusion model**: it models the distribution $p(X_{t+1}\mid X_t, X_{t-1})$ and samples from it. A diffusion model is trained by taking real states, adding random noise of a randomly chosen strength, and teaching a network, the **denoiser**, to recover the clean state. Learning to undo every noise level is what later lets it turn pure noise into a new, realistic sample. Each step starts from pure noise and refines it into a weather state over several denoising iterations, conditioned on the two previous states. The denoiser is an encoder, a **graph transformer** processor in which each node of a 6-times-refined icosahedral mesh attends to its k-hop neighborhood (the nodes within k edges of it), and a decoder.

It steps 12 hours at a time to 15 days (30 steps) at 0.25 degrees, with 6 surface variables and 6 atmospheric variables on 13 levels. It was trained on ERA5 from 1979 to 2018, and one 15-day forecast takes about 8 minutes on a Cloud TPU v5; members run in parallel.

**Animation: How GenCast samples an ensemble**
1. Each step starts from random noise plus the two most recent states as conditioning.
2. The denoiser refines the noisy candidate several times into a sharp, realistic state, a sample rather than an average.
3. The sample feeds the next 12-hour step. A different noise seed gives a different but equally plausible trajectory; 50 seeds give the ensemble.

To score an ensemble you need a metric for distributions. The **continuous ranked probability score (CRPS)** compares the forecast's cumulative distribution with the observed value. The cumulative distribution F(z) is the forecast probability that the value is at most z; it climbs from 0 to 1. The observation becomes a step from 0 to 1 at the observed value y, and CRPS adds up the squared gap between the two curves over every threshold z. For one forecast x, its curve is also a step, at x: the two steps differ by exactly 1 between x and y and agree elsewhere, so the area is the absolute error. For forecast samples $X, X'$ and truth $y$ it has a simple form: an accuracy term minus half a spread term, an identity shown by Gneiting and Raftery in 2007. It is a **proper** score: it is minimized by forecasting the true distribution, so a model cannot game it by being falsely confident or needlessly vague. The formula below shows the same fact another way: for a single deterministic forecast the spread term is zero, leaving only the absolute error.

$$
\mathrm{CRPS} = \mathbb{E}|X-y| - \tfrac{1}{2}\,\mathbb{E}|X-X'| \approx \frac{1}{M}\sum_{m}|x_m-y| - \frac{1}{2M^2}\sum_{m,n}|x_m-x_n|
$$
*With M members: the mean distance from members to the truth, minus half the mean distance over all M squared ordered member pairs (GenCast's estimator). WeatherBench 2's fair version divides by 2M(M-1), skipping the M zero self-pairs, to estimate the infinite-ensemble score.*

**Animation: CRPS of a 5-member ensemble at one grid point**
1. Five members forecast 1, 2, 3, 4 and 6 degrees at one point. The observed value is 4.
2. Accuracy term: absolute errors are 3, 2, 1, 0, 2, mean 1.6.
3. Spread term: all 25 ordered pairs (including each member with itself) sum to 48. Divide by 2 x 25 to get 0.96.
4. CRPS = 1.6 - 0.96 = 0.64. The fair estimator would divide by 2 x 5 x 4 = 40 instead, giving 1.6 - 1.2 = 0.40.
5. Using the ensemble mean, 3.2, as a single deterministic forecast: CRPS is its absolute error, 0.8. The ensemble scores better at 0.64.

**Animation: CRPS at the toy point (lower is better)**
1. The 5-member ensemble scores 0.64; the deterministic forecast at its mean scores 0.80.
2. An overconfident ensemble (2.0, 2.1, 2.2, 2.3, 2.4) misses 4 with almost no spread: accuracy 1.8, spread 0.08, CRPS 1.72. Being confident and wrong is punished.

**Predict:** GenCast is compared with ENS by CRPS on 1320 targets. Why would a deterministic model like GraphCast be a weak entrant in a CRPS comparison, even though it beats HRES on RMSE?

*Answer:* A single forecast has zero spread, so its CRPS is just its absolute error, with no credit for representing uncertainty. At long lead times the truth is genuinely uncertain, so a well-spread ensemble earns a large spread term. GenCast reports better CRPS than ENS on **97.4%** of its 1320 targets, using 50 members to match ENS.

> **key:** CRPS = accuracy minus half the spread. It rewards ensembles that are both close to the truth and honestly spread, and reduces to absolute error for one forecast.

**Quiz:** An ensemble's members are tightly clustered, and the observations usually fall outside the cluster. How do CRPS and the spread-skill ratio (ensemble spread divided by the error of the ensemble mean) flag this?
A. CRPS improves because the spread term is small
B. Both stay perfect because the ensemble mean is unbiased
C. CRPS is unaffected by spread
D. CRPS is high because the accuracy term dominates, and spread-skill falls below 1 (overconfident)

*Answer:* D. CRPS is high because the accuracy term dominates, and spread-skill falls below 1 (overconfident). With little spread, CRPS is close to the absolute error of every member, as in the tight ensemble (1.72). Spread smaller than the ensemble-mean error gives a spread-skill ratio below 1, which GenCast reports for GraphCast-Perturbed.

**Quiz:** Why does GenCast start each forecast step from fresh noise rather than from the previous step's output plus a small perturbation?
A. Diffusion models cannot accept conditioning inputs
B. Sampling from noise each step lets the model draw a new plausible state from the learned conditional distribution, giving sharp, distinct members
C. Noise makes the model run faster on TPUs
D. It removes the need for ERA5 initial conditions

*Answer:* B. Sampling from noise each step lets the model draw a new plausible state from the learned conditional distribution, giving sharp, distinct members. The diffusion model represents p(X(t+1) given X(t), X(t-1)). Each fresh noise draw yields a different sample of that distribution, so trajectories diverge realistically. The previous states still enter as conditioning, and forecasts still start from ERA5 plus perturbations.

## Lesson 6: Foundation models, hybrids, and where these models break

**Aurora** (Bodnar et al. 2024) asks whether the foundation-model recipe from language works for the Earth system: pretrain one large model on diverse data, then fine-tune it cheaply for many tasks. Aurora has 1.3 billion parameters and was pretrained on over a million hours of data: forecasts, analyses, reanalyses and climate simulations at different resolutions, with different variables and pressure levels.

The pretraining objective is next-step (6-hour) prediction with mean absolute error, run for 150k steps on 32 A100 GPUs, about two and a half weeks. Its fine-tuned tasks include air pollution, trained on data from CAMS, the Copernicus Atmosphere Monitoring Service, and ocean waves, compared against HRES-WAM, ECMWF's high-resolution ocean wave model.

Heterogeneous inputs need a flexible front end. Aurora's **encoder** uses Perceiver-style modules (a fixed set of learned latent vectors that cross-attend to however many input tokens arrive, so the output always has the same size) to map any set of variables and levels into one standard latent 3D representation. A **3D Swin Transformer** processor evolves that latent state in time, and a decoder maps it back to the variables a task needs.

For long rollouts, Aurora fine-tunes with **LoRA** (low-rank adaptation): each pretrained weight matrix in the attention layers stays frozen, and the model learns a small update, the product of two thin matrices of rank r, so only a few parameters train. It propagates gradients only through the last rollout step, and keeps a **replay buffer**: a pool of its own past predictions that are fed back as training inputs, so it practises on the imperfect inputs it meets deep in a rollout without backpropagating through the whole rollout.

**Animation: Aurora: one pretrained backbone, many fine-tuned tasks**
1. Pretraining on a large, mixed corpus is the expensive phase, done once.
2. Fine-tuning adapts the same backbone to new variables, like pollutants from CAMS data, at modest cost.
3. The paper reports beating 7 operational centers on all cyclone-track targets and beating HRES on 92% of 0.1 degree weather targets.

**NeuralGCM** (Kochkov et al. 2023) takes the opposite route: keep the physics, learn only what physics models handle worst. A **dynamical core** is the part of a weather or climate model that solves the fluid equations on its grid. NeuralGCM's is written in JAX (Google's Python library for array math with automatic gradients), so it is differentiable, and it solves the hydrostatic primitive equations (large-scale flow under gravity and the Coriolis force). A **learned physics** module, a neural network applied to each atmospheric column separately, predicts the effect of unresolved processes such as clouds, radiation and precipitation.

Because the solver is differentiable, the whole model is trained end to end on rollouts that grow from 6 hours to 5 days, backpropagating through hundreds of solver steps. A stochastic version is trained with a CRPS loss. It runs at 2.8, 1.4 and 0.7 degrees.

The hybrid pays off where pure MLWP struggles: stability. NeuralGCM is competitive with ML models for 1 to 10 day forecasts and with ENS for 1 to 15 days, and with prescribed sea-surface temperatures (SST, given from observations instead of predicted) it tracks global mean temperature over multiple decades. Its authors report realistic tropical cyclone frequency and tracks in 140 km climate runs.

**Animation: Headline claims, each against its own baseline (% of targets)**
1. Deterministic models: GraphCast significantly beats HRES on 90% of 1380 targets; Aurora at 0.1 degrees reports 92%.
2. Probabilistic: GenCast beats ENS on CRPS on 97.4% of 1320 targets. Aurora's fine-tuned tasks report 86% (waves vs HRES-WAM) and 74% (air quality vs CAMS).
3. Simplified view: target sets, baselines, years and metrics differ, so these bars are not a ranking of models against each other.

Where these models break, according to their own papers and WeatherBench 2:

- **Upstream dependence**: they need NWP data assimilation for initial states and reanalysis for training; research systems such as Aardvark Weather now map raw observations straight to forecasts, skipping data assimilation at forecast time.
- **Inherited bias**: they learn ERA5's errors, which is why precipitation is often excluded or treated specially.
- **Blur and extremes**: MSE training smooths long-range output; deterministic RMSE wins can hide unrealistic fields.
- **Weak spots**: GraphCast trailed HRES mostly in the stratosphere, the layer above roughly 10 to 15 km that holds the 50 hPa level, where its loss weight was low.
- **Long runs**: medium-range MLWP models like GraphCast and Pangu-Weather can drift or go unstable when rolled out for months; NeuralGCM's hybrid design targets this, as do purpose-built learned climate emulators such as Ai2's ACE2.

> **warn:** "Foundation model" here does not mean a chatbot for weather. It means one pretrained network whose weights are reused and fine-tuned across forecasting tasks.

**Quiz:** You need a 30-year climate simulation with prescribed sea-surface temperatures, and long-run stability matters more than peak 3-day accuracy. Which approach from this course fits best?
A. GraphCast rolled out for 30 years at 6-hour steps
B. Pangu-Weather's 24-hour model applied 10,950 times
C. NeuralGCM, the hybrid with a physics dynamical core and learned column physics
D. GenCast with 50 members

*Answer:* C. NeuralGCM, the hybrid with a physics dynamical core and learned column physics. NeuralGCM reports stable multi-decade runs tracking global mean temperature with prescribed SST. The pure MLWP models here were built and evaluated for medium-range (10 to 15 day) forecasting.

**Quiz:** A team has only 4 years of data for a new pollutant and wants global 5-day forecasts. Why is fine-tuning a pretrained Earth model like Aurora attractive?
A. The backbone already learned atmospheric dynamics from over a million hours of data, so only the new variables and mapping must be learned
B. Fine-tuning removes the need for any target data
C. Pretrained models do not need initial conditions
D. Fine-tuning guarantees beating CAMS on every target

*Answer:* A. The backbone already learned atmospheric dynamics from over a million hours of data, so only the new variables and mapping must be learned. This is the foundation-model argument: the expensive dynamics are learned once. Aurora fine-tuned on limited CAMS analysis data (plus CAMS reanalysis) and matched or beat CAMS on 74% of targets, not all of them.

## Sources

- [ERA5: data documentation (ECMWF Copernicus Knowledge Base)](https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation)
- [ERA5 hourly data on pressure levels from 1940 to present (Copernicus CDS)](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels)
- [Lam et al. 2022, GraphCast: Learning skillful medium-range global weather forecasting](https://arxiv.org/abs/2212.12794)
- [Bi et al. 2023, Accurate medium-range global weather forecasting with 3D neural networks (Nature)](https://www.nature.com/articles/s41586-023-06185-3)
- [Bi et al. 2022, Pangu-Weather: A 3D High-Resolution Model for Fast and Accurate Global Weather Forecast](https://arxiv.org/abs/2211.02556)
- [Price et al. 2023, GenCast: Diffusion-based ensemble forecasting for medium-range weather](https://arxiv.org/abs/2312.15796)
- [Bodnar et al. 2024, A Foundation Model for the Earth System (Aurora)](https://arxiv.org/abs/2405.13063)
- [Kochkov et al. 2023, Neural General Circulation Models for Weather and Climate](https://arxiv.org/abs/2311.07222)
- [Rasp et al. 2023, WeatherBench 2: A benchmark for the next generation of data-driven global weather models](https://arxiv.org/abs/2308.15560)
- [WeatherBench 2 website](https://sites.research.google/weatherbench/)
- [ECMWF 2025, ECMWF's AI forecasts become operational (AIFS)](https://www.ecmwf.int/en/about/media-centre/news/2025/ecmwfs-ai-forecasts-become-operational)
- [Allen et al. 2025, End-to-end data-driven weather prediction (Aardvark Weather, Nature)](https://www.nature.com/articles/s41586-025-08897-0)
- [Try it: WeatherBench 2 data and scoring code (weatherbench2, Python, xarray)](https://github.com/google-research/weatherbench2)
- [Try it: GraphCast and GenCast code (JAX; weights released for non-commercial use)](https://github.com/google-deepmind/graphcast)
- [Try it: NeuralGCM code and pretrained models (JAX)](https://github.com/neuralgcm/neuralgcm)
- [Try it: Aurora code and pretrained models (PyTorch, microsoft-aurora package)](https://github.com/microsoft/aurora)
