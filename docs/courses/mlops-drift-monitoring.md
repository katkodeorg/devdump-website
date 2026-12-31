# MLOps: feature stores, drift detection and model monitoring

Production models can get worse with no error. Learn to catch it: training-serving skew, feature stores, point-in-time joins, data validation, drift scores and tests, estimates without labels, and alerts.

Applied AI · Core · 13 lessons · about 155 minutes · https://devdump.katkode.com/courses/mlops-drift-monitoring

Why it matters: Models degrade silently in production; feature consistency and drift monitoring catch it.

Prerequisites: [ML fundamentals: loss, gradient descent, overfitting](https://devdump.katkode.com/courses/study-ml-fundamentals-loss-gradient-descent-overfitting.md), [Observability: metrics, traces, dashboards and SLOs](https://devdump.katkode.com/courses/observability-metrics-traces.md)

## What you will learn

- Explain covariate shift, label shift and concept drift, and which monitoring signal can detect each one
- Detect training-serving skew: join logged serving features to training rows by key
- Build training data that is correct at each point in time, with TTLs, as feature stores such as Feast do
- Compute PSI, Jensen-Shannon, Wasserstein and KS for a feature, and explain how sample size changes them
- Use domain classifiers, model-output tests, BBSE and CBPE when labels are missing or many features drift
- Design drift alerts that control false alarms, and sort an alert into a fix, a retrain or no action

## Lesson 1: How models fail silently: no exception, only worse answers

Picture a toy loan model with one input: a risk score $x$ that an upstream team sends. Applicants who default score around 2. The rest score around 0. The model flags anyone above 1.69. About 20 percent of applicants default.

On Monday the upstream team ships a change. Now the score is missing for 30 percent of applicants. A helper quietly fills each gap with the default value 0. No request fails. Every response is still an HTTP 200 with a well-formed probability, and latency does not move.

The *Observability: metrics, traces, dashboards and SLOs* course taught you to watch rate, errors and duration. All three stay green here. The service does exactly what its code says. But the model now answers a different question than the one it was trained for. People call this a **silent failure**: the system keeps running, but the quality of its decisions drops.

**Predict:** 
After the change, what happens to the share of applicants the model flags? What happens to the share of real defaulters it catches (its recall)?


*Answer:* Both fall. The flagged share drops from **16.0** to **11.2 percent**. Recall drops from **62.1** to **43.4 percent**. Of every 10,000 applicants, the model now catches about 869 defaulters instead of 1,241. Accuracy only slips from 88.8 to 86.2 percent. Nobody can even see that accuracy number yet, because a loan default becomes known months later.

On day one, the only visible signal is the flagged share. So monitoring watches inputs and outputs, not only outcomes.

**Animation: One upstream default value, three model metrics**
1. Before the change: the model flags 16.0 percent of applicants, catches 62.1 percent of defaulters, and is right 88.8 percent of the time.
2. After 30 percent of scores become 0: flags fall to 11.2 percent and recall to 43.4 percent. Accuracy barely moves, so it is a poor alarm even once labels arrive.

Engineers at Google described this class of problem in *Hidden Technical Debt in Machine Learning Systems* (Sculley et al., NeurIPS 2015). They list risks that are specific to ML. Among them are **changes in the external world**, **undeclared consumers** and **hidden feedback loops**. They note that unit tests and end-to-end tests are not enough "in the face of a changing world": live monitoring is needed.

Google's [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) (Rule 10, watch for silent failures) gives two concrete cases. First, Google Play once had a table that was stale for 6 months. A refresh of that table alone raised the install rate by 2 percent. Second, a feature column can quietly drop from populated in 90 percent of examples to 60 percent.

This course builds a monitoring stack in layers. The layers go from cheapest and most certain to most expensive:

1. **Data validation**: is each batch well formed (types, ranges, missing values)? Lesson 5.
2. **Training-serving consistency**: does the model see the same feature values in production as in training? Lessons 3 and 4.
3. **Input drift**: has the distribution of inputs moved away from the training data? Lessons 6 to 8.
4. **Output and performance monitoring**: have predictions moved? Once labels arrive, has accuracy dropped? Lessons 9 and 10.

Lessons 11 to 13 turn these numbers into alerts, responses and a working monitor.

**Animation: Where a production model can be watched**
1. A served prediction: upstream data becomes features, the model scores them, and the inputs and scores are logged.
2. Layer 1, data validation: check each batch from upstream and from the feature pipeline against a schema.
3. Layers 2 and 3: compare logged inputs with the training data, which serves as the reference distribution.
4. Layer 4: when outcomes arrive, join them to logged predictions by id and compute real accuracy.

> **warn:** Green service dashboards say nothing about model quality. A model that receives garbage returns confident garbage at normal latency. Model monitoring is an extra layer on top of the RED metrics (rate, errors, duration). It does not replace them.

> **key:** ML systems fail by degrading, not by crashing. Watch the data that goes in and the predictions that come out. When the outcomes finally arrive, watch them too.

**Quiz:** A recommendation model has normal error rate, p99 latency and CPU. But click-through has drifted down 15 percent over three weeks. Which explanation fits best?
A. The service is overloaded
B. The metrics pipeline is broken
C. Click-through always declines over time, so nothing is wrong
D. Inputs or the world changed, so the model's answers got worse, and service metrics cannot see that

*Answer:* D. Inputs or the world changed, so the model's answers got worse, and service metrics cannot see that. Service metrics measure whether the code ran, not whether its answers are good. A gradual quality drop with healthy service metrics is the typical sign of a silent failure. Possible causes are stale features, a changed upstream input or a changed world.

**Quiz:** In the toy loan model, which signal would have shown the upstream bug on the first day?
A. The flagged share, which fell from 16.0 to 11.2 percent
B. Accuracy computed on that day's loans
C. p99 latency
D. The HTTP error rate

*Answer:* A. The flagged share, which fell from 16.0 to 11.2 percent. Defaults take months to observe, so accuracy is not available on day one. The flagged share comes from the model's own outputs, so the flagged share moves immediately.

## Lesson 2: Covariate shift, label shift and concept drift

The *ML fundamentals* course named two kinds of distribution shift. In **covariate shift**, the inputs change, but the rule from input to label does not. In **label shift**, the class frequencies change, but each class looks the same. Monitoring needs a sharper picture. The kind of shift decides which signal can see it and which fix works.

Start from the joint distribution of inputs $X$ and label $y$ at time $t$. The concept drift review by Lu et al. (IEEE TKDE) defines drift as any change in this joint distribution. The review splits it with the product rule:

$$
P_t(X, y) = P_t(X)\,P_t(y \mid X)
$$
*Drift at time t means that the joint distribution changes. The change can be in P(X), in P(y | X), or in both.*

- **Covariate shift**, which Lu et al. also call *virtual drift*: $P(X)$ changes while $P(y \mid X)$ stays fixed. The decision boundary is still right. The model only sees different regions of input space.
- **Concept drift** in the narrow sense, or *actual drift*: $P(y \mid X)$ changes. The same input now deserves a different answer, so the old boundary is wrong.
- **Label shift**, also called prior shift (a change in the class shares): $P(y)$ changes while $P(X \mid y)$ stays fixed. Label shift is the mirror image of covariate shift. It factors the joint distribution the other way: $P(X, y) = P(y)P(X \mid y)$.

Make these ideas concrete with the loan model from lesson 1. Non-defaulters have score $x \sim \mathcal{N}(0, 1)$, defaulters have $x \sim \mathcal{N}(2, 1)$, and 20 percent default. The threshold is 1.69. The exact value is $1 + \ln 4 / 2 \approx 1.693$, and every number in this course uses that value. The threshold is the Bayes-optimal cut for that 20 percent prior (the default rate before you see any score). Above the threshold, a defaulter is more likely than not.

Move the sliders to shift the prior or the defaulters' scores. This picture is simplified. A move of the defaulters' scores changes $P(y \mid X)$, which is concept drift. But the move also shifts $P(X)$ a little. Pure concept drift keeps $P(X)$ fixed, so inputs alone could not show it.

**Animation: Two classes, one fixed threshold**
1. Training world: 20 percent default, defaulters centered at 2. Everything right of 1.69 is flagged.
2. Label shift: the default rate doubles to 40 percent. Each class looks the same, but the red hump grows, so more of the flagged area is truly red.
3. Concept drift: defaulters now look more like everyone else (mean 1). The same score means something different, and the threshold misses most of them.

**Animation: Same model, three worlds**
1. Training world: accuracy 88.8, precision 77.4, recall 62.1, and 16.0 percent of applicants flagged.
2. Label shift to 40 percent defaults: recall is unchanged (each class looks the same) but precision rises to 90.1 and the flagged share to 27.5 percent. Accuracy falls to 82.1.
3. Label shift to 5 percent defaults: precision collapses to 41.9 percent, so most flags are now false alarms, while accuracy rises to 93.8.
4. Concept drift, defaulters centered at 1: recall drops to 24.4 percent, precision to 57.4 percent and accuracy to 81.3. Non-defaulters' inputs did not change, though the overall input mix moved a little.

**Predict:** 
Covariate shift: the model's rule is still exactly right. But next month, all applicant scores come from $\mathcal{N}(-1, 1)$, far below the threshold. Does accuracy go up or down?


*Answer:* **Up, to 97.7 percent.** Most inputs now sit far from the boundary, where the right answer is obvious. Now move the inputs the other way, to $\mathcal{N}(1.7, 0.5)$, right on top of the threshold. Accuracy falls to **67.5 percent**, and the model flags 50.5 percent of applicants, even though the rule did not change.

So input drift is a reason to look, not proof of harm. Whether drift hurts depends on two things: where the inputs moved, and whether the model was good in that region.

Drift also has a shape in time. Lu et al. describe four patterns:

- **Sudden**: one concept replaces the old one at once, for example because of a new law.
- **Gradual**: the old and new concepts alternate, and the new one appears more and more often.
- **Incremental**: the concept slides through intermediate states.
- **Reoccurring**: an old concept comes back, such as seasonal behavior.

The pattern matters for detection. A sudden change shows up in a short window. Incremental drift may never look large from one day to the next.

**Animation: Four shapes of drift over time**
1. Weeks 0 to 4: every pattern still follows the old concept A.
2. From week 4: sudden switches to B at once; gradual alternates A and B with B winning; incremental passes through in-between states; reoccurring returns to A.

> **warn:** Tools and blog posts use "data drift" and "concept drift" loosely. When someone reports drift, ask which part moved: $P(X)$, $P(y)$ or $P(y \mid X)$. Only labels can show a change in $P(y \mid X)$ for certain.

> **key:** Covariate shift moves the inputs. Label shift moves the class mix. Concept drift moves the rule. Input monitoring sees the first two. The third needs outcomes.

**Quiz:** A fraud model was trained when 1 percent of transactions were fraud. A fraud wave raises the fraud rate to 3 percent, and fraudsters behave as before. What happens to the model's precision at a fixed threshold?
A. It falls, because the model is now wrong more often
B. It stays the same, because the model has not changed
C. It rises, because a larger share of flagged transactions are fraud
D. It cannot change under label shift

*Answer:* C. It rises, because a larger share of flagged transactions are fraud. Under label shift each class looks the same, so recall and false positive rate stay fixed. With more fraud in the mix, a larger share of the flagged transactions are true fraud. So precision rises. The same reasoning shows that precision falls when fraud becomes rarer.

**Quiz:** Spammers start to use new phrasing that the filter has never seen. Readers still agree on what counts as spam. Which description fits?
A. Concept drift, because the rule from content to label changed
B. Covariate shift: P(X) moved while P(y | X) did not
C. Label shift, because there is more spam
D. No shift at all

*Answer:* B. Covariate shift: P(X) moved while P(y | X) did not. The meaning of spam is unchanged, so P(y | X) is fixed. The inputs moved into a region the model has not seen. Covariate shift can still hurt badly when the model was never trained in that region.

## Lesson 3: Training-serving skew: one example, two different feature values

A site shows an ad at 10:00, and the model reads one feature: the ad's click count so far, **3**. The next day, a job builds training data. The job queries the same database for that impression. By then the ad has collected more clicks, so the training row says **7**. The model learns from a 7 that it never saw at serving time.

Breck et al. call this problem **time travel** in *Data Validation for Machine Learning* (MLSys 2019). That paper is behind the data validator in TFX (TensorFlow Extended), Google's ML pipeline platform. With time travel, the model trains on click rates that are systematically higher than the click rates it will meet in production.

Google's *Rules of Machine Learning* defines **training-serving skew** as "a difference between performance during training and performance during serving". The rules give three causes:

- different data handling in the training and serving pipelines
- data that changes between training and serving
- feedback loops between the model and the system

Breck et al. sort the skew they saw in production into three kinds:

- **Feature skew**: one example has different feature values in training and serving. One cause is a feature that was added to one code path but not the other. Time travel is another cause.
- **Distribution skew**: the training batch as a whole has a different distribution from serving traffic. A faulty sampling scheme is one example cause.
- **Scoring/serving skew**: the system shows only some scored items, and only shown items can get labels. Say the system shows 10 of 100 scored videos. The other 90 never enter training, and this gap creates a feedback loop against low-ranked items.

**Animation: Time travel, and the fix: log what you served**
1. At serving time the server reads clicks = 3 and scores the ad with that value.
2. A day later the training job asks the same database. The count now includes clicks that happened after the impression.
3. The fix from Rules of ML (Rule 29): log the features at serving time and train on the log.

The Rules of ML give the matching fixes:

- **Rule 29**: log the features used at serving time and pipe them into training. Even a log of a small fraction lets you verify consistency.
- **Rule 31**: if you join a table at training and serving time, the table may change in between. Log the joined values, or snapshot the table hourly or daily.
- **Rule 32**: reuse code between the training and serving pipelines. Avoid two different languages for the two pipelines.

**Rule 37** gives the test. Apply the model to the same example in training and at serving, and you should get exactly the same result. A difference there "probably indicates an engineering error."

Breck et al. describe a key join to detect feature skew:

1. Serving logs a sample of its examples with their features.
2. The validator joins those logged examples to the training rows with the same example ids.
3. The validator compares the two rows feature by feature.

The normal alerting system reports any mismatch.

**Animation: Key-joining logged serving features with training features**
1. Six impressions, joined by example id. Top: the value the model saw when it served. Bottom: the value the training job computed later.
2. Feature-wise comparison: 3 of 6 rows differ, and every difference goes the same way (training is higher). That one-sided pattern points at time travel, not random noise.

For distribution skew, the check uses aggregates instead. TFDV (TensorFlow Data Validation) is the open-source version of that validator. TFDV compares training and serving statistics with a **skew comparator** that the schema stores. Breck et al. use the **L-infinity distance** as the comparator for a categorical feature, and TFDV's docs show the same one. The L-infinity distance is the largest change in probability of any single value:

$$
d_\infty(p, q) = \max_i \lvert p_i - q_i \rvert
$$
*Breck et al. chose this distance because it is easy to interpret ("allow changes of only up to 1 percent for each value"). Also, every alert names a culprit value.*

**Animation: L-infinity distance for payment_type**
1. Training shares of payment_type: card 0.60, cash 0.30, other 0.10.
2. Serving shares: card 0.55, cash 0.36, other 0.09.
3. Absolute differences: 0.05, 0.06, 0.01. The L-infinity distance is 0.06 and the culprit is cash. With a threshold of 0.01 this would raise a skew anomaly.

The payoff can be large. Breck et al.'s paper describes a separate case from Google Play. Some features were always missing from serving logs but always present in training. The removal of that skew raised the app install rate on the store's main landing page by 2 percent in an online A/B experiment.

The *Feature engineering for ranking* course covers feature logging for learning-to-rank in detail. See its lesson "Feature logging: train on exactly the numbers you serve". This course stays with the general monitoring view.

> **warn:** Skew is not drift. Drift means that the world changed. Skew means that your two pipelines disagree about the same world. Retraining does not fix skew. Retraining only bakes the mismatch into a new model.

> **key:** Train on the feature values that you served. Then verify the match: join a sample of serving logs to training rows by example id, and require identical values.

**Quiz:** A team computes 'days since signup' in two places: a nightly Spark job for training, and a Go service at serving time. The Spark job uses UTC midnight, and the Go service uses local time. Which kind of skew is this, and what is the most durable fix?
A. Distribution skew; resample the training data
B. Concept drift; retrain weekly
C. Feature skew from two code paths; compute the feature once and log it, or share one implementation
D. Scoring/serving skew; show more items

*Answer:* C. Feature skew from two code paths; compute the feature once and log it, or share one implementation. The same example gets different values from two implementations: this is feature skew. Rule 32 says to reuse code across training and serving. Rule 29 says to log the served value and train on that value. Rule 29 removes the second implementation entirely.

**Quiz:** Training shares for device type are phone 0.70, desktop 0.25, tablet 0.05. Serving shares are phone 0.64, desktop 0.27, tablet 0.09. What is the L-infinity distance, and which value is the culprit?
A. 0.06, phone
B. 0.12, the total change
C. 0.04, tablet
D. 0.02, desktop

*Answer:* A. 0.06, phone. The absolute differences are 0.06, 0.02 and 0.04. L-infinity takes the largest single difference: 0.06, for phone. L-infinity is not a sum of the differences.

## Lesson 4: Feature stores: offline and online stores, point-in-time joins

A ride app predicts whether a driver will accept a trip. One feature is `trips_today`. At 10:30 the driver had done 3 trips. By 13:00 the driver had done 8. A training row for a prediction made at 10:30 needs the value **as of 10:30**, not the latest one. If you get this wrong, you build time travel into your training data, the skew from lesson 3.

A **feature store** is infrastructure that gets this right at scale. Google Cloud's MLOps guide calls it "a centralized repository where you standardize the definition, storage, and access of features". Teams use a feature store to share definitions, serve fresh values and avoid training-serving skew.

Feast, an open-source feature store, splits the job into parts:

- The **offline store** holds historical, timestamped feature rows that arrive in batches. Training sets come from the offline store.
- The **online store** is a database that "stores only the latest feature values for each entity," for low-latency lookups at serving time.
- **Materialization** (`feast materialize`) loads features from the offline store into the online store. Streams can also push fresh values directly.
- The **registry** stores the feature definitions. So training and serving use the same names, types and sources.

**Animation: One feature definition, two read paths**
1. Batch data lands in the offline store, which keeps every timestamped row.
2. Materialization copies the newest value per entity into the online store; a stream can push fresher values directly.
3. Serving reads only the latest value per entity, in milliseconds.
4. Training reads history with a point-in-time join. Both paths share one registry of definitions, which is what keeps them consistent.

The subtle part is in the training path. Feast's `get_historical_features` takes an **entity dataframe**: one row per training example. Each row has the entity key (`driver_id`), a timestamp and usually the label. For each row, Feast scans *backward* from the row's timestamp. Feast looks for the latest feature row with the same key, at or before the timestamp.

The feature view's **TTL** (time to live) limits the search. Feast's docs stress that the TTL is measured from each entity row's own timestamp, "not relative to the current point in time". If no feature row falls inside the window, Feast leaves the value empty. Feast does not fill the value with something stale.

**Animation: A point-in-time join for driver 7**
1. Driver 7's feature history in the offline store: three timestamped values of trips_today.
2. Training example at 10:30: scan backward, and the latest row at or before 10:30 is 09:00, so the value is 3.
3. Training example at 12:59: the 13:00 row is one minute in the future, so it is skipped and 11:00 is used: 5.
4. A naive join that takes the latest value gives 8 to both examples: values from the future leak into training.

**Predict:** 
Driver 9 has one feature row: `trips_today = 2` at 08:00. A training example for driver 9 has the timestamp 11:00, and the TTL is 2 hours. What value does the point-in-time join return?


*Answer:* **None (missing).** The only row is 3 hours older than the example, outside the 2-hour TTL. So Feast leaves the feature empty instead of serving a stale value. A naive "latest value" join would happily return 2.

This behavior matters for consistency. At serving time, you also do not want the model to see a value older than its TTL.

You can reproduce the join logic with pandas `merge_asof`. This function matches each left row to the last right row whose key is at or before it (`direction="backward"`). An optional `tolerance` limits the match and plays the role of the TTL. The script below builds the same example and prints both joins.

```
import pandas as pd

# Feature rows: a driver's trips_today, recorded at event times
features = pd.DataFrame({
    "driver_id": [7, 7, 7, 9],
    "event_ts": pd.to_datetime(["09:00", "11:00", "13:00", "08:00"], format="%H:%M"),
    "trips_today": [3, 5, 8, 2],
})
# Entity rows: one per prediction we want to train on, with its label
entities = pd.DataFrame({
    "driver_id": [7, 7, 9],
    "event_ts": pd.to_datetime(["10:30", "12:59", "11:00"], format="%H:%M"),
    "label": [1, 0, 1],
})

# Wrong: join the latest value, whenever it was written
latest = features.sort_values("event_ts").groupby("driver_id").tail(1)
leaky = entities.merge(latest[["driver_id", "trips_today"]], on="driver_id")

# Right: latest value at or before each entity row, at most 2 hours old
pit = pd.merge_asof(
    entities.sort_values("event_ts"), features.sort_values("event_ts"),
    on="event_ts", by="driver_id",
    direction="backward", tolerance=pd.Timedelta("2h"),
)
print(leaky[["driver_id", "label", "trips_today"]].to_string(index=False))
print()
print(pit.assign(t=pit.event_ts.dt.strftime("%H:%M"))
         [["driver_id", "t", "label", "trips_today"]].to_string(index=False))
```
*A point-in-time join with pandas: the tolerance plays the role of Feast's TTL. Run with pandas 3.1.*

```
 driver_id  label  trips_today
         7      1            8
         7      0            8
         9      1            2

 driver_id     t  label  trips_today
         7 10:30      1          3.0
         9 11:00      1          NaN
         7 12:59      0          5.0
```
*Output. The naive join leaks 8 into both driver-7 rows. The point-in-time join gives 3 and 5, and NaN for driver 9.*

One more trap is **late corrections**. Suppose a backfill on the next day fixed a value for 09:00. By default, Feast's join limits only the event timestamp. So the join returns the corrected value, even though nobody could have known it at 10:30.

The source can have a created timestamp column. If so, that column breaks ties between rows with the same event time: the highest created timestamp wins. Also, `filter_by_created_timestamp=True` hides any row created after the entity row's timestamp. That filter approximates what the online store would have served at that time.

> **warn:** A feature store makes the gap smaller, but it does not close the gap by itself. Three things can bring skew back:
> 
> - on-demand transformations that someone wrote twice
> - a materialization job that runs late, so the online store serves old values
> - late backfills
> 
> Keep the lesson 3 check: compare logged serving values with training values.

> **key:** For every training row, use the feature value that existed at that row's timestamp. Take the latest value at or before the timestamp, within the TTL. Never use a value written later.

**Quiz:** Materialization into the online store runs once a day at 02:00. A feature changes several times per hour. A monitor compares served values with point-in-time training values. What will the monitor show?
A. Nothing, because both read the same registry
B. Only latency changes
C. Concept drift
D. Served values lag behind training values computed at the true timestamps, so feature skew grows during the day

*Answer:* D. Served values lag behind training values computed at the true timestamps, so feature skew grows during the day. Training reads the value as of each example's timestamp. But serving reads whatever value the 02:00 materialization wrote. By evening the served value can be many hours stale, which is a form of feature skew. The fixes are to materialize more often, to push stream updates, or to train on logged served values.

**Quiz:** Feast measures the TTL from each training row's timestamp, not from the time you run the query. Why?
A. To make queries faster
B. Because the online store has no timestamps
C. So a training row sees only values that were fresh at its own moment, matching what serving would have accepted then
D. So that old training rows are dropped

*Answer:* C. So a training row sees only values that were fresh at its own moment, matching what serving would have accepted then. The goal is to reproduce what the model would have seen at that moment. Suppose the TTL ran from query time. Then every training row from last year would come back empty. Also, the freshness rule in training would have no link to the freshness rule in serving.

## Lesson 5: Data validation: schemas catch broken pipelines first

Rules of ML (Rule 10) describes a feature column that is populated in 90 percent of examples and suddenly in 60 percent. You do not need a distribution test to see that something broke. A rule such as "this column is present in at least 85 percent of rows" catches the problem immediately. The alert also says exactly what is wrong.

This kind of check is **data validation**: a check of each batch against explicit expectations before training or serving uses the batch. Data validation is the cheapest, most certain layer of monitoring, so it comes first.

TFDV, the open-source library from Breck et al.'s system, works in three steps:

1. It computes **statistics** for a dataset (counts, missing values, histograms).
2. It **infers a schema** from the statistics. The schema says which features exist, their type, and how many values each example has. It also gives the fraction of examples where each feature is present, and the domain of allowed values.
3. It **validates** new data against the schema and reports anomalies.

The docs strongly advise a review of the inferred schema by hand. Inference uses conservative heuristics. Only a person knows that an age can never be negative, or that a new payment type is expected next month.

TFDV's docs show the kind of report that validation produces. A serving batch contains a payment type that is missing from the schema's domain. Validation reports `Unexpected string values` for `payment_type` and lists the new value `Prcard`. If the value is legitimate, you add it to the domain. If not, you fix the data before it reaches training.

Schemas can also differ by **environment**. The label column must be present in training data, but serving data does not have it. So TFDV lets you exclude a feature from the `SERVING` environment. Otherwise TFDV would raise an anomaly on every serving batch.

Here is a minimal validator with the same three kinds of rule: presence, range and domain. The validator is plain pandas, not TFDV, so you can see every check.

```
import pandas as pd

schema = {  # expectations learned from training data, then reviewed by a person
    "amount":       {"type": "float", "min": 0.0, "max": 50_000.0, "min_presence": 0.99},
    "account_age":  {"type": "int",   "min": 0,   "max": 20_000,   "min_presence": 0.85},
    "payment_type": {"type": "str", "domain": {"card", "cash", "wire"}, "min_presence": 1.0},
}

def validate(df, schema):
    problems = []
    for col, rule in schema.items():
        if col not in df:
            problems.append(f"{col}: column missing"); continue
        present = df[col].notna().mean()
        if present < rule["min_presence"]:
            problems.append(f"{col}: present in {present:.0%} of rows, expected >= {rule['min_presence']:.0%}")
        vals = df[col].dropna()
        if "domain" in rule:
            bad = set(vals) - rule["domain"]
            if bad: problems.append(f"{col}: unexpected values {sorted(bad)}")
        else:
            out = ((vals < rule["min"]) | (vals > rule["max"])).mean()
            if out > 0: problems.append(f"{col}: {out:.0%} of values outside [{rule['min']}, {rule['max']}]")
    return problems

batch = pd.DataFrame({
    "amount":       [12.5, 80.0, -1.0, 43.2, 9.9, 15.0, 7.5, 22.0, 61.0, 30.0],
    "account_age":  [400, None, 35, None, 1200, None, 88, None, 640, 15],
    "payment_type": ["card", "card", "cash", "Card", "wire", "card", "cash", "card", "card", "wire"],
})
for p in validate(batch, schema):
    print(p)
```
*A small schema validator. In practice you would infer the schema from training data and then review the schema.*

```
amount: 10% of values outside [0.0, 50000.0]
account_age: present in 60% of rows, expected >= 85%
payment_type: unexpected values ['Card']
```
*Output. The validator finds three problems. Each problem names the column and the rule that the column broke.*

**Animation: What the validator found in a 10-row batch**
1. Today's batch, ten rows. Nothing here would crash a model server: every value parses.
2. Range rule: one amount is negative (-1.0), often a sentinel some upstream code uses for 'unknown'.
3. Presence rule: account_age is missing in 4 of 10 rows, 60 percent present against an expected 85 percent.
4. Domain rule: 'Card' is not 'card'. A model that one-hot encodes payment_type would treat it as an unseen category.

**Predict:** 
The negative amount is one row in ten. Would a drift metric, such as a mean comparison or a histogram distance, flag this batch as clearly as the range rule did?


*Answer:* Probably not. One -1.0 among ordinary amounts moves the mean a little and barely changes a histogram. So a distance would likely stay under any sensible threshold. The range rule fires on a single bad value and says which value.

Breck et al. report the same case. In one of their production pipelines, a failing backend produced the default value -1. Their distance metric reports the culprit value, so the investigation starts in the right place. Explicit rules catch broken data. Drift metrics catch a changing world.

Where validation runs matters as much as what it checks:

- **Before training**: a batch that fails the schema should stop the pipeline. Rules of ML (Rule 9) says to run sanity checks right before you export a model. The reason: a problem in a model that has not shipped yet only needs an email. A problem in a user-facing model may need a page.
- **On serving batches**: validate a sample of logged requests continuously. TFDV can also validate example by example, and then summarize the anomalous examples it found.
- **Upstream**: Sculley et al. recommend that you monitor upstream producers. They also recommend that you propagate the producers' alerts into the ML system's control plane.

> **tip:** Give every feature column an owner and documentation (Rules of ML, Rule 11). When an alert fires on `account_age` at 03:00, someone needs to know which team produces that column.

> **key:** Validate every batch against a reviewed schema: presence, types, ranges and domains. Validation catches pipeline bugs with certainty, and it names the broken column.

**Quiz:** Your schema says that `country` must be one of 40 codes. A new market launches, and serving logs start to show 'BR'. The schema does not contain 'BR'. What should happen?
A. Silently drop rows with 'BR'
B. Raise an anomaly; a person confirms the launch, adds 'BR' to the domain and checks how the model treats an unseen category
C. Retrain immediately on the new data
D. Lower the presence threshold for country

*Answer:* B. Raise an anomaly; a person confirms the launch, adds 'BR' to the domain and checks how the model treats an unseen category. An out-of-domain value is either a bug or a real change. The job of validation is to make the value visible. Here the change is real, so the team updates the schema. The team must also decide how the model handles a country that it never saw in training.

**Quiz:** Why should the schema exclude the label column from the serving environment, instead of giving the column a presence threshold of 0 percent?
A. Because labels are never missing
B. Because TFDV cannot read labels
C. Because a 0 percent threshold would also stop catching missing labels in training data, where they must be present
D. Because serving data has no schema

*Answer:* C. Because a 0 percent threshold would also stop catching missing labels in training data, where they must be present. One schema serves both datasets. A lower presence rule would weaken the check where the check matters (training). Environments keep the rule strict for training, and they do not expect the column at serving time.

## Lesson 6: Measuring drift: PSI, KL, Jensen-Shannon and Wasserstein

Validation asks "is this batch broken?" Drift asks a softer question: "has the distribution moved, and by how much?" The answer is a single number per feature. That number compares a **reference** sample (usually training data) with a **current** sample (for example, today's traffic).

A tiny example. Split the reference values of a feature into 5 bins that hold 20 percent each (quintiles). Today's traffic falls into those bins as 10, 15, 20, 25 and 30 percent. The distribution leaned right. How much?

The **Population Stability Index** (PSI) has a long history in credit scoring. PSI sums one term per bin. In the formula, $e_i$ is the reference share and $a_i$ is the current share:

$$
\mathrm{PSI} = \sum_i (a_i - e_i)\,\ln\frac{a_i}{e_i}
$$
*Each term is positive whenever the share of a bin changed, in either direction. So the terms never cancel.*

**Animation: PSI term by term for the 5-bin example**
1. Reference shares: 20 percent in every bin, by construction (quintiles of the reference).
2. Current shares: 0.10, 0.15, 0.20, 0.25, 0.30.
3. PSI terms: 0.0693, 0.0144, 0, 0.0112, 0.0405. The halved bin 1 contributes most. Sum: PSI = 0.135.

PSI is a symmetric version of the **Kullback-Leibler divergence**, $\mathrm{KL}(a \| e) = \sum_i a_i \ln(a_i / e_i)$. KL measures how surprised you would be by data from $a$ if you expected $e$. KL is not symmetric, but the sum of both directions is exactly PSI. Here $\mathrm{KL}(a \| e) = 0.0650$ and $\mathrm{KL}(e \| a) = 0.0704$, which sum to 0.1354.

Banks use a simple guide for PSI:
- Below 0.10: little shift.
- 0.10 to 0.25: a moderate shift.
- Above 0.25: a significant shift that calls for action.

Yurdakul wrote a dissertation on the statistical properties of PSI. It points out that people use these benchmarks "without reference to Type I or Type II error rates". The benchmarks are conventions, not tests.

**Predict:** 
Today, bin 1 is completely empty: shares 0, 0.25, 0.25, 0.25, 0.25. What is the PSI?


*Answer:* **Infinite**, because $\ln(0 / 0.2)$ diverges. So every tool replaces empty shares with a small constant. A constant of 0.0001 gives PSI 1.56. A constant of 0.000001 gives 2.49. The constant you pick drives the number.

An empty bin is a strong signal on its own. A whole range of values vanished, which often means a pipeline bug. So report the empty bin directly, and do not trust the exact PSI value.

How big a change is PSI 0.1? Take a normal feature whose mean shifts by $\delta$ standard deviations. Each of the two KL divergences is $\delta^2/2$, so the unbinned PSI is $\delta^2$. Binning loses a little. With 10 decile bins, a shift of 0.3 standard deviations gives PSI 0.086, and a shift of 0.5 gives 0.238. So PSI 0.1 is roughly a 0.32 standard deviation shift, and 0.25 is roughly half a standard deviation.

**Animation: Drift score versus mean shift for a normal feature**
1. PSI grows with the square of the shift; the dots are exact 10-bin values, slightly below the curve. A threshold of 0.1 is crossed at about 0.32 standard deviations.
2. The normed Wasserstein distance grows linearly: the same 0.1 threshold is crossed at a shift of only 0.1 standard deviations, about three times more sensitive.
3. Raise the threshold to 0.25: PSI now needs a half standard deviation shift, the Wasserstein score a quarter.

Two other scores are common. The **Jensen-Shannon divergence** compares each distribution with their average $m = (a + e)/2$: $\mathrm{JS} = \tfrac{1}{2}\mathrm{KL}(a \| m) + \tfrac{1}{2}\mathrm{KL}(e \| m)$. JS never becomes infinite, and it is symmetric. With base-2 logarithms, JS stays between 0 and 1. Its square root, the JS distance, is a true metric.

TFDV accepts a `jensen_shannon_divergence` threshold for numeric and categorical features.

The **Wasserstein-1 distance** (earth mover's distance) needs no bins at all. In one dimension, it is the area between the two cumulative distribution functions (CDFs). That area equals the average distance that each unit of probability must move. The distance uses the feature's own units. So Evidently, an open-source monitoring library, divides it by the reference standard deviation to get a unitless "normed" score. The Evidently source code shows this step.

Evidently shows how defaults differ between tools. Its docs list a default threshold of 0.1 for PSI, KL, Jensen-Shannon distance and normed Wasserstein alike. Evidently also picks a method automatically. For a reference set over 1,000 rows, it uses normed Wasserstein for numeric columns and Jensen-Shannon for categorical ones. So the same "0.1" means very different sensitivities, as the plot shows.

PSI also depends on binning. Quantile bins of the reference give equal reference shares. Fixed-width bins put most data in a few bins. Tools differ here, so compare numbers only within one configuration.

> **warn:** A drift score has no meaning outside its configuration: method, bins, empty-bin constant and threshold. "PSI was 0.12" from one tool and "drift score 0.12" from another tool can describe very different shifts.

> **key:** PSI is symmetric KL on binned shares. PSI grows like the square of a mean shift, but normed Wasserstein grows linearly. Know which score you use before you choose a threshold.

**Quiz:** Reference shares over 4 bins are 0.25 each; today they are 0.40, 0.30, 0.20, 0.10. Which bin contributes most to PSI?
A. Bin 2, which moved by 0.05
B. Bin 4, which fell from 0.25 to 0.10
C. Bin 1 and bin 4 contribute exactly equally
D. Bin 3, because it is in the middle

*Answer:* B. Bin 4, which fell from 0.25 to 0.10. The terms are 0.15 ln(1.6) = 0.0705 for bin 1 and (-0.15) ln(0.4) = 0.1374 for bin 4. The same absolute change counts more when a bin shrinks, because the logarithm of a small ratio is large. Shrinking bins are often the ones to investigate.

**Quiz:** Your monitor uses normed Wasserstein with threshold 0.1. It keeps alerting on features whose mean moved by 0.15 standard deviations. The accuracy of the model has not changed. What is the most sensible adjustment?
A. Switch to PSI with threshold 0.1 and change nothing else
B. Turn drift monitoring off
C. Pick the threshold per feature from the size of shift that matters, using past data and feature importance
D. Lower the threshold to 0.05

*Answer:* C. Pick the threshold per feature from the size of shift that matters, using past data and feature importance. A switch to PSI 0.1 would in effect raise the threshold to about 0.32 standard deviations. But the deeper fix is to choose thresholds from what matters for the model, not from a default. Lessons 7 and 11 show how sample size and importance enter that choice.

## Lesson 7: Statistical tests and sample size: when everything is significant

A distance says how far apart two samples are. A **two-sample test** asks a different question: could both samples have come from the same distribution, given how much they would differ by chance? The test answers with a **p-value**: the probability of a difference at least this large if nothing had changed.

For a numeric feature, the standard choice is the **Kolmogorov-Smirnov (KS) test**. Its statistic is the largest vertical gap between the two empirical CDFs. Here $F_p(z)$ is the fraction of reference values at or below $z$:

$$
D = \sup_z \lvert F_p(z) - F_q(z) \rvert
$$
*The KS statistic, as Rabanser et al. write it. Assume no change and large samples. Then D scaled by the square root of nm/(n+m) follows the Kolmogorov distribution, which gives the p-value.*

For categorical features, the usual test is **Pearson's chi-squared test** of homogeneity. Put the reference and current counts in a 2-row table. Then compare the count in each cell with the count you would expect if both rows shared one distribution.

Evidently's docs list these defaults when the reference has at most 1,000 rows:
- Numeric columns: KS, with a 0.05 significance level.
- Categorical columns: chi-squared, with a 0.05 significance level.
- Binary columns: a two-proportion Z-test.
- Numeric columns with 5 or fewer distinct values: treated as categorical.

**Predict:** 
A feature's mean shifts by a tiny 0.02 standard deviations, far too little to matter for any model. You run a KS test with reference and current samples of equal size $n$. What happens to the p-value as $n$ grows from 1,000 to 1,000,000?


*Answer:* The p-value collapses. Median p-values over 20 simulated trials: **0.34** at 1,000 rows, **0.13** at 10,000, **0.00004** at 100,000 and about **10 to the power -33** at 1,000,000. The measured gap $D$ settles near its true value of 0.008. Only the certainty of the test grows.

With enough data, a test detects any difference, however irrelevant. Production systems log millions of rows, so a rule based only on p-values alarms constantly.

**Animation: KS p-value versus sample size for a fixed gap D**
1. D = 0.008, the gap from a 0.02 standard deviation shift. The p-value crosses 0.05 at about 58,000 rows per sample. Simplified: leading term of the asymptotic formula for equal sizes.
2. D = 0.03, a real but modest change: significant at about 4,000 rows.
3. D = 0.004: still declared significant once samples pass about 230,000 rows. Every nonzero gap is significant eventually.

Breck et al. ran the same experiment at Google scale. They took 100 million values from $\mathcal{N}(0,1)$ and replaced 10,000 of them (0.01 percent) with draws from $\mathcal{N}(0,2)$. Any human would call the result "the same distribution". Even so, a chi-squared test at the 1 percent level raised an alert in 7 of 10 trials. Because of this flakiness, their validator uses distances such as L-infinity with thresholds a team can reason about, rather than p-values.

Categories behave the same way. Take payment shares of 60/30/10 percent in a reference of 10,000 rows. Compare them with 55/36/9 percent in 1,000 current rows. The chi-squared p-value is 0.0004. Multiply both counts by 10 with the same shares, and $p = 3 \times 10^{-34}$. The shift did not get bigger; the sample did.

Small samples have the opposite problem: distances become noisy. With no shift at all, PSI on 10 quantile bins averages about $(B-1)(1/n + 1/m)$. Here $B$ is the number of bins, and $n$ and $m$ are the sample sizes. This value is the chi-squared approximation, and a simulation confirms it. At 100 rows per side, the average is about 0.18, so a PSI of 0.1 means nothing. At 10,000 rows, this noise floor (the average PSI when nothing changed) is 0.002.

**Animation: PSI when nothing changed: the noise floor**
1. Mean PSI over 2,000 simulated no-shift batches (10 bins, equal sizes): 0.19, 0.018 and 0.0018. It shrinks roughly as 1/n.
2. Share of no-shift batches with PSI at or above 0.1: 85 percent at n = 100, and none at 1,000 or 10,000. The rule of thumb only works with enough rows.

The practical recipe combines both views:
1. Choose an **effect size** that matters. The effect size is a distance threshold, based on the importance of the feature and the sensitivity of the model.
2. Require enough rows for a reliable measurement: above the noise floor, or significant by a test.
3. Alert when the drift is both real and big.

Many tools do half of this automatically. For example, Evidently switches from p-value tests to distances when the reference passes 1,000 rows.

> **warn:** A tiny p-value is not a big shift. With millions of rows, p-values measure your sample size more than your drift. Always look at the effect size next to the p-value.

> **key:** Tests answer "is it different?" and distances answer "how different?". Alert on a distance that matters. Measure that distance on enough rows to be above the noise floor.

**Quiz:** Monitor A runs a KS test on 2 million rows per day and alerts at p < 0.05. Monitor B alerts when normed Wasserstein exceeds 0.2 on at least 5,000 rows. Which statement is right?
A. A is better because it uses a proper statistical test
B. Both alert on the same days
C. A will alert almost every day on harmless changes; B alerts only on shifts of a size someone chose as meaningful
D. B is wrong because distances have no sampling noise

*Answer:* C. A will alert almost every day on harmless changes; B alerts only on shifts of a size someone chose as meaningful. At 2 million rows any tiny gap is significant, so A becomes noise. B states an effect size and a minimum sample, and an alert should encode these two things. Distances do have sampling noise. That is why B also requires 5,000 rows.

**Quiz:** A low-traffic model sees 120 requests a day. Daily PSI on 10 bins often reads 0.15 to 0.2, although nothing changed. What is the best fix?
A. Lower the PSI threshold
B. Switch to a KS test and alert at p < 0.05
C. Use more bins
D. Compute PSI over a longer window, such as a week of requests, so the noise floor drops

*Answer:* D. Compute PSI over a longer window, such as a week of requests, so the noise floor drops. With 120 rows, the no-shift PSI already averages about 9 x (1/120 + 1/n_ref), roughly 0.08 to 0.15. A week of requests gives about 840 rows and a far lower noise floor. More bins would make the noise worse, not better.

## Lesson 8: Many features: multiple tests, domain classifiers, model outputs

A real model has dozens or hundreds of features. Separate tests for each feature create two problems.

**False alarms multiply.** Suppose you test 50 features, each at $\alpha = 0.05$, and nothing changed. The chance that at least one test fires is $1 - 0.95^{50} = 0.923$. Rabanser et al. (*Failing Loudly*, NeurIPS 2019) use the **Bonferroni correction**. For $K$ tests, the correction declares drift only if the smallest p-value is below $\alpha / K$, here $0.05 / 50 = 0.001$. Bonferroni makes no assumption about how the tests depend on each other, so it is conservative.

**Joint changes hide.** A change can leave the distribution of every single feature untouched.

Example: two features, each standard normal. Last month they were strongly correlated ($+0.8$). Today a pipeline change flips the sign of the relationship ($-0.8$). Each feature on its own has exactly the same distribution as before. So per-feature tests have nothing to find.

**Animation: The correlation flipped, the marginals did not**
1. Reference: each feature has variance 1, and their correlation is +0.8.
2. Today: the diagonal is unchanged (same marginal distributions), but the correlation is -0.8. Per-feature tests see each feature alone, never the off-diagonal relationship.

A **domain classifier** catches what per-feature tests miss. The method has three steps:
1. Label every reference row 0 and every current row 1.
2. Train a classifier on half of the rows.
3. Measure how well the classifier tells the two samples apart on the other half.

If the two samples come from the same distribution, no classifier can beat chance: an AUC (area under the ROC curve) of 0.5. Lopez-Paz and Oquab study this method as the **classifier two-sample test**. They note that it learns its own representation of the difference. Rabanser et al. test the held-out accuracy against chance with a binomial test.

```
import numpy as np
from scipy import stats
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split

rng = np.random.default_rng(0)
n = 5000
ref = rng.multivariate_normal([0, 0], [[1, 0.8], [0.8, 1]], n)   # last month
cur = rng.multivariate_normal([0, 0], [[1, -0.8], [-0.8, 1]], n) # today: correlation flipped

for j in range(2):
    print(f"feature {j}: KS p = {stats.ks_2samp(ref[:, j], cur[:, j]).pvalue:.2f}")

# Domain classifier: label reference rows 0 and current rows 1, test on held-out rows
X = np.vstack([ref, cur]); d = np.r_[np.zeros(n), np.ones(n)]
Xtr, Xte, dtr, dte = train_test_split(X, d, test_size=0.5, random_state=0, stratify=d)
for name, clf in [("logistic", LogisticRegression()),
                  ("boosted trees", HistGradientBoostingClassifier(random_state=0))]:
    auc = roc_auc_score(dte, clf.fit(Xtr, dtr).predict_proba(Xte)[:, 1])
    print(f"domain classifier ({name}): held-out AUC = {auc:.3f}")
```
*Per-feature KS tests versus domain classifiers on the flipped-correlation data. scikit-learn 1.9, run on 2 threads.*

```
feature 0: KS p = 0.14
feature 1: KS p = 0.59
domain classifier (logistic): held-out AUC = 0.502
domain classifier (boosted trees): held-out AUC = 0.886
```
*Output.*

**Predict:** 
Why does the logistic regression domain classifier score only 0.502, no better than a coin, while boosted trees reach 0.886?


*Answer:* A logistic regression draws one straight line through the plane. Both clouds are centered at the origin and symmetric, so every straight line splits each cloud in half. No line separates them. The difference lives in the *product* of the two features: positive for the old data, negative for the new. Trees can isolate that pattern with a few splits.

The detector only finds shifts that its classifier can represent. A flexible model is a safer default. Its most confident predictions point at the rows that changed most.

The other idea from *Failing Loudly* is to test the **outputs of the model itself**. Rabanser et al. call this method black box shift detection with soft predictions (BBSDs). It has three steps:
1. Run reference and current inputs through the deployed classifier.
2. Run univariate KS tests on its softmax outputs (the predicted class probabilities), one test per class.
3. Apply Bonferroni.

The model compresses hundreds of inputs into a few numbers. These numbers already weigh each feature by how much it matters to the predictions.

Across their image experiments, BBSDs was the best method overall. The domain classifier did badly with 100 or fewer samples, but it caught up with more samples.

**Animation: Shift detection accuracy by method (Rabanser et al., Table 1a)**
1. 100 current samples: testing model outputs detects 47 percent of shifts, raw per-feature KS 36 percent, the domain classifier only 21 percent.
2. 1,000 samples: model outputs 0.70, raw features 0.54, the domain classifier 0.51. The domain classifier is catching up as data grows.
3. 10,000 samples: model outputs 0.79, raw features 0.72, the domain classifier 0.67. Averages over many simulated shifts on MNIST and CIFAR-10, so treat them as relative, not universal.

A third family is kernel tests. **Maximum Mean Discrepancy** (MMD), from Gretton et al. (JMLR 2012), compares the average of a kernel embedding of each sample. A permutation test gives a p-value. MMD is multivariate and needs no classifier, but its cost grows with the square of the sample size. Rabanser et al. found that univariate tests with Bonferroni performed comparably to MMD, despite the heavy correction.

The same tools cover text, images and embeddings, where single features mean little. Test the outputs of the model, or run a domain classifier or MMD on the embedding vectors. Evidently's default for [embedding drift](https://docs.evidentlyai.com/metrics/customize_embedding_drift) is a domain classifier.

> **warn:** Tests on the model outputs only see shifts that change the outputs. Those shifts are usually what you care about. But some shifts stay invisible: a shift in an input that the model ignores, or a shift that will only matter after retraining. Keep per-feature checks on important inputs too.

> **key:** Correct for many tests (Bonferroni: alpha divided by K). Add a joint check. A domain classifier finds any difference, and tests on model outputs find the differences that the model reacts to.

**Quiz:** You test 200 features daily at alpha = 0.05 with no correction. When nothing has changed, about how many features will the tests flag each day?
A. About 10
B. None
C. About 1
D. About 50

*Answer:* A. About 10. Each test has a 5 percent false alarm rate, so you expect 200 x 0.05 = 10 false flags per day. At least one false flag is virtually certain. Bonferroni would test each feature at 0.05 / 200 = 0.00025.

**Quiz:** A domain classifier separates last month's and today's traffic with held-out AUC 0.97. What should you do next?
A. Retrain the production model immediately
B. Ignore it, since per-feature tests did not fire
C. Inspect the rows it is most confident are 'today' and the features it relies on, to find what changed
D. Lower the AUC threshold

*Answer:* C. Inspect the rows it is most confident are 'today' and the features it relies on, to find what changed. A high AUC proves that the samples differ. It does not show why, or whether the difference hurts. The classifier's most confident rows and its feature importances are the fastest route to the cause. The cause might be a bug, not a real shift.

## Lesson 9: Before labels arrive: prediction drift, BBSE and estimated accuracy

Outcomes often arrive late: a loan defaults months later, a chargeback weeks later. Until then, the outputs of the model are the closest thing to a quality signal.

Sculley et al. suggest a simple invariant, **prediction bias**. In a system working as intended, the distribution of predicted labels should equal the distribution of observed labels. A model that predicts 16 percent defaults should, in time, see about 16 percent. Sculley et al. note that this check is not a complete test: a model that always predicts the average passes it. But they find it surprisingly useful, especially when you slice it by country, device or other dimensions.

The predicted distribution can do more than raise an alarm. Under **label shift**, $p(x \mid y)$ stays fixed. For this case, Lipton, Wang and Smola show how to recover the new class mix from predictions alone, with **Black Box Shift Estimation** (BBSE). The key step: a prediction $\hat y$ depends on the label only through the input. So the chance of each prediction given each label does not change. The law of total probability then gives:

$$
q(\hat y = i) = \sum_j p(\hat y = i \mid y = j)\, q(y = j)
$$
*q is the new (target) distribution, and p is the old (source) one. We measure the confusion probabilities p(prediction | label) on labeled source data.*

In matrix form, this equation is $\mu_{\hat y} = C_{\hat y, y}\, w$. The symbols mean:
- $C$ is the joint confusion matrix on source data ($C_{ij} = p(\hat y = i, y = j)$).
- $\mu_{\hat y}$ is the new distribution of predictions.
- $w_j = q(y=j)/p(y=j)$ is how much the share of each class changed.

Solve the linear system and multiply back: $\hat q(y) = p(y)\,\hat w$. BBSE works for any classifier, even a biased or uncalibrated one, as long as $C$ is invertible.

**Animation: BBSE on the loan model: joint confusion matrix from source data**
1. On labeled source data (20 percent defaults), the joint probabilities of prediction and label. Columns sum to the source class shares 0.8 and 0.2.
2. The bottom row is what changes visibly: in source data 16.0 percent of predictions are 1 (0.0362 + 0.1241). Today, on 2,000 unlabeled applicants, 27.65 percent are.
3. Solving C w = (0.7235, 0.2765) gives w = (0.747, 2.01): defaulters have roughly doubled. Estimated default rate 0.2 x 2.01 = 0.402; the simulated truth is 0.40.

BBSE estimates the new class mix. Lipton et al. also build a test for whether label shift happened at all. But BBSE assumes that $p(x \mid y)$ is fixed. Under concept drift that assumption fails, and the estimate is wrong.

A second technique estimates **accuracy** itself. NannyML, a monitoring library, calls it **confidence-based performance estimation** (CBPE). Suppose the model's probabilities are **calibrated**: among predictions made with probability 0.7, about 70 percent are right. Then each prediction is correct with a probability equal to its confidence in the predicted class. Average that probability over today's predictions, and you have an estimate of today's accuracy, with no labels needed.

**Animation: Estimated versus actual accuracy on 2,000 simulated applicants**
1. Covariate shift (inputs move to N(1.7, 0.5), the rule is unchanged, the model is calibrated): estimate 67.7 percent, actual 69.2 percent. Close.
2. Concept drift (defaulters now centered at 1): the estimate says 89.3 percent, the truth on this simulated sample is 82.0 percent. The model is confidently wrong, so its confidence cannot reveal it.

**Predict:** 
Under concept drift, why can no method that uses only inputs and predictions be sure the model got worse?


*Answer:* Concept drift changes $P(y \mid X)$, and nothing in the inputs or predictions records $y$. The same inputs can arrive with the old meaning or a new one, and they look identical. NannyML's docs say it directly. CBPE does not handle changes in $P(Y \mid X)$. Outside special cases, there is no way to identify concept drift without ground truth.

So label-free estimates cover two cases:
- Covariate shift: CBPE, if the model is calibrated and the inputs stay in regions it learned.
- Label shift: BBSE.

Concept drift needs outcomes, the topic of the next lesson.

> **warn:** CBPE needs calibrated probabilities. Label shift breaks calibration too, because the true $P(y \mid x)$ changes with the prior. Use each estimator only under the assumption that its design depends on. Confirm with labels when they arrive.

> **key:** Without labels: watch the prediction distribution (prediction bias), estimate a new class mix with BBSE, and estimate accuracy with CBPE. None of them can see the rule itself change. CBPE assumes only the inputs moved (covariate shift). BBSE assumes only the class mix moved (label shift).

**Quiz:** A spam classifier's share of 'spam' predictions jumps from 30 to 45 percent overnight. Labels come from user reports days later. What is the most useful first step?
A. Retrain on yesterday's data immediately
B. Ignore it until labels arrive
C. Slice the prediction share by source, country and client version to see where it moved, and check those inputs for pipeline changes
D. Lower the spam threshold so the share returns to 30 percent

*Answer:* C. Slice the prediction share by source, country and client version to see where it moved, and check those inputs for pipeline changes. Sculley et al. recommend slicing prediction bias to isolate issues. A jump in only one client version suggests a bug. A jump everywhere suggests a real spam wave. A threshold change that forces the share back only hides the symptom.

**Quiz:** BBSE needs the confusion matrix C to be invertible. Which model would make it fail?
A. A model that predicts the same class for every input
B. A model with 70 percent accuracy
C. A model whose probabilities are not calibrated
D. A model trained on old data

*Answer:* A. A model that predicts the same class for every input. A constant model makes one row of C all zeros, so C has no inverse. Its predictions carry no information about the labels. Lipton et al. show that BBSE works with inaccurate and uncalibrated models, as long as C is invertible.

## Lesson 10: When labels arrive: joining outcomes, windows and drift detectors

Eventually some outcomes arrive. To use them, log every prediction with a stable **prediction id**, a timestamp, the model version and the features it used. When an outcome arrives (a default, a chargeback, a click), join it to its prediction by id. Only then can you compute real precision, recall or error, grouped by the time of the prediction.

This join has the same pitfalls as lesson 4. Group outcomes by **prediction time**, not arrival time. Also remember that a week whose outcomes are still arriving looks better or worse than its final numbers will be.

**Animation: Predictions, delayed labels and evaluation windows (toy delays)**
1. Predictions are made every week. In this toy setup each week's labels arrive over the following three weeks.
2. Week 1's labels trickle in during weeks 2 to 4. Until week 4, its accuracy is computed on an incomplete and possibly biased subset.
3. Week 1 can be evaluated for good only at week 4: a problem that began in week 1 is confirmed three weeks later. That delay is why the label-free signals of lessons 6 to 9 exist.

Windowed metrics are noisy. Accuracy on $n$ labeled examples is an average of 0/1 outcomes, so its standard error is $\sqrt{p(1-p)/n}$. With 500 labels a day and accuracy 0.888, the standard error is 0.014. A 95 percent interval is about plus or minus 0.028. A drop to 0.813 (the concept drift of lesson 2) is visible in a day. A drop of one point is not visible in a day, and would need many days of labels.

**Animation: How wide is a daily accuracy estimate?**
1. At accuracy 0.89, 500 labels give a half-width of about 0.028. Halving the width needs four times the labels.
2. A more accurate model (0.98) has narrower intervals for the same number of labels, because errors are rarer.

A **drift detector** is an alternative to fixed windows. It watches the stream of errors and decides when the error rate has risen. The classic one is **DDM** (Drift Detection Method, Gama et al., SBIA 2004). DDM works like this:
1. After $i$ labeled predictions, compute the error rate $p_i$ and the standard deviation $s_i = \sqrt{p_i(1-p_i)/i}$.
2. Remember the point where $p_i + s_i$ was lowest, with values $p_{min}$ and $s_{min}$.
3. Enter a **warning** when $p_i + s_i \ge p_{min} + 2 s_{min}$.
4. Declare **drift** when $p_i + s_i$ reaches $p_{min} + 3 s_{min}$.

The River library uses exactly these defaults: warning threshold 2.0, drift threshold 3.0, and at least 30 samples first.

The *Anomaly and outlier detection* course covers CUSUM and detection delay for metric shifts in general (lesson "Shifts and drift: CUSUM and detection delay"). DDM is the same idea, specialized to a stream of errors.

```
import math, random

def ddm(errors, warm_start=30, warn=2.0, drift=3.0):
    """Drift Detection Method (Gama et al. 2004) on a stream of 0/1 errors."""
    n = k = 0; best = math.inf; p_min = s_min = None; warned = None
    for i, e in enumerate(errors):
        n += 1; k += e
        p = k / n; s = math.sqrt(p * (1 - p) / n)
        if n < warm_start: continue
        if p + s < best: best, p_min, s_min = p + s, p, s
        if p + s >= p_min + drift * s_min: return warned, i
        if warned is None and p + s >= p_min + warn * s_min: warned = i
        elif p + s < p_min + warn * s_min: warned = None
    return warned, None

random.seed(23)
before = [int(random.random() < 0.112) for _ in range(3000)]  # error rate before the change
after  = [int(random.random() < 0.187) for _ in range(3000)]  # error rate after concept drift
warned, detected = ddm(before + after)
print(f"warning at prediction {warned}, drift at prediction {detected}")
print(f"labels needed after the change: {detected - 3000}")
```
*DDM written out in full. The error rate rises from 11.2 to 18.7 percent at prediction 3,000.*

```
warning at prediction 3019, drift at prediction 3597
labels needed after the change: 597
```
*Output for this random seed.*

One run proves little. We simulated 200 streams with the same change. DDM declared drift **before** the change in 80 of them and missed the change entirely in 20. In the rest, DDM needed a median of 573 labels after the change (10th to 90th percentile: 246 to 1,524).

On long stable streams, the cumulative error rate settles and $s_i$ shrinks. Then small wobbles cross the 3-sigma line.

DDM has the same tradeoff as the average run length of CUSUM: faster detection costs more false alarms. In practice, reset the detector after each confirmed alarm or after retraining. Treat a detection as a reason to look, not a reason to retrain automatically.

River also ships [ADWIN](https://riverml.xyz/latest/api/drift/ADWIN/). ADWIN keeps a variable-length window of recent values. When two sub-windows differ significantly, ADWIN drops the older part, so it needs no manual reset.

> **warn:** Labels are often not a random sample. A loan model only learns the outcome of loans it approved. A recommender only gets clicks on items it showed; Breck et al. call this second case scoring/serving skew.
> 
> Accuracy on these labels can look stable while the model gets worse on everything it rejected. This is the selective labels problem (reject inference, in credit scoring). A small share of randomly approved cases gives labels that do not depend on the choices of the model.

> **key:** Log every prediction with an id, version and features. Join outcomes by id, and group them by prediction time. Size windows so the interval is narrower than the drop you care about.

**Quiz:** Accuracy over the last 200 labels is 0.85, against a baseline of 0.89. With about 200 labels, the 95 percent half-width is roughly 0.04 to 0.05. What should you conclude?
A. The model has clearly degraded
B. Not much yet: the drop is about the size of the interval, so collect more labels or check other signals
C. The model has improved
D. Accuracy cannot be measured from 200 labels

*Answer:* B. Not much yet: the drop is about the size of the interval, so collect more labels or check other signals. 1.96 x sqrt(0.89 x 0.11 / 200) is about 0.043, so a 0.04 drop is on the edge of noise. More labels, or agreement from drift and prediction-share signals, would decide the question.

**Quiz:** A credit model only observes repayment for approved applicants. After a policy change, it approves fewer people, and the measured default rate on approved loans falls. Which reading is correct?
A. The model got better
B. The applicant population got safer
C. Neither follows: the labeled set changed, so the measured rate reflects who was approved, not overall model quality
D. Labels are now unbiased

*Answer:* C. Neither follows: the labeled set changed, so the measured rate reflects who was approved, not overall model quality. When labels exist only for chosen cases, a change in the choice changes the labeled population. You should expect a falling default rate in a stricter approved set, even if the model got worse at ranking everyone else.

## Lesson 11: Turning drift numbers into alerts people trust

If a monitor pages someone every night, people mute it within a week. The *Observability* course made this point for SLO alerts. Drift alerts have extra ways to go wrong. Start with the arithmetic. Check 200 features daily at $\alpha = 0.05$ with no correction, and you get 10 false alarms a day when nothing has changed. That is about 300 false alarms a month.

**Animation: Expected false drift alarms per day when nothing changed**
1. Testing every feature at 0.05: 200 x 0.05 = 10 false alarms per day.
2. Bonferroni tests each feature at 0.05/200, so the chance of any false alarm in a day is about 5 percent (0.05 expected). Watching only the 20 most important features at 0.01 gives 0.2 a day, about one every five days.

Multiple testing is one problem. Four design choices also decide whether alerts mean anything:

- **Reference window.** A comparison with the training data answers "is today unlike what the model learned from?". That is the right question for model risk. A comparison with a trailing window (last week) answers "did something just change?". A trailing window catches sudden breaks, but it slowly forgets a gradual drift.
- **Seasonality.** Weekend traffic differs from weekday traffic. A Saturday compared with a Monday reference drifts every week. Compare like with like: use the same weekday, or a reference that covers full weeks.
- **Importance.** Drift in a feature that the model barely uses rarely matters. Weight or filter features by importance, or test the model's outputs (lesson 8).
- **Persistence.** Require the condition to hold for several windows before you alert. Then one odd batch does not page anyone.

Severity should follow certainty and impact, as in Rules of ML (Rule 9). A problem before a model ships needs an email. A problem in a user-facing model may need a page. A reasonable mapping:

- Schema failure on training data: block the pipeline.
- Schema failure or skew on serving data: page, because it is almost always a bug.
- Large drift on an important feature or on the prediction share: ticket for the same day.
- Small drift: dashboard only.

Sculley et al. add **action limits** for models that act in the world (bidding, blocking messages). Action limits are broad sanity limits on how often the model takes an action. When the model hits a limit, the limit fires an alert and starts a human review.

Drift scores are ordinary time series, so they belong in the metrics system you already run. A drift job computes a score for each model and feature. The job exposes each score as a **gauge**. The *Observability* course introduced the gauge as the metric type for values that go up and down. Keep the label set small. Model and feature names come from a bounded set, unlike user ids.

```
from prometheus_client import CollectorRegistry, Gauge, generate_latest

registry = CollectorRegistry()
psi = Gauge("model_feature_psi", "PSI of a feature against the training reference",
            ["model", "feature"], registry=registry)

# written by the drift job after each batch (values from the build-it lesson)
psi.labels(model="risk-v12", feature="amount").set(0.105)
psi.labels(model="risk-v12", feature="account_age").set(0.001)

print(generate_latest(registry).decode())
```
*This code exposes drift scores as a Prometheus gauge with the official Python client. A long-running monitor would serve the output on /metrics.*

```
# HELP model_feature_psi PSI of a feature against the training reference
# TYPE model_feature_psi gauge
model_feature_psi{feature="amount",model="risk-v12"} 0.105
model_feature_psi{feature="account_age",model="risk-v12"} 0.001
```
*Output: the text exposition format Prometheus scrapes.*

```
groups:
  - name: model-drift
    rules:
      - alert: FeatureDriftHigh
        expr: model_feature_psi{feature=~"amount|account_age"} > 0.25
        for: 6h
        labels:
          severity: ticket
        annotations:
          summary: "Large PSI on an important feature of risk-v12"
```
*A Prometheus alerting rule. The for clause requires the condition to hold for 6 hours before the alert fires. That requirement implements persistence.*

**Predict:** 
A team's drift monitor compares each day with the previous day. Over six months, the mean of a key feature drifts by 0.04 standard deviations per week. Will the monitor alert?


*Answer:* **Probably never.** Each day-to-day change is about 0.006 standard deviations, below any sensible threshold. But after six months, the feature has moved about one full standard deviation from the training data (26 weeks x 0.04). This pattern is the incremental drift from lesson 2.

A training-data reference catches the drift. Compared with the training distribution, the shift grows steadily until it crosses the threshold. Many teams track both references: a trailing reference for sudden breaks, and the training reference for slow drift.

> **tip:** Put a link to a per-feature drift dashboard in every alert. Show the reference and current histograms side by side. Engineers resolve most drift alerts by looking at the two histograms for ten seconds.

> **key:** Alert on few, important signals. Correct for multiple tests. Compare against the training data and against like-for-like periods. Require persistence. Route by certainty: bugs page, drift files a ticket.

**Quiz:** Your weekend traffic has many more mobile users. Every Saturday, the device-type drift alert fires against a Monday-to-Friday reference. What is the right fix?
A. Raise the threshold until Saturdays pass
B. Delete the device-type check
C. Use a reference with the same weekly pattern, such as the same weekday or full weeks
D. Retrain the model every Saturday

*Answer:* C. Use a reference with the same weekly pattern, such as the same weekday or full weeks. The alert is right that Saturday differs from weekdays, but that difference is normal and expected. A like-with-like comparison removes the known seasonal pattern and keeps sensitivity to real change. A higher threshold would also hide real drift.

**Quiz:** Why does the alerting rule use a `for: 6h` clause?
A. So a short spike in the drift score does not fire an alert; the condition must persist
B. To reduce scrape load
C. Because Prometheus computes PSI only every 6 hours
D. To delay all alerts by 6 hours for review

*Answer:* A. So a short spike in the drift score does not fire an alert; the condition must persist. The for clause keeps the alert pending until the expression has been true for the whole period. Drift from one odd batch clears itself. Drift that lasts six hours is worth a ticket.

## Lesson 12: Responding to drift: diagnose, retrain, validate, roll out

An alert fires: PSI on `amount` is 0.31. What now? The first question is never "how do we retrain?" The first question is "**is this a bug or the world?**" Retraining on buggy data teaches the model the bug. If someone fixes the bug later, the retrained model is wrong in the other direction.

**Animation: Triage for a drift alert**
1. Step 1: rule out a pipeline problem. Check schema anomalies, serving-versus-training skew and recent upstream deploys.
2. Step 2: the shift is real. Does it hurt? Use labels if any, otherwise prediction share, BBSE or CBPE.
3. Step 3: it hurts. Choose a fix, then validate it before it reaches all users.

If the shift is real and harmful, the fix depends on its kind (lesson 2):

- **Label shift**: the classes look the same, and only their mix changed. You can correct the model's scores without retraining (*Dive into Deep Learning*, Environment and Distribution Shift). Add the log ratio of new to old priors to the logit, the model's score before the sigmoid. This correction is the same as moving the threshold. The correction assumes calibrated scores. If the scores are not calibrated, recalibrate on source data first, or retrain with classes weighted by their estimated prior ratio.

- **Covariate shift**: reweight training examples by how much more common they are now, $q(x)/p(x)$. D2L estimates that ratio with a domain classifier that is a logistic regression. Weight each training example by $\exp(h(x))$, where $h$ is the classifier's logit. You can clip the weights if you want. In deep networks, these weights fade as training goes on (Byrd and Lipton, 2019). So plain retraining is often as good.
- **Concept drift**: the old labels are partly wrong now. Retrain on recent labeled data. You may also give recent data more weight.

**Predict:** 
In the loan example, defaults rise from 20 to 40 percent, and each class looks the same. Without retraining, how much does it help to move the threshold to the Bayes cut for a 40 percent prior?


*Answer:* The prior correction adds $\ln(0.4/0.6) - \ln(0.2/0.8) = 0.98$ to the logit. So the threshold moves from 1.69 down to **1.20**.

Under the new mix, accuracy rises from **82.1** to **84.6 percent**. Recall rises from **62.1** to **78.7 percent**. Precision falls from 90.1 to 82.1 percent. A calibrated model needs no retraining, only a good estimate of the new prior. BBSE gives that estimate.

Sculley et al. warn about the opposite habit: hand-set thresholds in a changing system become out of date without any sign. Recompute thresholds from data whenever the model or the mix changes.

Google Cloud's MLOps guide lists the usual **retraining triggers**:

- on demand
- on a schedule (when new labeled data arrives daily, weekly or monthly)
- on availability of new training data
- on model performance degradation
- on significant changes in data distributions

Drift alerts are one trigger among several. A schedule plus a performance check is often simpler and more robust.

Whatever the trigger, you validate a retrained model twice:

1. **Offline.** On held-out recent data, the new model must beat the current model (Rules of ML, Rule 9: sanity checks before export).
2. **Online.** The guide describes a **canary deployment** or **A/B test**. The new model serves a small share of traffic. The same monitors from this course compare the new model with the old one before the new model takes over.

A gentler first step is **shadow mode**. The new model gets a copy of live requests, but the system returns only the old model's answers. So you can compare the two models with no user impact ([SageMaker shadow tests](https://docs.aws.amazon.com/sagemaker/latest/dg/shadow-tests.html)). Keep the previous model ready for rollback.

**Animation: Rolling out a retrained model**
1. Day 0 to 2: v13 is trained on recent data and validated offline against v12 while v12 serves all traffic.
2. Day 2 to 5: canary. v13 serves a small share; prediction share, drift and early outcomes are compared between the two.
3. Day 5 on: v13 is promoted; v12 stays deployable for rollback. The reference for drift monitoring becomes v13's training data.

Finally, watch for **feedback loops**. Sculley et al. list feedback loops among the hidden risks. A model's decisions shape its future training data. For example, a recommender trains on clicks for items that it chose to show. A fraud model trains on outcomes of transactions that it let through.

Retraining on that data can reinforce the model's own past choices. Common mitigations are to keep a small share of decisions randomized or held out. Then some labels come from cases that the model did not choose.

> **warn:** Do not connect drift alerts directly to automatic retraining. If you do, a broken upstream job retrains the model on broken data and ships the model. You can automate retraining on a schedule if you want. But gate every new model on validation and a canary.

> **key:** Decide bug or world first. Then fix by kind: re-threshold for label shift, reweight for covariate shift, retrain for concept drift. Validate offline, run a canary online and keep a rollback.

**Quiz:** PSI on `account_age` jumps to 7 overnight. The median value fell by a factor of about 30. Nothing else moved. What is the most likely cause and response?
A. Real customer behavior changed; retrain today
B. A unit change upstream (days to months); fix the pipeline and do not retrain on the bad data
C. Concept drift; collect labels first
D. Seasonality; widen the reference window

*Answer:* B. A unit change upstream (days to months); fix the pipeline and do not retrain on the bad data. A sudden change in one feature, by a factor near 30.4, is the signature of a unit bug. The number 30.4 is the average number of days in a month. Real behavior rarely moves that fast or by such a clean factor. Retraining would teach the model the bug.

**Quiz:** A pipeline retrains a model automatically every week. Which safeguard matters most?
A. Retrain more often
B. Drop drift monitoring because the model is always fresh
C. Train on all historical data only
D. Gate each new model on offline validation against the current one and a canary before full rollout

*Answer:* D. Gate each new model on offline validation against the current one and a canary before full rollout. Scheduled retraining keeps the model fresh, but the model will also absorb any bad week of data. Offline comparison plus a canary catches a bad model before it reaches every user. A kept previous version allows rollback.

## Lesson 13: Build it: a drift monitor in about 50 lines of Python

Now we put the pieces together. The monitor below takes a reference sample (training data) and a current batch. For each feature, the monitor reports three values:

- PSI on 10 quantile bins of the reference (lesson 6)
- the normed Wasserstein distance (lesson 6)
- a KS p-value, judged with a Bonferroni-corrected threshold (lessons 7 and 8)

Then the monitor adds a domain classifier over all features together (lesson 8).

All numbers below are real output from running the code with NumPy, SciPy 1.17 and scikit-learn 1.9 on 2 threads.

```
import numpy as np
from scipy import stats

def psi(ref, cur, bins=10, eps=1e-4):
    edges = np.quantile(ref, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf          # catch values outside the reference range
    e = np.histogram(ref, edges)[0] / len(ref)
    a = np.histogram(cur, edges)[0] / len(cur)
    e, a = np.clip(e, eps, None), np.clip(a, eps, None)   # empty bins would give log(0)
    return float(np.sum((a - e) * np.log(a / e)))

def drift_report(ref, cur, alpha=0.05):
    k = len(ref)                                   # one KS test per feature
    rows = []
    for name in ref:
        r, c = ref[name], cur[name]
        rows.append((name,
                     psi(r, c),
                     stats.wasserstein_distance(r, c) / max(np.std(r), 1e-3),
                     stats.ks_2samp(r, c).pvalue))
    print(f"{'feature':<12}{'PSI':>7}{'W/sd':>7}{'KS p':>10}  flag")
    for name, p, w, pv in rows:
        flag = "DRIFT" if (p >= 0.1 or w >= 0.2) and pv < alpha / k else ""   # big (lesson 6) and real (lesson 7)
        print(f"{name:<12}{p:7.3f}{w:7.3f}{pv:10.2g}  {flag}")
```
*Part 1: the per-feature report. The code opens the outer bin edges to infinity, so values outside the reference range land in the end bins.*

Part 2 simulates a payments model with four features. The reference has 20,000 rows. Today's batch has 5,000 rows and one real change. Amounts are about 35 percent higher: the location of the log-normal rose by 0.3, and $e^{0.3} = 1.35$.

```
rng = np.random.default_rng(7)
n = 20_000
ref = {"amount":      rng.lognormal(3.0, 1.0, n),
       "account_age": rng.exponential(400, n),
       "hour":        rng.integers(0, 24, n).astype(float),
       "items":       rng.poisson(3, n).astype(float)}
m = 5_000                                          # today's batch
cur = {"amount":      rng.lognormal(3.3, 1.0, m),   # prices went up: real drift
       "account_age": rng.exponential(400, m),
       "hour":        rng.integers(0, 24, m).astype(float),
       "items":       rng.poisson(3, m).astype(float)}
drift_report(ref, cur)
```
*Part 2: reference and current data. Amount drifts, and the other features do not.*

```
feature         PSI   W/sd      KS p  flag
amount        0.105  0.295   2.8e-66  DRIFT
account_age   0.001  0.019      0.87
hour          0.002  0.016      0.72
items         0.001  0.015         1  
```
*Output of part 2.*

Read the output like an on-call engineer. `amount` has PSI 0.105, slightly past the informal 0.10 threshold for a moderate shift. That value fits lesson 6: a 0.3 shift in log space gives about $0.3^2 = 0.09$. The normed Wasserstein score of `amount` is 0.295. On average, probability mass had to move about 0.3 reference standard deviations.

The flag needs two things. First, the effect size must be above the lesson 6 thresholds (PSI 0.1 or normed Wasserstein 0.2). Second, the p-value must pass the Bonferroni correction. Together they form the "real and big" rule from lesson 7. The other features sit at the noise floor of lesson 7: PSI near $9 \times (1/20000 + 1/5000) = 0.002$.

`items` and `hour` are discrete. KS assumes continuous data and becomes conservative with ties (note p = 1). For features like these, a chi-squared test on counts is the better choice.

**Predict:** 
Part 3 simulates a bug. An upstream job starts to send `account_age` in months instead of days, so every value becomes 30.4 times smaller. Guess the PSI for `account_age`. Will the domain classifier's AUC be higher for the real drift or for the bug?


*Answer:* PSI jumps to **7.36**. Nearly every value now lands in the lowest reference bins, and empty bins hit the 0.0001 floor (lesson 6). The domain classifier separates the buggy batch with AUC **0.963**. For the real price increase, the AUC is only **0.547**.

Both are real changes, but only one is gross (very large and obvious). A domain classifier AUC near 0.55 means a modest shift. An AUC near 0.96 means the batch is almost a different dataset, which is typical of bugs.

```
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.model_selection import cross_val_score

def domain_auc(ref, cur, size=5_000, seed=0):
    rng = np.random.default_rng(seed)
    r = np.column_stack([ref[k] for k in ref])[rng.choice(len(ref["amount"]), size, replace=False)]
    c = np.column_stack([cur[k] for k in cur])[:size]
    X, d = np.vstack([r, c]), np.r_[np.zeros(len(r)), np.ones(len(c))]
    clf = HistGradientBoostingClassifier(max_iter=100, random_state=0)
    return cross_val_score(clf, X, d, cv=5, scoring="roc_auc").mean()

bug = dict(cur, account_age=cur["account_age"] / 30.4)   # a job switched days to months
print()
drift_report(ref, bug)
print(f"\ndomain classifier AUC, today's batch: {domain_auc(ref, cur):.3f}")
print(f"domain classifier AUC, buggy batch:  {domain_auc(ref, bug):.3f}")
```
*Part 3: a unit bug, and a domain classifier with 5-fold cross-validated AUC.*

```
feature         PSI   W/sd      KS p  flag
amount        0.105  0.295   2.8e-66  DRIFT
account_age   7.359  0.977         0  DRIFT
hour          0.002  0.016      0.72
items         0.001  0.015         1

domain classifier AUC, today's batch: 0.547
domain classifier AUC, buggy batch:  0.963
```
*Output of part 3.*

**Animation: PSI per feature in the two batches**
1. Today's batch: only amount stands out, at 0.105. The others are at the noise floor near 0.002.
2. Buggy batch: account_age reads 7.36, off this chart's scale (capped at 1). A score that large is almost never the world changing; check the pipeline first.

To make this a production monitor, add the pieces from earlier lessons:

1. Validate the batch against a schema before you compute any drift (lesson 5).
2. Pick tests by feature type: KS or Wasserstein for continuous features, chi-squared or L-infinity for categorical and discrete features.
3. Weight or filter features by importance, and test the model's own output scores too (lesson 8).
4. Export each score as a gauge and alert with persistence (lesson 11).
5. Join outcomes when they arrive, and track windowed accuracy with its interval (lesson 10).
6. Store the reference with the model version, so that a retrained model gets a new reference (lesson 12).

> **tip:** Libraries such as Evidently, NannyML and TFDV package these checks with reports and dashboards. If you write the small version first, you know what their defaults do. You also know which defaults to change.

> **key:** A useful monitor is small. It has per-feature distances with sensible tests, a joint check, a schema in front and outcome tracking behind. The judgment is in thresholds, references and triage.

**Quiz:** In the report, `amount` has PSI 0.105, but its KS p-value is 2.8e-66. A colleague says that the tiny p-value proves the shift is severe. What is the best reply?
A. Agreed: p-values measure severity
B. The p-value mostly reflects 20,000 and 5,000 rows; PSI 0.105 and W/sd 0.295 describe a moderate shift, so check whether the model cares
C. The KS test is broken
D. PSI must be wrong because it disagrees with KS

*Answer:* B. The p-value mostly reflects 20,000 and 5,000 rows; PSI 0.105 and W/sd 0.295 describe a moderate shift, so check whether the model cares. With thousands of rows, even modest shifts give astronomically small p-values (lesson 7). Severity comes from the effect size. Severity also comes from whether the model's outputs or accuracy react to the shift.

**Quiz:** Why does the monitor open the outer bin edges to infinity?
A. To make PSI symmetric
B. So the end bins count current values outside the reference range, and the monitor does not drop them
C. Because quantiles cannot be computed otherwise
D. To avoid the Bonferroni correction

*Answer:* B. So the end bins count current values outside the reference range, and the monitor does not drop them. np.histogram ignores values outside the outermost edges. Suppose the edges stay closed and all values in a batch rose above the reference maximum. The batch would then show fewer counts, not a shifted distribution, and the monitor could miss the drift.

## Sources

- [Sculley et al., Hidden Technical Debt in Machine Learning Systems (NeurIPS 2015)](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems)
- [Google, Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Breck et al., Data Validation for Machine Learning (MLSys 2019)](https://mlsys.org/Conferences/2019/doc/2019/167.pdf)
- [TensorFlow Data Validation: Get started](https://www.tensorflow.org/tfx/data_validation/get_started)
- [Feast docs: point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)
- [Feast docs: components overview](https://docs.feast.dev/getting-started/components/overview)
- [Google Cloud, MLOps: continuous delivery and automation pipelines in ML](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [Lu et al., Learning under Concept Drift: A Review (arXiv 2004.05785)](https://arxiv.org/abs/2004.05785)
- [Rabanser, Guennemann and Lipton, Failing Loudly: detecting dataset shift (arXiv 1810.11953)](https://arxiv.org/abs/1810.11953)
- [Lipton, Wang and Smola, Detecting and Correcting for Label Shift with Black Box Predictors (arXiv 1802.03916)](https://arxiv.org/abs/1802.03916)
- [Lopez-Paz and Oquab, Revisiting Classifier Two-Sample Tests (arXiv 1610.06545)](https://arxiv.org/abs/1610.06545)
- [Gretton et al., A Kernel Two-Sample Test (JMLR 2012)](https://jmlr.org/papers/v13/gretton12a.html)
- [Yurdakul, Statistical Properties of Population Stability Index (dissertation)](https://scholarworks.wmich.edu/dissertations/3208/)
- [Evidently docs: data drift explainer](https://docs.evidentlyai.com/metrics/explainer_drift)
- [Evidently docs: customize data drift (methods and thresholds)](https://docs.evidentlyai.com/metrics/customize_data_drift)
- [Evidently source code](https://github.com/evidentlyai/evidently)
- [NannyML: how performance estimation (CBPE) works](https://nannyml.readthedocs.io/en/stable/how_it_works/performance_estimation.html)
- [River docs: DDM drift detector](https://riverml.xyz/latest/api/drift/binary/DDM/)
- [Dive into Deep Learning: Environment and Distribution Shift](https://d2l.ai/chapter_linear-classification/environment-and-distribution-shift.html)
- [SciPy: scipy.stats.ks_2samp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ks_2samp.html)
- [pandas: merge_asof](https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html)
- [Prometheus: alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
