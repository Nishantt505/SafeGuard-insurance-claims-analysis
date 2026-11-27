# SafeGuard Insurance Group: Claims Intelligence Analysis

End-to-end analysis of an insurance claims case study: data cleaning and merging, eight operational business questions, and five statistical hypothesis tests, all in Python (pandas, matplotlib, scipy).

## Business problem

SafeGuard Insurance Group offers auto, home and personal liability cover and groups customers into Platinum, Gold and Silver tiers. Internal audits raised several red flags: a rising average claim amount compared with the 2016-17 baseline of $10,000, possible fraud slipping through manual review, injury claims with no police report, and inconsistent customer data. This project cleans the two source extracts, answers the operations team's questions, and tests the business's long-held assumptions statistically.


## Data

Two CSV extracts (claims system and CRM). The raw files are **not included** in this repository because they contain personal-style fields (phone numbers, dates of birth). To re-run the notebook, place them in a `Data/` folder.

| File | Rows | Columns |
|---|---|---|
| `claims.csv` | 1,100 | claim_id, customer_id, incident_cause, claim_date, claim_area, police_report, claim_type, claim_amount, total_policy_claims, fraudulent |
| `cust_demographics.csv` | 1,085 | CUST_ID, gender, DateOfBirth, State, Contact, Segment |

Claim dates run from 1 Jan 2017 to 30 Oct 2018 (22 months).

## Phase A: data engineering and quality checks

| Issue found | Decision |
|---|---|
| `claim_amount` stored as text with a `$` sign | Symbol removed, converted to numeric |
| `claim_date` and `DateOfBirth` stored as text | Converted to datetime |
| Two-digit birth years: 246 dates of birth parsed into the future (up to 2068) | Shifted back by 100 years (final range 1960 to 1999) |
| 65 missing `claim_amount` | Filled with the median of the same `claim_type` (Injury only 11, Material and injury 11, Material only 43 missing). Mean moved from $12,468 to $12,370, so the distribution is preserved |
| 10 missing `total_policy_claims` | Filled with the mode (1) |
| Duplicate customer IDs in the CRM | Checked: all 1,085 IDs are unique, so nothing needed removing |
| 15 claims with no matching customer in the CRM | Dropped by the inner merge (1,100 to 1,085 rows) |

Derived features:

- `age`: whole years as of 1 Oct 2018
- `age_category`: 18-30, 31-45, 46-60
- `injury_no_police_strict`: injury claim with police report = No (147 claims)
- `injury_no_police_broad`: injury claim with police report = No or Unknown (297 claims)

Final dataset: 1,085 rows x 19 columns, no missing values, `claim_id` unique.

## Phase B: operational insights

1. **Segment vs claim amount:** average claim is $11,892 (Silver), $12,774 (Gold) and $12,410 (Platinum), so higher tiers do not clearly claim more.
2. **Exposure before the Q3 2018 cut-off:** total claim amount by incident cause for claims filed on or before 11 Sep 2018 (at least 20 days before 1 Oct 2018); see chart.
3. **Adults in TX, DE and AK with driver-related claims:** 35 unique claimants (36 claims).
4. **Gender x segment share of total claim value:** males account for 52.4% and females 47.6%; the largest single group is Male Gold (20.1%).
5. **Driver-related claims by gender:** males filed about 28% more (284 vs 222) with almost the same average claim (about 1% lower). Driver-related claims are 51.1% of male claims but 42.0% of female claims.
6. **Fraud by age group:** 247 of 1,085 claims (22.8%) are flagged. The 46-60 group has the highest fraud rate (24.8%, versus 22.2% for 18-30 and 21.5% for 31-45).
7. **Monthly claims:** no meaningful trend. January to October totals were $6.04M in 2017 and $6.09M in 2018 (+0.86%), and no consistent seasonal pattern.
8. **Fraud vs non-fraud average claim:** $12,931 vs $12,204 overall, but the pattern is not consistent. Fraudulent claims are about 24% higher for males and about 11% lower for females; by age they are 57% higher in 31-45 and lower in 18-30 and 46-60.

## Phase C: hypothesis tests (5% significance level)

| # | Question | Test | Result | Conclusion |
|---|---|---|---|---|
| 1 | Do male and female claim amounts differ? | Welch t-test (Mann-Whitney check) | p = 0.491 (0.669) | No significant difference |
| 2 | Is customer segment related to age category? | Chi-square test of independence | chi2 = 2.26, df = 4, p = 0.688 | No association |
| 3 | Are claims above the $10,000 baseline? | One-sample t-test, one-tailed (Wilcoxon check) | mean $12,370, t = 5.70, p < 0.001 | Significantly higher (about 24% above baseline) |
| 4 | Do claim amounts differ by age group? | One-way ANOVA (Kruskal-Wallis check) | F = 2.91, p = 0.055 (0.175) | Not significant at 5%; borderline result comes from fraud-flagged claims (non-fraud only: p = 0.999) |
| 5 | Is claim frequency related to claim amount? | Pearson and Spearman correlation | r = -0.016 (p = 0.610), rho = 0.011 (p = 0.720) | No relationship |

## Selected charts

![Average claim by segment](Outputs/avg_claim_by_segment.png)
![Claim share by gender and segment](Outputs/claim_share_gender_segment.png)
![Fraud by age group](Outputs/fraud_by_age_group.png)
![Monthly claims trend](Outputs/monthly_claims_trend.png)
![Fraud vs non-fraud average claim](Outputs/fraud_vs_nonfraud_avg.png)

## Repository structure

```
.
├── NoteBooks/
│   └── safeguard_analysis.ipynb   # full analysis
├── Outputs/                       # saved charts
├── Data/                          # place the two CSV files here (not tracked)
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook NoteBooks/safeguard_analysis.ipynb
```

## Assumptions and limitations

- Age is calculated as of 1 Oct 2018 and the adult filter uses 18 or older; every customer is already 18 or older.
- "Driver-related" means the causes Driver error and Other driver error.
- Imputed claim amounts (65) use the claim-type median and may slightly understate variation.
- Statistical tests are run at claim level (1,085 claims from 1,078 customers), except the segment vs age test, which uses one row per customer.
- Phase B comparisons are descriptive; significance is tested only in Phase C.

## Author

Nishant Singh Kushwah
