# Temporal reasoning: years of experience and current roles

Turn messy resume dates into bounded intervals, merge overlaps, weight relevant roles, test current roles and time windows, and store intervals so a database answers tenure filters.

Applied AI · Core · 8 lessons · about 105 minutes · https://devdump.katkode.com/courses/temporal-reasoning

Why it matters: Dates and tenure are extracted as structured query filters.

Prerequisites: [LLM query parsing: natural language to structured filters](https://devdump.katkode.com/courses/llm-query-parsing.md)

## What you will learn

- Normalize year-only dates and Present to bounded intervals anchored to an explicit reference date
- Extract resume dates verbatim, normalize odd formats with their precision, validate them and measure extraction accuracy
- Compute total experience as the union of role intervals and explain why summing durations overcounts
- Classify a pair of roles with Allen's 13 interval relations and test which roles are current
- Clip experience to windows like since 2019 or in the last 5 years
- Weight part-time, internship and off-topic roles with a max-per-month rule and expose the policy
- Explain why date arithmetic belongs in code, citing LLM benchmark failure modes
- Store roles as PostgreSQL ranges or Elasticsearch date_range fields and answer tenure filters exactly

## Lesson 1: Why summing job durations overstates experience

A recruiter types: *ML engineers with 5+ years of experience who currently work at a startup*. From the previous course you know how an LLM turns that sentence into a structured filter such as `min_years: 5` and `current: true`. But a filter is only as good as the numbers it is compared against. Somewhere, a program must compute **years of experience** and **current role** for every profile, from date ranges that people typed into a resume.

Here is a toy resume with five roles, exactly as written:

- **A** Software Engineer, Acme: Jun 2015 to Mar 2018
- **B** Teaching Assistant, Univ (part-time): 2017 to 2017
- **C** ML Engineer, Beta: Sep 2018 to 2021
- **D** Senior ML Engineer, Gamma: Sep 2021 to Present
- **E** Advisor, Delta (part-time): Mar 2024 to Present

Every number in this course uses the **reference date 2026-10-20** (the day "Present" and "now" mean) and counts whole calendar months, with the month of the reference date counted as worked.

**Animation: Five roles on one time axis**
1. The five roles on an axis of months since Jan 2015. Year-only dates use the generous convention for now: a start year means January, an end year means December.
2. B sits entirely inside A. Summing durations counts the 12 months of 2017 twice, once for each job, although the person lived through them once.
3. C and D share Sep to Dec 2021 (4 months), and E runs inside D for 32 months. That is another 36 months counted twice.
4. Merging overlaps gives the union: two blocks, 34 + 98 = 132 months (11.0 years). The 5 empty months in 2018 are a gap and are not experience.
5. The marker is the reference date. Roles whose interval contains it (D and E) are the current roles. A person can hold two current roles at once.

**Predict:** Adding up the five durations gives 34 + 12 + 40 + 62 + 32 = 180 months, or 15.0 years. How many years did this person actually spend working?

*Answer:* **132 months, 11.0 years**, under the generous convention. The naive sum counts 48 months twice: 12 from B inside A, 4 from C overlapping D, and 32 from E inside D. A filter for *12+ years* would wrongly match this profile if it used the naive sum.

**Animation: Naive sum vs merged union (years)**
1. Generous convention for year-only dates (start in January, end in December): naive 15.0 years, union 11.0 years.
2. Strict convention (start in December, end in January): naive 13.17 years, union 10.42 years. Both the double counting and the ambiguity of year-only dates move the answer.

The toy already shows the five problems this course solves, in order:

1. **Partial dates** like `2021` and `Present` must be normalized to something a program can compare, relative to a stated reference date.
2. **Overlaps** must be merged so concurrent jobs are not double counted.
3. **Gaps** between jobs are not experience.
4. **Current role** means the interval contains the reference date.
5. **Time-scoped queries** (*since 2019*, *in the last 5 years*) must be anchored to the same reference date and intersected with the merged intervals.

> **warn:** Common misconception: an LLM can read the resume and state the years of experience. Benchmarks say otherwise. On TimeQA, a question answering benchmark about facts that change over time, the best model reached 46% accuracy on its hard questions versus 87% for humans, and on Test of Time, a benchmark of date and time questions, the leading LLMs of 2024 answered only 13.5% to 16% of date *duration* questions correctly. Lesson 7 covers why and what to do instead.

**Quiz:** A candidate has two roles: Jan 2020 to Dec 2022 full-time and Jan 2021 to Dec 2021 part-time (both inclusive). A filter asks for 4+ years of experience. What should happen?
A. Match: 36 + 12 = 48 months is exactly 4 years
B. No match: the union is 36 months, 3 years
C. Match, because part-time roles always count double
D. It cannot be decided without the LLM

*Answer:* B. No match: the union is 36 months, 3 years. The part-time role lies entirely inside the full-time one, so the union is Jan 2020 to Dec 2022, 36 months. Summing gives 48 months only because 2021 is counted twice.

**Quiz:** Which single fact must be fixed before *current role* or *in the last 5 years* can be computed at all?
A. The candidate's time zone
B. The job titles of each role
C. The reference date that Present and now refer to
D. Whether the roles overlap

*Answer:* C. The reference date that Present and now refer to. Both questions are relative to a moment: current means containing that moment, and the last 5 years is a window ending at it. Without an explicit reference date the same resume gives different answers on different days.

## Lesson 2: Normalizing partial dates and Present against a reference date

Before any arithmetic, each date string must become a value a program can compare. The standard target is **ISO 8601** (the International Organization for Standardization's standard number 8601 for dates and times), which writes calendar dates as `YYYY-MM-DD` and allows **reduced precision**: `2004-05` means May 2004 and `1981` means the year 1981. A reduced value never means a single day; it names a whole month or a whole year. So `2021` on a resume is not a point in time. It is a span of 12 possible months, and the true end of the job is somewhere inside it.

ISO 8601 also defines **durations** as `PnYnMnDTnHnMnS`, so `P5Y` is five years and `P2M` is two calendar months, and **intervals** as `start/end`, `start/duration` or `duration/end`. In that pattern `P` (for period) marks a duration, each number `n` is followed by its unit letter (Y years, M months, D days), and a `T` separates the date part from the time part (H hours, M minutes, S seconds), so M means months before the T and minutes after it. A bare duration is ambiguous: `P1M` can be 28, 29, 30 or 31 days. Anchored to a start it is exact: `2003-02-15/P2M` ends on 2003-04-15, 59 days later. The EDTF extension (Extended Date/Time Format, drafted by the US Library of Congress and now part of ISO 8601-2, the standard's extensions) adds open-ended intervals like `2024/..` for exactly the *to Present* case; `2024/` instead means the end is unknown.

NLP (natural language processing) has a standard for normalizing time expressions in text. **TimeML** (Pustejovsky and colleagues) is a markup language: it wraps the events and time expressions in a document in tags that record when things happen. Its tag for a time expression is **TIMEX3**, the third version of the TIMEX (time expression) tag. Each expression gets a `type` (DATE, TIME, DURATION or SET) and a `value` in an ISO 8601 based format, optionally an `anchorTimeID` naming another time in the document that it is relative to, and documents can mark one time as the `CREATION_TIME`, the date the document was written, which is the usual anchor for words like *today*.

Rule-based taggers implement it: programs that find time expressions with hand-written patterns and output these tags. HeidelTime, from Heidelberg University, maps *currently* and *now* to the special value `PRESENT_REF` (a placeholder meaning the reference time), leaves *today* as an unresolved `UNDEF-this-day` until a reference date is known, and normalizes *the last 20 years* to the duration `P20Y`. SUTime, Stanford's tagger, gives *today* the extra field `alt_value` = `THIS P1D` (the current one-day period, using the ISO duration P1D for one day) when no document date is given.

> **key:** A relative expression has no value until it is anchored. *Present*, *now*, *today*, *last year* and *the past 5 years* all need a reference date, and the normalizer should receive it as an explicit input, never read a hidden clock or let a model guess it.

```
MONTHS = {'Jan': 1, 'Feb': 2, 'Mar': 3, 'Apr': 4, 'May': 5, 'Jun': 6,
          'Jul': 7, 'Aug': 8, 'Sep': 9, 'Oct': 10, 'Nov': 11, 'Dec': 12}
PRESENT = {'present', 'current', 'now'}

def normalize(s, side, ref, mode='generous'):
    """Return (year, month); side is 'start' or 'end'."""
    s = s.strip()
    if s.lower() in PRESENT:
        return (ref.year, ref.month)          # anchored to the reference date
    parts = s.split()
    if len(parts) == 2:                       # 'Sep 2018': month precision
        return (int(parts[1]), MONTHS[parts[0]])
    year = int(s)                             # '2021': year precision
    if mode == 'generous':
        return (year, 1) if side == 'start' else (year, 12)
    # strict; the caller then clamps end up to start ('2017 to 2017' is 2017-12)
    return (year, 12) if side == 'start' else (year, 1)
```
*A minimal normalizer for the toy's formats; lesson 3 handles the many others real resumes use. It resolves Present at once, safe only when run at query time with the query's reference date; lesson 3's parser keeps Present open, the design later lessons store. Keep the raw string and precision.*

**Animation: Normalizing the toy resume**
1. The raw strings as typed. A has month precision on both ends, B and C contain bare years, and D and E end in Present.
2. Month-precision strings normalize directly. A runs 2015-06 to 2018-03, shown here as YY-MM to fit the cells.
3. Present resolves to the month of the reference date, 2026-10. Change the reference date and these two cells change with it.
4. Generous convention for bare years: a start year becomes January, an end year becomes December. This is the widest interval consistent with the text.
5. Strict convention: a start year becomes December, an end year becomes January, but never before the start, so B is just 2017-12. B shrinks to 1 month and C to 29. The truth lies between the two rows.

$$
\text{months}(s, e) = 12\,(y_e - y_s) + (m_e - m_s) + 1
$$
*Months worked from start year $y_s$, month $m_s$ to end year $y_e$, month $m_e$ (months 1 to 12, both ends counted): each year adds 12, the month difference corrects for where each end falls, and +1 counts both end months. For A: $12 \cdot 3 + (3 - 6) + 1 = 34$.*

**Predict:** Role B reads *2017 to 2017*. Given only that text, what is the shortest and the longest it could have lasted, at month granularity?

*Answer:* **Between 1 and 12 months.** It could be a single month (say, December 2017) or all of 2017. Neither number is wrong; the text does not say. The honest output is an interval of possible durations, which is why the course carries both a generous and a strict figure (11.0 and 10.42 years in total).

> **warn:** *Present* and a missing end date are not the same thing. *Present* is an explicit claim of a current role. A blank end date may mean the person forgot to fill it in. Pick a convention, store which case occurred, and do not silently treat blanks as current.

> **tip:** Store four things per date: the raw string, the normalized lower bound, the upper bound, and the precision (day, month, year). Filters can then choose strict or lenient matching without re-parsing.

**Quiz:** A resume says *Jan 2020 to 2020*. Using the generous convention from the code above, how many months does the role last?
A. 12 months (Jan 2020 to Dec 2020)
B. 1 month
C. 0 months, because the end is year-only
D. 11 months

*Answer:* A. 12 months (Jan 2020 to Dec 2020). The start has month precision (2020-01). The end is a bare year, which the generous convention maps to December, giving 2020-01 to 2020-12 inclusive: 12 months. The strict convention would map the end to January and give 1 month.

**Quiz:** Your normalizer computes *Present* using the server clock at index time. A profile indexed on 2025-01-15 with *Sep 2021 to Present* is searched on 2026-10-20. What goes wrong?
A. Nothing, Present is stored as a string
B. Its tenure keeps growing, because tenure is recomputed at query time
C. The role is double counted
D. Its tenure is frozen at the index date and is about 21 months short

*Answer:* D. Its tenure is frozen at the index date and is about 21 months short. Index-time resolution freezes Present to 2025-01, so tenure stops growing: Sep 2021 to Jan 2025 is 41 months, while at the query date it is 62. The role also stops counting as current. Store the open end and resolve it against the query's reference date, or re-index regularly.

## Lesson 3: Getting dates out of real resumes: formats, extractors and checks

Lesson 2's normalizer handled the tidy strings of the five toy roles. A real batch of resumes contains lines like `Staff Engineer, Ivel Systems, 2023 -`. Is the end missing, or does the dash mean Present? Another says `Analyst, Acme Robotics (2 years)` with no dates at all. Every later lesson assumes the role intervals are right, so this lesson covers the input side: which formats appear, who should read them, how to check the result and how to measure the whole extraction step. All resumes here are synthetic, with fictional people and companies.

The rule from lesson 2 generalizes: a raw string names a **set of possible months**, so store its first month (lo), last month (hi) and the **precision**. `Jun 2015` is one month. `2019` is twelve. `Q2 2019` (the second calendar quarter) is April to June. *Summer 2017* has no standard month range, so pick a policy and write it down; here seasons follow the northern-hemisphere meteorological split (summer is June to August). *Since 2019* is a start with an open end. A blank end is unknown, which lesson 2 warned is not the same as Present. TimeML's TIMEX3 `value` attribute has its own Season datatype for exactly this kind of expression.

**Animation: What each string can mean, in months of 2019**
1. Each string covers a set of possible months of 2019 (axis: months from January). A bare year spans 12, a quarter 3, a season 3 by policy, and month/year exactly 1.
2. A full numeric date is a different problem: 06/03/2019 is June 3 to a month-first reader and 6 March to a day-first one. Only a locale setting can decide, not a convention.
3. Stored as lo and hi months with a precision, every string is usable. The generous convention takes lo for a start and hi for an end; strict does the reverse.

```
import re
MON = {m: i + 1 for i, m in enumerate(
    'jan feb mar apr may jun jul aug sep oct nov dec'.split())}
SEASON = {'spring': (3, 5), 'summer': (6, 8), 'fall': (9, 11), 'winter': (12, 14)}

def ym(y, m):                              # month 13 or 14 rolls into next year
    return f'{y + (m - 1) // 12:04d}-{(m - 1) % 12 + 1:02d}'

def parse_date(s):
    """Raw string to (lo, hi, precision): the first and last month it can mean."""
    s = s.strip().lower().removeprefix('since ').strip()
    if s in ('present', 'current', 'now'):
        return ('OPEN', 'OPEN', 'open')        # resolved later, at query time
    if s == '':
        return ('UNKNOWN', 'UNKNOWN', 'missing')  # not the same as Present
    if m := re.fullmatch(r'(\d{4})', s):
        y = int(m[1]); return (ym(y, 1), ym(y, 12), 'year')
    if m := re.fullmatch(r'q([1-4]) (\d{4})', s):
        q, y = int(m[1]), int(m[2]); return (ym(y, 3*q - 2), ym(y, 3*q), 'quarter')
    if m := re.fullmatch(r'([a-z]+)\.? (\d{4})', s):
        y, w = int(m[2]), m[1]
        if w in SEASON:
            a, b = SEASON[w]; return (ym(y, a), ym(y, b), 'season')
        if w[:3] in MON: return (ym(y, MON[w[:3]]),) * 2 + ('month',)
    if m := re.fullmatch(r'(\d{1,2})/(\d{4})', s):
        mo, y = int(m[1]), int(m[2])
    elif m := re.fullmatch(r'(\d{4})-(\d{2})', s):
        y, mo = int(m[1]), int(m[2])
    if m and 1 <= mo <= 12:
        return (ym(y, mo),) * 2 + ('month',)
    raise ValueError(f'unparsed: {s!r}')     # never guess silently
```
*A normalizer for the common formats. It returns bounds and a precision, keeps Present open for query time, and refuses what it cannot read instead of guessing. The caller turns Since into an open end.*

```
'Jun 2015'     ('2015-06', '2015-06', 'month')
'Jan. 2020'    ('2020-01', '2020-01', 'month')
'03/2018'      ('2018-03', '2018-03', 'month')
'2019'         ('2019-01', '2019-12', 'year')
'Q2 2019'      ('2019-04', '2019-06', 'quarter')
'Summer 2017'  ('2017-06', '2017-08', 'season')
'Winter 2019'  ('2019-12', '2020-02', 'season')
'Since 2019'   ('2019-01', '2019-12', 'year')
'Present'      ('OPEN', 'OPEN', 'open')
''             ('UNKNOWN', 'UNKNOWN', 'missing')
'03/04/2018'   ValueError: unparsed: '03/04/2018'
'5+ years'     ValueError: unparsed: '5+ years'
```
*Real output of the function above on a test table of odd formats. The two errors are deliberate: a full numeric date needs a locale rule, and 5+ years is not a date at all. Winter 2019 reads as Dec 2019 to Feb 2020, a second season policy to write down.*

**Duration-only statements** such as *5+ years of Python* or *3 yrs at Acme* cannot be placed on the timeline: they have a length but no anchor. TimeML marks them as type DURATION with an ISO 8601 value and an optional `mod` attribute for modifiers the value cannot express; its own example is *no more than 60 days* as `P60D` with `mod="EQUAL_OR_LESS"`. By the same rule *5+ years* is `P5Y` with `EQUAL_OR_MORE`. Store such claims separately from intervals, never invent start and end dates for them, and note that years with a skill are a different claim from tenure in a role.

**Who parses the strings?** General parsers exist. Duckling, a Haskell library from Facebook, returns each time value with a `grain` (its precision). dateparser and dateutil turn strings into Python datetimes, and that is where a classic bug hides: a datetime has no precision field, so missing parts must be filled from somewhere. dateparser's docs say the day and month default to the current ones (`PREFER_DAY_OF_MONTH` and `PREFER_MONTH_OF_YEAR` both default to `current`), relative strings use `RELATIVE_BASE`, which defaults to now, and `REQUIRE_PARTS` or `STRICT_PARSING` make it return nothing instead.

```
from dateutil import parser                  # python-dateutil 2.9.0, run on 2026-11-29
parser.parse('Jun 2015').date()              # 2015-06-29  day taken from the run date
parser.parse('03/2018').date()               # 2018-03-29
parser.parse('2019').date()                  # 2019-11-29  month and day from the run date
parser.parse('Q2 2019')                      # ParserError
parser.parse('Summer 2017')                  # ParserError
parser.parse('03/04/2018').date()            # 2018-03-04  month first by default
parser.parse('03/04/2018', dayfirst=True).date()   # 2018-04-03
from datetime import datetime
parser.parse('2019', default=datetime(2026, 1, 1)).date()   # 2019-01-01
```
*Real output. dateutil's docs say missing elements are taken from the datetime passed as default; without one, this run filled them from the day it ran.*

**Predict:** A pipeline feeds the start string `2019` to dateutil with no default, on 2026-11-29. What start month is stored, and what would lesson 2's generous convention store?

*Answer:* **2019-11** (the 29th, even). Month and day were copied from the run date, so the stored role silently loses ten months against the generous reading (2019-01) and is still not the strict one (2019-12). Run the same job in March and you get 2019-03. The value looks precise but is neither bound, and it changes with the calendar.

> **warn:** A parser that fills missing parts from the clock produces a precise-looking date that is neither bound and is not reproducible. Pass an explicit default or base date, require the parts you need, or, best, keep the precision yourself as `parse_date` does.

An **LLM extractor** earns its place on the messy part: finding which text belongs to which role in free-form layouts. Give it a schema that only *copies*: per role `start_raw`, `end_raw`, `is_current` and `duration_raw`, plus the instruction to copy dates exactly and never convert or compute. *Sep 2018 to Present* becomes `{"start_raw": "Sep 2018", "end_raw": "Present", "is_current": true, "duration_raw": ""}`. Code then normalizes. How to enforce a schema (JSON Schema, constrained decoding, validate-and-retry) is the subject of the *LLM prompting and structured output* course; which query-side date fields a parser should emit is covered in *LLM query parsing*.

To see the difference, a local model (qwen3:8b, an open-weight model with 8 billion parameters, in its 4-bit quantized Q4_K_M build, run locally by the Ollama server 0.40.9 at temperature 0 with its thinking mode off) read 10 synthetic resumes with 50 roles and 94 dated fields under three output contracts: **copy raw** strings for the code above to normalize; **model writes YYYY-MM**, nullable; and **forced YYYY-MM**, where a regex pattern in the schema made every value a month. No prompt gave a reference date, which is the point: the first contract never needs one. This is one small model on one synthetic set, a demonstration, not a benchmark.

**Animation: Same model, three output contracts (50 synthetic roles)**
1. Date fields judged right, of 94: code output must equal the labeled bounds; a model month counts if it lies inside the span the text allows. 93, 73 and 79.
2. Present ends handled correctly, of 13. Copying keeps them open for query time. Left to write months, the model wrote Present, present or the string null.
3. Dates with no support in the text. Forced to emit a month, it invented ends for all 13 Present roles (2021-01 to 2025-12), one blank end, and both dates of the 3 duration-only roles: 13 + 1 + 6 = 20.

The single miss under the copy contract is instructive: `2023 -` was copied as `-` with `is_current: true`, turning a blank end into a current role. So check the output with **validation rules in code**: end before start; a start after the reference date, or an end after it (which may be a fixed-term contract); a career longer than, say, 50 years; a missing end; a raw date that does not parse; and overlapping full-time roles longer than a threshold, flagged for review rather than trusted. On this set the rules flagged exactly four problems: two errors planted in the synthetic resumes (an end in Jan 2027, a role from Feb 2017 to Nov 2016), which the copy step reproduced faithfully and so scored as correct copies, and two produced by the model (the planted blank end copied as `-`, and `18 months` copied into `start_raw`).

**Measure the extractor** like any other model, on a labeled set: exact match per field (as the *LLM query parsing* course does for query fields), plus a relaxed score. TempEval-3, the 2013 shared task on time expressions, events and temporal relations, scored extraction with **strict** match (identical text extent) and **relaxed** match (any overlap), then scored normalization separately as Value F1, the extraction F1 times the accuracy of the normalized value. The best Value F1 was 77.61 (HeidelTime) while relaxed extent F1 reached about 90, so normalizing is the harder half; every participant normalized with hand-written rules. For resumes, a useful relaxed rule is that a normalized month counts if it lies inside the span its raw string allows.

> **key:** Let the model copy, let code parse, let rules check, and measure each stage on labeled data: raw-copy exact match, normalized bounds exact match, and a relaxed match within the stated precision. A field the text does not support must stay empty, never be filled in.

**Quiz:** For the line *Staff Engineer, Ivel Systems, 2023 -* the copy contract returned `start_raw: "2023"`, `end_raw: "-"` and `is_current: true`. What should the pipeline store?
A. An open role to Present, because the model set is_current
B. An end of Dec 2023, the generous reading of a bare year
C. An unknown end: parse_date refuses `-`, so the missing-end rule flags the role for review and it is not counted as current
D. Nothing: drop the role because one field is bad

*Answer:* C. An unknown end: parse_date refuses `-`, so the missing-end rule flags the role for review and it is not counted as current. `-` is not a date, so parse_date raises and the end becomes UNKNOWN, which lesson 2 warned is not Present. is_current is the model's guess and conflicts with the text, so the rule flags it instead of trusting it; this was the run's only copy miss. Inventing Dec 2023 fills a field the text does not support, and dropping the role loses a real 2023 start.

**Quiz:** Which stored record is right for the resume line *5+ years of Python*?
A. An interval from 5 years before the reference date to the reference date
B. A duration claim P5Y with modifier EQUAL_OR_MORE and no anchor, kept apart from role intervals
C. A start date 5 years before the resume's upload date
D. Nothing: drop statements without dates

*Answer:* B. A duration claim P5Y with modifier EQUAL_OR_MORE and no anchor, kept apart from role intervals. The text gives a length and a lower bound, not a position in time. Placing it on the timeline invents dates; dropping it loses a usable claim. TimeML's DURATION type with a mod attribute captures exactly what was said.

## Lesson 4: Merging overlapping roles: union, gaps and double counting

To count each month once, compute the **union** of the role intervals. The classic way is a sort-and-sweep: sort intervals by start, then walk through them keeping one open block. If the next interval starts before the open block ends, it overlaps, so extend the block's end to the later of the two ends. Otherwise close the block, record the gap, and open a new one. After sorting, this is a single linear pass.

Use **half-open intervals** $[s, e)$: the start month is included and the end is the first month *not* worked. With months numbered from Jan 2015, role A (Jun 2015 to Mar 2018) is $[5, 39)$ and its length is simply $e - s = 34$. Half-open intervals make lengths a subtraction and make back-to-back jobs touch exactly: a job ending in March 2018 has exclusive end 39 and one starting in April 2018 has start 39, so the merge test `s <= end` joins them with no gap.

**Animation: Sweeping the toy resume (generous convention)**
1. Sorting by start gives A [5,39), B [24,36), C [44,84), D [80,142), E [110,142) in months since Jan 2015. Here that is the written order, which real resumes do not guarantee.
2. A opens the first block. Nothing is merged yet, so there is no gap to record.
3. B starts at 24, before the open block ends at 39. It overlaps, and max(39, 36) keeps the end at 39: B adds nothing new.
4. C starts at 44, after 39. The block closes and the gap [39, 44) is recorded: Apr to Aug 2018, 5 months.
5. D starts at 80, inside C's block (Sep 2021 is before C's end, Jan 2022 exclusive). The end extends to 142, which is Nov 2026 exclusive.
6. E starts at 110 inside the block and ends at the same place, so nothing changes. The union is 34 + 98 = 132 months: 11.0 years.

Where did the extra 48 naive months come from? The matrix below has each role's length on the diagonal and the months two roles share off the diagonal. Pairwise overlaps tell you which roles are concurrent, and here, because no month is covered by three roles, the naive sum minus the union equals the sum of the pairwise overlaps.

**Animation: Months shared by each pair of roles**
1. Generous convention. The diagonal holds each role's length (they sum to the naive 180 months). Off the diagonal: months two roles have in common.
2. The three overlapping pairs: A and B share 12 months, C and D 4, D and E 32. Together 48 months, exactly the gap between 180 and 132.
3. Strict convention. B shrinks to 1 month and C ends in Jan 2021, so C and D no longer overlap. Overlaps total 1 + 32 = 33, and 158 naive minus 33 gives the 125 month union.

$$
|A \cup B| = |A| + |B| - |A \cap B|
$$
*Inclusion-exclusion for two intervals. With three or more roles covering the same month you would need triple terms too, which is why the sweep, not pairwise subtraction, is the general method.*

**Gaps** fall out of the same pass. Under the generous convention there is one: Apr to Aug 2018, 5 months, between Acme and Beta. Under the strict convention C ends in Jan 2021 and a second gap of 7 months appears (Feb to Aug 2021). The career **span**, first start to reference month, is 137 months; minus the 5 gap months it equals the 132 month union, a useful sanity check. A gap is a fact worth exposing (a query might ask for *no gap over 6 months*), but it is never experience, and filtering on it is a policy decision for a human to review, not a default: gap filters screen out parental leave, illness and caregiving, and the EU's AI Act classes hiring systems as high-risk.

> **key:** Total experience is the length of the union of role intervals, not the sum of their lengths. Sort by start, sweep, extend with max of the ends, and record gaps as you close blocks.

**Quiz:** In the sweep, `merged[-1][1]` is the end of the last merged block. A developer writes `merged[-1][1] = e` instead of `max(merged[-1][1], e)`. On the toy resume (generous convention), what total does the code report?
A. 132 months, the bug never triggers
B. 180 months, it stops merging
C. 129 months: B, nested inside A, cuts A's block short by 3 months
D. 137 months, gaps are counted

*Answer:* C. 129 months: B, nested inside A, cuts A's block short by 3 months. When B (ending Dec 2017) is merged into A's block, the end is overwritten from Mar 2018 to Dec 2017, losing Jan to Mar 2018. C still starts a new block, D and E extend it correctly, so the total is 31 + 98 = 129. Nested intervals are exactly the case max() exists for.

**Quiz:** Roles are stored with *inclusive* end months, and the merge test is `s <= end`. One job ends in Mar 2019 and the next starts in Apr 2019. What happens?
A. They merge correctly
B. A spurious gap is recorded between them, because Apr is greater than Mar, though no month separates the jobs
C. The second job is dropped
D. The total is 1 month too high

*Answer:* B. A spurious gap is recorded between them, because Apr is greater than Mar, though no month separates the jobs. With inclusive ends, back-to-back jobs differ by one, so `s <= end` fails and the code records a gap (Mar, Apr) that holds no months, yet `s - end` reports it as 1 month, so gap filters break. Lengths break too: `e - s` is one month short for every block. Half-open intervals avoid both off-by-ones.

## Lesson 5: Allen relations, current roles and time-scoped queries

Totals are not the only question. Queries also ask about **order and containment**: *worked at Beta before Gamma*, *held a part-time role during a full-time one*, *is currently at Gamma*. James Allen's 1983 paper *Maintaining Knowledge about Temporal Intervals* gives the standard vocabulary. Between two intervals there are exactly **13** possible relations, and they are mutually exclusive: any ordered pair of intervals is in exactly one of them.

Seven are basic: **before**, **meets**, **overlaps**, **starts**, **during**, **finishes** and **equals**. The other six are inverses (*after*, *met by*, *overlapped by*, *started by*, *contains*, *finished by*); *equals* is its own inverse. Allen also groups *during, starts, finishes* together when only containment matters. Each relation is a condition on the four endpoints, so computing one is a few comparisons.

**Animation: Allen's seven basic relations, X relative to Y**
1. X before Y: X ends strictly before Y starts. There is a gap between them.
2. X meets Y: X ends exactly where Y starts. With half-open months this is a job ending in March followed by one starting in April.
3. X overlaps Y: X starts first, Y starts before X ends, and X ends first. Beta and Gamma under the generous convention.
4. X starts Y: same start, X ends first.
5. X during Y: X lies strictly inside Y. The teaching job B is during A.
6. X finishes Y: same end, X starts later. The advisor role E finishes D: both run to Present.
7. X equals Y: same start and same end. Swap the roles of X and Y in the other six to get the six inverses: 13 relations in total.

$$
\begin{aligned}X \text{ before } Y &: e_X < s_Y & X \text{ meets } Y &: e_X = s_Y\\ X \text{ overlaps } Y &: s_X < s_Y < e_X < e_Y & X \text{ starts } Y &: s_X = s_Y,\ e_X < e_Y\\ X \text{ during } Y &: s_Y < s_X,\ e_X < e_Y & X \text{ finishes } Y &: e_X = e_Y,\ s_Y < s_X\end{aligned}
$$
*For half-open $[s, e)$, $s$ is the start and $e$ the exclusive end. Before: $e_X < s_Y$. Meets: $e_X = s_Y$. Overlaps: $s_X < s_Y < e_X < e_Y$. Starts: $s_X = s_Y$ and $e_X < e_Y$. During: $s_Y < s_X$ and $e_X < e_Y$. Finishes: $e_X = e_Y$ and $s_Y < s_X$. Equals: both endpoints match.*

On the toy resume: **B during A**, **A before C** (the 5 month gap), **E finishes D**, and C versus D depends on the convention: **C overlaps D** if *2021* means December, **C before D** if it means January. A query like *moved from Beta to Gamma without a break* (C meets or overlaps D) cannot be answered with certainty from year-only data. TimeML encodes the same relations between events and times as TLINK (temporal link) types such as BEFORE, IBEFORE (immediately before, i.e. meets), BEGINS, ENDS, INCLUDES and IS_INCLUDED.

Allen's paper is mostly about a harder case: knowing only *relations*, not dates. A resume may list undated roles with phrases such as *joined Beta while still at Acme*. Allen stores what is known as a network and infers new relations with a **transitivity table** (often called the composition table): given X r1 Y and Y r2 Z, it lists every relation X can have to Z. Worked by hand: X overlaps Y and Y overlaps Z. X starts before Y and Y starts before Z, so X starts before Z; X ends before Y ends and Y ends before Z ends, so X ends before Z ends; but nothing says whether X ends before, at, or after Z starts. The table entry is exactly that: X is **before**, **meets** or **overlaps** Z. Adding a fact intersects these sets and propagates to other pairs; Allen notes this propagation only guarantees consistency among every three intervals, not globally.

**Current role** is the simplest containment test: role $[s, e)$ is current if $s \le \text{ref} < e$. With the reference month 2026-10, D and E are current. A **time-scoped query** turns a phrase into a window anchored to the same reference date, then clips the merged union to it:

- *since 2019*: window from 2019-01 to the reference month.
- *in the last 5 years*: the 60 months ending at the reference month, 2021-11 to 2026-10.
- *in June 2021*: the single month 2021-06.

Experience inside a window $[w_0, w_1)$ is the sum over merged blocks of $\max(0, \min(e, w_1) - \max(s, w_0))$. In words: a block's overlap with the window runs from the later of the two starts to the earlier of the two ends, and is zero when that range is empty.

**Predict:** Restrict to the ML roles C and D. How many months of ML experience does the candidate have *since 2019*, under each convention? And were they employed at all in June 2021?

*Answer:* **Generous**: C and D merge into Sep 2018 to Oct 2026; clipped to start at 2019-01 that is **94 months** (7.83 years). **Strict**: C ends Jan 2021, so C contributes 25 months and D 62, **87 months** (7.25 years). **June 2021**: employed at Beta under the generous convention, but inside a gap under the strict one. Year-only ends make point-in-time questions genuinely uncertain.

> **key:** Every time-scoped question becomes interval arithmetic once two things are fixed: the reference date, and the convention for partial dates. Allen relations, current-role tests and window clipping are all a few endpoint comparisons.

**Quiz:** At month granularity with half-open intervals, role X is Jan 2020 to Jun 2020 and role Y is Jul 2020 to Dec 2020 (both as written, inclusive). Which Allen relation holds for X relative to Y?
A. before, because June is before July
B. overlaps, because they share the month boundary
C. during
D. meets

*Answer:* D. meets. As half-open intervals X is [2020-01, 2020-07) and Y is [2020-07, 2021-01). X's exclusive end equals Y's start, which is the definition of meets: back-to-back, no gap and no overlap.

**Quiz:** A query asks for *8+ years of ML experience*. For the toy candidate, ML roles C and D give 98 months (8.17 years) under the generous convention and 91 months (7.58 years) under the strict one. What is the most defensible behavior?
A. Treat it as uncertain: match under lenient mode, exclude under strict mode, and expose why
B. Always match, because the generous number is above 8
C. Always exclude, because resumes exaggerate
D. Ask an LLM to decide which number is correct

*Answer:* A. Treat it as uncertain: match under lenient mode, exclude under strict mode, and expose why. The text supports both numbers. A precise system says so: strict filters use the lower bound, lenient filters the upper bound, and the UI can show *7.6 to 8.2 years*. Picking one silently hides a real ambiguity.

**Quiz:** Which pair of toy roles is in the relation *finishes*?
A. B finishes A
B. C finishes D
C. E finishes D
D. A finishes C

*Answer:* C. E finishes D. E (Mar 2024 to Present) and D (Sep 2021 to Present) end at the same point and E starts later, so E finishes D. B is during A, A is before C, and C overlaps or precedes D depending on the convention.

**Quiz:** Undated roles: P overlaps Q (they joined Q before leaving P), and Q is during R (Q sits inside a longer engagement R). What can P be relative to R?
A. Only during: P must sit inside R as Q does
B. overlaps, during or starts
C. before, meets or overlaps
D. Anything: two relations constrain nothing

*Answer:* B. overlaps, during or starts. Allen's table gives overlaps composed with during as {overlaps, during, starts}. P ends inside Q, so it ends inside R; P can start before R (overlaps), at R's start (starts) or after it (during). A brute-force check over small integer intervals gives the same three.

## Lesson 6: Relevant experience: part-time, internships and off-topic roles

Queries rarely ask for total working time. They ask for *5+ years of ML experience*. Take Candidate F (fictional): a research assistant at 20 hours a week in ML from Jan 2019 to Dec 2020, a full-time ML internship in summer 2020, and an ML engineer job from Jan 2021 to Present. Lesson 4's union says 94 months, 7.83 years. But two of those years were half-time. Should they count fully? That is a policy question, and this lesson makes the policy explicit and computable.

Model the career as a **month array** from the first start to the reference month. Each role paints its months with a **weight**: full-time 1.0; part-time hours/40 when hours are known, else 0.5; an internship 0, 0.5 or hours/40 by policy; education 0. A **relevance** flag says whether the role counts toward the skill asked for, here ML. It comes from a title and skill classifier (the optional *Entity normalization* course covers this in its job-title lesson, and *Named entity recognition* covers tagging titles and skills in text; neither is a prerequisite), not from the date code. Where roles overlap, a month takes the **maximum** weight, never the sum.

$$
E = \sum_{m = m_0}^{\text{ref}} \; \max_{r \,:\, m \in r} \; w_r \cdot \text{rel}_r
$$
*Experience E sums over months m from the window start to the reference month; each month contributes the largest weight among roles r covering it ($w_r$ is the weight, $\text{rel}_r$ is 1 if relevant else 0). An uncovered month adds 0.*

With every weight and relevance flag set to 1, the max over covering roles is 1 for any covered month and 0 otherwise, so $E$ is the length of the union: lesson 4's sweep is the special case. Windows from lesson 5 just change the first and last month of the sum. For the toy, assume the classifier marks C, D and E as ML roles and A and B as not. Lesson 5 counted only C and D; E sits inside D, so adding it changes none of lesson 5's numbers.

**Animation: Painting months with weights, one year at a time**
1. 2017 on the toy: role 1 is A (full-time SWE, 1.0), role 2 is B (half-time TA, 0.5). The max is 1 every month: B adds nothing to total experience.
2. 2021, ML only, generous: role 1 is C (Beta, to Dec), role 2 is D (Gamma, from Sep). The 4 shared months are counted once: 12 ML months that year.
3. Same year, strict convention: C ends in January. Feb to Aug are a gap, so 2021 holds 5 ML months instead of 12. Over the career: 91 strict vs 98 generous.
4. 2024, ML only: role 1 is D (1.0), role 2 is E (ML advisor, half-time, from Mar). E sits inside D, so the max stays 1: E adds nothing to ML months.
5. Candidate F in 2020: role 1 is the 20 h/week RA (0.5), role 2 the full-time intern in Jun to Aug (1.0 by hours). The max is 1.0 for 3 months: 7.5 that year, or 6 if internships count 0.

```
def experience(roles, ref, policy, ml_only=False, combine=max):
    """roles: (start, end_exclusive, hours_per_week, kind, is_ml) in month indices."""
    month = {}                                    # month index to weight
    for s, e, hours, kind, is_ml in roles:
        if ml_only and not is_ml:
            continue
        w = policy.get(kind, min(1.0, hours / 40))  # kind rule, else hours/40
        for m in range(s, min(e, ref + 1)):
            month[m] = combine(month.get(m, 0.0), w)
    return sum(month.values())

def mi(y, m): return (y - 2015) * 12 + m - 1    # 0 = Jan 2015
REF = mi(2026, 10)
F = [(mi(2019, 1), mi(2021, 1), 20, 'job', True),     # research assistant, 20 h/week
     (mi(2020, 6), mi(2020, 9), 40, 'intern', True),  # summer internship
     (mi(2021, 1), REF + 1, 40, 'job', True)]         # ML engineer to Present
print(experience(F, REF, {}, combine=lambda a, b: 1.0))  # plain union
for name, policy in [('intern 0', {'intern': 0.0}), ('intern 0.5', {'intern': 0.5}),
                     ('intern by hours', {})]:
    print(name, experience(F, REF, policy))
# output: 94.0 / intern 0 82.0 / intern 0.5 82.0 / intern by hours 83.5
```
*The month array as a dictionary. combine=max is the rule; passing a function that always returns 1.0 recovers the plain union. Output from running it.*

**Predict:** A recruiter filters for *7+ years of ML experience* (84 months) as of Oct 2026. Does Candidate F match under the plain union, under the weighted rule with internships at 0, and with internships by hours?

*Answer:* Union: 94 months, **match**. Weighted, internships 0: 82 months (6.83 years), **no match**. Internships by hours: 83.5 months (6.96 years), **still no match**. The RA's 24 half-time months count as 12. The internship overlaps the RA, so at 0 or 0.5 it adds nothing; at 1.0 it lifts three months from 0.5 to 1. The same resume passes or fails on policy alone.

Combine this with lesson 2's conventions and the honest answer is an **interval per policy**. For the toy, ML experience under max-weight is 91 months strict and 98 generous, 7.58 to 8.17 years, the same numbers as lesson 5, because every part-time role sits inside a full-time one. A strict filter compares its threshold with the lower bound, a lenient one with the upper bound, and the UI can show both.

> **key:** Weights, relevance and the internship rule are product decisions. Expose them as named settings in the query schema and the UI, store which policy produced each number, and keep the overlap rule fixed: a calendar month contributes at most once, with its largest weight.

> **warn:** Summing weights brings double counting back. A full-time job plus an evening teaching role would give 1.5 months per month, and two overlapping full-time roles 2.0. Max keeps every month at or below 1. The one case where a sum is defensible is the quiz below, and even then it must be capped at 1.

**Quiz:** A candidate held two half-time ML jobs at the same time for 24 months (both at 0.5). What does the max-weight rule give, and what is the argument for a capped sum instead?
A. 24 months under max; a sum would double count
B. 12 months under max; a sum capped at 1.0 gives 24, arguing two half-time jobs are a full-time workload
C. 48 months under max, because both roles are relevant
D. 0 months: part-time roles never count

*Answer:* B. 12 months under max; a sum capped at 1.0 gives 24, arguing two half-time jobs are a full-time workload. Each month's max is 0.5, so 24 months give 12. Capped summation gives min(1, 0.5 + 0.5) = 1 per month, 24 in total, on the argument that the hours add up to full-time work. Which is right is a policy choice; the cap keeps any month from counting twice.

**Quiz:** On the toy (generous, max-weight), which change would raise ML experience above 98 months?
A. Making the advisor role E full-time
B. Classifying the TA role B as non-ML
C. Counting part-time roles at hours/40 instead of 0.5
D. Classifying the SWE role A as ML-relevant

*Answer:* D. Classifying the SWE role A as ML-relevant. E and B already sit inside full-time roles, so their weights never win the max, and B is not ML anyway. Relabeling A as relevant adds its 34 months (Jun 2015 to Mar 2018) to the ML union, giving 132. Relevance changes the answer far more than part-time weights here.

## Lesson 7: Let the LLM parse and let code do the date math

Why build a normalizer and a sweep instead of asking a model *how many years of experience does this resume show?* Because date arithmetic is a known weak spot. **Test of Time**, ToT for short (Fatemi et al., 2024), separates temporal *semantics* from temporal *arithmetic*. Its ToT-Semantic part asks logic questions about made-up entities and time intervals, so a model cannot answer from memorized facts; its ToT-Arithmetic part is a crowd-sourced set of calculation questions, such as adding durations, converting time zones and counting the time between two dates. On ToT-Arithmetic, accuracy on **Duration** questions (the difference between two dates) was 15.00% for Claude 3 Sonnet, 16.00% for GPT-4 and 13.50% for Gemini 1.5 Pro, the lowest of all categories.

**Animation: GPT-4 accuracy on ToT-Arithmetic by question type**
1. Reported accuracy for GPT-4 per category (Test of Time, Table 8). Timezone conversion is strong; computing a duration between two dates is the weakest.
2. Duration is exactly the operation that years of experience needs. Models from that paper; newer models may do better, but a few lines of code get it right every time.

The paper names typical errors. **Direction**: from February 11 to October 11, 2002 is 8 months, yet models sometimes answered 4. **Leap years**: day counts spanning several years miss February 29. Some errors are near misses: when GPT-4 or Gemini 1.5 Pro got a duration wrong, about 21% and 25% of answers were within one day. The ToT-Semantic part also found that the **order of facts** in the prompt matters: Claude 3 Sonnet went from 45.71% with shuffled facts to 73.57% with facts sorted by target entity and start time.

**TimeQA** (Chen et al., 2021) built questions over time-evolving facts from Wikidata (the structured database of facts behind Wikipedia) aligned to Wikipedia. Its hard version asks about times that fall *inside* a span rather than on its boundary (*what position did X hold in 2010* when the text says *from 2008 to 2013*), which requires reasoning over implicit intervals. The best model, FiD (Fusion-in-Decoder, a reader that encodes each retrieved passage separately and lets its decoder combine them), reached 46% versus 87% for humans. That is the containment test from lesson 5, which code does exactly.

**Animation: LLM for language, code for time**
1. Ingest: the LLM only copies date strings out of messy text, a language task. It does not compute anything. Lesson 3 shows the schema and how to measure it.
2. Code normalizes each string to lower and upper bounds with a precision flag and stores the intervals, Present kept open. The dashed reference-date edge is for validation only (no start after it), never for resolving Present.
3. Query time: the LLM parser turns *5+ years in ML in the last 5 years* into fields like min_years: 5 and window: P5Y, keeping relative phrases unresolved.
4. The interval engine resolves the window and every Present against one explicit reference date, merges, clips and compares. Same inputs, same answer, every time.
5. Middle path: a chat agent calls the interval engine as a tool and gets exact numbers back. The reference date is an explicit tool argument, never the model's guess of today.

Many systems use a middle path: **tool use**. Instead of answering *how many years at Gamma?* in text, the model emits a structured call such as `tenure(role_id, ref="2026-10-20")`, the harness runs the interval engine, and the model phrases the exact result. The arithmetic stays in code even inside a chat agent. Two rules carry over: the reference date is an explicit argument that the application fills in, not something the model invents, and the tool returns numbers with their convention (generous or strict). The tool-call protocol itself is covered in the *Agent harnesses* course, which is not a prerequisite here.

Inside the engine, use calendar-aware arithmetic. Python's `datetime.timedelta` stores only days, seconds and microseconds, so it cannot represent *one month*. The `dateutil` package's `relativedelta` adds calendar years and months, and its docs note that adding a month never crosses the month boundary: January 31 plus one month is the last day of February. Dividing a day count by 365 is a different, slightly wrong, definition of a year, because a leap year has 366 days: the Gregorian calendar adds February 29 every fourth year except century years not divisible by 400, so a year averages 365.2425 days, and neither 365 nor 365.25 matches calendar years and months exactly.

```
from datetime import date
from dateutil.relativedelta import relativedelta

ref = date(2026, 10, 20)                       # explicit reference date
relativedelta(ref, date(2021, 9, 1))           # years=+5, months=+1, days=+19
(ref - date(2021, 9, 1)).days                  # 1875 days
1875 / 365, 1875 / 365.25                      # 5.137, 5.133 'years'

ref - relativedelta(years=3)                   # 2023-10-20, start of 'last 3 years'
date(2023, 1, 31) + relativedelta(months=1)    # 2023-02-28 (clamped)
date(2024, 1, 31) + relativedelta(months=1)    # 2024-02-29 (leap year)
date(2024, 2, 29) + relativedelta(years=1)     # 2025-02-28
```
*Outputs from running this with python-dateutil 2.9.0. Tenure at Gamma (D) as of the reference date is 5 years, 1 month and 19 days, about 61.6 months; the course's count of 62 months for D counts October 2026 as a whole worked month.*

> **warn:** Derived numbers go stale. *Years of experience* computed at index time is wrong a month later for everyone with a current role. Store intervals with open ends and compute tenure at query time against the query's reference date, or recompute on a schedule and record the as-of date. Lesson 8 shows both designs in a database and a search engine.

> **key:** Let the LLM do language: extract date strings and turn query phrases into structured fields. Let code do time: normalize against an explicit reference date, merge, clip and compare. The result is exact, testable and the same on every run.

**Quiz:** Your query parser receives *candidates with 3+ years at their current company*. Which output should the LLM produce?
A. `{"min_years": 3}` with the filter applied to total experience
B. `{"current_role_min_tenure": "P3Y"}`, leaving the date math to the engine
C. A list of matching candidate IDs it reasoned out from the resumes
D. `{"start_before": "2023-10-20"}` computed from its own idea of today

*Answer:* B. `{"current_role_min_tenure": "P3Y"}`, leaving the date math to the engine. The model's job is to capture meaning as structure: tenure in the current role, at least three years, as an ISO 8601 duration. The engine then finds roles containing the reference date and checks their length. Option D bakes in a date the model guessed; option A loses the current-company scope.

**Quiz:** Why does `date(2023, 1, 31) + relativedelta(months=1)` return 2023-02-28 instead of raising an error or returning March 3?
A. relativedelta clamps to the last valid day: adding months never crosses a month boundary
B. It adds 28 days
C. It converts the date to a timestamp and adds 30 days
D. February 29 is skipped in non-leap years by adding 29 days

*Answer:* A. relativedelta clamps to the last valid day: adding months never crosses a month boundary. The dateutil docs state that adding a month never crosses the month boundary, so day 31 is clamped to the last day of February. That is the calendar-month semantics you want for *Sep 2021 plus 3 years* style questions.

## Lesson 8: Storing intervals and answering tenure filters at scale

The filter *currently at Gamma, with at least 3 years there, as of 2026-10-20* is easy for one resume. For millions of profiles per query, the interval engine has to live where the data lives: in a database or a search index, with an index that avoids reading every role. This lesson stores the toy in PostgreSQL range types and in an Elasticsearch `date_range` field, then deals with the number that goes stale fastest, total tenure for someone whose current job is still running.

PostgreSQL has built-in **range types**. A `daterange` is a set of dates with a lower and an upper bound, and for discrete types like dates the canonical form is `[)`: lower bound included, upper excluded, which is lesson 4's half-open interval. Omitting a bound makes the range unbounded on that side, which is how Present is stored; `upper_inf` tests for it. `@>` means *contains* and `&&` means *overlaps*. `range_agg` aggregates ranges into a **multirange**, an ordered list of ranges that neither overlap nor touch: the union, computed by the database. A GiST index on the range column (GiST, the Generalized Search Tree, is a balanced tree that serves as a template for many indexing schemes) accelerates `=`, `&&`, `<@`, `@>`, `<<`, `>>`, `-|-`, `&<` and `&>`.

```
CREATE TABLE roles (person int, role text, company text, ml boolean,
                    during daterange);        -- half-open [start, end)
INSERT INTO roles VALUES
 (1, 'A', 'Acme',  false, '[2015-06-01,2018-04-01)'),
 (1, 'B', 'Univ',  false, '[2017-01-01,2018-01-01)'),
 (1, 'C', 'Beta',  true,  '[2018-09-01,2022-01-01)'),
 (1, 'D', 'Gamma', true,  '[2021-09-01,)'),   -- Present: no upper bound
 (1, 'E', 'Delta', true,  '[2024-03-01,)');
CREATE INDEX roles_during ON roles USING gist (during);

SELECT role, company, during, upper_inf(during) AS open
FROM roles WHERE during @> DATE '2026-10-20';
--  D | Gamma | [2021-09-01,) | t
--  E | Delta | [2024-03-01,) | t

SELECT range_agg(during) FROM roles WHERE person = 1;
--  {[2015-06-01,2018-04-01),[2018-09-01,)}
```
*Run on PostgreSQL 17 with the output shown as comments. Ends are the first day after the last month worked, so A (Jun 2015 to Mar 2018) ends at 2018-04-01.*

```
-- months as of Oct 2026: cap the open end at 2026-11-01, then sum
SELECT b, (extract(year FROM upper(b)) * 12 + extract(month FROM upper(b)))
        - (extract(year FROM lower(b)) * 12 + extract(month FROM lower(b))) AS months
FROM (SELECT unnest(range_agg(during)
             * datemultirange(daterange(NULL, '2026-11-01'))) AS b
      FROM roles WHERE person = 1) t;
--  [2015-06-01,2018-04-01) |  34
--  [2018-09-01,2026-11-01) |  98

-- ML months since 2019: the window is one more multirange intersection
--  (same query with AND ml and daterange('2019-01-01', '2026-11-01'))  94

-- currently at Gamma for at least 3 years, as of 2026-10-20
SELECT person, role, lower(during) FROM roles
WHERE company = 'Gamma'
  AND during @> daterange('2023-10-20', '2026-10-20', '[]');
--  1 | D | 2021-09-01
```
*Same database. Intersecting the multirange with a window is lesson 5's clipping, and the totals match lessons 1 and 5: 34 + 98 = 132 months, 94 ML months since 2019.*

The last query uses one containment test for two conditions: the role must contain the whole closed range from 2023-10-20 to 2026-10-20, so it started on or before the first date and has not ended by the second. On a synthetic table of 400,000 roles with a GiST index, PostgreSQL chose a bitmap index scan (find matching rows in the index, then fetch only their pages) for a one-month overlap window (58,490 matching rows) but a parallel sequential scan (several workers read every row) for *current as of 2026-10-20* (115,611 rows, 29% of the table). An index pays off for selective predicates; a current-role test alone is not one, so combine it with company, title or other filters.

In **Elasticsearch**, a `date_range` field stores a role's interval; dates are parsed to milliseconds since the epoch. A query on a range field takes a `relation`: `intersects` (default), `contains` (the stored range contains the query range) or `within`. Put roles in a `nested` field: without it, arrays of objects are flattened, and a query could match the company of one role with the dates of another. Two warnings. Indexed values may not contain `now` date math, so leave out the upper bound for Present, which then takes the type's default, its maximum value. The *LLM query parsing* course has the parser emit relative math such as `now-3y` so cached parses stay valid, and covers rounding; keep that, but have the engine replace `now` with the request's reference date (`2026-10-20||-3y`) before sending, so a replayed or tested query gives the same answer.

```
PUT profiles
{ "mappings": { "properties": {
    "roles": { "type": "nested", "properties": {
      "company": { "type": "keyword" },
      "during":  { "type": "date_range", "format": "yyyy-MM-dd" } } } } } }

PUT profiles/_doc/1
{ "roles": [ { "company": "Beta",  "during": { "gte": "2018-09-01", "lt": "2022-01-01" } },
             { "company": "Gamma", "during": { "gte": "2021-09-01" } } ] }

GET profiles/_search
{ "query": { "nested": { "path": "roles", "query": { "bool": { "filter": [
    { "term":  { "roles.company": "Gamma" } },
    { "range": { "roles.during": { "gte": "2026-10-20||-3y", "lte": "2026-10-20",
                                   "relation": "contains" } } } ] } } } } }
```
*This mapping was not run. Field types and parameters follow the Elasticsearch docs; contains with gte and lte is the same two-condition test as the PostgreSQL query.*

**Index time or query time?** Totals for profiles with an open-ended role grow every month. Storing *years of experience* as a number means it is stale from the next month on: the toy indexed in Sep 2026 stores 131 months, one short in October, and a year-old index is 12 months short. Recomputing nightly with a recorded as-of date works. Exact answers at any reference date need only two stored values: the closed part $C$ (months in blocks that have ended, 34 for the toy) and the start $o$ of the open block (Sep 2018).

$$
\text{total}(\text{ref}) = C + (\text{ref} - o + 1) = (\text{ref} + 1) - v, \qquad v = o - C
$$
*With months as integers, $v$ is a virtual start: when the career would have begun with no gaps. A filter total of at least N months becomes $v \le \text{ref} + 1 - N$, a plain range filter on one stored value.*

**Animation: One stored date answers min-years filters at any date**
1. The toy's merged union (generous), months since Jan 2015: a closed block of 34 months and an open block from Sep 2018 (month 44) to the reference month.
2. Slide the closed block right until it touches the open one. Nothing about the total changes, but now the career is one block starting at month 10, Nov 2015: the virtual start v.
3. At reference month 141 (Oct 2026) the total is 142 - 10 = 132, matching the sweep. A filter for 11+ years (132 months) is v <= 142 - 132 = 10: match.
4. Stored as a plain number in Sep 2026, the total would read 131 and fail that filter in October. The virtual start never changes while the role stays open; only the query's ref moves.

**Without range types**, store integer months with a NULL end for Present and resolve it in the query, as below in SQLite with window functions (aggregates like `max` or `sum` computed over a window of related rows for each row, here all earlier rows, without collapsing the rows; this is a gaps-and-islands query: a new island starts whenever a role begins after every earlier role has ended). Watch the date functions too: SQLite's docs note there is no consensus on resolving a month shift that lands past the end of a month. Its default (`ceiling`) turns 2023-01-31 plus one month into March 3, while `floor`, like dateutil's relativedelta, gives February 28.

```
CREATE TABLE roles(person INT, role TEXT, s INT, e INT);  -- months, e exclusive
INSERT INTO roles VALUES (1,'A',5,39),(1,'B',24,36),(1,'C',44,84),
                         (1,'D',80,NULL),(1,'E',110,NULL);       -- NULL = Present
WITH r AS (SELECT person, s, coalesce(e, 141 + 1) AS e FROM roles), -- ref Oct 2026
m AS (SELECT *, max(e) OVER (PARTITION BY person ORDER BY s, e
        ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS prev_end FROM r),
g AS (SELECT *, sum(CASE WHEN prev_end >= s THEN 0 ELSE 1 END)
        OVER (PARTITION BY person ORDER BY s, e) AS island FROM m)
SELECT island, min(s), max(e), max(e) - min(s) AS months FROM g
GROUP BY person, island;
-- 1 | 5  | 39  | 34
-- 2 | 44 | 142 | 98
SELECT date('2023-01-31', '+1 month'), date('2023-01-31', '+1 month', 'floor');
-- 2023-03-03 | 2023-02-28
```
*Run on SQLite 3.51 with the output shown as comments: the same 34 and 98 months as the sweep.*

However the union is computed, **test it against the reference implementation**. Property-based testing generates many random inputs and checks a property that must always hold; the Hypothesis library does this for Python, choosing inputs including edge cases. Here the property is that the database union equals lesson 4's sweep, checked with a plain seeded random loop.

```
import random, subprocess
def merge(roles):                       # lesson 4's sweep on half-open months
    out = []
    for s, e in sorted(roles):
        if out and s <= out[-1][1]: out[-1][1] = max(out[-1][1], e)
        else: out.append([s, e])
    return [tuple(b) for b in out]
rng = random.Random(7)
cases = {p: [(s, s + rng.randint(1, 60)) for s in
             (rng.randint(0, 300) for _ in range(rng.randint(1, 6)))]
         for p in range(1000)}
# insert every case as daterange rows, run range_agg grouped by person through
# psql, parse the blocks back to month indices into db[p] ...
bad = [p for p in cases if merge(cases[p]) != db[p]]
print(len(cases), 'random role sets,', len(bad), 'mismatches')
# 1000 random role sets, 0 mismatches   (3,453 roles in total)
```
*Abridged: the psql round trip is elided. Ranges that merely touch are merged by both, so meets counts as continuous, as in lesson 4. Output from the full script.*

> **key:** Store intervals, not derived numbers: open ends for Present, a range type or range field with an index for containment and overlap, and the union either computed in the query or packed into a virtual start. Every query passes its reference date explicitly.

**Quiz:** Which PostgreSQL filter finds people currently at Gamma with at least 3 years there, as of 2026-10-20?
A. `company = 'Gamma' AND during && daterange('2023-10-20', '2026-10-20')`
B. `company = 'Gamma' AND during @> DATE '2026-10-20'`
C. `company = 'Gamma' AND upper_inf(during) AND lower(during) <= now() - interval '3 years'`
D. `company = 'Gamma' AND during @> daterange('2023-10-20', '2026-10-20', '[]')`

*Answer:* D. `company = 'Gamma' AND during @> daterange('2023-10-20', '2026-10-20', '[]')`. Containing the whole range means starting by 2023-10-20 and not ending before 2026-10-20. Overlap (&&) accepts a role that ended in 2024. The bare @> drops the 3-year condition. The third reads the database clock instead of the query's reference date and misses current roles that have a known future end date.

**Quiz:** A profile with an open role has closed part C = 50 months and open block start o = month 100 (integer months). What is stored, and does it pass *at least 120 months* at reference month 170?
A. v = 150; 170 + 1 - 150 = 21 months, no
B. v = 50; total is 171 - 50 = 121 months, yes
C. v = 100; total is 70 + 50 = 120 months, yes
D. Nothing can be stored; the open block must be rescanned per query

*Answer:* B. v = 50; total is 171 - 50 = 121 months, yes. v = o - C = 100 - 50 = 50. Total at ref 170 is (170 + 1) - 50 = 121, which is C plus the 71 open months from 100 to 170 inclusive. The filter is v <= 171 - 120 = 51, and 50 passes.

## Sources

- [Allen (1983), Maintaining Knowledge about Temporal Intervals, CACM 26(11)](https://cse.unl.edu/~choueiry/Documents/Allen-CACM1983.pdf)
- [ISO 8601: reduced precision, durations and intervals (overview)](https://en.wikipedia.org/wiki/ISO_8601)
- [TimeML 1.2.1 specification (TIMEX3, TLINK)](https://timeml.github.io/site/publications/timeMLdocs/timeml_1.2.1.html)
- [HeidelTime temporal tagger (source and rule resources)](https://github.com/HeidelTime/heideltime)
- [Stanford CoreNLP SUTime source (SUTime.java, alt_value)](https://github.com/stanfordnlp/CoreNLP/blob/main/src/edu/stanford/nlp/time/SUTime.java)
- [Chen et al. (2021), A Dataset for Answering Time-Sensitive Questions (TimeQA)](https://arxiv.org/abs/2108.06314)
- [Fatemi et al. (2024), Test of Time: A Benchmark for Evaluating LLMs on Temporal Reasoning](https://arxiv.org/abs/2406.09170)
- [dateutil relativedelta documentation](https://dateutil.readthedocs.io/en/stable/relativedelta.html)
- [Python datetime documentation](https://docs.python.org/3/library/datetime.html)
- [dateparser documentation: settings for incomplete dates](https://dateparser.readthedocs.io/en/latest/settings.html)
- [dateutil parser documentation](https://dateutil.readthedocs.io/en/stable/parser.html)
- [Duckling (Facebook), parsing text into structured data](https://github.com/facebook/duckling)
- [UzZaman et al. (2013), SemEval-2013 Task 1: TempEval-3](https://aclanthology.org/S13-2001/)
- [PostgreSQL documentation: range types](https://www.postgresql.org/docs/current/rangetypes.html)
- [PostgreSQL documentation: range and multirange functions](https://www.postgresql.org/docs/current/functions-range.html)
- [Elasticsearch reference: range field types](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/range)
- [Elasticsearch reference: range query](https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-range-query)
- [Elasticsearch reference: date math (common options)](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/common-options)
- [Elasticsearch reference: nested field type](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/nested)
- [SQLite date and time functions](https://www.sqlite.org/lang_datefunc.html)
- [PostgreSQL documentation: GiST indexes](https://www.postgresql.org/docs/current/gist.html)
- [Hypothesis: property-based testing for Python](https://hypothesis.readthedocs.io/en/latest/)
- [PostgreSQL documentation: aggregate functions (range_agg)](https://www.postgresql.org/docs/current/functions-aggregate.html)
