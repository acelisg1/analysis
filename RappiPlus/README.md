# RappiPlus | Should we launch the new checkout?

**Alejandro Celis · TripleTen Data Analytics capstone**  
SQL · Python · pandas · Tableau · A/B testing

[Read the four-page decision brief](RappiPlus_LinkedIn.pdf) · [Explore the notebook](RappiPlus.ipynb) · [LinkedIn post](https://www.linkedin.com/feed/update/urn:li:activity:7541617720036032512/)

**Recommendation: hold off on a full rollout.** The redesigned checkout converted at 16.29% versus 15.69% for the original. The observed gain of 0.60 percentage points was inconclusive in a two-sided test of proportions (p = 0.4161, α = 0.05). The experiment leaves both the size and direction of the true effect uncertain.

## Where to investigate

Across 120,000 events, I counted distinct users at each step.

| Event | Unique users |
| --- | ---: |
| Began checkout | 7,208 |
| Added payment details | 6,250 |
| Purchased | 6,240 |

The gap of 958 users suggests a place to investigate. These counts do not establish how many people abandoned checkout because a user can appear in one group without appearing in the previous one. I would reconstruct each session in timestamp order and audit missing or duplicate events before reporting a drop-off rate.

The A/B test used a separate experiment dataset. Its conversion rates cannot be calculated from the event totals above.

## Business context

- **Profitability.** The order analysis estimated a 30.52% margin after recorded product costs and marketing spend. Costs were unavailable for 80 orders, so this estimate may overstate profitability. It excludes other operating expenses.
- **Retention.** Across the January–May 2025 registration cohorts, week-one retention ranged from 41.20% to 42.84%. The notebook also compares weeks two and three.
- **Next experiment.** Estimate how many additional orders would cover rollout costs using contribution per order. Translate that target into a minimum worthwhile conversion gain, then set sample size and a stopping rule before testing.

## Reproduce the analysis

Use Python 3 in a virtual environment. Install the dependencies and open the notebook.

```bash
python -m pip install jupyter pandas numpy sqlalchemy psycopg2-binary statsmodels
jupyter notebook RappiPlus.ipynb
```

The notebook preserves the original Spanish code comments and selected aggregate outputs. It contains no database credentials or raw customer exports.

- Sections 1–3 load course CSVs from the source URLs in the notebook, subject to availability.
- Sections 4–5 require authorized PostgreSQL access to the course tables `events`, `users` and `user_activity`. Configure `RAPPIPLUS_DATABASE_URL` in your local environment before launching Jupyter. Keep credentials out of version control.
- To reproduce the A/B test without database access, run the imports followed by section 6. It reads the separate checkout experiment CSV.

This is an educational case study. The recommendation reflects the analysis, not a production deployment.
