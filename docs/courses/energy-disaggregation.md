# Energy disaggregation (NILM): from Hart's edges to seq2point

Split one smart-meter signal into per-appliance power: Hart's edge detection and ON/OFF matching, combinatorial optimisation and factorial HMMs, neural seq2point models, and how to score them.

Applied AI · Advanced · 11 lessons · about 165 minutes · https://devdump.katkode.com/courses/energy-disaggregation

Why it matters: NILM splits one meter signal into appliance time series.

Prerequisites: [Signal processing basics: sampling, the FFT and filters](https://devdump.katkode.com/courses/signal-processing-basics.md), [Time-series forecasting: baselines, ARIMA, intervals and ML models](https://devdump.katkode.com/courses/time-series-forecasting.md)

## What you will learn

- Explain why disaggregating one aggregate signal is ill-posed and what prior knowledge each method adds
- Explain which features each sampling rate allows: harmonics and V-I shapes at kHz, steps at seconds, load shapes at half hours
- Run Hart-style steady-state edge detection, clustering and ON/OFF matching, and spot when simultaneous events break it
- Decode a two-appliance factorial HMM with Viterbi, learning its transitions by counting sub-metered states
- Compare CO and factorial HMMs, including why exact inference costs K to the power 2N per step
- Compute MAE, SAE, NEP, NDE, F1 and energy accuracy, and explain why they rank the same methods differently
- Train a small seq2point model and show how an appliance unseen in training breaks it
- Judge a NILM result by its houses, sample rate, aggregate, metric threshold and pipeline

## Lesson 1: One meter, many appliances: the disaggregation problem

A smart meter reports one number per sample: the total power the home draws. **Energy disaggregation**, also called **non-intrusive load monitoring (NILM)**, estimates how that total splits across individual appliances, using only that single measurement point. *Non-intrusive* means nobody installs a sensor on each appliance; the alternative, **sub-metering**, puts a meter on every plug or circuit and is costly to install.

The motivating use case in the Neural NILM paper by Jack Kelly and William Knottenbelt is an itemised electricity bill produced from a single whole-home smart meter.

From the prerequisite courses you know how to treat a sampled signal and how to model a time series. NILM adds one twist: the signal you observe is a **sum of hidden signals**, and you must recover the parts.

Write $y^{(i)}_t$ for the power of appliance $i$ at sample $t$, $\bar{y}_t$ for the aggregate, and $\varepsilon_t$ for everything not modelled (noise, unknown loads):

$$
\bar{y}_t = \sum_{i=1}^{N} y^{(i)}_t + \varepsilon_t
$$
*Real power adds, so the aggregate is a sum. At every sample you see one number and must infer N unknowns.*

One equation with $N$ unknowns per sample has infinitely many solutions, so the problem is **ill-posed**. Chaoyun Zhang and colleagues, in the paper that introduced seq2point (sequence-to-point, a neural method lesson 8 covers) at the AAAI 2018 conference of the Association for the Advancement of Artificial Intelligence, describe NILM as a single-channel blind source separation problem that is inherently unidentifiable. **Blind source separation** means recovering the individual source signals from their mixture without measuring the sources themselves; **single-channel** means only one mixture is recorded, here the one meter. **Unidentifiable** means different sets of parts produce exactly the same sum, so the meter data alone can never tell them apart. Every method in this course adds prior knowledge to pick one answer: appliance signatures, state models, or patterns learned from data.

Lessons 1, 4, 5, 7 and 8 share one toy house: 60 samples, one per minute, with three appliances. Lesson 6 adds a separate fridge-and-TV toy, and lessons 9 and 10 a synthetic five-house dataset.

**Animation: The toy house: when each appliance is on**
1. The fridge compressor cycles: on for 10 minutes, off for 10, three times (minutes 5-14, 25-34, 45-54). Each on period draws 120 W.
2. The kettle adds two short 2000 W spikes (minutes 18-20 and 40-41). It uses little time but a lot of energy.
3. A 60 W lamp is on from minute 10 to 44. Note minute 45: the lamp switches off in the same minute the fridge switches on. Keep an eye on it.

**Animation: What the meter actually reports (watts per minute)**
1. The aggregate: the three appliances plus 0 to 10 W of simulated measurement noise. This is the only input a NILM algorithm gets.
2. The kettle minutes stand out at about 2060 W. Anything that shares those minutes (here the lamp) is hidden under a signal 30 times larger.
3. Levels near 120 W, 180 W and 60 W are fridge, fridge plus lamp, and lamp. From minute 45 the level is about 125 W again, but it is the fridge alone, not the lamp: the meter cannot tell you that.

Two public datasets made NILM research comparable:

- **REDD**, the Reference Energy Disaggregation Data Set (J. Zico Kolter and Matthew Johnson, MIT, 2011) records whole-home current and voltage at 15 kHz, up to 24 labelled circuits at 0.5 Hz and up to 20 plug monitors at 1 Hz. The paper behind NILMTK, the Non-Intrusive Load Monitoring Toolkit (an open-source Python toolkit that lesson 7 returns to), calls it the first public dataset collected specifically for NILM; its public release has six houses.
- **UK-DALE**, UK Domestic Appliance-Level Electricity (Kelly and Knottenbelt, 2015), records five UK homes: individual appliances every 6 seconds, and whole-house signals at 16 kHz in three of them. House 1 ran for 655 days with 54 channels.

Both give **ground truth**: sub-metered appliance signals recorded alongside the mains, so you can score an algorithm.

> **warn:** Real aggregates are not the clean sum of the appliances you know about. UK-DALE reports that in House 1, with monitors on almost every appliance, only 80% of the energy was sub-metered, partly because the 52 plug monitors themselves draw about 50 W. The $\varepsilon_t$ term is never zero.

> **key:** NILM is an inverse problem: one observed sum, many hidden parts. Every algorithm you will meet differs only in what extra knowledge it uses to choose among the many decompositions that add up to the same total.

**Quiz:** At minute 47 the meter reads 122 W. Which statement is correct using only that one reading?
A. It must be the fridge, because the fridge draws 120 W
B. It could be the fridge alone, or two 60 W lamps if the house had two, so one reading cannot decide
C. It must be the lamp plus 62 W of noise
D. It is the kettle in a low-power state

*Answer:* B. It could be the fridge alone, or two 60 W lamps if the house had two, so one reading cannot decide. A single reading only constrains the sum. With three known appliances, 120 W happens to match one combination, but adding a second 60 W lamp would create a second exact match. Context over time (what changed, and when) is what breaks such ties.

## Lesson 2: Hart's NALM: steady states, step changes and signatures

George Hart, with Edward Kern and Fred Schweppe at MIT, designed the **Nonintrusive Appliance Load Monitor (NALM)** in the 1980s; their US patent 4858141 describes it, and Hart's 1992 *Proceedings of the IEEE* paper "Nonintrusive appliance load monitoring" describes it in depth. The NILMTK authors credit Hart with proposing the first algorithm for disaggregating household energy use.

The core idea, in the words of Hart's project page: if a refrigerator consumes 250 W and 200 VAR, a step increase of that size means it turned on, and a decrease of that size means it turned off.

Two units appear in that quote. Mains voltage and current swing back and forth 50 or 60 times a second; **real power** $P$, in watts (W), is the average of their product, the rate at which energy is actually used. In a motor the current lags behind the voltage, so for part of every cycle energy flows into the motor's magnetic field and then back out to the grid. That back-and-forth flow is **reactive power** $Q$, measured in VAR (volt-ampere reactive): it does no net work, but the meter can measure it.

The patent spells out a pipeline:

1. Measure real power $P$ and reactive power $Q$ at the meter and **normalise** them to a nominal voltage (the supply's rated value, for example 230 V in the UK), so a voltage sag is not mistaken for an appliance event.
2. Detect **steady-state** periods: stretches where every measurement stays within a tolerance band for a minimum time. The patent's preferred tolerance is about plus or minus 35 W or VAR over 2 seconds.
3. Record the **net change** $(\Delta P, \Delta Q)$ between consecutive steady states. These are the events, or edges.
4. **Cluster** the changes in the $\Delta P$-$\Delta Q$ plane; each tight cluster is one switching action of one appliance.
5. **Match** each positive cluster with a negative cluster of about equal and opposite size; each ON/OFF pair is one appliance.
6. Energy = power step x on-time. A lookup table names the appliance class.

$$
P_{\text{norm}} = \left(\frac{V_{\text{nominal}}}{V_{\text{observed}}}\right)^{2} P_{\text{observed}}
$$
*Voltage normalisation from Hart, as described in the NILMTK paper (exponent 2 for resistive loads; Hart found 0.7 for a fridge). A resistive load (a plain resistance R that turns current into heat, like a kettle element) draws V squared over R, so its power scales with voltage squared; multiplying by the squared voltage ratio gives its draw at nominal voltage.*

**Animation: The event-based pipeline, stage by stage**
1. Raw voltage and current come in at the meter socket. Nothing is installed inside the home.
2. Normalisation removes the effect of supply voltage changes; edge detection waits for a steady level, then records the net step between steady levels.
3. Each step becomes a point (dP, dQ), short for the changes in real and reactive power. Repeated switching of the same appliance produces a tight cluster of points.
4. A positive cluster is paired with a negative cluster of matching size. The time between paired ON and OFF events is the on-time.
5. Energy per appliance is step size times on-time, summed over all pairs. Simplified: Hart's later work adds multi-state appliance models.

Why measure reactive power at all? An inductive load is built around coils of wire, such as motor windings, whose magnetic field makes the current lag the voltage. A resistive load, such as a heating element, draws current exactly in step with the voltage, so it has no reactive power. A kettle or filament lamp is nearly resistive, so its $\Delta Q$ is near zero, while a fridge compressor motor has a large $\Delta Q$. Two appliances with the same wattage can sit far apart in the $\Delta P$-$\Delta Q$ plane. The patent's Figure 8 plots the clusters of changes exactly this way: real power on the x axis, reactive power on the y axis.

How does a meter get $Q$? It samples voltage $v$ and current $i$ many times per cycle. Real power is the average of $v \times i$ over whole cycles. **Apparent power** $S$, in volt-amperes (VA), is RMS voltage times RMS current, where RMS (root mean square) is the square root of the mean of the squared samples. When the current is a sine wave lagging the voltage by a phase angle $\varphi$, $P = S\cos\varphi$ and $Q = S\sin\varphi$, so $Q = \sqrt{S^2 - P^2}$. For a current that is not a sine wave the two routes disagree; lesson 3 computes an example.

**Animation: Same watts, different signature in the P-Q plane**
1. Hart's example fridge steps by 250 W and 200 VAR, so it sits on the line dQ = 0.8 dP.
2. A purely resistive 250 W load (hypothetical heater) has the same dP but lies on dQ = 0. In P alone the two would collide; in the P-Q plane they separate.

The method rests on what the NILM review by Klemenjak and Goldsborough calls Hart's **switch continuity principle**: in a short enough interval, the number of appliances changing state is small, ideally zero or one. That is what lets one observed step be read as one appliance's switching. The sample rate must be high enough to see steady periods between events.

> **warn:** Event-based methods need step changes. Hart's own NALM page lists three appliance classes: ON/OFF (bulbs, toasters), multi-state (washing machines, dishwashers with fill, rinse and spin states) and continuously variable (light dimmers, variable-speed tools). The last class is hard to monitor nonintrusively because it does not generate step changes in power.

**Quiz:** A 1500 W kettle and a 1500 W space heater (both nearly resistive) live in the same house. Which feature from Hart's pipeline separates them best?
A. Nothing in a single (dP, dQ) step; you need other cues such as typical duration or time of day
B. Their reactive power steps, since dQ differs
C. Voltage normalisation, since it rescales each appliance differently
D. The steady-state tolerance of 35 W

*Answer:* A. Nothing in a single (dP, dQ) step; you need other cues such as typical duration or time of day. Both are resistive, so dQ is near zero for both and dP matches: the two points land in one cluster. Reactive power only helps when the loads differ in it. Normalisation is applied to the aggregate, not per appliance. Separating them needs extra features such as on-duration or usage patterns, which is why later models add temporal structure.

**Quiz:** The supply voltage rises from 230 V to 240 V while every appliance stays on. What happens without voltage normalisation?
A. Nothing, power does not depend on voltage
B. The meter reports reactive power instead
C. Only the fridge is affected because it has a motor
D. Resistive loads draw more power, the aggregate steps up, and the edge detector may report a spurious event

*Answer:* D. Resistive loads draw more power, the aggregate steps up, and the edge detector may report a spurious event. A resistive load draws power proportional to voltage squared, so every resistive appliance draws more and the total steps up with no appliance switching. Normalising to a nominal voltage removes that step, which is why Hart's pipeline normalises before edge detection.

## Lesson 3: Sampling rate decides the features: high- vs low-frequency NILM

Picture two loads that each draw 100 W: a filament lamp and a laptop power supply. A meter that reports one number per minute sees 100 W for both. A meter that records the current waveform 16,000 times a second sees two very different shapes.

So before any algorithm runs, the meter has already decided what is knowable: which quantities it records and how often. This lesson orders the sampling regimes and shows, with computed waveforms, what each one can and cannot see.

Three regimes matter in practice:

- **High frequency (kHz)**: the raw voltage and current waveforms. REDD records mains at 15 kHz and UK-DALE at 16 kHz (lesson 1); the PLAID dataset records at 30 kHz. With 50 Hz mains, 16 kHz is 320 samples per cycle, enough to see the shape of each cycle.
- **Low frequency**: Klemenjak, Makonin and Elmenreich define a low sampling rate as 1 to 60 samples per minute. Each sample is power averaged over its interval, so only the level and its steps survive. UK-DALE's appliance channels (6 s) and REFIT (a dataset of 20 UK houses at 8 s, lesson 11) live here, and so does everything in lessons 2 and 4 to 10.
- **Billing interval data**: in Great Britain, Ofgem describes smart meters that record consumption for every half hour. One reading then averages a 3-minute kettle boil with 27 other minutes.

$$
i(t) = \sum_{h=1}^{\infty} I_h \sin\left(2\pi h f_0 t + \theta_h\right)
$$
*A current that repeats every mains cycle is a sum of sines: the fundamental (h = 1) at mains frequency f0 and harmonics h = 2, 3, 4 and so on at its multiples (the three loads below have only odd ones). The FFT from the signal processing prerequisite measures each amplitude I_h from sampled cycles.*

Build three synthetic 100 W loads on 230 V, 50 Hz mains, sampled at 16 kHz:

- a **resistive** lamp, where current is voltage divided by resistance, $i = v/R$;
- a **motor-like** load whose sine-wave current lags the voltage by $\varphi = 36.9^\circ$;
- a simplified **electronic power supply**: a rectifier charging a capacitor draws current only near the voltage peaks (here, whenever $|v|$ exceeds 85% of its peak).

The **power factor** is $P/S$, real power over apparent power. It is 1 for a resistive load and below 1 when current is shifted or distorted.

```
import numpy as np
fs, f0, Vrms = 16000, 50, 230.0            # 16 kHz, UK mains
t = np.arange(fs) / fs                     # one second, 50 cycles
v = Vrms * np.sqrt(2) * np.sin(2 * np.pi * f0 * t)
Vp = v.max()

lamp = v / (Vrms**2 / 100)                 # resistive: i = v / R
phi = np.arccos(0.8)                       # motor-like: lags by phi
motor = 100 / (Vrms * 0.8) * np.sqrt(2) * np.sin(2 * np.pi * f0 * t - phi)
raw = np.maximum(0, v - 0.85 * Vp) - np.maximum(0, -v - 0.85 * Vp)
psu = raw * 100 / np.mean(v * raw)         # simplified rectifier: peaks only

for name, i in [("lamp", lamp), ("motor", motor), ("psu", psu)]:
    P = np.mean(v * i)                     # real power
    S = Vrms * np.sqrt(np.mean(i**2))      # apparent power
    I = np.abs(np.fft.rfft(i)) / len(i) * 2    # 1 Hz bins
    h = [100 * I[k * f0] / I[f0] for k in (3, 5, 7)]
    print(f"{name:5s} P={P:5.1f} W  S={S:5.1f} VA  PF={P/S:.3f}  "
          f"H3={h[0]:4.1f}%  H5={h[1]:4.1f}%  H7={h[2]:4.1f}%")
```
*Run with NumPy 2.0. Output:
lamp  P=100.0 W  S=100.0 VA  PF=1.000  H3= 0.0%  H5= 0.0%  H7= 0.0%
motor P=100.0 W  S=125.0 VA  PF=0.800  H3= 0.0%  H5= 0.0%  H7= 0.0%
psu   P=100.0 W  S=134.6 VA  PF=0.743  H3=77.4%  H5=43.0%  H7=11.9%*

**Animation: Three 100 W loads, seen at 16 kHz**
1. Real power P in watts: identical, 100 W each. A meter that only reports P cannot tell these loads apart.
2. Apparent power S = Vrms x Irms in VA: 100, 125 and 134.6. Both non-resistive loads draw more current than their real power needs.
3. Reactive power of the 50 Hz component, in var: 0, 75 and 0. Q separates the motor, but the power supply's fundamental current is in phase, so in the P-Q plane it sits on top of the lamp. The S-and-P route gives it 90 var: distortion, not phase shift.
4. Third harmonic as a percentage of the fundamental: 0, 0 and 77.4. The power supply's peaky current is rich in odd harmonics; the two sine-wave currents have none.
5. Fifth harmonic: 0, 0 and 43.0 percent. Harmonics are what separate the lamp from the power supply, and they exist only in waveform data.

A second way to read the same waveforms is the **V-I trajectory**: plot instantaneous current against instantaneous voltage over one cycle. A resistive load traces a straight line, since $i = v/R$ at every instant. A sine-wave current shifted by $\varphi$ traces an ellipse whose area grows with $\varphi$. A load that conducts only near the peaks traces a curve that is flat through the middle and steep at the ends.

**Animation: V-I trajectories over one mains cycle**
1. The lamp: current is voltage over 529 ohms at every instant, so the trajectory is a straight line through the origin.
2. The motor-like load at phi = 0.64 rad (power factor 0.8): an ellipse. Drag phi to 0 and it collapses to a line; larger phi opens it. Enclosed area tracks the phase shift.
3. The simplified power supply: zero current until the voltage passes 276 V, then a steep rise to 1.35 A. Flat middle segment, steep ends. Simplified: a real rectifier's pulse also leans in time.
4. All three together. Same 100 W of real power, three different shapes. A classifier on shape features can tell them apart; a 1-minute power reading cannot.

Taha Hassan, Fahad Javed and Naveed Arshad (IEEE Transactions on Smart Grid, 2014) turned the V-I trajectory into numeric features: looping direction (the sign of the phase difference), enclosed area (proportional to the phase difference), non-linearity of the mean curve, number of self-intersections (which signals higher-order harmonics), slope of the middle segment (near zero for power-electronic loads) and span. On switching events from REDD they report that these features gave better or generally comparable classification precision than real and reactive power or harmonic content, across several classifiers.

**Predict:** Now average each load's real power over one minute, as a 1-minute meter would. Which of the three can you still tell apart? And what about the 1500 W kettle and 1500 W heater from lesson 2's quiz, measured at 16 kHz?

*Answer:* None of the three: each minute reads exactly 100.0 W, because averaging $v \times i$ discards both the phase shift and the harmonics. If the meter also reports $Q$, the motor separates, but the lamp and power supply stay identical.

The kettle and heater do not separate even at 16 kHz: running the same code for two 1500 W resistive loads gives identical straight-line trajectories, power factor 1.000 and 0.0% harmonics. A higher sampling rate only helps when the loads differ electrically.

**Animation: What one reading per interval keeps (watts)**
1. Fifteen 1-minute readings: a 150 W background and a 3-minute 2000 W kettle boil. The step is obvious, so edge detection works.
2. Averaged to 15 minutes the boil becomes one 550 W reading: (12 x 150 + 3 x 2150) / 15. No step and no duration are left.
3. If the next 15 minutes stay at 150 W, the half-hour reading is 350 W, exactly what a 200 W load on for the whole half hour would give. At this rate the kettle is unidentifiable.

For high-frequency appliance work the standard public dataset is **PLAID**, the Plug-Load Appliance Identification Dataset. It was first released by Jingkun Gao, Suman Giri, Emre Kara and Mario Berges at BuildSys 2014, and Roberto Medico and colleagues described the current version in *Scientific Data* in 2020: 1876 records of individually metered appliances of 17 types (330 makes and models) from 65 locations in Pittsburgh, sampled at 30 kHz, plus 1314 records of 13 types operating together. Each record covers a few seconds including the appliance's switch-on, so the typical task is **appliance identification**: supervised classification of a short window around a switching event, not estimating power over days.

> **key:** Pick the meter before the algorithm. Waveform data (kHz) supports harmonic and V-I features; second-to-minute power data supports steps, levels and learned models; half-hourly data supports daily load shapes, not individual short appliance runs.

> **warn:** Waveform rates are not free. At 16 kHz with one voltage and one current channel stored as 16-bit integers, a home produces 64 kB per second, about 5.5 GB per day before compression, versus 1440 numbers per day at 1-minute resolution. That cost is why most deployed NILM work uses low-rate data.

**Quiz:** A laptop power supply and a filament lamp both draw 100 W, and the meter reports real and reactive power every second. Which addition would most directly separate them?
A. Sampling P and Q faster, at 10 samples per second
B. Voltage normalisation
C. Recording the current waveform at kHz rates and using harmonic or V-I shape features
D. A longer steady-state tolerance window

*Answer:* C. Recording the current waveform at kHz rates and using harmonic or V-I shape features. Both loads have the same P and essentially zero fundamental Q, so any amount of P and Q data leaves them identical. Their current waveforms differ: the power supply's has large odd harmonics and a flat-middle V-I trajectory. Normalisation and steady-state settings act on the same two numbers.

**Quiz:** A utility offers you half-hourly readings from 10,000 homes. Which NILM goal is realistic with that data?
A. Counting kettle boils per home per day
B. Estimating each home's always-on base load and daily or seasonal load shape
C. Classifying appliances by V-I trajectory
D. Running Hart's ON/OFF matching for the fridge

*Answer:* B. Estimating each home's always-on base load and daily or seasonal load shape. Half-hour averages erase short steps and durations, so per-boil counts and fridge ON/OFF pairs are gone, and V-I shapes need waveform data. What survives is slow structure: the minimum level overnight (a base-load estimate) and the shape of consumption over a day or a year, plus long large loads such as electric heating or electric-vehicle charging.

## Lesson 4: Running edge detection and ON/OFF matching on the toy house

Now apply a simplified version of Hart's pipeline to the toy aggregate. Our toy has only real power, one sample per minute, so the steps are:

1. **Edge detection**: take the first difference $\Delta_t = \bar{y}_t - \bar{y}_{t-1}$ and keep samples where $|\Delta_t| > 30$ W.
2. **Clustering**: group the edge magnitudes $|\Delta_t|$ with 1-D k-means, $k = 3$: repeatedly assign each value to the nearest of 3 centres, then move each centre (also called a centroid) to the mean of its values.
3. **Matching**: an ON edge opens an interval for its cluster; the next OFF edge of the same cluster closes it.
4. **Assignment**: each closed interval gets the cluster's mean step as its power.

**Animation: First differences of the aggregate (W)**
1. Each cell is the change from the previous minute. Noise moves the level by at most 10 W when no appliance switches.
2. Threshold |dP| > 30 W keeps 11 edges (green). The 30 W threshold sits between the 10 W noise and the smallest real step.
3. Two edges look odd. Minute 10 shows +51, not +60, because noise fell by 9 W in the same minute. Minute 45 shows +64: the lamp went off (-60) while the fridge came on (+120), so the meter sees only the net +64 (noise included).

Our toy uses raw first differences, but Hart's pipeline first waits for **steady states**, and that matters when a switch-on is not a clean step. Suppose, hypothetically, a fridge's first minute reads high before it settles: the lamp alone gives about 60 W, the fridge's first minute pushes the total to 360 W, then the total settles at about 180 W. First differences report two events, +301 and -179 W, neither of them the fridge's real 120 W. The steady-state rule (here: consecutive readings within 35 W, held for at least 2 samples, a per-minute stand-in for the patent's 35 W over 2 seconds) skips the transient minute and reports one step between the two steady levels.

**Animation: First difference versus steady-state step on a start-up spike (W)**
1. A lamp at about 60 W, then a fridge switches on with one high first minute (360 W) before settling near 180 W total.
2. Thresholding first differences at 30 W finds two edges, +301 and -179. Clustering would invent a 300 W appliance switching on and a 180 W one switching off.
3. Steady-state detection: minutes 0 to 2 form one steady level (mean 60), minutes 4 to 7 another (mean 180.5). Minute 3 belongs to neither. The single event is +120.5 W, the fridge.

Multi-state appliances break one-to-one matching in a different way. A washing machine that heats at about 2 kW, washes at about 200 W and spins at about 400 W produces steps of several sizes, so clustering yields several clusters for one appliance, and its heater-on step may be followed by an off step of another size. ON/OFF pairs then do not match. Hart's later work models such appliances as finite-state machines; lesson 9 shows what happens when a method lacks such a model.

**Animation: The 11 edges, clustered by size**
1. The edges in time order. Signs say ON (+) or OFF (-); magnitudes say which appliance.
2. 1-D k-means on |dP| converges to centroids 57.5, 118.8 and 2001.8 W. Naming the clusters lamp, fridge and kettle is the lookup-table step.
3. The +64 edge at minute 45 lands in the lamp cluster (|64 - 57.5| is smaller than |64 - 118.8|). The algorithm now believes the lamp switched ON at minute 45.

**Predict:** The lamp has been on since minute 10 (its +51 edge). Now a lamp ON edge arrives at 45 and a fridge OFF edge arrives at 55, but the fridge is not on according to the matcher. Predict the lamp and fridge estimates for minutes 45 to 59.

*Answer:* The lamp is already on, so the second ON edge is dropped. No lamp OFF edge ever arrives, so the lamp interval stays open to the end: **lamp estimated on for minutes 10 to 59**. The fridge OFF at 55 has no open ON, so it is dropped too: **fridge estimated off for minutes 45 to 54**. One collision causes two errors, 15 false-positive lamp minutes and 10 missed fridge minutes.

**Animation: ON/OFF matching, edge by edge**
1. Edge detection keeps 11 of the 59 differences.
2. Clustering assigns each edge to lamp, fridge or kettle.
3. Minute 5, +121: fridge ON. The fridge interval opens.
4. Minute 15, -115: fridge OFF closes the interval (5, 15). Kettle pairs (18, 21) and (40, 42) and fridge (25, 35) follow the same way.
5. Minute 45, +64 labelled lamp, but the lamp is already on since minute 10. The edge is silently dropped.
6. Minute 55, -113: fridge OFF, but no fridge interval is open. Dropped again.
7. End of data: the lamp interval is still open, so it is closed at minute 60. Five pairs in total.

**Animation: Ground truth versus the event-based estimate**
1. Estimates use the cluster centroids, rounded, as power: fridge 119 W, kettle 2002 W, lamp 58 W. The kettle is perfect in timing.
2. The errors all trace back to minute 45: the third fridge cycle is missed and the lamp never switches off. The kettle, whose edges never collide, is untouched.

> **key:** Event-based NILM reads each step as one appliance switching. When two appliances switch inside one sample, the switch continuity assumption breaks: the net step looks like a third, unrelated appliance, and the ON/OFF bookkeeping fails for both. Higher sample rates make such coincidences rarer but never impossible.

**Quiz:** Which change to the toy pipeline would most directly avoid the minute-45 failure?
A. Raise the edge threshold from 30 W to 70 W
B. Use more clusters in k-means
C. Sample faster so the lamp-off and fridge-on events fall in different samples
D. Use the cluster median instead of the mean as each appliance's power

*Answer:* C. Sample faster so the lamp-off and fridge-on events fall in different samples. The failure comes from two events sharing one sample. Faster sampling separates them into two clean edges (-60 then +120). A 70 W threshold would drop the +64 edge but also the lamp's real +51 ON edge, and the fridge would still have no ON edge at 45. More clusters or a median do not undo a merged edge.

**Quiz:** In this toy, which appliance would also be hurt if its ON edge merged with another event, given how the matcher is written?
A. Any appliance: a merged ON edge leaves that appliance's later OFF edge unmatched and dropped
B. None: only the lamp can be affected
C. Only the kettle, because its step is largest
D. Only appliances whose step is below the threshold

*Answer:* A. Any appliance: a merged ON edge leaves that appliance's later OFF edge unmatched and dropped. The matcher drops an OFF edge whenever no ON is open for that cluster. Any appliance whose ON edge gets merged into a differently sized step loses that whole interval, exactly as the fridge did at minutes 45 to 54.

## Lesson 5: Combinatorial optimisation and factorial HMMs

Instead of reading edges, a second family of methods works on the **levels**. NILMTK ships two benchmark algorithms of this kind.

**Combinatorial optimisation (CO)**, which NILMTK attributes to Hart's 1992 paper, assumes each appliance has a few known power levels (learned from sub-metered training data). At each sample it picks the combination of appliance states whose summed power is closest to the aggregate:

$$
\hat{x}_t = \arg\min_{x_t} \left| \bar{y}_t - \sum_{n=1}^{N} \hat{y}^{(n)}_t(x^{(n)}_t) \right|
$$
*For each sample, try every combination of appliance states, add up each appliance's modelled power in its chosen state, and keep the combination whose sum is closest to the meter reading. With K states per appliance and N appliances there are K to the power N combinations to check.*

**Animation: CO on the toy: |aggregate minus combination| for six minutes**
1. Rows are minutes, columns the 8 on/off combinations of fridge (F), kettle (K) and lamp (L) with model powers 120, 2000 and 60 W. Each cell is the residual in watts.
2. CO picks the smallest residual in each row (highlighted). At minute 47, the fridge-only column wins with 2 W: CO gets the minute-45 collision right, because it never looks at edges.
3. Run over all 60 minutes, CO recovers every appliance exactly on this toy: MAE 0 W and F1 1.0 for all three (F1 is an on/off detection score, 1 at best; lesson 7 defines it). Simplified: the appliance models here are the true powers and the noise is tiny.

**Predict:** Add a 120 W television to the toy house. At minute 47 the reading is 122 W. What does CO do now?

*Answer:* Two combinations now sum to exactly 120 W: fridge alone and TV alone. Both have residual 2 W, so CO has a **tie** it cannot break; whichever it picks, it may be wrong for whole stretches. CO treats each sample independently, so it cannot use the fact that the level appeared together with a fridge-sized step at minute 45, or that the fridge was cycling every 20 minutes. The NILMTK paper also notes CO resembles the subset-sum problem (pick numbers from a list that add up to a target) and is NP-complete (no known algorithm solves every case quickly as the list grows).

The **factorial hidden Markov model (FHMM)** adds time. Each appliance is its own **hidden Markov model (HMM)**: a hidden state (off, on, or several on-levels) that evolves with transition probabilities, and an emitted power for each state. *Hidden* because the meter never sees the state, only power; *Markov* because the next state depends only on the current one, through a table such as the probability that the fridge is on next minute given it is on now. *Factorial* because the whole house's state is built from independent factors, one chain per appliance (independent until the meter's sum is observed, which couples them). The meter observes the sum of all emissions. Because states persist, a fridge that just turned on is likely still on next minute, which breaks ties CO cannot.

The price is size. An FHMM is equivalent to one big HMM whose state is the joint state of every appliance: $K$ to the power $N$ joint states, and a square transition matrix with that many rows and that many columns. **Exact inference** means finding the single most likely sequence of joint states over all $T$ samples, by dynamic programming (the Viterbi algorithm): at each of the $T$ steps, every one of the $K$ to the power $N$ joint states checks every one of the $K$ to the power $N$ states it could have come from. That is $K$ to the power $2N$ work per step, so this naive loop costs $O(T K^{2N})$ (updating one chain at a time cuts that to about $O(T N K^{N+1})$, still exponential in $N$). Lesson 6 runs it by hand.

**Animation: A factorial HMM: independent chains, one summed observation**
1. Each appliance is its own Markov chain over time. Transition probabilities encode habits such as the fridge staying on for several minutes.
2. The observed aggregate at each time is the sum of the three emitted powers plus noise. Only these bottom nodes are seen.
3. Inference must decode all chains jointly. With two states each, the toy has 2^3 = 8 joint states; the transition matrix of the equivalent HMM has 64 entries.

**Animation: How the joint state space explodes**
1. Two-state appliances: the toy's 3 appliances give 8 joint states; 20 appliances give about a million. NILMTK reports that the transition matrix for just 14 two-state appliances needs 8 GB of RAM.
2. REDD's FHMM baseline used 4 states per device and typically about 20 devices per home: 4^20, about 1.1 x 10^12 joint states. Kolter and Johnson therefore used blocked Gibbs sampling (lesson 6) instead of exact inference.

> **warn:** Do not read CO's perfect toy score as "CO beats event detection". CO was given the exact appliance powers and only three appliances with no sum collisions. Add one appliance whose power equals a sum of others, or real-world power that drifts, and per-sample matching breaks while temporal models degrade more gracefully.

**Quiz:** A house has 10 appliances with 3 states each. How many joint states does the equivalent single HMM have?
A. 30
B. 59,049
C. 1,000
D. 3,628,800

*Answer:* B. 59,049. Joint states are K to the power N = 3^10 = 59,049. 30 would be K times N (independent chains, which is what approximate methods exploit), 1,000 is 10^3 with base and exponent swapped, and 3,628,800 is 10 factorial.

## Lesson 6: Decoding a factorial HMM by hand: Viterbi on two appliances

Recall the tie from lesson 5's predict block: a fridge and a TV both draw 120 W. Suppose the meter reads about 121 W for ten minutes and then drops to 4 W. CO scores each minute alone, so every minute is a coin flip between fridge and TV.

A factorial HMM asks a different question: which complete story of switching, minute by minute, is most probable? That needs two ingredients, how each appliance tends to switch and what power each joint state produces, and one algorithm, Viterbi, to search all stories at once.

**Step 1: learn the transitions by counting.** In a house with sub-meters you can read each appliance's on/off state directly, then count. This is a second toy, separate from the 60-minute house: a house with only a fridge and a TV. Its training data: the fridge's sub-meter shows 20 minutes off then 10 on, repeated 20 times; the TV's shows 2 hours off then 1 hour on, 4 times.

The probability of moving from state $a$ to state $b$ is the number of $a$-to-$b$ steps divided by all steps out of $a$. The fridge stays on with probability $180/199 = 0.905$ and turns on from off with $20/400 = 0.05$. The TV stays on with $236/239 = 0.987$ and turns on with $4/480 = 0.008$. These two small tables are all the habits the model knows.

$$
A = A_F \otimes A_T, \qquad P\big((f,t) \to (f',t')\big) = A_F[f,f']\,A_T[t,t']
$$
*The chains are independent, so a joint move's probability is the product of each appliance's move. Writing that out for all 4 x 4 pairs of joint states (none, TV, F, F+TV) is the Kronecker product, which is how NILMTK's exact FHMM combines appliance models.*

**Step 2: emissions.** Each joint state $s$ predicts a total power $\mu_s$: 0, 120, 120 and 240 W. A reading $y_t$ is scored with a Gaussian of standard deviation $\sigma = 10$ W around $\mu_s$; its log-probability is $-(y_t - \mu_s)^2 / (2\sigma^2)$ plus a constant.

**Step 3: Viterbi.** Let $\delta_t(s)$ be the log-probability of the best path that ends in state $s$ at time $t$. Each step keeps, for every state, only the best way in, and remembers where it came from in a **back-pointer** $\psi_t(s)$. At the end, start from the best final state and follow the back-pointers backwards.

$$
\delta_t(s) = \log b_s(y_t) + \max_{s'}\big[\delta_{t-1}(s') + \log A_{s's}\big], \qquad \psi_t(s) = \arg\max_{s'}\big[\delta_{t-1}(s') + \log A_{s's}\big]
$$
*Dynamic programming: the best path into s at time t extends the best path into some s' at t minus 1. Keeping one number per state per step is what avoids listing every path.*

**Animation: Viterbi on 12 minutes: log10 delta relative to the best state**
1. Columns are the 12 readings in watts. At t = 0 the meter reads 3 W: 'none' is best (0); the others are about 32 orders of magnitude less likely. Values below -40 are shown as -40.
2. The level jumps to 124 W. F and TV both fit the reading equally, but F wins by 0.8 in log base 10 (a factor of about 6): the fridge turns on far more often (0.05 versus 0.008 per minute).
3. Through minute 10 the TV row creeps up from -0.8 to -0.6: each minute the TV story pays 0.987 x 0.95 while the fridge story pays 0.905 x 0.992. Long runs favour the TV.
4. At 4 W 'none' is best again. Its back-pointer says it was reached from F, because the fridge turns off 7.6 times more often than the TV (0.096 versus 0.013).
5. Follow back-pointers from the end: none, then F for minutes 1 to 10, then none. The decoded story is a 10-minute fridge cycle, a judgment CO could not make.

What decided it? Over the whole path, the fridge story wins at the start (turn-on 0.05 versus 0.008) and at the end (turn-off 0.096 versus 0.013), while the TV story gains about 4.5% per minute in the middle. For this 10-minute run the fridge path is 33 times more probable. Rerunning with longer runs of 121 W, the decoder says fridge for runs up to 88 minutes and TV from 89 minutes on: the FHMM uses **duration**, information CO throws away.

```
import numpy as np
def count_A(s):                      # transition counts from a sub-meter
    A = np.zeros((2, 2))
    for a, b in zip(s[:-1], s[1:]): A[a, b] += 1
    return A / A.sum(1, keepdims=True)
A_f = count_A(([0]*20 + [1]*10) * 20)   # fridge: 20 min off, 10 on
A_t = count_A(([0]*120 + [1]*60) * 4)   # TV: 2 h off, 1 h on
A = np.kron(A_f, A_t)                # joint states: none, TV, F, F+TV
mu = np.array([0, 120, 120, 240.])   # summed power of each joint state
names = ["none", "TV", "F", "F+TV"]

def viterbi(y, pi, sigma=10.0):
    logB = -0.5 * ((y[:, None] - mu) / sigma) ** 2
    logA = np.log(A)
    delta = np.log(pi) + logB[0]
    back = []
    for t in range(1, len(y)):
        cand = delta[:, None] + logA     # rows: from, cols: to
        back.append(cand.argmax(0))
        delta = cand.max(0) + logB[t]
    path = [int(delta.argmax())]
    for bp in reversed(back):
        path.append(int(bp[path[-1]]))
    return [names[s] for s in path[::-1]]

pi = np.array([0.97, 0.01, 0.01, 0.01])
for L in (10, 60, 80, 120):
    y = np.array([3.] + [121.] * L + [4.])
    print(L, "min at 121 W:", viterbi(y, pi)[1])
```
*A complete two-appliance FHMM Viterbi in NumPy (log space, constant terms dropped). Output:
10 min at 121 W: F
60 min at 121 W: F
80 min at 121 W: F
120 min at 121 W: TV*

**Predict:** Take the 60-minute run, which decodes as fridge, and cut the series off before the drop: the window ends while the meter still reads 121 W. What does Viterbi decode for those 60 minutes now?

*Answer:* **TV.** Without the final drop, any run longer than 41 minutes decodes as TV, because the fridge's frequent turn-off is no longer rewarded at the end. With the drop observed, the same 60 minutes flip to fridge.

A later reading changed the decision about earlier minutes. Viterbi is an offline decoder: it scores whole sequences. A system that must label the current minute right now has strictly less information.

**The cost, numerically.** Each step, every one of the $K^N$ joint states checks every predecessor, $K^{2N}$ operations in the naive loop. Two two-state appliances: 16 per step. The three-appliance toy house: 64. Ten two-state appliances: 1,048,576. REDD's setup of about 20 appliances with 4 states each: $16^{20} \approx 1.2 \times 10^{24}$ per step, for every sample. Exact decoding is a teaching tool, not a deployment plan.

**Where real parameters come from.** NILMTK's `fhmm_exact` fits one `hmmlearn` `GaussianHMM` per appliance on that appliance's sub-metered power. Its `fit` runs **expectation-maximisation (EM)**: alternately infer the hidden states given the current parameters, then re-estimate state means, variances and transitions from those inferred states. The per-appliance models are combined with Kronecker products for start and transition probabilities and summed means for every state combination, then the combined model's `predict` decodes the mains. Our counting is the re-estimation step with the states already known, which sub-meters nearly give you. Both routes need sub-metered training houses.

**When exact decoding is too big.** For REDD's setup of about 4 to the power 20 joint states, neither the transition table nor the Viterbi loop fits in any computer, so Kolter and Johnson sampled instead of decoding exactly.

Blocked Gibbs sampling, as the REDD paper describes it, fixes the hidden states of every chain but one, draws a new state sequence for that one chain given the rest, then moves to the next chain, repeating until the samples settle. Each draw handles one appliance's $K$ states, so the $K$ to the power $N$ joint states are never listed.

**Animation: One blocked Gibbs sweep on the two-appliance house**
1. Start from any guess for both chains, for example CO's answer. Nothing has been sampled yet.
2. Hold the TV sequence fixed and subtract its power. What remains is a one-appliance problem: draw a whole new fridge sequence from its 2-state HMM given that residual.
3. Now hold the new fridge sequence fixed and draw a TV sequence the same way. One sweep is done; repeat until the draws settle. Each draw costs one chain's K states, never K to the N.

AFAMAP takes a different route: no sampling at all. Kolter and Tommi Jaakkola (at AISTATS 2012, the International Conference on Artificial Intelligence and Statistics) made FHMM inference practical with **AFAMAP** (additive factorial approximate MAP). **MAP**, maximum a posteriori, means the single most probable assignment of hidden states given the observed signal; the **posterior** is that probability of the states given the data.

AFAMAP combines three ideas: model the **difference signal** $\bar{y}_t - \bar{y}_{t-1}$ as well as the total (Hart's edges reappear inside a probabilistic model), add a **robust mixture component** with an $\ell_1$ penalty that soaks up unmodelled loads, and constrain the posterior so **at most one chain changes state per time step**. The robust component is an extra power signal, outside every appliance model, that may take any value, so it can stand in for a device nobody modelled. An $\ell_1$ penalty charges in proportion to absolute size; here it is applied to the component's jumps from one sample to the next, so the component changes rarely and stays flat in between, like an unknown appliance, and the model leans on it only where the appliance models cannot explain the power. The result is a convex quadratic program relaxation: the 0 or 1 state choices are relaxed to continuous values, the objective is quadratic, and because the problem is convex (bowl-shaped) there are no local optima; the relaxed values are then rounded back to on or off. Its cost grows roughly linearly in the number of HMMs.

> **key:** An FHMM beats CO by using time: transition probabilities learned from sub-meters encode how long each appliance stays on and how often it switches. Exact Viterbi finds the most probable whole story but costs K to the 2N per step; Gibbs sampling and AFAMAP trade exactness for cost that grows with the number of chains, not the number of joint states.

**Quiz:** In the 12-minute example, the fridge and TV fit every reading equally well. Why does the decoded path still name the fridge?
A. The emission model gives the fridge a smaller sigma
B. The transition probabilities make a short on-run starting and ending sooner far more likely for the fridge than for the TV
C. Viterbi always picks the first appliance in the list when scores tie
D. The fridge's power is learned to be closer to 121 W

*Answer:* B. The transition probabilities make a short on-run starting and ending sooner far more likely for the fridge than for the TV. Both joint states predict 120 W with the same sigma, so emissions cancel. The difference is entirely in the transitions: the fridge turns on and off much more often, which outweighs the TV's higher probability of staying on over a 10-minute run. For runs of 89 minutes or more the TV wins instead.

**Quiz:** Why does the one-change-per-step constraint in AFAMAP make sense for energy data?
A. Appliances are physically prevented from switching together
B. It forces the kettle to be modelled separately
C. It removes the need for training data
D. It restates the switch continuity principle: at short sample intervals, simultaneous switching is rare, and the constraint shrinks the search enormously

*Answer:* D. It restates the switch continuity principle: at short sample intervals, simultaneous switching is rare, and the constraint shrinks the search enormously. Simultaneous switches are possible (our minute 45), but rare at short sampling intervals. Assuming at most one change per step turns an exponential joint search into one over N single-chain changes, which is what makes the convex relaxation efficient. It is a modelling assumption, so it will occasionally be wrong.

**Quiz:** You add a third two-state appliance to the exact FHMM. By what factor does the naive Viterbi loop's work per time step grow?
A. 2
B. 16
C. 8
D. 4

*Answer:* D. 4. Work per step is K to the power 2N. Going from N = 2 to N = 3 with K = 2 takes it from 16 to 64, a factor of K squared = 4: the number of joint states doubles, and each of them now checks twice as many predecessors.

## Lesson 7: Scoring a disaggregation: MAE, NEP, NDE and F1

The NILMTK paper (Nipun Batra, Jack Kelly, Oliver Parson and colleagues, 2014) points out a practical problem: papers on REDD used four slightly different accuracy metrics, so their numbers could not be compared. NILMTK fixed a common pipeline and a shared metric suite. The current NILMTK code defines, per appliance with truth $y_t$ and estimate $\hat{y}_t$ over $T$ samples:

$$
\text{MAE} = \frac{1}{T}\sum_t |\hat{y}_t - y_t| \qquad \text{NEP} = \frac{\sum_t |y_t - \hat{y}_t|}{\sum_t y_t} \qquad \text{NDE} = \sqrt{\frac{\sum_t (y_t - \hat{y}_t)^2}{\sum_t y_t^2}}
$$
*MAE averages the absolute error, in watts. NEP (normalised error in assigned power) divides total absolute error by the appliance's true total. NDE (normalised disaggregation error) is the square root of total squared error over the sum of squared true power. Both are unitless.*

Zhang and colleagues add a fourth number, the **signal aggregate error (SAE)**: the relative error in an appliance's total energy over a period (they use one day), where $r = \sum_t y_t$ and $\hat{r} = \sum_t \hat{y}_t$. It ignores *when* the energy was used, so a model can score well on SAE with poor timing; they note it suits daily usage reports. The reporting problem did not go away. In 2020, Klemenjak, Makonin and Elmenreich (lesson 11) still found no accepted format for reporting test setups and accuracy, and pointed to Stephen Makonin and Fred Popowich's 2015 unified reporting approach as one candidate.

$$
\text{SAE} = \frac{|\hat{r} - r|}{r}
$$
*For the toy's event method: fridge |39.67 - 60| / 60 = 0.339 (equal to its NEP: every error is an under-estimate), lamp |48.33 - 35| / 35 = 0.381 (below its NEP of 0.448, because its 2 W under-estimates partly cancel its 58 W over-estimates), kettle 0.001 (totals: see the energy chart below).*

For **F1**, NILMTK turns each sample into an on/off label with a 10 W threshold (below 10 W is off), then counts time slices: a **true positive** is a slice where the appliance is on and predicted on, a **false positive** is predicted on while off, a **false negative** is predicted off while on. Precision, $TP/(TP+FP)$, is the share of slices predicted on that really were on; recall, $TP/(TP+FN)$, is the share of really-on slices that were found. F1 is their harmonic mean: two times precision times recall, divided by precision plus recall, which stays low if either one is low. Note that this F1 is about time slices, not about detecting switching events.

**Animation: Minutes 40-59: where the event method's errors come from**
1. Truth and estimate side by side for the last 20 minutes, in watts.
2. Fridge: 10 false negatives (minutes 45-54), each off by 120 W. Earlier cycles were right except a 1 W offset (119 vs 120) on 20 minutes.
3. Lamp: 15 false positives (minutes 45-59), each off by 58 W, plus a 2 W offset on the 35 true minutes.

Working the fridge through by hand: absolute error is $20 \times 1 + 10 \times 120 = 1220$ W-minutes over 60 minutes, so MAE $= 20.33$ W. True fridge energy is $30 \times 120 = 3600$, so NEP $= 1220/3600 = 0.339$. Squared error is $20 + 10 \times 120^2 = 144{,}020$ against $\sum y^2 = 432{,}000$, so NDE $= \sqrt{0.3334} = 0.577$. With $TP = 20$, $FP = 0$, $FN = 10$: precision 1.0, recall 0.667, F1 0.8.

**Animation: Event-based method on the toy, metric by metric**
1. MAE in watts: fridge 20.33, kettle 0.17, lamp 15.67. The kettle's only error is its 2 W offset on 5 minutes.
2. NEP: fridge 0.339, kettle 0.001, lamp 0.448. Normalising by each appliance's own energy shows the lamp is proportionally the worst.
3. NDE: fridge 0.577, kettle 0.001, lamp 0.634. Squaring punishes the large 120 W and 58 W misses more than the small offsets.
4. F1 on 10 W on/off labels: fridge 0.8 (recall 0.667), kettle 1.0, lamp 0.824 (precision 0.7). CO scores 1.0 on all three on this toy.

REDD's original paper scored the FHMM with **energy correctly assigned**, which sums errors over all appliances and divides by twice the aggregate energy (each misassigned watt is counted once as missing and once as extra):

$$
\text{Acc} = 1 - \frac{\sum_t \sum_i |\hat{y}^{(i)}_t - y^{(i)}_t|}{2 \sum_t \bar{y}_t}
$$
*One minus the total absolute error over all appliances and samples, divided by twice the total aggregate energy. Kolter and Johnson's metric; Kelly and Knottenbelt use the same form as proportion of total energy correctly assigned.*

**Predict:** The event method mislabels 25 appliance-minutes in the toy. Guess its energy-correctly-assigned score Acc.

*Answer:* Total absolute error is $1220 + 10 + 940 = 2170$ W-minutes, and the aggregate sums to 15,988 W-minutes, so $\text{Acc} = 1 - 2170/(2 \times 15988) = 0.932$. It looks excellent, because the kettle, with 10,000 of the 15,700 appliance W-minutes, is nearly perfect. An energy-weighted score can hide large errors on small appliances, which is why NILMTK reports several metrics per appliance.

**Animation: Energy per appliance over the hour (Wh), truth versus estimate**
1. Truth: fridge 60 Wh, kettle 166.67 Wh, lamp 35 Wh (one sample per minute, so W-minutes divided by 60).
2. Estimate: fridge 39.67 Wh (one cycle missed), kettle 166.83 Wh, lamp 48.33 Wh (15 extra minutes). An itemised bill would under-report the fridge by about 20 Wh and over-report the lamp by about 13 Wh.

> **warn:** Metric details change numbers silently. The on/off threshold (10 W in NILMTK) sets F1; whether a paper reports NEP, NDE or energy accuracy changes which appliances look good; and per-appliance averages weight a lamp and a kettle equally while energy accuracy is dominated by the kettle. Always state the metric definition alongside a number.

**Quiz:** Your model gets an energy-correctly-assigned score of 0.93 on a house. A user complains that the fridge estimate is badly wrong. Which is the most likely explanation?
A. The metric has a bug, since 0.93 rules out a large fridge error
B. The fridge must be below NILMTK's 10 W threshold
C. The metric is weighted by energy, so a well-estimated high-energy appliance can dominate while a smaller one is badly wrong
D. Energy accuracy only counts false positives

*Answer:* C. The metric is weighted by energy, so a well-estimated high-energy appliance can dominate while a smaller one is badly wrong. Acc sums absolute errors over all appliances and divides by total energy. In the toy, Acc is 0.932 while the fridge NEP is 0.339 and the lamp NEP is 0.448. Look at per-appliance MAE, NEP or F1 to find such problems.

**Quiz:** Two models have the same fridge MAE. Model A is off by 5 W on every sample; model B is exactly right except for a few samples off by a lot. Which metric separates them, and how?
A. NDE: B scores worse because squaring weights its few large errors more
B. F1: A scores lower because small offsets flip the on/off labels
C. NEP: A scores worse because it has more errors
D. None: equal MAE means every normalised metric is equal

*Answer:* A. NDE: B scores worse because squaring weights its few large errors more. NEP is MAE times T divided by total energy, so equal MAE means equal NEP. NDE squares errors, so B's few large misses count more. F1 barely moves for A, since a 5 W offset on a 120 W fridge does not cross the 10 W on/off threshold.

## Lesson 8: Neural NILM, seq2point, and the unseen-house problem

Kelly and Knottenbelt's **Neural NILM** (BuildSys 2015, an ACM conference on energy-efficient buildings) trained one deep network per target appliance. The input is a window of aggregate power; the target is that appliance's power over the same window. They adapted three architectures. The first, the **LSTM** (long short-term memory), is a recurrent network: it reads the window one sample at a time and carries a learned memory forward. An **autoencoder** is a network trained to rebuild its own input after squeezing it through a narrow middle layer, so it must learn the signal's typical shapes. A **denoising autoencoder** is trained to output a clean signal from a corrupted input; here the target appliance is the clean signal and every other appliance is the noise. A "rectangles" network regresses the start time, end time and average power of an **activation**, one run of the appliance from switch-on to switch-off.

Window width was chosen per appliance, from 128 samples (13 minutes) for the kettle to 1536 samples (2.5 hours) for the dish washer, at UK-DALE's 6-second rate. Width matters: with a 1024-sample fridge window the autoencoder learned nothing useful, while 512 samples let it reach F1 0.87.

Two training ideas from that paper are worth keeping:

- **Synthetic aggregates.** Since appliances add, you can paste real sub-metered appliance activations into windows to fabricate unlimited aggregate data. Mixing synthetic and real data 50:50 acted as a regulariser (it discouraged the nets from memorising their training houses) and appeared to improve generalisation to unseen houses. Validation and testing used real data only.
- **Test on a house not seen in training.** On the unseen house, the autoencoder and rectangles nets beat NILMTK's CO and FHMM on every appliance on F1, precision, energy correctly assigned and MAE. The LSTM beat them on two-state appliances (kettle, fridge, microwave) but not on multi-state ones (dish washer, washing machine).

Kelly's LSTM and autoencoder are **sequence-to-sequence** (the rectangles net outputs just three numbers): a window of mains in, a window of appliance power of the same length out. Sliding such a network along a long signal means each sample is predicted many times, once per window that covers it, and the overlapping predictions must be averaged. Zhang and colleagues' **sequence-to-point (seq2point)** instead maps a window of mains to a single value: the target appliance's power at the **midpoint** of the window. The reasoning: a midpoint sample has context on both sides, unlike samples near a window's edges.

**Animation: Who predicts minute 45: seq2seq versus seq2point (W = 5)**
1. Five windows of W = 5 minutes contain minute 45 (the marker). A seq2seq net outputs all 5 minutes of each window, so minute 45 gets 5 different predictions, which are averaged.
2. Seq2point: each window predicts only its midpoint. Only the window 43-47 predicts minute 45, and it sees 2 minutes on each side. Every minute gets exactly one prediction, always made with context on both sides.

$$
\hat{y}^{(i)}_{\tau} = F_p\left(\bar{y}_{t:t+W-1}\right), \qquad \tau = t + \lfloor W/2 \rfloor
$$
*A network F sub p reads W mains samples, from t to t plus W minus 1, and outputs appliance i's power at the middle sample tau, t plus half of W rounded down. The paper uses W = 599 samples for every appliance, with inputs and targets standardised (subtract mean, divide by standard deviation).*

**Training details.** The model assumes $y^{(i)}_\tau = F_p(\text{window}) + \varepsilon$ with Gaussian noise $\varepsilon$, and training maximises the log-likelihood of the true midpoint values over all windows. With Gaussian noise that is the same as minimising the squared error between predicted and true midpoint power. Input windows and targets are standardised by subtracting a mean and dividing by a standard deviation; the paper lists fixed values per appliance (for the kettle, mean 700 W and standard deviation 1000 W). Whatever constants you use, take them from training houses only. To predict every sample of a long series, the paper pads it with $\lceil W/2 \rceil$ zeros at the beginning and end. Lesson 10 runs this recipe.

**Animation: Seq2point training pairs on the toy (W = 9)**
1. A window of 9 mains samples centred on minute 45 (shaded) becomes one input; the fridge power at minute 45 (120 W) is its single target.
2. Slide by one: centred on 47 the window spans 43-51 and the target is fridge power at 47. Unlike the edge matcher, the window shows the level stayed near 125 W, the fridge's level, not the lamp's 60 W.
3. Centred on 52, the window already contains the drop to about 8 W at minute 55: future context informs the midpoint estimate.
4. Centred on 55 the target is 0 W. On a 60-sample series, W = 9 yields 60 - 9 + 1 = 52 training pairs, with midpoints 4 to 55; the first and last 4 minutes need padding to get predictions.

The seq2point network is a stack of five 1-D convolution layers (30, 30, 40, 50 and 50 filters of widths 10, 8, 6, 5 and 5, ReLU, stride 1), a 1024-unit dense layer and a single linear output. A 1-D convolution layer slides each learned **filter**, a short list of weights, along the window and outputs the weighted sum at every position; stride 1 means it moves one sample at a time. The ReLU (rectified linear unit) activation replaces negative outputs with zero, and a **dense** layer connects every unit to every output of the layer before.

On UK-DALE they trained on houses 1, 3, 4 and 5 and tested on house 2; on REDD, trained on houses 2 to 6 and tested on house 1. Compared with Kelly's seq2seq autoencoder, seq2point reduced overall MAE by 84% and SAE (lesson 7) by 92% on UK-DALE. The authors also show the convolution filters respond to change points in the mains: the network learns Hart's edges on its own.

> **key:** Every NILM method injects prior knowledge to resolve an unidentifiable sum. Hart hand-designs it (step signatures), FHMMs encode it as state machines, and neural nets learn it from sub-metered houses. The test that matters is a house the model never saw.

**Quiz:** A seq2point model for the fridge is trained with W = 599 at 6-second samples. Which input does it use to predict fridge power at time t?
A. Only the mains sample at time t
B. About an hour of mains before time t only
C. About an hour of mains centred on time t, past and future
D. The fridge's own past power readings

*Answer:* C. About an hour of mains centred on time t, past and future. 599 samples x 6 s is about 60 minutes in total, roughly 30 minutes on each side of the midpoint. Seq2point is non-causal: it uses both past and future mains. It never sees sub-metered fridge data at test time, only the aggregate.

**Quiz:** A model reaches F1 0.95 on houses it was trained on and 0.60 on a new house. What is the most useful next step suggested by this course's sources?
A. Report 0.95, since the training houses are representative
B. Shrink the window to one sample to avoid overfitting
C. Switch to CO, which needs no training data
D. Add synthetic aggregates built from activations of many houses and evaluate on a held-out house

*Answer:* D. Add synthetic aggregates built from activations of many houses and evaluate on a held-out house. Kelly and Knottenbelt found that mixing synthetic aggregates with real data regularised the nets and helped on unseen houses, and both they and Zhang and colleagues test on a held-out house. A one-sample window throws away the context that makes neural NILM work, and CO still needs appliance models learned from sub-metered data.

## Lesson 9: Lab: a synthetic house, and Hart, CO and an FHMM on it

Time to leave the 60-minute toy. Real datasets such as REDD and UK-DALE have the same structure as what we build here: whole-house mains plus sub-meters as ground truth. We generate it, so every number below can be rerun with NumPy alone and nothing has to be downloaded.

The question for this lab: on a house none of the methods has seen, how well do Hart's edges, CO and an exact FHMM recover the kettle, and where do they fail?

The generator covers Hart's three appliance classes at 1-minute resolution:

- **ON/OFF**: a fridge (80 to 140 W per house, on 12 to 20 minutes, off 25 to 40, first minute 1.5 times higher) and a kettle (1800 to 2400 W, 2 to 4 minutes, about 3 boils a day).
- **Multi-state**: a washing machine every 2 to 3.5 days: heating at 1800 to 2200 W for 10 to 20 minutes, a 40-minute wash at 150 to 250 W with motor noise, then a 10-minute spin at 300 to 500 W.
- **Continuously variable**: an evening load from 17:00 to 23:00 that wanders between 0 and 250 W as a random walk.

Add an **unmetered** base load of 40 to 120 W with a daily swing, and Gaussian noise with a 5 W standard deviation. Four training houses get 60 days each; test house 5 gets 30 days.

```
import numpy as np
DAY = 1440                                    # 1-minute samples

def make_house(seed, days):
    rng = np.random.default_rng(seed); T = days * DAY
    minute = np.arange(T) % DAY
    f = np.zeros(T + DAY); p_on = rng.uniform(80, 140); t = 0
    while t < T:                              # fridge: on/off cycles
        on, off = rng.integers(12, 21), rng.integers(25, 41)
        f[t:t + on] = p_on; f[t] += 0.5 * p_on   # start-up minute
        t += on + off
    k = np.zeros(T + DAY); kw = rng.uniform(1800, 2400)
    for d in range(days):                     # kettle: 2-4 min boils
        for _ in range(rng.poisson(3)):
            s = d * DAY + rng.choice([7, 8, 12, 16, 18, 21]) * 60 + rng.integers(0, 60)
            k[s:s + rng.integers(2, 5)] = kw
    # washer (heat, wash, spin) and an evening random-walk load
    # are built the same way; see the lesson text for their ranges
    apps = {"fridge": f[:T], "kettle": k[:T]}
    base = rng.uniform(40, 120) + 10 * np.sin(2 * np.pi * minute / DAY)
    mains = sum(apps.values()) + base + rng.normal(0, 5, T)
    return np.clip(mains, 0, None), apps

TRAIN = [make_house(s, 60) for s in (1, 2, 3, 4)]   # 4 houses x 60 days
TEST = make_house(5, 30)                            # unseen house, 30 days
```
*Excerpt of the generator (fridge, kettle, base load, noise). Each house draws its own appliance powers from its seed. The full script also offsets the fridge start and draws the washer and variable load first, so this excerpt alone gives different houses.*

**Animation: Test house 5: share of total energy**
1. Over 30 days the fridge uses 28.5% of the energy, the kettle 8.0%, the washer 6.4%, the variable load 13.9%, and the unmetered base load the remaining 43.2%.
2. The models below know only the four metered appliances. Like UK-DALE's 80% sub-metered house, a large part of the aggregate belongs to nobody the model can name.

**Training.** For CO and the FHMM, each appliance's states come from 1-D k-means on its pooled sub-metered training power (as in lesson 4): fridge 0 and 110 W, kettle 0 and 1918 W, washer 0, 239 and 1998 W, variable load 0, 53 and 169 W. That is $2 \times 2 \times 3 \times 3 = 36$ combinations. The FHMM counts transitions on the quantised sub-meters (lesson 6), adding one to every count so no transition has probability zero, and scores readings with a Gaussian whose $\sigma = 60$ W was set by hand to leave room for the unmodelled base load.

**Hart.** Steady states are runs where consecutive minutes differ by less than 35 W; the 2044 steps larger than 30 W in the test house's mains are clustered into 4 groups (centroids 72, 131, 326 and 2059 W). The group nearest the training kettle's mean is named kettle, and its ON edges are matched with the next OFF edge.

**Animation: Kettle on the unseen house: three metrics, four methods**
1. MAE in watts: 22.93, 8.07, 8.14 and 5.65. Predicting the training kettle's average power at every minute is worst; on this one house the exact FHMM is best.
2. SAE (lesson 7), over the whole 30 days: 0.120, 0.617, 0.162 and 0.083. The constant predictor now beats Hart and CO: its total energy is close even though it is never right minute by minute.
3. F1 on 10 W on/off labels: 0.012, 0.750, 0.718 and 0.807. The constant predictor is 'on' every minute, so its precision is about 0.6%. MAE and F1 rank the four methods the same way; SAE puts the constant second. On this one house the metrics disagree.

**Predict:** The washer's heater draws about 2000 W for 10 to 20 minutes, close to the kettle's level. Over 30 days it heats for 143 minutes. Predict which method labels the most of those minutes as kettle, and which the fewest.

*Answer:* Hart labels all 143 as kettle, CO 114 and the FHMM 75. Hart's clusters look only at step size, and the heater's steps land in the kettle's cluster; nothing in ON/OFF matching cares that the run lasts 15 minutes. CO picks levels per minute, so it confuses the two whenever 'kettle plus something small' fits better than 'washer heating'. The FHMM's kettle chain almost never stays on for 15 minutes, so it hands more of those runs to the washer, the same duration effect as the fridge and TV in lesson 6.

The fridge fares much worse. CO scores fridge F1 0.171 and the FHMM 0.267, with NEP 1.17 and 0.98: errors about as large as the fridge's whole energy, or larger. The cause is the unmodelled base load. It sits at one level between 40 and 120 W (drawn per house) around the clock, right where the fridge's 110 W level and the variable load's 53 W level are, so level-based methods explain the base load as appliances being on. AFAMAP's robust component (lesson 6) exists for exactly this problem.

> **warn:** These are numbers from one synthetic test house and one random seed. They show how the methods fail, not which method is best in general; real houses differ in appliances, noise and how much is sub-metered, and lesson 11 covers how published comparisons try to control for that.

**Quiz:** On this house a constant 'average kettle' predictor gets SAE 0.120 while Hart's method gets 0.617. What does that tell you?
A. SAE only compares total energy, so a model that is wrong at every minute can still score well; it must be read alongside a timing metric
B. The constant predictor is the better disaggregator
C. Hart's method has a bug, because a working method should beat a constant
D. SAE punishes false positives twice, which favours constants

*Answer:* A. SAE only compares total energy, so a model that is wrong at every minute can still score well; it must be read alongside a timing metric. SAE is the relative error of the summed energy over the period. The constant predictor's total happens to land near the true total, while it is 'on' every minute, F1 0.012. Hart's method has the timing mostly right but adds the washer heater's energy to the kettle, which inflates its total. Use SAE for billing-style questions and F1 or MAE for when.

**Quiz:** Which change would most directly attack the fridge's failure in this lab?
A. Add more k-means states to the kettle
B. Lower Hart's 35 W steady-state tolerance
C. Give the model a way to explain the always-on base load, such as an extra always-on chain or a robust residual term
D. Train on fewer houses so the fridge level is more precise

*Answer:* C. Give the model a way to explain the always-on base load, such as an extra always-on chain or a robust residual term. The fridge errors come from 40 to 120 W of power that no appliance model owns, so the decoder assigns it to the fridge or variable states. Modelling it, or letting a robust component absorb it as AFAMAP does, removes the false explanation. The kettle's states and Hart's tolerance do not touch it.

## Lesson 10: Lab: train a tiny seq2point and break it with an unseen appliance

Same houses, now a neural model. We train a scaled-down seq2point network (lesson 8) for the kettle on the four training houses and test on house 5. Then we change the test house in two ways the model never saw: add a new appliance, and swap in a much bigger kettle.

The setup follows Zhang and colleagues' recipe: a window of mains in, the kettle's power at the window's midpoint out, inputs and targets standardised, squared-error loss. Window length here is 59 minutes, so the midpoint has 29 minutes of context on each side.

```
import numpy as np, torch, torch.nn as nn
torch.set_num_threads(2)
W, H = 59, 29                        # 59-minute window, midpoint target
mu_x, sd_x = mains_tr.mean(), mains_tr.std()   # training houses only
mu_y, sd_y = kettle_tr.mean(), kettle_tr.std()

def windows(m):                      # pad H zeros each end: one window per sample
    x = (np.concatenate([np.zeros(H), m, np.zeros(H)]) - mu_x) / sd_x
    v = np.lib.stride_tricks.sliding_window_view(x, W)
    return torch.tensor(v.copy(), dtype=torch.float32)

net = nn.Sequential(                 # seq2point, scaled down
    nn.Conv1d(1, 16, 9, padding=4), nn.ReLU(),
    nn.Conv1d(16, 16, 7, padding=3), nn.ReLU(),
    nn.Conv1d(16, 24, 5, padding=2), nn.ReLU(),
    nn.Conv1d(24, 32, 5, padding=2), nn.ReLU(),
    nn.Flatten(), nn.Linear(32 * W, 128), nn.ReLU(), nn.Linear(128, 1))
opt = torch.optim.Adam(net.parameters(), lr=1e-3)
for step in range(2276):             # what fit in 90 s on 2 threads
    i = torch.randint(0, len(X), (256,))
    loss = nn.functional.mse_loss(net(X[i, None]).squeeze(1), Y[i])
    opt.zero_grad(); loss.backward(); opt.step()

with torch.no_grad():                # predict, undo scaling, clip at 0 W
    pred = net(windows(test_mains)[:, None]).squeeze(1).numpy()
pred = np.clip(pred * sd_y + mu_y, 0, None)
```
*The core of the run. The real script used a 90-second time budget instead of a fixed step count; that budget gave 2276 Adam steps of 256 windows. X and Y (standardised training windows and midpoint targets) and the mains and kettle arrays come from the generator in lesson 9.*

The numbers of the run, on a laptop CPU with PyTorch limited to 2 threads:

- 345,600 training pairs (4 houses x 60 days x 1440 minutes), one per minute;
- standardisation from training houses only: mains mean 157.5 W, standard deviation 202.8 W; kettle mean 10.8 W, standard deviation 143.7 W;
- 249,705 parameters (the paper's network has 30 to 50 filters per layer and a 1024-unit dense layer; ours has 16 to 32 and 128);
- 90 s of training saw 582,656 sampled windows, about 1.7 passes over the data; the whole script took 108 s including test predictions.

This is one run. A 90 s budget is not a fixed step count, so a rerun with the same budget fitted 2479 steps and gave MAE 1.36 W, F1 0.502 at 10 W and 1.000 at 1 kW, hob SAE 0.697 and 3000 W kettle SAE 0.091. The pattern held; the decimals moved. Every number below is from the first run.

**Animation: One kettle boil in the unseen house (watts)**
1. A 2-minute boil at 2070 W starting at minute 491. This house's kettle differs from all four training kettles (1825 to 2129 W), yet both predicted on-minutes are within 60 W.
2. Around the boil the output leaks: 73, 16 and 24 W on minutes when the kettle is off. Small in watts, but each is above NILMTK's 10 W on/off threshold, so each counts as a false positive.
3. The 2 W outputs are below 10 W and count as off. Whether a minute is a false positive depends entirely on where the threshold sits.

On the normal test house this run has the lowest MAE of any method so far, 1.47 W (1.36 W in the rerun), and SAE 0.104. Its F1 at NILMTK's 10 W threshold, though, is only 0.566, worse than Hart's 0.750: 392 off-minutes get small leaked outputs of 10 W or more. The 99th percentile of its output during off-minutes is 9.3 W, so those leaks are rare among the 42,944 off-minutes but numerous next to the 256 true on-minutes. Raise the threshold and the same predictions score very differently.

**Animation: The same predictions, F1 at different on/off thresholds**
1. F1 rises from 0.566 at 10 W to 0.881 at 50 W and 0.961 at 100 W. Nothing about the model changed, only the rule that turns watts into on or off.
2. At 1000 W F1 is 1.000: every true kettle minute is found and no false one survives. Seq2point's own paper lists a 2000 W on-power threshold for the kettle; NILMTK's f1score uses 10 W for every appliance.

**Predict:** Now give test house 5 an electric hob, an appliance no training house has: on most evenings, 15 to 30 minutes of 1900 W pulses lasting 1 to 3 minutes each, 300 hob-minutes in total. The kettle is unchanged. Predict what the kettle model does.

*Answer:* It reports kettle on most of those minutes: output of 10 W or more on 290 of the 300 hob-minutes, and 1000 W or more on 147. Averaged over all 300 hob-minutes, the output is 1036 W. Predicted kettle energy rises to 14.97 kWh against a true 8.83 kWh, so SAE jumps from 0.104 to 0.695, and F1 at 1000 W falls from 1.000 to 0.784.

The classical methods are fooled too: CO labels 161 hob-minutes as kettle, the FHMM 296, with FHMM SAE 1.140.

**Animation: The unseen hob at 19:24 on day 1 (watts)**
1. Twenty minutes of a hob session. Every 1900 W pulse is a sharp ON step, a level near kettle power and a 1 to 3 minute duration: the three cues the network learned for 'kettle'.
2. The kettle is off throughout, yet the network outputs 1000 to 1470 W on several pulses. It is not confused at random: it is confidently applying what it learned to an appliance it has never seen.
3. Some pulses get low or zero output (minute 1178, one minute long, gets 0). Partial confusion like this is hard to spot from aggregate metrics alone.

Why the hob fools it: D'Incecco, Squartini and Zhong looked inside trained seq2point networks and found the learned features are mainly ON-OFF changes, power levels and activity duration. The hob matches the kettle on all three, and no training house ever showed a negative example.

The other change, a 3000 W kettle (the four training kettles drew 1825 to 2129 W), did much less harm in this run: MAE 2.37 W, SAE 0.126, F1 at 1000 W 0.998, mean output 3239 W while it was on. Here a new *size* of a familiar appliance extrapolated tolerably, while a new *kind* of appliance did not. That is one run, not a law.

**Animation: One seq2point run on three versions of house 5**
1. SAE: 0.104, 0.695 and 0.126. Over 30 days the hob raises predicted kettle energy from 9.75 to 14.97 kWh, about 5 kWh of phantom energy.
2. F1 at a 1000 W threshold: 1.000, 0.784 and 0.998. False kettle minutes during hob pulses cut precision; recall is untouched.
3. MAE in watts: 1.47, 8.81 and 2.37. The hob house's MAE is now worse than the FHMM's 5.65 on the normal house.

> **key:** A disaggregator is only as good as the appliance mix it was trained on. Report the threshold with every F1, read SAE together with a timing metric, and test on held-out houses whose appliance inventory you know, including appliances the model has never seen.

On real data, NILMTK's experiment API runs this whole loop: you describe datasets, buildings, date ranges, sample rate, appliances, methods and metrics in one dictionary, and it trains every method on the same split and scores each on the same test data. The dictionary below follows the shape of the nilmtk-contrib sample notebook.

```
# A template: needs NILMTK, nilmtk-contrib and a REDD HDF5 file
# converted with NILMTK's converter. Dict shape as in the
# nilmtk-contrib sample notebook.
from nilmtk.api import API
from nilmtk.disaggregate import Mean
from nilmtk_contrib.torch import Seq2PointTorch

experiment = {
    'power': {'mains': ['apparent', 'active'],
              'appliance': ['apparent', 'active']},
    'sample_rate': 60,
    'appliances': ['fridge'],
    'methods': {'Seq2Point': Seq2PointTorch({'n_epochs': 50,
                                             'batch_size': 32}),
                'Mean': Mean({})},
    'train': {'datasets': {'REDD': {'path': 'redd.h5',
        'buildings': {2: {'start_time': '2011-04-17',
                          'end_time': '2011-04-27'}}}}},
    'test': {'datasets': {'REDD': {'path': 'redd.h5',
        'buildings': {1: {'start_time': '2011-04-18',
                          'end_time': '2011-04-28'}}}},
             'metrics': ['mae', 'f1score', 'nep']},
}
results = API(experiment)      # trains each method, then scores it
print(results.errors)
```
*This one is a template: point it at a converted REDD file to run it. Training is on house 2 and testing on house 1, an unseen house. The dates are placeholders to set from the converted file.*

**Quiz:** Your kettle model's F1 at 10 W is 0.57 but its MAE is excellent. Most false positives are 10 to 100 W outputs next to real boils. What is the honest fix?
A. Report F1 only for the training houses
B. Switch the metric to MAE and stop reporting F1
C. Retrain with a much larger network
D. State the threshold, report F1 at a threshold suited to the appliance (or post-process small outputs to zero), and say which you did

*Answer:* D. State the threshold, report F1 at a threshold suited to the appliance (or post-process small outputs to zero), and say which you did. The predictions are fine in watts; the 10 W rule turns small leaks into false positives. A kettle-appropriate threshold or clipping small outputs is legitimate if stated, since the same predictions score 0.566 to 1.000 depending on the rule. Hiding F1 or reporting training houses would mislead.

**Quiz:** Which test would have caught the hob problem before deployment?
A. Evaluating on a held-out house whose appliances include ones absent from training, and inspecting false positives by time of day
B. A larger validation split from the same four training houses
C. Checking that the training loss went below 0.001
D. Computing SAE on the training houses

*Answer:* A. Evaluating on a held-out house whose appliances include ones absent from training, and inspecting false positives by time of day. The failure appears only when the test house contains an appliance the training houses lack, so only such a house can reveal it. More data from the same houses, lower training loss or training-set SAE all measure fit to the appliances the model already knows.

## Lesson 11: Beyond seq2point: benchmarks, transfer learning and open problems

Suppose a new paper reports 30% lower MAE than seq2point on UK-DALE. Is the method better? After the last two lessons you know the number depends on the houses, the sample rate, the threshold, the metric definition and whether the test house holds surprises. This lesson covers how the field has tried to make such numbers comparable, what transfer learning showed about moving models between countries, where attention models fit, and what is still unsolved.

**Reproducibility.** Nipun Batra and colleagues (BuildSys 2019, "Towards reproducible state-of-the-art energy disaggregation") observed that although NILMTK had been the reference library since 2014, few papers contributed their algorithms back to it. They rewrote NILMTK's disaggregation API, added the experiment API from lesson 10, and released **nilmtk-contrib** with NILMTK-compatible implementations of 3 benchmarks and 9 recent algorithms, evaluated on several public datasets across three experiment scenarios. The point is that algorithms run on identical splits, preprocessing and metrics, which separate papers rarely share.

Christoph Klemenjak, Stephen Makonin and Wilfried Elmenreich (at the 2020 IEEE PES Innovative Smart Grid Technologies conference, ISGT) list what else changes numbers silently:

- **Denoised versus real aggregates.** Testing on the sum of sub-metered channels instead of the real mains removes the unmetered remainder; on DRED, a public single-house dataset, this lowered the disaggregation error by up to 14.2 W for CO and 9.3 W for an FHMM.
- **Noise-to-aggregate ratio (NAR)**: the share of the aggregate not explained by sub-meters. Several households in their comparison exceed 50%.
- **How much was tested**: they propose reporting the test set ratio (test duration over total duration) and event ratio (events in the test set over events in the dataset).

**Animation: What must match before two NILM numbers are comparable**
1. A reported number is the end of a chain of choices. Change any link and the number moves, even with the same model.
2. Real versus denoised aggregate and same versus held-out house are the two biggest levers: REDD's FHMM fell from 64.5% to 47.7% energy correctly assigned on a held-out house.
3. The metric and threshold link: in lesson 10 one set of predictions scored F1 from 0.566 to 1.000. nilmtk-contrib fixes the earlier links by running every method through the same pipeline.

**Transfer learning.** Michele D'Incecco, Stefano Squartini and Mingjun Zhong (2019) asked whether seq2point transfers. They trained on REFIT, 20 UK houses with mains and appliances every 8 s, and defined two schemes:

- **Appliance transfer learning (ATL)**: keep the convolutional layers trained on one appliance and train only the dense layers for another. Convolutions learned on the washing machine served kettle, microwave, fridge and dishwasher, and training took half the time.
- **Cross-domain transfer learning (CTL)**: train on one dataset, test on another, either directly or after fine-tuning the dense layers on a small subset of the new data.

**Animation: Which layers are trained where**
1. New model (from scratch): every layer is trained on the target appliance and data.
2. ATL: convolutions trained on the washing machine are reused unchanged; only the dense layers learn the new appliance. The convolutions act as a shared detector of edges, levels and durations.
3. CTL: the whole REFIT model is applied directly to UK-DALE or REDD, or its dense layers are fine-tuned (FT) on a small subset of the new dataset first.

Their findings: a REFIT model applied directly to UK-DALE performed similarly to training and testing on REFIT, which the authors attribute to both being UK data, and on UK-DALE it even improved MAE and SAE over seq2point trained on UK-DALE itself. Applied directly to REDD, a US dataset, performance decreased greatly. Fine-tuning the dense layers helped on REDD but made UK-DALE worse, possibly by overfitting a small sample of a similar domain. Their summary: within a similar domain seq2point transfers without fine-tuning; across domains it needs fine-tuning, and only the dense layers need it.

**Attention models.** Zhenrui Yue, Camilo Requena Witzig, Daniel Jorde and Hans-Arno Jacobsen proposed **BERT4NILM** at the 2020 NILM workshop held with ACM SenSys. It adapts BERT, the bidirectional transformer encoder from language modelling, to disaggregation: it follows the sequence-to-sequence pattern, is trained with masking (hiding parts of the input so the model must infer them from context on both sides) and uses an objective function designed for NILM. The authors report that it outperforms state-of-the-art models across several metrics on UK-DALE and REDD. Like seq2point, it reads context on both sides of each sample, so it is an offline decoder too.

Open problems the sources keep returning to:

- **Multi-state and variable loads.** Washing machines and dishwashers cycle through states; dimmers and variable-speed drives produce no clean steps.
- **Unseen houses.** REDD's FHMM baseline scored 64.5% energy correctly assigned when trained and tested in the same houses but 47.7% on a held-out house (a simple mean predictor: 42.7% and 25.9%).
- **Unmetered loads.** Ground truth rarely covers the whole aggregate, as UK-DALE's 80% sub-metered house shows.
- **Privacy.** In 1989 Hart warned that the same technique could reveal what people do at home, and REDD's authors store no identifying information about the houses and release only historical data for that reason.

Each of those has shown up in this course:

- **Multi-state loads**: in lesson 9 the washer's heater minutes were partly labelled kettle by every classical method, and all of them by Hart's.
- **Continuously variable loads**: the evening random walk in lesson 9 has no clean steps for Hart and no fixed level for CO (the lab did not score it separately).
- **Unseen houses and appliances**: in one training run in lesson 10, the hob raised seq2point's kettle SAE from 0.104 to 0.695.
- **Unmetered loads**: the 43% base load in lesson 9 wrecked the fridge for CO and the FHMM.
- **Low-rate data**: half-hourly readings make a kettle boil unidentifiable (lesson 3).

> **key:** To read a NILM result, ask five things: which houses were trained and tested (is the test house unseen?), what sample rate, real or denoised aggregate, which metric with which threshold, and whether the baselines ran through the same pipeline. A gain that survives all five is worth believing.

**Quiz:** Paper A reports kettle MAE 4 W testing on the sum of sub-meters in a training house. Paper B reports 9 W on the real mains of a held-out house. What can you conclude about the methods?
A. A's method is better, since 4 is less than 9
B. B's method is better, since its test was harder
C. The methods are equal once you average them
D. Nothing yet: denoised versus real aggregate and seen versus unseen house each move MAE, so the numbers are not comparable

*Answer:* D. Nothing yet: denoised versus real aggregate and seen versus unseen house each move MAE, so the numbers are not comparable. Denoised testing removes the unmetered remainder, which lowers error, and testing on a training house hides generalisation failures such as REDD's FHMM dropping from 64.5% to 47.7%. To compare the methods, run both through one pipeline, for example nilmtk-contrib's experiment API.

**Quiz:** You trained seq2point on UK houses and must deploy it in US homes, where you can sub-meter a few homes for a week. Following D'Incecco and colleagues, what should you do?
A. Retrain all layers from scratch on the week of US data
B. Keep the convolutional layers and fine-tune the dense layers on the small US sample, then test on a held-out US home
C. Apply the UK model unchanged, since it transferred well from REFIT to UK-DALE
D. Switch to CO, which needs no training

*Answer:* B. Keep the convolutional layers and fine-tune the dense layers on the small US sample, then test on a held-out US home. Their REFIT model transferred directly to UK-DALE (same country) but degraded greatly on REDD (US); fine-tuning only the dense layers on a small REDD subset improved it. A week of data is too little to retrain everything, and CO still needs appliance models from sub-meters.

## Sources

- [Hart, Kern and Schweppe: Non-intrusive appliance monitor apparatus (US patent 4858141)](https://patents.google.com/patent/US4858141A/en)
- [George Hart: Nonintrusive Appliance Load Monitoring project page](https://georgehart.com/research/nalm.html)
- [Hart (1989): Residential energy monitoring and computerized surveillance via utility power flows](https://resenv.media.mit.edu/classarchive/MAS961/readings/UtilityPowerFlows.pdf)
- [Kolter and Johnson (2011): REDD, a public data set for energy disaggregation research](https://zicokolter.com/publications/kolter2011redd.pdf)
- [Kolter and Jaakkola (2012): Approximate inference in additive factorial HMMs (AISTATS)](https://proceedings.mlr.press/v22/zico12.html)
- [Batra et al. (2014): NILMTK, an open source toolkit for NILM](https://arxiv.org/abs/1404.3878)
- [NILMTK source: metric definitions (losses.py)](https://github.com/nilmtk/nilmtk/blob/master/nilmtk/losses.py)
- [Kelly and Knottenbelt (2015): The UK-DALE dataset](https://arxiv.org/abs/1404.0284)
- [Kelly and Knottenbelt (2015): Neural NILM, deep neural networks applied to energy disaggregation](https://arxiv.org/abs/1507.06594)
- [Zhang et al. (2018): Sequence-to-point learning with neural networks for NILM](https://arxiv.org/abs/1612.09106)
- [Klemenjak and Goldsborough (2016): Non-intrusive load monitoring, a review and outlook](https://arxiv.org/abs/1610.01191)
- [Hassan, Javed and Arshad (2014): V-I trajectory based load signatures for NILM](https://arxiv.org/abs/1305.0596)
- [Medico et al. (2020): PLAID, a voltage and current dataset for plug load identification](https://www.nature.com/articles/s41597-020-0389-7)
- [Ofgem: Electricity settlement, moving to half hourly settlement](https://www.ofgem.gov.uk/guidance/electricity-settlement-moving-half-hourly-settlement)
- [NILMTK source: exact FHMM (fhmm_exact.py)](https://github.com/nilmtk/nilmtk/blob/master/nilmtk/disaggregate/fhmm_exact.py)
- [Makonin and Popowich (2015): NILM performance evaluation (Energy Efficiency)](https://link.springer.com/article/10.1007/s12053-014-9306-2)
- [nilmtk-contrib: NILMTK-compatible disaggregation models and experiment API](https://github.com/nilmtk/nilmtk-contrib)
- [Batra et al. (2019): Towards reproducible state-of-the-art energy disaggregation (record)](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1145/3360322.3360844?fields=title,authors,year,venue,abstract)
- [Klemenjak, Makonin and Elmenreich (2020): Towards comparability in NILM](https://arxiv.org/abs/2001.07708)
- [D'Incecco, Squartini and Zhong (2019): Transfer learning for NILM](https://arxiv.org/abs/1902.08835)
- [Yue et al. (2020): BERT4NILM, a bidirectional transformer for NILM (record)](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1145/3427771.3429390?fields=title,authors,year,venue,abstract)
