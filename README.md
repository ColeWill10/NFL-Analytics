# NFL 2026 Season Analytics: A Live Pipeline and a Research Question

An automated Databricks pipeline that has tracked the 2026 NFL season since September, plus ten years of play-by-play data used to answer one question: **did defenses make the right call going lighter?**

**What I found**
- **Going lighter was roughly a break-even choice.** Light boxes give up more on the ground every season, but teams throw against them about two-thirds of the time, and the pass savings mostly cancel it out.
- **Pre-snap information predicts pass or run 75% of the time.** That's up from 65% using only down and distance, tested on a season the model had never seen.
- **Offense is much easier to forecast than defense.** Blending in last season beat current-season numbers alone in 6 of 8 seasons.

**Built with** Python (pandas, NumPy, scikit-learn), SQL, Databricks (Unity Catalog, Jobs, AI/BI dashboards, Genie), and GitHub. I used Claude Code as an AI coding assistant.

*EPA (expected points added) measures how much each play helped or hurt a team's chances of scoring. It's the main stat used here.*

## How it works

```mermaid
flowchart LR
    A[nflverse data] -->|01_ingest_raw| B[(Raw tables)]
    B -->|02_explore| C[(Analytics tables)]
    B -->|04_pass_run_model| M[Pass/run model]
    M --> C
    C --> D[Dashboard + Genie]
    B --> V[03_validate]
    C --> V
```

1. **[`01_ingest_raw`](Notebooks/01_ingest_raw.ipynb)** loads 10 nflverse datasets, covering 2016–2026.
2. **[`02_explore`](Notebooks/02_explore.ipynb)** builds the weekly rankings, forecasts, and research tables.
3. **[`03_validate`](Notebooks/03_validate.ipynb)** runs 33 checks that rebuild key numbers from the raw data, compare them to the dashboard tables, and make sure the data is current. An AI agent (Llama 3.3 70B, hosted on Databricks) looks into any failure. It can only read data, and it has to give evidence for anything it flags.
4. **[`04_pass_run_model`](Notebooks/04_pass_run_model.ipynb)** trains and tests the pass/run model.

A Databricks job runs the weekly steps on a schedule. A Genie space answers plain-English questions about the tables.

---

## Part 1: The 2026 season

![2026 team efficiency through Week 15](Efficiency.png)

**Top 5 through Week 15**

| Rank | Overall | Offense | Defense |
|---|---|---|---|
| 1 | 49ers | 49ers | Vikings |
| 2 | Jaguars | Cowboys | Jaguars |
| 3 | Chiefs | Bengals | Seahawks |
| 4 | Bears | Bills | Rams |
| 5 | Rams | Lions | Chiefs |

**Full tables:** [Overall](results/team_efficiency_2026.csv) · [Offense](results/off_rankings_2026.csv) · [Defense](results/def_rankings_2026.csv) · [Pass defense](results/def_pass_2026.csv) · [Rush defense](results/def_rush_2026.csv)

### Three rankings, three questions

| Column | Question | How it's built |
|---|---|---|
| `raw_rank` | What happened? | Plain EPA per play, every play |
| `rank` | How good are they really? | Adjusted for opponents, with garbage time counted less |
| `forecast_rank` | What should we expect next? | EPA and success rate, blended with last season |

The offense and defense tables also show a likely range for each rank (`rank_low` to `rank_high`), because one game can move a team several spots.

### Season log

What stood out during the season, and what it led to. Ranks from Week 9 on use the current version of the model.

| Week | What happened | What it led to |
|---|---|---|
| 4 | Minnesota led the league in pressure by blitzing on most dropbacks | Added blitz rate and results without the blitz |
| 4 | Denver jumped from 24th to 5th on a few games of opponent adjustment | Limited how much a few games can move a team |
| 5 | Pass interference and other penalty plays were being dropped | Switched to the standard filter that keeps them |
| 6 | Atlanta looked bad in yards allowed but was above average per play | Split defense into pass and rush rankings |
| 6 | Jacksonville fell from 4th to 13th after one shootout | Added likely ranges for each rank |
| 7 | Detroit's offense dropped from 3rd to 11th without garbage time | Counted garbage time less instead of cutting it |
| 8 | Early rankings were still noisy | Added a forecast that uses last season |
| 9 | Box counts jumped in 2023 even though teams ran just as often. The data source had changed that year | The light-box research only compares plays within the same season (Part 2) |
| 10 | Dallas lost to the 49ers 46–40 with the 6th-ranked offense and the worst defense in the league | Added an overall ranking that combines offense and defense |
| 11 | The 49ers put up 35 on Minnesota, the top-ranked defense, and Minnesota still ranked 1st afterward | A good reminder to read the likely range, not just the rank |
| 12 | Kansas City held four straight opponents to 13 points or fewer and climbed from 18th to 7th on defense since Week 8 | The forecast had seen it coming: it ranked them 14th at Week 8 and 5th by Week 11 |
| 13 | Seattle held Dallas, the 4th-ranked offense, to 10 points and took over the No. 1 defense for a week | Minnesota was back on top a week later, so the top spot was close to a tie |
| 14 | The weekly job had stopped running in mid-November without showing an error | Reset the schedule and built a validator that checks every table is current. Each run reloads the full season, so no weeks were lost |
| 15 | Dallas showed up 2nd in pressure rate but last in pass defense. Part of that was a data lag: pressure charting runs about a week behind | Only charted games count now, which puts Dallas 11th in pressure rate |
| 15 | Detroit led the league with 52 sacks, about 9 more than its pressure would normally produce | Pass rush now combines pressure and finishing, and pass defense is split into pass rush, scrambles, and coverage |
| 15 | NFC teams were 43–29 against the AFC | Compared the two by EPA in those games, and NFC offenses were better per play too (0.04 vs. 0.02) |
| 16 | nflverse rebuilt its EPA model and republished every past season | Recalculated everything here. The numbers moved, but the conclusions held |
| 16 | The republished charting files used a different date format, which broke the box-count load without stopping the job | Fixed the load and added a check that fails the job if charting data falls behind |

---

## Part 2: Did defenses make the right call going lighter?

**Mostly yes. It's close to break-even, not a mistake.**

Defenses now play with more defensive backs and fewer players near the line. A **light box** means six or fewer defenders in the box. I compared light and heavy boxes at the same down and distance, on early downs in competitive games, across about 204,000 plays.

![Light-box tradeoff by season](Light_Box.png)

| Season | Cost per run (EPA) | Saved per pass (EPA) | Pass rate vs. light box | Net per play |
|---|---|---|---|---|
| 2016 | 0.053 | 0.012 | 67% | +0.009 |
| 2017 | 0.045 | 0.031 | 68% | −0.007 |
| 2018 | 0.043 | 0.028 | 68% | −0.006 |
| 2019 | 0.053 | 0.029 | 67% | −0.002 |
| 2020 | 0.029 | 0.031 | 67% | −0.011 |
| 2021 | 0.051 | 0.005 | 67% | +0.013 |
| 2022 | 0.041 | 0.020 | 66% | +0.001 |
| 2023 | 0.027 | 0.020 | 67% | −0.004 |
| 2024 | 0.060 | 0.043 | 62% | −0.004 |
| 2025 | 0.045 | 0.003 | 61% | +0.016 |

*Negative net means the light box helped the defense. Data: [light_box_tradeoff.csv](results/light_box_tradeoff.csv)*

- **The cost is real.** Offenses gained an extra 0.03 to 0.06 EPA per run against light boxes in all ten seasons.
- **The savings are real but uneven.** Light boxes saved up to 0.04 EPA per pass, though almost nothing in 2021 and 2025.
- **It evens out because teams pass more.** The net effect stayed between −0.011 and +0.016 per play, and averaged about zero.
- **Offenses can't just run more.** Even against a light box, the average run (about −0.03 EPA) is worth less than the average pass (about +0.08). Early-down run rates have stayed near 44% for a decade.

**Why defenses can afford it:** my read is that a light box isn't as light as it looks. Teams fill it with hybrid players, like big nickels, safeties who tackle like linebackers, and linebackers who can cover. Box counts don't show who those players are, so measuring that directly is a next step.

**A trap in the data:** box counts come from NFL Next Gen Stats through 2022 and from FTN after that. The share of early-down runs against light boxes jumped from 41% in 2022 to 60% in 2024 while run rates stayed flat. That looks more like a change in how boxes are counted than a change in football, so I only compare plays within the same season.

---

## Part 3: Can you tell pass from run before the snap?

I trained a gradient boosting model on 2018–2025 (about 289,000 plays), then tested it on the 2026 season through Week 15 (about 29,000 plays), which it had never seen.

| 2026 test | Accuracy | AUC |
|---|---|---|
| Down and distance only | 64.6% | 0.711 |
| Logistic regression | 72.7% | 0.797 |
| **Gradient boosting** | **75.4%** | **0.831** |

- **It holds up across seasons.** Trained through 2024 and tested on 2025, gradient boosting got 74.9% right with a 0.825 AUC.
- **The probabilities hold up too.** Predicted and actual pass rates are 0.9 points apart on average.
- **It's right when it's sure.** It was at least 80% confident on 39% of plays, and right on 92% of those.
- **What matters most:** shotgun, down, yards to go, then the score.

**Working around missing data:** personnel and box counts for 2026 aren't published yet. A model trained with them drops to 69.7% when they're missing, so the 2026 version leaves them out. It also doesn't know the quarterback, the play-caller, or pre-snap motion.

Results: [pass_run_model_results.csv](results/pass_run_model_results.csv)

---

## How I tested the rankings

I checked each choice on 2018–2025 by using the first part of a season to predict the rest.

| Choice | Result |
|---|---|
| Blending in last season vs. using only this season's adjusted EPA | Better in 6 of 8 seasons, for both offense and defense |
| Predicting points the rest of the way | Correlation rose from 0.49 to 0.51 on offense and 0.21 to 0.23 on defense |
| Cutting garbage time completely | Worst at predicting later EPA, so it's counted less instead |
| Leaving out penalty plays | Almost no difference, so they stay in |

The gains are small but steady. Defense is hard to predict, so treat those ranks as ranges.

## Limitations

- Rankings cover offense and defense only, not special teams.
- Pressure rate and box counts depend on human charting.
- The light-box results measure each play on its own. They don't capture running to set up play-action, or a quarterback changing the play after seeing the box.
- The forecast doesn't know about injuries, trades, or new quarterbacks.

## Repository

```
Notebooks/
  01_ingest_raw        loads the raw data
  02_explore           rankings, forecasts, personnel trends, light-box research
  03_validate          checks the dashboard numbers against the raw data
  04_pass_run_model    pass/run prediction model
results/               current tables as CSVs
archive/week_09/       Week 9 tables and screenshots, from before the EPA update
Efficiency.png         team efficiency chart
Light_Box.png          light-box chart
```

## What's next

- [ ] Finish moving the transformations into dbt with tests (in progress)
- [ ] Publish an interactive Tableau dashboard (in progress)
- [ ] Review how the midseason forecast held up once the season ends
- [ ] Measure hybrid defenders directly
- [ ] Test whether light boxes cost more against elite running games

## Data

All data comes from [nflverse](https://github.com/nflverse) through [`nflreadpy`](https://github.com/nflverse/nflreadpy), including Pro Football Reference stats and FTN charting. **Charting data provided by FTN Data via nflverse.** Used here for non-commercial analysis.

*Built by Cole Williams, Industrial and Systems Engineering, University of Southern California.*
