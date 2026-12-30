# A/B testing: power, variance reduction, sequential tests and pitfalls

Run online experiments you can trust: hash-based assignment, OEC and guardrails, delta method and CUPED, sample ratio checks, group sequential and always-valid tests, interference and the ship decision.

Applied AI · Core · 14 lessons · about 175 minutes · https://devdump.katkode.com/courses/ab-testing-experimentation

Why it matters: Every ranking, model and product change ships through an experiment; peeking, low power and sample ratio mismatch produce false wins.

Prerequisites: [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Explain why randomization makes a difference in means an unbiased estimate of the average treatment effect
- Design hash-based assignment with salts, layers and monotonic ramps, and recognize carryover
- Choose an OEC and guardrails, and compute correct standard errors for skewed and ratio metrics with Welch's t-test and the delta method
- Detect sample ratio mismatch with a chi-square test and trace it to assignment, execution, logs or analysis
- Apply CUPED and predict its variance reduction from the pre-post correlation
- Choose between group sequential tests and mSPRT always-valid p-values for monitoring a running test
- Control false wins across many metrics and segments, spot Simpson's paradox, novelty and interference, and use cluster or switchback designs
- Make a ship decision from trust checks, practical significance, guardrails and Twyman's law

## Lesson 1: Why randomize: confounding and the average treatment effect

A team adds dark mode as an opt-in setting. A month later the dashboard shows that users who turned it on had 5.2 sessions a week, against 2.38 for everyone else. Should the team credit dark mode with more than doubling engagement?

Look at who opts in. In this toy population of 10,000 users, 1,000 **heavy users** average 10 sessions a week and 9,000 **light users** average 2. Sixty percent of heavy users opt in, but only 10 percent of light users. Dark mode changes nothing here, yet the opt-in group is 40 percent heavy users (600 of 1,500) while the rest is 4.7 percent heavy (400 of 8,500). The gap is entirely about *who* chose the feature.

**Animation: A confounder opens a back door; a coin closes it**
1. Opt-in: being a heavy user causes both opting in and many sessions. Heavy use is a confounder, a common cause of the treatment and the outcome.
2. Comparing opt-in users with the rest mixes the back-door path through heavy use into the answer: 5.2 against 2.38 sessions with no real effect at all.
3. Randomized: a coin decides who gets dark mode. The coin cannot know who is heavy, so the arrow from heavy use into treatment disappears.

Statisticians make this precise with **potential outcomes**. Each user $i$ has two numbers: $Y_i(1)$, the outcome if they get the treatment, and $Y_i(0)$, the outcome if they do not. The individual effect is $Y_i(1) - Y_i(0)$, but you only ever see one of the two, because a user either has dark mode or does not. The quantity an experiment targets is the **average treatment effect** (ATE), the mean of the individual effects over the population.

$$
\tau = E\big[Y(1) - Y(0)\big], \qquad E\big[\bar Y_T - \bar Y_C\big] = E[Y(1) \mid T{=}1] - E[Y(0) \mid T{=}0] = E[Y(1)] - E[Y(0)]
$$
*T = 1 marks treated users. The last step needs T to be independent of the potential outcomes, which a coin flip guarantees and self-selection breaks. Then the plain difference in means is an unbiased estimate of the ATE.*

With random assignment, heavy users land in both arms at the same expected rate, 10 percent, so both arms average the population's 2.8 sessions until the treatment changes something. Any leftover imbalance is chance, and chance is exactly what the standard error from *Probability and statistics basics for machine learning* already measures. The Microsoft guide to online experiments by Ron Kohavi, Randal Henne and Dan Sommerfield (KDD 2007, the ACM data mining conference where most industry papers cited in this course appeared) puts it this way: if the experiment is designed and run properly, the only thing consistently different between the variants is the change, so differences in the outcome are the result of the assignment, which establishes causality.

**Animation: Sessions per week: self-selected versus randomized groups**
1. Self-selection: 5.2 against 2.38 sessions, a 2.2x gap produced entirely by who chose the feature.
2. Randomized with the same zero effect: both arms expect the population mean, (1,000 x 10 + 9,000 x 2) / 10,000 = 2.8 sessions. The gap is gone.

**Predict:** Randomize the 10,000 users into two arms of 5,000. Will each arm contain exactly 500 heavy users?

*Answer:* **No, only about 500.** Each of the 1,000 heavy users lands in this arm with probability one half, so the count has standard deviation about $\sqrt{1000 \times 0.5 \times 0.5} \approx 16$ (exactly 15.0 when both arms are forced to 5,000 users). About 95 percent of randomizations put between 471 and 529 heavy users in an arm. That chance imbalance is not a flaw: the standard error of the difference in means already includes it, which is why a randomized comparison can be wrong only by chance, and by an amount the test quantifies.

An **online controlled experiment**, or **A/B test**, applies this to live traffic. Users are randomly split between the **control** (the current product, A) and one or more **treatments** (B, C, ...), each a **variant**. The thing randomized, usually a user or a cookie, is the **randomization unit**. Companies have their own names for it: the CUPED paper (Deng, Xu, Kohavi and Walker, WSDM 2013) lists a weblab at Amazon, a live traffic experiment at Google, a flight at Microsoft and a bucket test at Yahoo.

The prerequisite course already analyzed a finished test (10 percent against 12 percent click rate), its power and the danger of peeking. This course is about everything between that formula and a decision you can trust: how users are assigned, what to measure, how to get the variance right, how to look early safely, and how real experiments go wrong.

> **warn:** "Before and after" comparisons, where you launch to everyone and compare this week with last week, are confounded by time: seasons, holidays, marketing pushes and other launches all change the metric. The *Search evaluation basics* course shows a search engine whose abandonment rate differed significantly between Christmas and February with no change to the ranker at all.

> **key:** Randomization makes the treatment independent of everything about the user, measured or not. That is what turns a difference in means into an unbiased estimate of the average treatment effect. Self-selection, rollouts by region or before and after comparisons give up that guarantee.

**Quiz:** Users who enabled a new "smart compose" feature write 30 percent more emails than users who did not. Which study would tell you whether the feature causes more emails?
A. Randomly give the feature to half of all users and compare the two halves
B. Compare enabled and not-enabled users, controlling for country
C. Compare the same users' email counts before and after they enabled it
D. Survey users who enabled it and ask whether they write more

*Answer:* A. Randomly give the feature to half of all users and compare the two halves. Only random assignment makes feature status independent of user traits such as how much someone emails already. Controlling for country removes one confounder and leaves the rest; before and after mixes in time trends and the reason people chose to enable it then; surveys measure belief, not behavior.

## Lesson 2: Assigning users: hashing into buckets, layers and ramps

A user visits on Monday and again on Tuesday. If a coin is flipped on every request, they see the new design one day and the old one the next. Google's experiment paper (Tang, Agarwal, O'Brien and Meyer, KDD 2010) notes exactly this problem with per-query random diversion: for a user-visible change, a user's queries pop in and out of the experiment.

The Microsoft guide lists four properties an assignment algorithm needs: users are equally likely to see each variant (for a 50/50 split); a returning user gets the **same** variant every time; assignments in concurrent experiments are **uncorrelated**; and the treatment share can be **ramped up** without moving users who were already treated.

The guide compares two ways to get there. A pseudorandom generator plus a stored assignment per user (in a database or cookie) needs shared state across every server, and the authors had not seen such a system support ramp-up; they also found that seeding a generator on each request correlated experiments. The stateless alternative is **hash and partition**: append the experiment's name to the user id, hash the result to a number, and map ranges of that number to variants. Google takes a cookie number modulo 1000; Microsoft describes 1,000 buckets of 0.1 percent of users each.

```
import hashlib
from collections import Counter

def bucket(user_id: str, salt: str, n_buckets: int = 1000) -> int:
    h = hashlib.sha256(f"{salt}:{user_id}".encode()).hexdigest()
    return int(h[:15], 16) % n_buckets            # 60 bits of the hash, then mod

def variant(user_id, salt, treat_pct=50):
    return "B" if bucket(user_id, salt) < treat_pct * 10 else "A"   # 10 buckets per percent

users = [f"user{i}" for i in range(100_000)]
print(Counter(variant(u, "exp-42") for u in users))
print("user7 always gets", {variant("user7", "exp-42") for _ in range(5)})
# two experiments with different salts are independent: cross-tabulate
print(Counter((variant(u, "exp-42"), variant(u, "exp-43")) for u in users))
# ramp 10% to 50%: nobody who was in B leaves B
b10 = {u for u in users if variant(u, "exp-42", 10) == "B"}
b50 = {u for u in users if variant(u, "exp-42", 50) == "B"}
print(len(b10), len(b50), b10 <= b50)
```
*Output: Counter({'A': 50011, 'B': 49989}); user7 always gets {'B'}; cross-tab ('A','B') 25181, ('B','A') 25028, ('B','B') 24961, ('A','A') 24830; then 9876 49989 True. A chi-square test on the cross-tab gives p = 0.19: no sign that the two experiments are correlated.*

**Animation: Ten users, their buckets and their variants**
1. user0 to user9 hashed with SHA-256 and the salt exp-42, then taken mod 1000. The bucket is a pure function of id and salt, so it never changes and needs no storage.
2. Ramp to 10 percent: buckets 0 to 99 get B. Only user7 (bucket 46) is treated.
3. Ramp to 50 percent: buckets 0 to 499. user7 stays in B and users 0, 4 and 8 join it. Raising the cut point only adds users, which is the monotonic ramp property.
4. A second experiment uses its own salt, exp-43, and every bucket changes. Eight of these ten users still match arms by chance; ten are too few to judge, and over 100,000 users the cross-tab shows the two experiments are independent.

The hash must behave like a fair random function. The guide warns against hash functions with *funnels* (nearby keys mapping to the same code), which break the equal split, and *characteristics* (a small change to the key producing a predictable change in the code), which correlate experiments. In their tests only MD5 produced no correlations between experiments; SHA-256 came close, needing a five-way interaction to show one; and the .NET string hash failed even a two-way test. Cryptographic hashes are a safe default, though any well-mixed hash works (some experimentation SDKs use MurmurHash3); what fails are weak hashes like that .NET one.

A big site runs hundreds of experiments at once, so users must be in several at a time without conflicting changes. Google's design has **domains** (slices of traffic), **layers** (disjoint subsets of the system's parameters, such as the UI, the ranker and the ads) and **experiments** inside layers. A request is in at most one experiment per layer, so two experiments that change the same parameter cannot overlap. To keep layers independent the bucket is computed per layer, `f(cookie, layer) % 1000`. Bing calls the same idea **number lines**: in 2013, 90 percent of eligible users were each in over 15 concurrent experiments, and the other 10 percent were held out of all experiments to measure the overall cost of experimenting.

**Animation: Layers: one request, at most one experiment per layer**
1. A request's id is hashed once to pick a domain. Most traffic goes to the overlapping domain; a slice can be a holdout that sees no experiments at all.
2. In the overlapping domain each layer hashes the id with its own name. This request lands in one UI experiment, one ranking experiment and one ads experiment.
3. Each layer owns its parameters, so the three experiments never fight over one setting. Different hash inputs make the three assignments independent of each other.
4. The holdout users stay on defaults everywhere, a top-level control for the combined effect of all running experiments. Bing held out 10 percent of eligible users this way.

New code should reach users gradually. The guide's example ramps a planned 50/50 test from 0.1 percent treatment to 0.5, 2.5, 10 and finally 50 percent, checking for egregious problems at each step; because detecting a large effect needs far fewer users than detecting a small one (the $1/\sqrt n$ law), a broken treatment shows up while few users have seen it. With hash and partition, ramping just raises the bucket cut point, as the array above showed.

Reusing the same buckets for experiment after experiment has a cost. Kohavi and colleagues (KDD 2012, *Five puzzling outcomes explained*) describe **carryover**: users hurt or helped by one experiment still behave differently when their buckets join the next one. In one case the effect persisted about three weeks after the experiment ended, and after a bad bug the buckets had still not fully recovered three months later. Their fix is to **re-randomize**, changing the hash salt, and to check a new split with a retrospective A/A comparison on pre-experiment data; if key metrics differ with p below 0.2, they change the hashing key and retry. Lesson 11 returns to effects that change over time.

> **warn:** Never assign by user id parity, sign-up date, region or any rule a person picked. Those rules correlate with behavior (old accounts are more engaged than new ones) and recreate the confounding that randomization was supposed to remove.

> **key:** Assignment should be a pure function: bucket = hash(salt, unit id) mod 1000, with a fresh salt per experiment or layer and a ramp that only moves the cut point. It is consistent for returning users, independent across experiments and needs no stored state.

**Quiz:** Two teams both hash `user_id` alone (no salt) into 1,000 buckets and both use buckets 0 to 499 as treatment. What goes wrong?
A. Nothing, since each experiment is still a fair 50/50 split
B. Users switch variants between visits
C. The same users are treated in both experiments, so the two treatment effects are confounded with each other
D. The second team's split is no longer even

*Answer:* C. The same users are treated in both experiments, so the two treatment effects are confounded with each other. Each split is fair on its own, but treatment in one experiment now perfectly predicts treatment in the other, so the measured lift of either includes the other's effect. Salting the hash with the experiment or layer name makes assignments independent, which is the guide's third requirement.

**Quiz:** To ramp from 10 to 50 percent, an engineer changes the salt and assigns buckets 0 to 499 to treatment. What is the main problem?
A. The new split will have a sample ratio mismatch
B. About half of the users already treated move back to control, so many users see both experiences
C. The hash becomes slower
D. There is no problem; the new split is still random

*Answer:* B. About half of the users already treated move back to control, so many users see both experiences. A new salt reshuffles everyone. Of the 10 percent previously treated, only about half land in the new 50 percent, so many users flip between variants, mixing exposures and breaking consistency. Keeping the salt and raising the cut point only adds users, the monotonic ramp property.

## Lesson 3: Choosing what to measure: OEC, guardrails and metric roles

Bing once shipped a bug into an experiment that showed users very poor search results. Two key company metrics improved significantly: distinct queries per user rose over 10 percent and revenue per user over 30 percent (Kohavi et al., KDD 2012). Users with bad results search again and click more ads. If those metrics decided launches, the best strategy would be to make search worse.

The lesson: the metric an experiment optimizes must reflect long-term value, not just move when something happens.

That metric is the **Overall Evaluation Criterion** (OEC): the quantitative measure of the experiment's objective, which drives the go or no-go decision. The 2012 paper argues that lifetime customer value should guide the choice, and decomposes Bing's query share to show why queries per user is the wrong target.

$$
\frac{\text{distinct queries}}{\text{month}} = \frac{\text{users}}{\text{month}} \times \frac{\text{sessions}}{\text{user}} \times \frac{\text{distinct queries}}{\text{session}}
$$
*In an A/B test the first factor is fixed by the design (the split decides how many users each arm has). A better search engine should lower queries per session, because users find answers faster, so the measurable part to raise is sessions per user.*

Papers from Microsoft's experimentation team sort metrics by role (Dmitriev, Gupta, Kim and Vaz, KDD 2017; Deng and Shi, KDD 2016):

- **Data quality metrics** check that the experiment itself worked, for example that the ratio of users between arms matches the design (lesson 6).
- **OEC metrics** decide success. Deng and Shi name two mandatory qualities: **directionality** (a move up clearly means better) and **sensitivity** (it moves detectably when the product really changes).
- **Guardrail metrics** must not get meaningfully worse, such as page load time: a small degradation is expected from any added feature, a large one is not allowed. Agree on the limit in advance and check that the confidence interval for the change stays inside it, since a guardrail that is merely not significant may just be too noisy to tell.
- **Local feature and diagnostic metrics**, such as the click rate on one module, explain *why* the OEC moved.

**Animation: Metric roles on an experiment scorecard**
1. Data quality comes first: if the split or the logging is broken, no other number on the scorecard can be trusted.
2. The OEC decides. It should be measurable within a few weeks and still predict long-term value, which is why Bing chose sessions per user over queries per user.
3. Guardrails veto: an OEC win does not ship if page load time or error rate degrades beyond an agreed limit.
4. Local metrics explain the result. A feature metric that jumps while the OEC stays flat usually means clicks moved around the page rather than more value being created.

Two traps make local metrics look better than they are. **Cannibalization**: it is easy to raise clicks on one feature by making it bigger, and hard to raise the whole page's click rate, so a feature often just takes clicks from its neighbors (Kohavi, Deng and Longbotham, KDD 2014). **Dilution**: a 10 percent improvement for a 1 percent segment, say weather queries, is worth about 0.1 percent overall, so always translate a segment's gain to the whole population before comparing it with other ideas.

**Ratio metrics** need care. Click-through rate on a module is clicks divided by times the module was shown. In an MSN experiment a module near the bottom of the page was moved higher, and its click-through rate fell 40 percent. Was the move bad? Broken into numerator and denominator, clicks on the module rose 74 percent but displays rose 200 percent, because far more users now scrolled far enough to see it. Revenue went up and the change was a success (Dmitriev et al. 2017). A ratio means "quality" only when its denominator is the same population in both arms.

**Animation: MSN module moved up the page: ratio against its parts**
1. Control, indexed to 100 percent.
2. Treatment: clicks up 74 percent and displays up 200 percent, so CTR is roughly 1.74 / 3.00 = 0.58 of control. The paper reports a 40 percent drop (its CTR averages each user's ratio, so the parts do not divide exactly).

> **tip:** Put the numerator and the denominator of every ratio metric on the scorecard as separate count metrics. If the denominator moves between arms, the ratio compares different populations and can move in any direction for reasons unrelated to quality.

For ranking changes there is also a paired alternative to comparing metrics between arms: **interleaving** mixes two rankers' results in one list and counts which ranker's results users click. *Search evaluation basics* covers it; it needs far fewer queries, but it cannot measure effects beyond the result page, such as revenue or return visits, which still need an A/B test.

> **key:** Pick one OEC before the experiment, with clear direction and enough sensitivity; protect guardrails; use local metrics to explain, not to decide. Read every ratio together with its numerator and denominator.

**Quiz:** A team proposes "clicks on the new recommendations carousel" as the OEC for its experiment. What is the main risk?
A. The metric is not sensitive enough to detect changes
B. Click metrics cannot be tested with a t-test
C. The metric has no direction
D. It is a local feature metric: the carousel can gain clicks by taking them from the rest of the page without improving anything overall

*Answer:* D. It is a local feature metric: the carousel can gain clicks by taking them from the rest of the page without improving anything overall. Feature-level clicks almost always rise when a feature is made prominent; the question is whether users are better off overall. That calls for a page- or user-level OEC such as sessions per user, with carousel clicks as a diagnostic.

**Quiz:** An experiment lowers a ratio metric, revenue per page view, by 3 percent, while page views per user rose 8 percent and revenue per user rose 5 percent. What is the best reading?
A. The treatment hurts monetization and should not ship
B. The result is invalid because ratios cannot be compared
C. The ratio fell because its denominator grew faster than its numerator; per-user revenue, measured over the same users in both arms, rose
D. Revenue per page view is the OEC, so the 3 percent loss decides it

*Answer:* C. The ratio fell because its denominator grew faster than its numerator; per-user revenue, measured over the same users in both arms, rose. With 1.05 / 1.08 = 0.972, the ratio drops about 3 percent purely because users viewed more pages. The per-user metrics divide by the number of users, which the design fixes, so they compare the same populations and show the treatment earned more.

## Lesson 4: Means of skewed metrics: sample size, Welch's t-test and capping

Conversion is a yes or no outcome. Revenue per user is not: most users spend nothing and a few spend a lot. The Microsoft guide's example is an online store where 5 percent of visitors buy, buyers spend about USD 75, the average user spends USD 3.75, and the standard deviation is about USD 30. How many users does it take to detect a 5 percent change in revenue?

$$
n_{\text{per arm}} = \frac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2\,\sigma^2}{\Delta^2} \approx \frac{15.7\,\sigma^2}{\Delta^2} = \frac{15.7\,\text{CV}^2}{\delta^2}
$$
*The prerequisite course's formula with each arm's variance written as sigma squared. With alpha 0.05 and 80 percent power, 2 x (1.96 + 0.84) squared is 15.7. CV = sigma / mean is the coefficient of variation; delta = Delta / mean is the relative change to detect.*

Revenue has CV $= 30 / 3.75 = 8$. Detecting a 5 percent change needs $15.7 \times 64 / 0.05^2 \approx 401{,}900$ users per arm. Conversion, a Bernoulli outcome with $p = 0.05$, has CV $= \sqrt{0.95/0.05} = 4.36$ and needs about 119,300 per arm for the same relative change: less noisy metrics are cheaper. Detecting a 20 percent change in conversion needs only about 7,460, because $n$ falls with the square of the effect. The guide reaches the same conclusions with a more conservative 90 percent power formula (over 1.6 million users in total for revenue, under 500,000 for conversion), and adds a third lever: analyze only users who could be affected. If a change is in checkout, users who never start checkout add only noise.

**Animation: Users per arm to detect a relative change (alpha 0.05, 80% power)**
1. Revenue per user, CV 8: about 401,900 users per arm for a 5 percent change and 25,100 for a 20 percent change.
2. Conversion at a 5 percent rate, CV 4.36: about 119,300 per arm for a 5 percent relative change. The lower-variance metric needs 3.4 times fewer users.
3. A metric with CV 1 needs about 6,300 users per arm for 5 percent. Every halving of the change to detect multiplies the users by 4.

For a continuous metric the usual test is **Welch's t-test**: the difference in means divided by its standard error, with each arm's variance estimated separately, so it does not assume the arms have equal variances. In SciPy it is `scipy.stats.ttest_ind(b, a, equal_var=False)`. With the thousands of users online experiments have, the t distribution is practically the standard normal, so this is the z-test of the prerequisite course; the CUPED paper notes that normality of the metric itself is unnecessary at these sizes because of the central limit theorem.

$$
t = \frac{\bar y_B - \bar y_A}{\sqrt{s_A^2 / n_A + s_B^2 / n_B}}
$$
*s squared is each arm's sample variance. Unlike the pooled two-sample t-test, nothing forces the two variances to be equal, which matters when the treatment changes the spread as well as the mean.*

The central limit theorem needs more data when a metric is **skewed** (a long right tail). Kohavi, Deng and Longbotham (KDD 2014) give a rule of thumb: the mean is close enough to normal once each variant has at least $355\,s^2$ users, where $s$ is the skewness, $E[(X - \mu)^3] / \sigma^3$, used when $|s| > 1$. Bing's revenue per user had skewness 17.9, so about 114,000 users. After capping revenue at USD 10 per user per week, skewness fell to about 5 and the rule needed 9,700 users; for the same sample size, capped revenue could detect a change 30 percent smaller. Kohavi and colleagues also recommend equal-sized arms for skewed metrics: the two means are skewed the same way, so their difference is close to symmetric and the normal approximation works sooner.

**Animation: Users per variant before the mean is near normal (355 s squared rule)**
1. Bing metrics from Kohavi et al. 2014, with skewness in brackets. Raw revenue needs about 114,000 users per variant before its mean is close to normal.
2. Capped revenue needs 9.7k, sessions per user 4.7k and time to success 1.55k. The rule grows with the square of the skewness.

```
import numpy as np
from scipy import stats

rng = np.random.default_rng(1)
def revenue(n, lift=0.0):
    buys = rng.random(n) < 0.05                      # 5% of users buy
    spend = rng.lognormal(np.log(20), 2.0, n) * (1 + lift)
    return np.where(buys, spend, 0.0)

n, runs, cap = 100_000, 1_000, 1000.0                 # users per arm, cap in USD
x = revenue(1_000_000)
print(f"per user: mean {x.mean():.2f} sd {x.std():.2f} skew {stats.skew(x):.1f}; "
      f"capped skew {stats.skew(np.minimum(x, cap)):.1f}, share capped {np.mean(x > cap):.4f}")
for lift in [0.0, 0.10]:
    hits = {"raw": 0, "capped": 0}
    for _ in range(runs):
        a, b = revenue(n), revenue(n, lift)
        hits["raw"] += stats.ttest_ind(b, a, equal_var=False).pvalue < 0.05
        hits["capped"] += stats.ttest_ind(np.minimum(b, cap), np.minimum(a, cap),
                                          equal_var=False).pvalue < 0.05
    print(f"true lift {lift:.0%}: reject rate raw {hits['raw']/runs:.3f}, capped {hits['capped']/runs:.3f}")
```
*Output: per user: mean 7.25 sd 177.08 skew 125.5; capped skew 15.6, share capped 0.0012. true lift 0%: reject rate raw 0.044, capped 0.057. true lift 10%: reject rate raw 0.131, capped 0.356.*

In this simulated store the raw revenue has skewness 125.5, so the rule asks for $355 \times 125.5^2 \approx 5.6$ million users per variant; capped at USD 1,000, skewness is 15.6 and the rule asks for about 86,000. Capping touches only 0.12 percent of users, yet with 100,000 users per arm it lifts power for a true 10 percent lift from 13.1 to 35.6 percent. Both tests keep their false positive rate near 5 percent (4.4 and 5.7 percent over 1,000 runs, each with a simulation error of about 0.7 points).

> **warn:** Capping changes what is measured: capped revenue ignores spending above the cap, so a treatment that only changes big spenders becomes invisible. Fix the cap before the experiment from pre-experiment data, apply the same cap to both arms, and keep uncapped revenue on the scorecard.

**Quiz:** Metric X has mean 10 and standard deviation 50; metric Y has mean 2 and standard deviation 4. For the same relative change, which needs more users, and by about how much?
A. X, about 6.25 times as many
B. Y, because its mean is smaller
C. X, about 12.5 times as many
D. They need the same number, since only the relative change matters

*Answer:* A. X, about 6.25 times as many. Required users scale with CV squared. X has CV 50 / 10 = 5 and Y has CV 4 / 2 = 2, so X needs (5 / 2) squared = 6.25 times as many users for the same relative change.

**Quiz:** Kohavi et al. recommend equal-sized arms (50/50) for skewed metrics. Why does an equal split help beyond maximizing power?
A. It removes the need for a t-test
B. It makes revenue normally distributed
C. It prevents sample ratio mismatch
D. With equal sizes the difference of the two means has a symmetric distribution under the null, so the skewness of each mean cancels

*Answer:* D. With equal sizes the difference of the two means has a symmetric distribution under the null, so the skewness of each mean cancels. Each arm's mean is skewed the same way; subtracting two equally skewed, equally sized means gives a difference with zero skewness under the null, so the normal approximation for the test works sooner. With unequal arms the skew of the smaller arm dominates.

> **key:** Sample size grows with CV squared over the relative change squared. Choose low-variance metrics, analyze only users who could be affected, and tame long tails by capping with a pre-registered threshold; Welch's t-test then works at online sample sizes.

## Lesson 5: Ratio metrics and the delta method

Click-through rate (CTR) for a search page is total clicks divided by total page views. The experiment randomizes **users**, but the metric counts **page views**. Take three users: one with 100 page views and 20 clicks, one with 2 views and no clicks, one with 10 views and 1 click. The CTR is $21 / 112 = 0.1875$, and 100 of the 112 page views come from one person. If that person happens to land in treatment, the treatment's CTR swings with them.

Page views from the same user are not independent draws: a user who likes to click clicks on many of their pages. Treating each page view as an independent coin flip understates how much the CTR can vary between two random halves of the users.

Alex Deng, Ulf Knoblich and Jiannan Lu (2018) frame this as two units. The **randomization unit** is what the coin flips assign (the user). The **analysis unit** is what the metric averages over (the page view). Analysis is simple when they agree, such as revenue per user with user randomization. When the randomization unit is a cluster of analysis units, the variance must be computed at the level of the clusters, and their tool is the **delta method**: a first-order Taylor expansion that turns the variance of averages into the variance of a smooth function of those averages.

$$
\bar Y = \frac{\bar S}{\bar N},\qquad \operatorname{Var}(\bar Y) \approx \frac{1}{K}\left(\frac{\sigma_S^2}{\mu_N^2} - \frac{2\,\mu_S\,\sigma_{SN}}{\mu_N^3} + \frac{\mu_S^2\,\sigma_N^2}{\mu_N^4}\right)
$$
*K users; S is a user's clicks and N their page views, both i.i.d. across users. sigma_S squared and sigma_N squared are their variances and sigma_SN their covariance; mu are the means. Plug in sample estimates. Deng et al. 2018, equation 6.*

Each user contributes one pair (clicks $S_i$, views $N_i$), and users *are* independent, so the CLT applies to the two averages $\bar S$ and $\bar N$. The CTR is their ratio. The delta method approximates $f(\bar S, \bar N) = \bar S / \bar N$ by a straight line around the true means, whose variance follows from the variance rules of the prerequisite course. The middle term matters: clicks and views are strongly positively correlated, which reduces the variance, while a large spread in views per user ($\sigma_N^2$) increases it. Deng et al. draw a practical conclusion: experiments are more sensitive when cluster sizes are homogeneous.

$$
\operatorname{Var}(\bar Y) = \frac{\sigma^2 + \tau^2}{K m}\,\big(1 + (m - 1)\,\rho\big), \qquad \rho = \frac{\tau^2}{\sigma^2 + \tau^2}
$$
*The special case of K clusters that all have m units: tau squared is the variance between clusters' means, sigma squared the variance within. The factor 1 + (m - 1) rho, the design effect, is how much a naive formula underestimates the variance.*

```
import numpy as np

rng = np.random.default_rng(2)
def arm(users):                                    # one arm of an A/A test
    views = rng.geometric(1/20, users)             # page views per user, mean 20
    ctr = rng.beta(2, 18, users)                   # each user has their own CTR, mean 0.10
    clicks = rng.binomial(views, ctr)
    return clicks, views

def se_naive(c, v):                                # treats every page view as independent
    p = c.sum() / v.sum()
    return np.sqrt(p * (1 - p) / v.sum())

def se_delta(c, v):                                # delta method over users (Deng et al. 2018)
    k, ms, mn = len(c), c.mean(), v.mean()
    vs, vn, cov = c.var(ddof=1), v.var(ddof=1), np.cov(c, v)[0, 1]
    return np.sqrt((vs/mn**2 - 2*ms*cov/mn**3 + ms**2*vn/mn**4) / k)

runs, users = 4000, 2000
fp = {"naive": 0, "delta": 0}
for _ in range(runs):
    (ca, va), (cb, vb) = arm(users), arm(users)
    diff = cb.sum()/vb.sum() - ca.sum()/va.sum()
    for name, f in [("naive", se_naive), ("delta", se_delta)]:
        se = np.hypot(f(ca, va), f(cb, vb))
        fp[name] += abs(diff / se) > 1.96
print(f"A/A false positive rate: naive {fp['naive']/runs:.3f}, delta {fp['delta']/runs:.3f}")
(ca, va) = arm(users)
print(f"one arm: CTR {ca.sum()/va.sum():.4f}, naive SE {se_naive(ca, va):.5f}, delta SE {se_delta(ca, va):.5f}")
```
*Output: A/A false positive rate: naive 0.241, delta 0.052. one arm: CTR 0.1014, naive SE 0.00150, delta SE 0.00248. Simulated users have geometric page view counts (mean 20) and their own CTR drawn from a Beta(2, 18).*

**Animation: A/A tests on page-level CTR: how often p < 0.05**
1. A test at alpha 0.05 promises 5 percent false positives in an A/A test, where nothing differs between arms.
2. Treating page views as independent gives a standard error of 0.00150 instead of 0.00248, so variance is 2.7 times too small and 24.1 percent of A/A tests look significant. The delta method gives 5.2 percent over 4,000 runs.

The bootstrap from the prerequisite course also works here, as long as it resamples **users**, carrying all of a user's page views together; resampling page views repeats the naive mistake. The delta method is preferred at scale because it needs only per-user sums, sums of squares and cross products, which a distributed job can compute in one pass. The same paper extends it to the **percent change** $(\bar Y_B - \bar Y_A) / \bar Y_A$, the number most scorecards report, which is again a ratio of averages. It also covers **quantile metrics** such as 95th percentile page load time, whose variance, too, must be computed over users rather than over page loads.

> **warn:** "Average of ratios" (compute each user's CTR, then average users) and "ratio of averages" (total clicks over total views) are different metrics: the first weights users equally, the second weights them by activity. Dmitriev et al. (2017) prefer the first for sensitivity and robustness to heavy users. Either is valid if its variance is computed over the randomization unit.

**Predict:** Suppose the experiment randomized each page view independently instead of each user. Which standard error would be right for page-level CTR now?

*Answer:* **The simple binomial one is now roughly right**, because the analysis unit and the randomization unit agree: each page view gets its own coin flip. The price is elsewhere: the same user sees both experiences, which breaks a consistent experience, lets learning on one variant spill into the other, and cannot measure user-level outcomes such as retention. Deng et al. note that the randomization unit cannot be finer than the analysis unit, or each analysis unit would mix both arms.

**Quiz:** A test randomizes by user and reports a CTR lift with p = 0.01, using the binomial formula over 2 million page views. The design effect for this metric is about 3. What is the honest p-value closer to?
A. Still about 0.01, since 2 million page views is plenty
B. Larger, around 0.1 or more
C. Smaller, around 0.0001
D. It cannot be estimated

*Answer:* B. Larger, around 0.1 or more. p = 0.01 means z = 2.58. A design effect of 3 means the true variance is 3 times larger, so the standard error is sqrt(3) = 1.73 times larger and z = 2.58 / 1.73 = 1.49, a two-sided p of about 0.14. The reported significance was an artifact of treating page views as independent.

> **key:** Compute variance over the unit that was randomized. For a metric averaged over smaller units (page views, sessions, queries), treat it as a ratio of per-user averages and use the delta method, or bootstrap whole users.

## Lesson 6: A/A tests and sample ratio mismatch: check the experiment first

Before trusting a test of B against A, run A against A. In an **A/A test** both groups get the identical experience. The Microsoft guide lists what it checks: users are split in the planned proportions, the data match the system of record, and the test reports a significant difference about 5 percent of the time, as the threshold promises. Run continuously, A/A tests catch broken assignment, broken logging and broken statistics before they mislead a real decision.

A strong check is the whole distribution of A/A p-values. When nothing differs and the test is correct, a p-value is equally likely to fall anywhere between 0 and 1.

**Animation: p-values from 4,000 A/A tests on page-level CTR**
1. Delta method (the correct variance from lesson 5): each tenth of the range holds about 10 percent of p-values, a flat histogram. This is what a healthy analysis looks like.
2. Naive binomial variance on the same simulated data: 31.6 percent of p-values fall below 0.1. A pile-up near zero means the variance is underestimated.

The cheapest and most useful data quality check is the **sample ratio**. Aleksander Fabijan and colleagues (KDD 2019) define a **sample ratio mismatch** (SRM) as a significant difference between the proportions of users configured for each variant and the proportions observed. Their example: a 50/50 experiment ended with 821,588 users in one arm and 815,482 in the other, a 50.2/49.8 split. That looks harmless, but the chance of a gap this large from a fair split is below 1 in 500,000. A chi-square goodness-of-fit test measures it.

$$
\chi^2 = \sum_{\text{arms}} \frac{(O - E)^2}{E} = \frac{3053^2}{818{,}535} \times 2 = 22.77, \qquad p = 1.8 \times 10^{-6}
$$
*O is the observed count, E the expected count (half of 1,637,070 users is 818,535). With two arms the statistic has one degree of freedom; p is about 1 in 549,000.*

```
from scipy import stats

r = stats.chisquare([821_588, 815_482])          # expected counts: equal, by default
print(f"chi2 = {r.statistic:.2f}, p = {r.pvalue:.2e}")
for n in [10_000, 100_000, 1_000_000]:            # the same 50.2/49.8 split at other sizes
    a = round(n * 0.502)
    print(n, f"p = {stats.chisquare([a, n - a]).pvalue:.5f}")
```
*Output: chi2 = 22.77, p = 1.82e-06; then 10000 p = 0.68916, 100000 p = 0.20590, 1000000 p = 0.00006. The same 0.2 point imbalance is noise at 10,000 users and a red flag at a million.*

Because every experiment gets this check, platforms use a strict cutoff, such as p below 0.001, so healthy experiments are rarely flagged. Why does a small imbalance matter so much? Users are not lost at random. Fabijan et al. tell the story of an MSN experiment that increased the cards on a carousel from 12 to 16. The result showed *less* engagement, and the treatment had fewer users than expected. The cause: the most engaged treatment users clicked the cards so much that a bot detection algorithm classified them as bots and removed them. The missing users were exactly the ones the feature helped. After accounting for the bot filter the result flipped, and the feature shipped.

**Animation: Where sample ratio mismatches come from (Fabijan et al. 2019)**
1. Assignment: a bug gave control one bucket too few out of 1,000, turning a 50/50 split into 49.9/50. It showed up as an SRM even in an A/A test.
2. Execution: redirecting only the treatment loses users whose redirect fails, and a variant that crashes or loads more slowly can stop logging. The fix is to redirect both arms.
3. Log processing: filters that use post-treatment data, like the bot filter in the carousel example, remove users unevenly between arms.
4. Analysis: a triggering condition (who counts as exposed) that differs between arms, or a segment the treatment itself changes, creates an SRM inside the analysis.
5. Interference: someone changes a running experiment, or forces a variant through a hidden override, and the planned proportions no longer hold.

SRMs are common. Fabijan et al. found that about 6 percent of experiments at Microsoft had one, and they cite LinkedIn's finding that about 10 percent of triggered analyses did: a product running 10,000 experiments a year can expect at least one SRM per day. Not every SRM is bad news. If the treatment makes a page load faster, more load events reach the logs and the treatment gains users; the authors quote an analyst who calls such cases wins. Either way the analysts in the study agreed that an SRM must be investigated and resolved before a decision is made.

> **warn:** Do not "fix" an SRM by reweighting the arms or by dropping the extra users at random. The users who are missing are usually different from the rest (the most engaged, the slowest devices), so the comparison is biased in an unknown direction. Find the cause, then rerun or repair the analysis.

> **key:** Check data quality before results: the sample ratio with a chi-square test, the A/A p-value distribution, and the logging pipeline. With millions of users even a 50.2/49.8 split is a red flag, and an unexplained SRM invalidates the experiment.

**Quiz:** A 50/50 experiment shows a large, significant lift in sessions per user. The SRM check gives p = 0.0002 with fewer users in treatment than expected. What should you do?
A. Treat the result as invalid until you find why treatment users are missing, for example a filter or logging loss that removes some users more in one arm
B. Ship: the lift is significant and an SRM only reduces power
C. Reweight the arms to 50/50 and recompute the lift
D. Rerun the chi-square test with a stricter threshold

*Answer:* A. Treat the result as invalid until you find why treatment users are missing, for example a filter or logging loss that removes some users more in one arm. An SRM signals that the arms no longer contain comparable users. If light users are dropping out of treatment (or heavy users out of control), sessions per user rises with no real effect. Reweighting cannot restore users you never observed.

**Quiz:** Over 1,000 A/A tests, 18 percent of p-values fall below 0.05. Which is the most likely explanation?
A. Bad luck: the expected 5 percent can easily vary to 18 percent
B. The A/A tests need more users
C. The variance is underestimated, for example a page-level metric analyzed as if page views were independent
D. The metric is too sensitive

*Answer:* C. The variance is underestimated, for example a page-level metric analyzed as if page views were independent. With 1,000 tests the count of significant results has a standard deviation of about 7 (sqrt(1000 x 0.05 x 0.95)), so 180 instead of 50 is far beyond chance. A variance that is too small inflates every z, the pattern of lesson 5's naive CTR analysis.

## Lesson 7: CUPED: shrink variance with pre-experiment data

Much of the noise in "queries per user" has nothing to do with the treatment: some users search 50 times a week and some twice. You already know who is who, because you logged their behavior before the experiment started. Six users make the idea concrete: their queries in the two weeks before the experiment were 2, 4, 6, 10, 14 and 24, and during the experiment 5, 2, 9, 8, 19 and 17. Most of the spread in the second list is predicted by the first.

**Animation: CUPED on six users: subtract what the pre-period predicts**
1. Pre-period queries X and in-experiment queries Y. Both average 10. Y has variance 44.8, mostly because heavy users stay heavy.
2. Correlation between X and Y is 0.834. The best slope is theta = cov(X, Y) / var(X) = 0.689.
3. Adjusted Y = Y - 0.689 x (X - 10). The heavy user's 17 becomes 7.35 and the first user's 5 becomes 10.51. The mean stays 10.
4. Variance falls from 44.8 to 13.66, a factor of 0.305 = 1 - 0.834 squared. A test on adjusted Y has the power of a test with about 3.3 times the users.

$$
\hat Y_{cv} = \bar Y - \theta\,(\bar X - E[X]), \qquad \theta = \frac{\operatorname{Cov}(Y, X)}{\operatorname{Var}(X)}, \qquad \operatorname{Var}(\hat Y_{cv}) = \operatorname{Var}(\bar Y)\,(1 - \rho^2)
$$
*rho is the correlation between X and Y. This is the control variate method from Monte Carlo simulation, which Deng, Xu, Kohavi and Walker (WSDM 2013) adapted as CUPED: Controlled-experiment Using Pre-Experiment Data.*

Why is it unbiased? In Monte Carlo the trick needs the true $E[X]$. In an experiment you never need it: $X$ was measured **before** the treatment existed, so randomization makes $E[X_T] = E[X_C]$, and in the difference $\Delta_{cv} = \hat Y_{cv,T} - \hat Y_{cv,C}$ the unknown $E[X]$ cancels. Use the **same** $\theta$ in both arms, estimated from the pooled data. The optimal $\theta$ is the least squares slope of $Y$ on $X$, so the variance remaining is $1 - R^2$, which links CUPED to regression adjustment. With a categorical $X$, such as the browser a user had before the experiment, control variates give the same answer as **post-stratification**, comparing arms within each stratum.

**Animation: Variance left after CUPED, by pre-post correlation**
1. Variance remaining is 1 - rho squared. A correlation of 0.7 removes about half the variance, which is what Bing typically saw.
2. The standard error shrinks more slowly, as the square root. Required users scale with variance, so a correlation of about 0.83 means about 30 percent of the users for the same power.

```
import numpy as np
from scipy import stats

rng = np.random.default_rng(4)
def users(n, lift=0.0):
    rate = rng.gamma(2.0, 2.5, n)                 # each user's weekly query rate, mean 5
    x = rng.poisson(rate * 2)                     # 2 pre-experiment weeks
    y = rng.poisson(rate * 2 * (1 + lift))        # 2 experiment weeks
    return x, y

n = 20_000
(xa, ya), (xb, yb) = users(n), users(n, lift=0.02)
x, y = np.concatenate([xa, xb]), np.concatenate([ya, yb])
theta = np.cov(x, y)[0, 1] / x.var(ddof=1)        # pooled over both arms
adj = lambda xi, yi: yi - theta * (xi - x.mean())   # same theta, same pooled mean
for name, a, b in [("plain", ya, yb), ("CUPED", adj(xa, ya), adj(xb, yb))]:
    d = b.mean() - a.mean()
    se = np.sqrt(a.var(ddof=1)/n + b.var(ddof=1)/n)
    print(f"{name}: delta {d:+.3f}  se {se:.3f}  z {d/se:.2f}  p {2*stats.norm.sf(abs(d/se)):.4f}")
rho = np.corrcoef(x, y)[0, 1]
print(f"theta {theta:.3f}  rho {rho:.3f}  predicted variance ratio 1-rho^2 = {1-rho**2:.3f}")
```
*Output: plain: delta +0.182 se 0.077 z 2.34 p 0.0191; CUPED: delta +0.219 se 0.043 z 5.11 p 0.0000; theta 0.837 rho 0.833 predicted variance ratio 1-rho^2 = 0.305. The true effect is 2 percent of a mean of 10 queries, +0.20.*

The standard error drops from 0.077 to 0.043, a variance ratio of 0.31 as predicted, and the estimate stays centered on the truth. Bing's results (Deng et al. 2013): CUPED reduced variance by about 50 percent, and three recent experiments with one week of experiment and one week of pre-period data showed 45, 52 and 49 percent. In a deliberate 250 millisecond slowdown experiment, the ordinary t-test barely crossed p = 0.05 after two weeks, while CUPED was significant from the first day; even run on only half the users, CUPED gave a more sensitive test than the plain t-test.

Their practical findings: the **same metric** measured in the pre-period is usually the best covariate; the day a user first appeared in the experiment (a valid covariate, since the treatment cannot change it) gave only about 9 to 10 percent, and adding it to the pre-period metric gained just 2 to 3 points more. A pre-period of **one to two weeks** works well. For revenue per user, CUPED cut the variance by less than 5 percent, because revenue barely correlates week to week. Users with no pre-period data (new users, cleared cookies) get an extra indicator covariate, which splits them into their own stratum.

> **warn:** Never adjust with a covariate the treatment can change. Bing tried in-experiment distinct queries per user as the covariate for queries per user: it is extremely correlated, so the intervals were very narrow, but the treatment had raised it too, and CUPED reported a significant *negative* effect for an experiment known to increase queries.

**Quiz:** Which covariate would bias a CUPED estimate of the effect on sessions per user?
A. Sessions per user in the two weeks before the experiment
B. The number of pages the user viewed during the experiment
C. The day of the week the user first appeared in the experiment
D. The user's country recorded at sign-up

*Answer:* B. The number of pages the user viewed during the experiment. Pages viewed during the experiment can be changed by the treatment, so its means differ between arms and the adjustment subtracts part of the real effect (or adds a fake one). Pre-period behavior, entry day and sign-up attributes are fixed before or independently of treatment.

**Quiz:** Your metric's pre-post correlation is 0.6. With CUPED, about what fraction of the original sample size gives the same power?
A. 40 percent
B. 80 percent
C. 36 percent
D. 64 percent

*Answer:* D. 64 percent. Variance falls to 1 - 0.6 squared = 0.64 of the original, and required users scale with variance, so 64 percent of the users suffice: a 36 percent saving in traffic or time.

> **key:** CUPED subtracts theta times (pre-period value minus its mean) from each user's metric, with one pooled theta. It is unbiased because pre-period data cannot be affected by treatment, and it cuts variance by the factor 1 - rho squared: often half the users for the same power.

## Lesson 8: Peeking safely: group sequential tests and alpha spending

The prerequisite course simulated a tempting habit: check an A/A test every day and stop at the first p < 0.05. With 20 daily looks, 24.8 percent of tests declared a winner where none existed; with 5 looks, 14.3 percent. Yet looking early is valuable: a harmful treatment should be stopped quickly, and a clear winner shipped early. A **group sequential test** (GST) allows a fixed plan of looks while keeping the overall false positive rate at alpha.

Plan a maximum sample size $N$ and $K$ analyses at **information fractions** $t_k = n_k / N$. At look $k$ compute the usual $z_k$ and stop if $|z_k| > c_k$. The boundaries $c_k$ are chosen so that, if there is no effect, the chance of ever crossing is alpha. The $z_k$ are strongly correlated, since each look reuses all the earlier data, which is why the boundaries need not be as strict as a Bonferroni split. Two classic shapes: **Pocock** boundaries are roughly constant across looks; **O'Brien-Fleming** boundaries are very strict early and close to 1.96 at the end.

$$
f_{OF}(t) = 2 - 2\,\Phi\!\left(\frac{\Phi^{-1}(1 - \alpha/2)}{\sqrt t}\right), \qquad f_{P}(t) = \alpha \ln\big(1 + (e - 1)\,t\big)
$$
*Lan and DeMets (1983) spending functions, as written in the docs of gsDesign, an R package: the share of alpha used up by information fraction t, approximating O'Brien-Fleming and Pocock. gsDesign specifies alpha one-sided, normally 0.025; a two-sided 0.05 test applies it to each side.*

A **spending function** $f(t)$ says how much of the false positive budget may be used by information fraction $t$, rising from 0 to alpha at $t = 1$. At each look you spend the increase since the last look and solve for the boundary that crosses with exactly that probability, given that earlier looks did not cross. The Spotify engineering team, whose platform uses GSTs with alpha spending, lists the practical upside: you do not have to fix in advance how many looks you take or when, and a skipped look saves its alpha for later. If you never peek, the final test is exactly the ordinary z-test.

**Animation: Alpha spent by information fraction (two-sided total 0.05)**
1. O'Brien-Fleming type: almost nothing is spent early, 0.0001 percent by t = 0.2 and 0.08 percent by t = 0.4, then most of the 5 percent near the end. (Drawn with a tanh approximation of the normal CDF.)
2. Pocock type spends 1.5 percent at the first look and the rest steadily, so early stopping is easier, at the price of a stricter final boundary.
3. Any increasing curve from 0 to alpha is valid, as long as it is fixed before the data arrive.

**Animation: z boundaries at five equally spaced looks (two-sided alpha 0.05)**
1. Naive peeking uses 1.96 at every look. Over 5 looks the false positive rate becomes 14.3 percent.
2. Pocock-type spending: about 2.44, 2.43, 2.41, 2.40 and 2.39. Overall false positive rate 5.0 percent.
3. O'Brien-Fleming-type spending: 4.88, 3.36, 2.68, 2.29 and 2.03. Early stopping needs overwhelming evidence; the final boundary is close to 1.96 (nominal p 0.042).

```
import numpy as np
from scipy.stats import norm

def spend(t, a=0.025):          # Lan-DeMets O'Brien-Fleming type, per side (gsDesign sfLDOF)
    return 2 - 2 * norm.cdf(norm.ppf(1 - a / 2) / np.sqrt(t))

rng = np.random.default_rng(0)
K, R = 5, 2_000_000                       # 5 equally spaced looks, simulated null experiments
t = np.arange(1, K + 1) / K
S = rng.normal(0, np.sqrt(1 / K), (R, K)).cumsum(axis=1)   # running sum, Var = t
Z = np.abs(S) / np.sqrt(t)                                 # |z| at each look under H0
alive = np.ones(R, bool)
bounds, spent = [], 0.0
for k in range(K):
    target = 2 * spend(t[k]) - spent                       # two-sided alpha to spend now
    c = np.quantile(np.where(alive, Z[:, k], 0), 1 - target)
    bounds.append(c)
    alive &= Z[:, k] <= c
    spent = 1 - alive.mean()
print("z boundaries:", np.round(bounds, 2))
print(f"overall false positive rate: {spent:.4f}")
```
*Output: z boundaries: [4.86 3.36 2.68 2.29 2.03]; overall false positive rate: 0.0500. Exact numerical integration gives 4.877, 3.357, 2.680, 2.290 and 2.031; the first look's tail is so small that 2 million simulated tests pin it only to about 0.02.*

What does sequential monitoring cost? Simulating 200,000 experiments sized so that a single final test has 80 percent power: with O'Brien-Fleming-type spending, power is 79.1 percent and the average experiment stops at 80.8 percent of the planned sample. With Pocock-type spending, experiments stop at 71 percent of the plan on average but power drops to 71.3 percent, unless $N$ is raised. Both kept false positives at 5.0 percent. One cost the false positive rate does not show: a test that stops early stopped because its estimate happened to be high, so the reported lift overstates the truth; use a confidence interval adjusted for the design, or a replication run, for the size of the effect. Bing uses O'Brien-Fleming thresholds: in a 7-day experiment, the first day's p-value cutoff is $5 \times 10^{-8}$ and the last is 0.040 (Kohavi et al. 2013).

The Spotify team also lists the catch: you must know or estimate the maximum sample size. If fewer users arrive than planned, spend all the remaining alpha at the final look, or the test is conservative; if you keep going past the planned total, the false positive rate is inflated, because the whole budget was spent by $t = 1$. Computing boundaries takes numerical integration, so GSTs suit batch data with up to a few hundred looks, not a check after every user. In their simulations, with 14 looks a plain Bonferroni correction (alpha / 14 at each look) had more power than the always-valid tests of the next lesson.

> **warn:** A sequential plan is a contract: maximum sample size, spending function and primary metric are fixed before the experiment. Extending a test that "almost" crossed, or switching to a more generous spending function midway, brings the peeking problem back.

**Quiz:** A 5-look O'Brien-Fleming-type design is at look 2 and the OEC shows z = 3.1. What do you do?
A. Stop and ship: 3.1 is far above 1.96
B. Lower the later boundaries, since the effect looks real
C. Continue: the boundary at look 2 is 3.36, so this look has not crossed
D. Restart the experiment with a Pocock design

*Answer:* C. Continue: the boundary at look 2 is 3.36, so this look has not crossed. The look 2 boundary is 3.357. A z of 3.1 is strong evidence, but crossing a lower bar this early is exactly how peeking inflates errors. Continue to look 3, where the boundary falls to 2.68.

**Quiz:** Why does an O'Brien-Fleming-type design lose almost no power compared with a single fixed-horizon test of the same maximum size?
A. Its early boundaries are so high that it spends very little alpha early, leaving a final boundary of 2.03, barely above 1.96
B. It uses a one-sided test
C. It needs more users
D. It ignores the correlation between looks

*Answer:* A. Its early boundaries are so high that it spends very little alpha early, leaving a final boundary of 2.03, barely above 1.96. Nearly all the alpha is kept for the final analysis, so the last look is almost an ordinary z-test (79.1 against 80 percent power in the simulation). Early stops happen only for very large effects, which a fixed test would have caught anyway.

> **key:** Group sequential tests let you look a planned number of times at a fixed maximum sample size by spending alpha across looks. O'Brien-Fleming-type spending gives up almost no power and still stops big effects early.

## Lesson 9: Always-valid p-values: the mixture sequential probability ratio test

Group sequential tests need a maximum sample size and planned looks. Real dashboards refresh every few minutes, and people look whenever they like. Ramesh Johari, Leo Pekelis and David Walsh (Operations Research, 2022) designed p-values for that situation and deployed them in a large commercial A/B testing platform (the authors worked with Optimizely). They show a dashboard where an A/A test's "chance to beat baseline" crosses 95 percent under continuous monitoring, and note that even with 10,000 samples the false positive rate can easily rise fivefold.

They define an **always-valid p-value**: a sequence $p_n$ such that for any stopping rule $T$, even one that depends on the data, $P(p_T \le s) \le s$ when there is no effect.

The building block is the **likelihood ratio**: for a candidate effect $\theta$, $\Lambda_n(\theta)$ is how much more likely the first $n$ observations are if the effect is $\theta$ than if it is 0. With no effect, $\Lambda_n$ is a **martingale** with mean 1: a process whose expected next value equals its current value, like a fair bet. **Ville's inequality** (1939) bounds such a nonnegative martingale over all time: the chance that it *ever* reaches $1/\alpha$ is at most $\alpha$. So "stop when $\Lambda_n \ge 1/\alpha$" can be checked after every observation and never exceeds alpha. Since the true effect is unknown, the **mixture SPRT** (mSPRT, from Herbert Robbins, 1970) averages $\Lambda_n(\theta)$ over a mixing distribution of plausible effects.

$$
\Lambda_n = \int \frac{f_\theta(\text{data})}{f_0(\text{data})}\,\mathcal N(\theta; 0, \tau^2)\,d\theta = \sqrt{\frac{V}{V + n\tau^2}}\,\exp\!\left(\frac{n^2\tau^2\,\bar d_n^{\,2}}{2V\,(V + n\tau^2)}\right), \qquad p_n = \min\Big(1, \frac{1}{\max_{m \le n} \Lambda_m}\Big)
$$
*Normal data in pairs: d is treatment minus control for one pair of users, with variance V (2 sigma squared) and mean d-bar after n pairs. The closed form follows from integrating a Gaussian; checked numerically. Reject when Lambda reaches 1 / alpha.*

The mixing scale $\tau$ encodes which effect sizes you care about. Johari et al. show that the run-time optimal choice approximately matches $\tau^2$ to the variance of the effects your experiments actually have, and that performance is fairly robust to the exact value. Rewriting the rule with $z_n = \bar d_n \sqrt{n / V}$ turns it into a boundary on the familiar z scale: reject when $z_n^2 \ge \frac{V + n\tau^2}{n\tau^2}\big(2\ln(1/\alpha) + \ln\frac{V + n\tau^2}{V}\big)$. That boundary is about 3 to 3.5 standard errors over most of an experiment instead of 1.96: the price of being allowed to look at any time.

**Animation: mSPRT rejection boundary on the z scale (alpha 0.05, V = 2)**
1. tau = 0.1: the boundary is 4.38 at 100 pairs, dips to about 3.04 near 1,600, and climbs slowly to 3.50 by 100,000. It never reaches 1.96.
2. tau = 0.02 tunes the test for small effects: very strict early (off the top of the chart until about 1,000 pairs), lowest near 41,000 pairs.
3. tau = 0.5 tunes for large effects: the boundary is lowest early (3.05) and rises to 3.93 by 100,000. Pick tau from the effects you expect, before the experiment.

```
import numpy as np

rng = np.random.default_rng(6)
alpha, tau, V = 0.05, 0.1, 2.0          # V = Var(y - x) for unit-variance metrics
n_max, runs = 20_000, 2_000             # pairs of users (one per arm); runs per setting
n = np.arange(1, n_max + 1)

def monitor(effect):
    naive = msprt = 0
    stops = []
    for _ in range(runs):
        d = rng.normal(effect, np.sqrt(V), n_max)       # treatment minus control, per pair
        dbar = np.cumsum(d) / n
        z = dbar * np.sqrt(n / V)
        log_lr = 0.5*np.log(V/(V + n*tau**2)) + n**2*tau**2*dbar**2 / (2*V*(V + n*tau**2))
        naive += np.any(np.abs(z) > 1.96)               # stop at the first |z| > 1.96
        hit = np.flatnonzero(log_lr >= np.log(1/alpha))  # stop when mixture LR >= 1/alpha
        if hit.size:
            msprt += 1
            stops.append(hit[0] + 1)
    med = int(np.median(stops)) if stops else None
    return float(naive / runs), msprt / runs, med

print("A/A (no effect): naive, mSPRT, median stop:", monitor(0.0))
print("effect 0.05 sd:  naive, mSPRT, median stop:", monitor(0.05))
```
*Output: A/A (no effect): naive, mSPRT, median stop: (0.682, 0.033, 1743); effect 0.05 sd: naive, mSPRT, median stop: (1.0, 0.9815, 5829). The median stop is over the runs that rejected.*

Checking after every pair of users up to 20,000, stopping at the first $|z| > 1.96$ declares a winner in **68.2 percent** of A/A tests. The mSPRT does so in 3.3 percent, inside its 5 percent guarantee. With a true effect of 0.05 standard deviations, it rejected in 98.2 percent of runs, with a median stopping point of 5,829 pairs. For comparison, a fixed-horizon test with 80 percent power for that effect needs 6,279 users per arm; by that point only about 53 percent of mSPRT runs had stopped, and about 87 percent by twice that. Flexibility costs power at any fixed sample size, and pays off when effects are larger than planned or the deadline is unknown. The same caution as for group sequential tests applies to the estimate: a run that stops early stopped on a high estimate, so the lift it reports overstates the true effect.

The interval version is a **confidence sequence**: a sequence of intervals that contains the true effect at all times simultaneously with probability $1 - \alpha$. Steven Howard, Aaditya Ramdas, Jon McAuliffe and Jasjeet Sekhon (2021) build time-uniform confidence sequences under nonparametric assumptions and apply them to the average treatment effect, generalizing the SPRT. Choosing between this family and group sequential tests is mostly about planning and data delivery: Spotify's simulations found GSTs more powerful whenever the maximum sample size can be estimated (they handle batches of up to a few hundred looks), while always-valid tests suit streaming data and open-ended experiments, and become conservative when you only look occasionally.

> **warn:** For conversion (binary) data, Johari et al. use a normal approximation inside the mixture; they report that type I error is then only approximately controlled, with simulation showing approximate validity for small alpha. Like every test here, the guarantee also assumes independent users and a fixed allocation, not a bandit that shifts traffic during the test.

**Predict:** You use an mSPRT designed for continuous monitoring, but in practice you only look once a day. Is your false positive rate above or below alpha?

*Answer:* **Below alpha.** The guarantee holds for any stopping rule, including "look once a day", but it was paid for by protecting against every possible look. Skipping looks gives the noise fewer chances to cross the boundary, so the real error rate falls under alpha and power is lower than a test designed for daily looks, such as a group sequential test. The Spotify comparison found exactly this conservativeness for always-valid tests analyzed in batches.

**Quiz:** Which statement about the mSPRT is correct?
A. It reaches the same power as a fixed-horizon test at the fixed test's sample size
B. It needs the maximum sample size in advance
C. It uses the boundary 1.96 like an ordinary z-test
D. Its false positive rate stays at or below alpha however often and whenever you look, because the mixture likelihood ratio is a nonnegative martingale under the null

*Answer:* D. Its false positive rate stays at or below alpha however often and whenever you look, because the mixture likelihood ratio is a nonnegative martingale under the null. Ville's inequality bounds the chance that the mixture likelihood ratio ever reaches 1 / alpha. No maximum sample size is needed; the cost is a stricter boundary (about 3 to 3.5 on the z scale here) and less power at any fixed sample size.

> **key:** An always-valid p-value stays valid under any stopping rule. The mSPRT gets it by averaging likelihood ratios over plausible effects and rejecting when the average reaches 1 / alpha. Use it when people will look continuously or the end date is unknown; prefer a group sequential test when you can plan the maximum size and look in batches.

## Lesson 10: Many metrics, many segments, and Simpson's paradox

A real scorecard has hundreds of metrics, several treatments and dozens of segments (browser, country, new or returning user). Each extra comparison is another chance for noise to look like a win. Kohavi et al. (KDD 2013) give Bing's arithmetic: a feature that does nothing shows a significant *positive* movement 2.5 percent of the time (one tail of a two-sided 0.05 test), so $k$ tries give $1 - 0.975^k$. Five treatments give 11.9 percent; six iterations of a five-treatment experiment give 53 percent, better than even odds of celebrating something that does nothing.

Standard corrections apply to scorecards unchanged. **Bonferroni** tests each of $m$ comparisons at $\alpha / m$. **Holm's** step-down version sorts the p-values and compares the $k$-th smallest with $\alpha / (m - k + 1)$, stopping at the first failure; it never rejects less than Bonferroni. **Benjamini-Hochberg** controls the **false discovery rate**, the expected share of declared wins that are false, by rejecting the $k$ smallest p-values for the largest $k$ with $p_{(k)} \le k\alpha / m$. *Avoiding overfitting to a public query set* covers them in depth. The practices Bing describes are simpler: standardize success on a small set of metrics, such as sessions per user; ask for lower p-values (for example below $10^{-4}$) when slicing and dicing; demand lower p-values from projects with many treatments or iterations; and finish with a **replication** run, preferably with more power, which decides the final result and gives a less biased effect size.

Segments add a subtler trap. Dmitriev et al. (2017) warn against recursively segmenting users until something is significant, which is multiple testing in disguise: with 20 independent segments, about one will be significant by chance. Worse, a segment defined by something the treatment changes compares different people. In one of their experiments, users were split into those who saw a deep link and those who did not; the treatment changed who saw one, and both segments showed higher sessions per user while the overall metric did not move. That is **Simpson's paradox**: a comparison that holds in every subgroup and reverses or vanishes in the total.

Simpson's paradox also appears when traffic allocation changes during an experiment. A toy ramp: on day 1 (a high-conversion day) treatment gets 1 percent of 100,000 users; on day 2 (a low-conversion day) the ramp reaches 50 percent.

- Day 1: control 99,000 users at 5.0 percent, treatment 1,000 at 5.2 percent.
- Day 2: control 50,000 at 2.0 percent, treatment 50,000 at 2.2 percent.

Treatment wins by 0.2 points on both days. Pooled, control converts $(4{,}950 + 1{,}000) / 149{,}000 = 3.99$ percent and treatment $(52 + 1{,}100) / 51{,}000 = 2.26$ percent: treatment "loses" by 1.7 points.

**Animation: A ramp that reverses the pooled result (toy numbers)**
1. Day 1, treatment at 1 percent of traffic: 5.2 against 5.0 percent conversion. Treatment is better.
2. Day 2, treatment ramped to 50 percent on a slower day: 2.2 against 2.0 percent. Treatment is better again.
3. Pooled: control 3.99 percent, treatment 2.26 percent. Control's users come mostly from the high-conversion day 1, treatment's almost all from day 2.

$$
\bar p = \sum_{d} w_d\, p_d, \qquad w^{C} = \Big(\tfrac{99{,}000}{149{,}000}, \tfrac{50{,}000}{149{,}000}\Big) = (0.66, 0.34), \qquad w^{T} = \Big(\tfrac{1{,}000}{51{,}000}, \tfrac{50{,}000}{51{,}000}\Big) = (0.02, 0.98)
$$
*A pooled rate is a weighted average of the daily rates. When the two arms weight the days differently, the pooled comparison mixes the day effect into the treatment effect. Compare within each period, or analyze only the period with a stable split.*

Kohavi, Deng and Longbotham (2014) state that in every example they report, the proportions assigned to the variants were stable over the experiment period, precisely to avoid Simpson's paradox. A per-segment SRM test catches segments the treatment changes: in the deep link experiment, the sample ratio within each segment was significantly off, so those segment results were invalid.

Effects really can differ by segment. Dmitriev et al. describe an experiment meant to keep ads per page constant: on pages reloaded after users pressed the back button, ads per page fell 2.3 percent, while on original pages they rose 0.3 percent, so the experiment missed its goal for the pages that mattered most. Plan the segments you care about before the experiment, and treat surprises found afterwards as hypotheses for a new experiment.

**Quiz:** Each day of a 2-week test, treatment beats control on conversion. The pooled 2-week numbers show treatment losing. The SRM check passes for the full period. What is the most likely cause?
A. A bug in the conversion logging
B. The treatment share changed during the test (for example a ramp), so the arms weight high- and low-conversion days differently
C. The effect is a novelty effect
D. The test was underpowered

*Answer:* B. The treatment share changed during the test (for example a ramp), so the arms weight high- and low-conversion days differently. A within-day win that reverses when pooled is Simpson's paradox. It needs different weights per arm across days, which a ramp or allocation change produces. Analyze per period or only the stable-allocation period.

**Quiz:** An experiment shows no overall change. Among 20 segments you examined after the fact, one (Safari users in Canada) shows a significant gain with p = 0.03. What is the right next step?
A. Treat it as a hypothesis: with 20 segments about one is significant by chance, so confirm it in a new experiment targeted at that segment
B. Ship to Safari users in Canada
C. Report the experiment as a success with a segment win
D. Apply a Bonferroni correction and ship if p < 0.05

*Answer:* A. Treat it as a hypothesis: with 20 segments about one is significant by chance, so confirm it in a new experiment targeted at that segment. At alpha 0.05, 20 null segments give about one false hit, and p = 0.03 does not survive a correction for 20 tests (0.05 / 20 = 0.0025). A pre-registered follow-up experiment on that segment can confirm or refute it.

> **key:** Count every comparison: metrics, treatments, iterations and segments. Decide on a few primary metrics in advance, demand stronger evidence for slices, keep allocation stable, test sample ratios inside segments, and confirm surprising winners with a replication run.

## Lesson 11: Effects over time: early noise, novelty, carryover and holdouts

Day 1 of an experiment shows the treatment 2 percent behind. Day 2 is 1 percent behind, day 4 nearly even. The owner draws a line through the points and predicts a win by day 6: users are just getting used to the feature. Kohavi et al. (KDD 2012) call this one of their five puzzling outcomes, and their answer is usually: wrong. A cumulative estimate from little data swings widely, and because each day's estimate includes all earlier days, the swings form smooth curves that look like trends.

**Animation: Spread of the running estimate when the true effect is zero**
1. Simplified model: one batch of new users per day, so the standard error shrinks with the square root of the days. On day 1 the estimate can land anywhere within plus or minus 1.96 day-1 standard errors.
2. The final 3-week interval is plus or minus 0.43 day-1 standard errors. The day 1 estimate lands outside it with probability 67 percent, and day 2 with 55 percent: early numbers are mostly noise.

The 67 and 55 percent come from the paper's simplified model and are easy to check: day 1's standard error is $\sqrt{21}$ times the final one, so it falls outside the final band when $|Z| > 1.96 / \sqrt{21} = 0.43$, which has probability 0.67; for day 2 the cutoff is $1.96\sqrt{2/21} = 0.60$, probability 0.55. In their experience, effects that are significant early mostly get stronger in the same direction; the authors could not find a single experiment where a significantly negative result became significantly positive as users learned. They conclude it is of little value to extend experiments that are significantly negative after a couple of weeks.

Real time effects exist too. The Microsoft guide defines a **primacy effect**: after a navigation change, experienced users are less efficient until they adapt, which favors control at first. A **novelty effect** is the opposite: users explore something new, click everywhere, and the effect fades. Kohavi et al. (2012) report that opening Hotmail in a new tab from the MSN home page had a strong novelty effect, yet a positive long-term effect, and it stayed live. Two checks: compute the OEC only for **new users**, who are affected by neither, and run long enough. Bing requires the final scorecard to cover a multiple of whole weeks, usually two, so every weekday is represented equally (Kohavi et al. 2013).

**Carryover** (lesson 2) is the time effect that crosses experiments. In one Bing case, the same user buckets were watched through a 7-day A/A period, a 47-day A/B experiment and more than three weeks afterwards. The difference in sessions per user did not vanish when the experiment ended; it died out around the third week. After an experiment exposed users to a really bad experience, the buckets had still not fully recovered after three months. The remedy is re-randomizing (changing the hash salt) and checking each new split with a retrospective A/A comparison on pre-experiment data.

**Animation: Bing carryover example: one set of user buckets over time**
1. Seven days of A/A on the buckets (no gap, as expected), then the A/B experiment runs for 47 days.
2. The experiment is switched off on day 54, but the same buckets keep differing in sessions per user for about three more weeks. Reusing these buckets in that window biases the next experiment.

Some effects need far longer than a two-week test: the Bing bug in lesson 3 raised revenue in the short term while, by the authors' reasoning, it would drive users to competitors over time. A **long-term holdout** keeps a slice of users away from launched features or from all experiments, so the cumulative effect can be measured months later. Bing kept 10 percent of eligible users out of all experiments to measure the impact of the experimentation system itself and to help with alerting.

> **warn:** "It is trending up, give it another week" is usually the running estimate settling down, not users learning. Decide the duration in advance from the power calculation, in whole weeks, and treat early curves as noise unless a sequential test (lessons 8 and 9) says otherwise.

**Quiz:** On day 2 a treatment shows +3 percent on the OEC; after the planned 3 weeks the estimate is +0.4 percent with a tight interval. What is the most defensible interpretation?
A. A strong novelty effect that faded
B. A primacy effect
C. The early estimate was mostly noise; day 2 estimates land outside the final interval about half the time even when nothing changes
D. A bug that was fixed during the test

*Answer:* C. The early estimate was mostly noise; day 2 estimates land outside the final interval about half the time even when nothing changes. Novelty is possible, but the simplest explanation is sampling noise: day 2 has about a tenth of the final data. To claim novelty, look at the effect for cohorts by first exposure date, or for new users only, and see whether it decays within cohorts.

**Quiz:** A new experiment reuses buckets that just finished a long test with a bad treatment. Which check catches carryover before you launch?
A. An SRM chi-square test
B. A retrospective A/A comparison of the new split's arms on recent pre-experiment data
C. A power calculation
D. Comparing the OEC between weekdays and weekends

*Answer:* B. A retrospective A/A comparison of the new split's arms on recent pre-experiment data. If the new arms already differ on key metrics before the new treatment starts, the split inherited something. Kohavi et al. rehash with a new salt when such an A/A shows a difference with p below 0.2. The SRM test only checks counts, not behavior.

> **key:** Early results are noisy and autocorrelated, so they look like trends. Run whole weeks, check new users for novelty and primacy, re-randomize to avoid carryover, and use long-term holdouts for effects that take months.

## Lesson 12: When users affect each other: interference, clusters and switchbacks

A booking site has 1,000 customers and 100 rooms. Each control customer wants to book with probability 0.2, and a new ranking makes treated customers want to book with probability 0.3. Rooms go to customers who want one, at random. Split customers 50/50: 100 control and 150 treatment customers want a room, 250 compete for 100 rooms, so each gets one with probability 0.4. Control books 40 rooms (8 percent of 500), treatment 60 (12 percent): a 50 percent lift.

Now launch to everyone: 300 customers want the 100 rooms and 100 are booked, exactly as many as with no launch. The true effect on bookings is zero. The treatment did not create bookings; it took them from control customers.

**Animation: Simplified marketplace: true effect versus a 50/50 customer split**
1. 1,000 rooms (demand-constrained): everyone who wants a room gets one. True lift 50 percent (0.2 to 0.3), and the split test estimates 50 percent. No bias.
2. 250 rooms: launching to all lifts bookings from 200 to 250, a true 25 percent. The test still shows 50 percent, because 250 wanting customers fit in 250 rooms. Twice the truth.
3. 100 rooms (supply-constrained): the true lift is 0, the test still shows 50 percent. All of the measured effect is treatment taking rooms from control.

The assumption that fails is **SUTVA**, the stable unit treatment value assumption: each unit's outcome depends only on its own treatment, not on who else is treated. It is what lets a 50/50 split stand in for two parallel worlds, one where everyone has A and one where everyone has B. Johari, Li, Liskovich and Weintraub (2022) model two-sided marketplaces and find that the best design depends on market balance: randomizing **customers** is unbiased in strongly demand-constrained markets and biased in supply-constrained ones, and randomizing **listings** is the reverse. They propose **two-sided randomization** of both, and cite earlier work showing the bias can be as large as the treatment effect itself.

Social products interfere through the network: a messaging feature is worth more when your friends have it. Johan Ugander, Brian Karrer, Lars Backstrom and Jon Kleinberg (KDD 2013) propose **graph cluster randomization**: partition the social graph into clusters and assign whole clusters, so that many users have all or most of their friends in the same arm (**network exposure**). An inverse-probability (Horvitz-Thompson) estimator weighted by each user's chance of being fully exposed is then unbiased if the exposure model is right. They show the variance of such estimators can grow exponentially with node degree under general randomization schemes, but only linearly with a suitable clustering on graphs with restricted growth.

**Animation: Randomizing users versus randomizing clusters of friends**
1. Two friend groups, with one tie between them. Randomizing individuals mixes treatment (T) and control (C) users inside each group, so treated users' friends mostly lack the feature.
2. Cluster randomization assigns each group as a whole. Most users now experience the world where all their friends match their arm; only the one cross-cluster tie leaks.
3. The cost: the effective sample size is closer to the number of clusters than the number of users, so variance must be computed per cluster (the delta method of lesson 5).

When a whole market interacts, as with a ride-hailing city's prices or dispatch algorithm, there may be no way to split it. A **switchback experiment** randomizes over time instead: the entire city runs treatment or control in alternating time blocks chosen at random, and outcomes are compared between blocks. Iavor Bojinov, David Simchi-Levi and Jinglong Zhao derive optimal switchback designs given the **order of the carryover effect** (how many periods a treatment keeps influencing outcomes after it is switched off), and give exact randomization-based p-values and a central limit theorem for inference.

**Animation: A switchback schedule for two cities (illustrative)**
1. Each 2-hour block is assigned to treatment or control at random, per city. Every block is one unit, so 12 hours in two cities give only 12 units.
2. With carryover, the first part of a block still reflects the previous assignment (drivers repositioned under the old policy). Longer blocks dilute carryover but give fewer units: the design tradeoff.

The pattern across all three designs: make the randomization unit large enough to contain the interference (a market side, a friend cluster, a city for a time block), and pay for it with fewer independent units and wider intervals. An A/A test or an SRM check will not reveal interference, because an A/A test has no treatment to leak; it has to be anticipated from how the product works.

**Quiz:** A ride-hailing company wants to test a new surge-pricing algorithm in one city. Drivers and riders all share one pool. Which design fits best?
A. Randomize riders 50/50 by user id
B. Randomize drivers 50/50 by driver id
C. Compare this month with last month
D. A switchback design that alternates the whole city between algorithms in randomized time blocks

*Answer:* D. A switchback design that alternates the whole city between algorithms in randomized time blocks. Splitting riders or drivers lets the two arms compete for the same pool, so each arm's outcome depends on the other's treatment. Randomizing the whole city over time avoids that, at the cost of fewer units and the need to handle carryover between blocks.

**Quiz:** In the room example with 250 rooms, a 50/50 customer split estimates a 50 percent lift. What is the effect of launching to all customers?
A. 50 percent
B. 0 percent
C. 25 percent
D. 100 percent

*Answer:* C. 25 percent. With everyone treated, 300 customers want 250 rooms, so 250 are booked against 200 under full control: 250 / 200 = 1.25, a 25 percent lift. The test doubles it because, at 250 wanting customers, the split test never hit the room limit.

> **key:** A/B tests assume SUTVA: no unit's outcome depends on another's treatment. Marketplaces, social features and shared resources break it. Randomize larger units (market side, graph cluster, time block) so interference stays inside a unit, and accept higher variance.

## Lesson 13: Bayesian A/B analysis and the ship decision

Return to the prerequisite course's test: A got 200 clicks from 2,000 users, B got 240 from 2,000, and the two-sided p-value was 0.043. Many product managers ask a different question: what is the probability that B is better? That is a Bayesian question, and the Beta-binomial model from the prerequisite's lesson on priors and posteriors answers it directly.

$$
p_A \mid \text{data} \sim \text{Beta}(1 + 200,\ 1 + 1800), \quad p_B \mid \text{data} \sim \text{Beta}(1 + 240,\ 1 + 1760), \qquad \text{loss}(\text{ship } B) = E\big[\max(p_A - p_B, 0)\big]
$$
*A flat Beta(1, 1) prior updated with clicks and non-clicks. P(B > A) and the expected loss, the conversion you would give up on average by shipping B if A were really better, are computed by sampling from the two posteriors.*

**Animation: Posterior beliefs about each click rate (normal approximation)**
1. Posterior means 0.1004 and 0.1204, standard deviations 0.0067 and 0.0073. The curves overlap a little: P(B > A) = 0.979.
2. With 4 times the data at the same rates, each curve is half as wide and the overlap nearly vanishes.

```
import numpy as np

rng = np.random.default_rng(8)
draws = 1_000_000
a = rng.beta(1 + 200, 1 + 1800, draws)     # Beta(1,1) prior + 200 clicks of 2,000
b = rng.beta(1 + 240, 1 + 1760, draws)     # 240 clicks of 2,000
print(f"P(B > A)            = {(b > a).mean():.3f}")
print(f"expected loss, ship B = {np.maximum(a - b, 0).mean():.5f}")
print(f"expected loss, keep A = {np.maximum(b - a, 0).mean():.5f}")
lo, hi = np.percentile(b - a, [2.5, 97.5])
print(f"95% credible interval for B - A: [{lo:.4f}, {hi:.4f}]")
```
*Output: P(B > A) = 0.979; expected loss, ship B = 0.00008; expected loss, keep A = 0.02006; 95% credible interval for B - A: [0.0006, 0.0394].*

With a flat prior and this much data, the Bayesian numbers mirror the frequentist ones: P(B > A) = 0.979 is close to 1 minus the one-sided p-value (0.978), and the 95 percent credible interval matches the prerequisite's confidence interval, 0.06 to 3.94 points. The expected loss is the more useful decision number: shipping B risks giving up 0.008 points of click rate on average, while keeping A gives up 2.0 points. At the planned end of the test, ship when the expected loss falls below a threshold you would not care about.

Does the Bayesian view make peeking safe? Alex Deng, Jiannan Lu and Shouyuan Chen (2016) prove that posterior statements stay valid under proper stopping rules, but that guarantee is an average over the prior: it holds to the extent the prior matches the real distribution of effects, which they suggest learning from past experiments. It does not promise a false positive rate for an experiment where nothing changed. A simulation of 20,000 A/A tests with 1,000 users per arm per day and a 10 percent base rate shows the difference.

**Animation: A/A tests: how often B is declared the winner when P(B > A) > 0.95**
1. Checked once at the end, P(B > A) exceeds 0.95 in 4.9 percent of A/A tests, like a one-sided 5 percent test.
2. Checked every day and stopped at the first crossing, 21.3 percent of A/A tests crown B. The posterior rule is not a sequential test.

Priors also explain **Twyman's law**, which Kohavi, Deng and Longbotham (2014) quote as "any figure that looks interesting or different is usually wrong". At Bing few experiments move sessions per user much; if effects were normal around 0 with a standard deviation of 0.25 percent, a reported +2.0 percent would be 8 standard deviations out, probability about $10^{-15}$ before anything else is considered. A result that good calls for a bug hunt (instrumentation, SRM, a filter), not a celebration. Base rates are low: only about a third of ideas tested at Microsoft improved the metrics they were designed to improve, and the 2013 paper quotes Jim Manzi that about 10 percent of Google's experiments led to business changes.

The ship decision then combines several questions:

- Is the experiment trustworthy? Sample ratio, A/A checks, logging, no interference.
- Is the OEC effect **practically** significant? Bing does not alert on a 2 millisecond page load degradation even with p below $10^{-10}$; a confidence interval tells you whether the effect could be big enough to matter.
- Do guardrails hold?
- Is the evidence strong enough for the number of tries? Iterated or multi-treatment projects need a replication run.

**Multi-armed bandits** shift traffic toward the better arm while the test runs, trading clean inference for less regret; *Recommender retrieval: two towers, sequences and bandits* covers them. Johari et al. note that their always-valid inference assumes a fixed allocation, so bandit allocation needs other methods.

> **warn:** Bayesian A/B testing is not a cure for peeking or for a broken experiment. Stopping when P(B > A) first crosses 0.95 inflated false wins from 4.9 to 21.3 percent in the simulation. Use a sequential design if you will look early, and run the data quality checks first.

**Quiz:** A dashboard shows P(B > A) = 0.97 after the owner checked it daily for three weeks and stopped the day it crossed 0.95. How should you read it?
A. The number is not reliable as evidence: stopping at the first crossing makes crossings likely even when nothing differs
B. There is a 97 percent chance B is better, so ship
C. It equals a p-value of 0.03
D. It proves B is at least 3 percent better

*Answer:* A. The number is not reliable as evidence: stopping at the first crossing makes crossings likely even when nothing differs. Choosing the stopping time by the posterior's value picks a lucky moment. In the A/A simulation this rule declared B the winner 21 percent of the time. A pre-planned horizon or a sequential test is needed for the number to carry its face value.

**Quiz:** A minor UI change reports a +4 percent lift in sessions per user, p = 0.001. Historically almost no experiment moves this metric by more than 0.5 percent. What does Twyman's law suggest?
A. Ship immediately: the p-value is tiny
B. Run the test for one more day
C. Report it as a breakthrough and replicate later
D. Investigate for a bug first (SRM, logging, bot filtering), because a prior that strong makes an error more likely than a real 4 percent gain

*Answer:* D. Investigate for a bug first (SRM, logging, bot filtering), because a prior that strong makes an error more likely than a real 4 percent gain. When the prior says such effects almost never happen, a data or instrumentation problem is the likelier explanation. Check sample ratios, logging and filters, then replicate with fresh users before believing it.

> **key:** Bayesian summaries (P(B > A), expected loss, credible intervals) are often easier to act on, and match frequentist answers with flat priors and lots of data. They do not fix peeking. Decide with trust checks, practical significance, guardrails and replication, and apply Twyman's law to results that look too good.

## Lesson 14: Build it: a trustworthy experiment analysis in Python

Time to put the course together. The script below simulates one experiment and analyzes it the way the earlier lessons recommend: users are assigned by hashing; the analysis checks the sample ratio first; sessions per user is tested with Welch's t-test, with and without CUPED; and click-through rate, a page-level ratio, gets a delta method standard error. The simulated truth is a 3 percent lift in sessions and no change in CTR, so you can see whether each step finds what is really there.

**Animation: One experiment, from assignment to verdict**
1. Assignment: SHA-256 of salt plus user id, first 60 bits, mod 1000, buckets below 500 get treatment. No state is stored and the split is reproducible.
2. Simulated users: an activity rate per user drives both pre-period and in-experiment sessions (true lift 3 percent) and page views; each user's own click propensity drives clicks.
3. Data quality first: 19,908 users in A and 20,092 in B. The chi-square p-value is 0.358, so there is no sign of a sample ratio mismatch and the analysis may proceed.
4. CUPED: theta = 0.852 from pooled data; pre-post correlation 0.835. Welch's t on raw sessions gives t = 3.86, on adjusted sessions t = 6.64.
5. CTR as a ratio of per-user means with the delta method variance: 0.1002 against 0.0989, z = -1.25, p = 0.21. No evidence of a change, which matches the simulated truth.

Read the output top to bottom, in the order a careful analyst would. The sample ratio passes. Sessions per user rose about 3 percent; the plain test is already convincing (t = 3.86), and CUPED makes it far more so (t = 6.64) because pre-period sessions predict in-experiment sessions with correlation 0.835. The two lift estimates, 3.05 and 2.88 percent, differ only by noise around the true 3 percent. The CTR difference is within noise, as it should be. A real analysis would add the OEC decided in advance, guardrails such as latency and errors, and a sequential boundary if anyone looked before the planned end.

**Predict:** Instead of using CUPED, you could double the number of users. Which gives the larger t statistic for the sessions metric here?

*Answer:* **CUPED wins.** Doubling users multiplies t by $\sqrt 2$, from 3.86 to about 5.46. CUPED raised it to 6.64. Compare standard errors, not t values: the CUPED standard error is about 0.55 of the plain one, a variance ratio of 0.30, the same as $1 - 0.835^2$ for a pre-post correlation of 0.835, and the same power as roughly 3 times the users. The t values differ by a bit more because the CUPED estimate, 2.88 percent, landed a little below the plain 3.05 percent by chance.

A checklist that collects the course:

1. **Before**: one OEC and its guardrails with their limits, written down; power and duration in whole weeks from the metric's variance (with CUPED if pre-period data exist); a sequential plan if anyone will look early; interference considered and the randomization unit chosen to contain it.
2. **Assignment**: salted hash per experiment or layer, ramp by moving the cut point, re-randomize to avoid carryover; continuous A/A tests.
3. **Analysis**: SRM chi-square first; variance at the randomization unit (delta method for ratios); stable allocation periods; capped or robust versions of skewed metrics.
4. **Decision**: practical significance and guardrails, corrections for many metrics and segments, Twyman's law, and a replication run for surprising or iterated results.

> **key:** A trustworthy result needs every layer: random and consistent assignment, a sample ratio that matches, variance computed at the right unit, a stopping rule that matches how people looked, and a decision that weighs practical size, guardrails and how many things were tried.

**Quiz:** In the script, suppose the SRM check had printed p = 0.000001. What should happen next?
A. Report the sessions lift anyway, since CUPED removes bias
B. Stop and find out why the arms are unbalanced before reading any metric
C. Drop random users from the larger arm until the counts match
D. Switch to the delta method for all metrics

*Answer:* B. Stop and find out why the arms are unbalanced before reading any metric. A failed sample ratio check means the arms may contain different kinds of users. CUPED only reduces variance; it cannot remove selection bias. Rebalancing by dropping users hides the symptom without fixing the cause.

**Quiz:** The CTR result is p = 0.21. Which conclusion is correct?
A. The data are consistent with no change; the confidence interval shows how large a change could still be hidden
B. The treatment does not change CTR
C. CTR fell, because B's CTR is lower
D. The test is invalid because CTR is a ratio

*Answer:* A. The data are consistent with no change; the confidence interval shows how large a change could still be hidden. A non-significant result is not proof of no effect. The interval, here about -0.0013 plus or minus 1.96 x 0.0010, shows which changes remain plausible, and whether the experiment could have detected a change that would matter.

## Sources

- [Kohavi, Henne, Sommerfield: Practical Guide to Controlled Experiments on the Web (KDD 2007)](https://exp-platform.com/Documents/GuideControlledExperiments.pdf)
- [Tang et al.: Overlapping Experiment Infrastructure (Google, KDD 2010)](https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/)
- [Kohavi et al.: Trustworthy Online Controlled Experiments: Five Puzzling Outcomes Explained (KDD 2012)](https://exp-platform.com/Documents/puzzlingOutcomesInControlledExperiments.pdf)
- [Kohavi et al.: Online Controlled Experiments at Large Scale (KDD 2013)](https://exp-platform.com/Documents/2013%20controlledExperimentsAtScale.pdf)
- [Kohavi, Deng, Longbotham: Seven Rules of Thumb for Web Site Experimenters (KDD 2014)](https://exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf)
- [Deng, Xu, Kohavi, Walker: Improving Sensitivity Using Pre-Experiment Data, CUPED (WSDM 2013)](https://exp-platform.com/Documents/2013-02-CUPED-ImprovingSensitivityOfControlledExperiments.pdf)
- [Deng, Shi: Data-Driven Metric Development for Online Controlled Experiments (KDD 2016)](https://exp-platform.com/Documents/2016KDDMetricDevelopmentLessonsDengShi.pdf)
- [Dmitriev et al.: A Dirty Dozen: Twelve Common Metric Interpretation Pitfalls (KDD 2017)](https://exp-platform.com/Documents/2017-08%20KDDMetricInterpretationPitfalls.pdf)
- [Fabijan et al.: Diagnosing Sample Ratio Mismatch in Online Controlled Experiments (KDD 2019)](https://exp-platform.com/Documents/2019_KDDFabijanGupchupFuptaOmhoverVermeerDmitriev.pdf)
- [Deng, Knoblich, Lu: Applying the Delta Method in Metric Analytics (arXiv)](https://arxiv.org/abs/1803.06336)
- [Johari, Pekelis, Walsh: Always Valid Inference: Bringing Sequential Analysis to A/B Testing (arXiv)](https://arxiv.org/abs/1512.04922)
- [Howard, Ramdas, McAuliffe, Sekhon: Time-uniform, nonparametric, nonasymptotic confidence sequences (arXiv)](https://arxiv.org/abs/1810.08240)
- [Spotify Engineering: Choosing a Sequential Testing Framework (2023)](https://engineering.atspotify.com/2023/03/choosing-sequential-testing-framework-comparisons-and-discussions)
- [gsDesign documentation: Lan-DeMets spending functions (sfLDOF)](https://keaven.github.io/gsDesign/reference/sfLDOF.html)
- [Deng, Lu, Chen: Continuous Monitoring of A/B Tests without Pain: Optional Stopping in Bayesian Testing (DSAA 2016)](https://exp-platform.com/Documents/2016DSAAcontinuousMonitoringDengLuChen.pdf)
- [Johari, Li, Liskovich, Weintraub: Experimental Design in Two-Sided Platforms: An Analysis of Bias (arXiv)](https://arxiv.org/abs/2002.05670)
- [Ugander, Karrer, Backstrom, Kleinberg: Graph Cluster Randomization (arXiv)](https://arxiv.org/abs/1305.6979)
- [Bojinov, Simchi-Levi, Zhao: Design and Analysis of Switchback Experiments (arXiv)](https://arxiv.org/abs/2009.00148)
- [SciPy: scipy.stats.ttest_ind (Welch's t-test with equal_var=False)](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html)
- [SciPy: scipy.stats.chisquare](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.chisquare.html)
- [Kohavi, Tang, Xu: Trustworthy Online Controlled Experiments (Cambridge University Press, 2020), book site](https://experimentguide.com/)
