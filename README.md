# Website A/B Test: Did the New Homepage Get More Clicks?

![CTR by group](images/ctr_by_group.png)

A complete A/B test analysis of a music app's homepage redesign. It covers data quality checks, turning the action log into one row per visitor, two hypothesis tests and a confidence interval for the lift.

## Result

| Group | Visitors | Clicks | Click-through rate |
|---|---:|---:|---:|
| Control (current page) | 3,332 | 932 | 28.0% |
| Experiment (new page) | 2,996 | 928 | **31.0%** |

- The new page lifted click-through by **+3.0 percentage points** (about +11% relative). The 95% CI is +0.75 to +5.25 points.
- **Two-proportion z-test:** z = 2.62, one-sided **p = 0.004**. Reject H₀ at α = 0.05.
- A binomial "expected clicks" test gives p = 0.0001. That test treats the control rate as known exactly, so it overstates the evidence. The notebook explains why the z-test is the better choice.

**Recommendation:** the new homepage is a likely improvement. Before rolling it out, confirm that the extra clicks turn into sign-ups or listening time, since the lower end of the confidence interval is small.

## Data

`homepage_actions.csv` has 8,188 actions (6,328 views and 1,860 clicks) from 24 Sep 2016 to 18 Jan 2017. Checks found:
- no duplicate views;
- no clicks without a view;
- no visitors in both groups.

## Repository

```
├── index.ipynb           # Full analysis
├── homepage_actions.csv  # Raw action log
├── images/               # Chart used above
└── requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

*Originally a Flatiron School / Moringa School data science lab, completed and written up as a standalone analysis.*
