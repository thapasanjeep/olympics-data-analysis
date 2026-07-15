# Olympic Athletes Data Analysis

Exploratory data analysis of **271,116 Olympic athlete records** spanning 120 years of the modern
Games, joined to national-committee reference data — using pandas, NumPy, Matplotlib and Seaborn.

**[View the analysis →](olympics_data_analysis.ipynb)** (charts render directly on GitHub)

## What this analyses

Who competes at the Olympics, how has participation changed, and what characterises medallists?

| Step | What I did |
|---|---|
| Joining | Left-joined athlete records to NOC region reference data |
| Data quality | Standardised column naming; profiled nulls across every field before analysing |
| Participation | Analysed by country, age and gender using groupby aggregation |
| Gender | Tracked the growth of female participation across successive Games |
| Medals | Analysed 39,783 medal outcomes, golds by country, and medallists over 50 |
| Physical attributes | Examined height/weight relationships among medallists |

## Key findings

- **The USA leads overall participation** by a wide margin — counts track team size and history,
  not just success.
- **Athletes cluster in their early-to-mid twenties**, with a long right tail: medallists over 50
  concentrate in low-physical-load sports (shooting, sailing, equestrian, art competitions, archery).
- **Female participation has grown dramatically**, from near-absent in early Games to approaching
  parity — the clearest trend in the data.
- **Height and weight correlate strongly** among medallists, clustering by sport-specific body type.

## Data quality notes

Nulls were profiled before analysis rather than after:

- `Age`, `Height`, `Weight` — incomplete, especially for earlier Games. Rows were **filtered**
  where the field was required (e.g. `np.isfinite` on `Age`) rather than imputed, to avoid
  inventing values.
- `Medal` — null for most rows **by design**: most athletes don't medal. Expected, not a defect —
  but it matters, since `value_counts()` excludes nulls.
- `Region` — a small number of NOCs don't resolve after the join.

## Caveats

- Counts are of **athlete-event entries, not unique athletes** — competing in several events means
  several rows. Team events award a medal per team member, so totals differ from published country
  medal tables.
- Descriptive findings, not causal claims.

## Running it

```bash
git clone https://github.com/thapasanjeep/olympics-data-analysis.git
cd olympics-data-analysis
pip install -r requirements.txt
# download athlete_events.csv first - see data/README.md
jupyter notebook olympics_data_analysis.ipynb
```

## Stack

Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter
