# Marketing Funnel & Conversion Analysis: Bank Telemarketing

An end-to-end analysis of **41,176 phone contacts** from a Portuguese bank's term-deposit campaigns (May 2008 to Nov 2010). The goals: measure the conversion funnel, find where prospects drop off, compare channels, campaigns and time periods, and recommend ways to raise conversions.

**[View the interactive dashboard →](https://YOUR-USERNAME.github.io/bank-marketing-funnel/)**

![Dashboard overview](images/dashboard_overview.png)

## Business questions

1. What share of contacts become leads, and what share of leads become customers?
2. At which funnel stage are most prospects lost?
3. Which channel, call strategy and timing convert best?
4. Which customer segments should the bank prioritise?

## Funnel definition

The dataset has no web traffic, so the funnel stages are mapped onto the phone calls:

| Stage | Marketing equivalent | Definition | Count | % of reach |
|---|---|---|---:|---:|
| Reach | Traffic | Every contact | 41,176 | 100% |
| Lead | Engaged prospect | Call of 60 seconds or more | 36,997 | 89.9% |
| Qualified | Interested prospect | Call of 3 minutes or more | 20,597 | 50.0% |
| Customer | Conversion | Subscribed to a term deposit | 4,639 | 11.3% |

![Funnel](images/funnel.png)

## Key findings

- **Overall conversion is 11.3%.** It takes about 23 calls to win one customer.
- **The biggest leak is Lead → Qualified.** 16,400 engaged prospects (44%) end the call before the 3-minute mark.
- **Extra calls stop paying off after the 3rd.** Calls beyond the 3rd are 26.5% of all dialling effort but produce only 12% of customers.
- **Past converters convert at 65%**, six times the average, yet they are only 3.3% of contacts.
- **Mobile beats landline in every year.** After adjusting for timing and segment, mobile has about 27% better odds. The raw gap (14.7% vs 5.2%) is inflated because most landline calls were made in 2008, the weakest year.
- **Big call blitzes convert poorly.** May held 33% of all contacts but converted at 6.4%. Monthly volume and conversion are inversely related (Spearman r = −0.67).
- **Students (31.4%), retirees (25.3%) and over-65s (47.3%) convert best.** Blue-collar workers convert worst (6.9%) but are the second-largest group called.
- **Housing and personal loans make no significant difference** to conversion (p > 0.05).

![Conversion by number of calls](images/calls_per_prospect.png)
![Monthly trend](images/monthly_trend.png)
![Segments](images/segments.png)

## Recommendations

| # | Action | Evidence |
|---|---|---|
| 1 | Cap calls at 3 per prospect per campaign | 26.5% of calls produce 12% of customers |
| 2 | Call past converters and past responders first | 65.1% conversion vs 11.3% average |
| 3 | Replace big blitzes with steady monthly campaigns | May: 33% of volume at 6.4% |
| 4 | Make mobile the default channel | +27% odds after controls |
| 5 | Re-weight call lists toward high-converting segments | Students 31.4% vs blue-collar 6.9% |
| 6 | Coach agents on the first 3 minutes of the call | 16,400 leads lost before 3 minutes |
| 7 | Review the funnel monthly | Makes leaks visible early |

## Method

1. **Cleaning:** removed 12 duplicate rows, kept `unknown` as its own category, recoded `pdays = 999` as "never contacted", and inferred the year from row order (the file is in date order).
2. **Funnel metrics:** reach → lead, lead → qualified, qualified → customer, plus drop-off counts at each stage.
3. **Comparisons:** by channel, number of calls, previous outcome, month, weekday, year and customer segment.
4. **Statistics:** chi-square tests for every comparison. A logistic regression checks the channel effect while controlling for timing and segment.

**Limitations:** this is observational data, so the results are associations, not proven causes. Year-over-year gains coincide with falling interest rates and smaller campaigns. Call duration is known only after a call ends, so it describes engagement and is not used to predict conversion.

## Repository structure

```
bank-marketing-funnel/
├── data/
│   ├── raw/bank-additional-full.csv          original dataset
│   └── processed/bank_marketing_cleaned.csv  cleaned data with derived fields
├── notebooks/Marketing_Funnel_Analysis.ipynb full analysis, step by step
├── docs/index.html                           interactive dashboard (GitHub Pages)
├── images/                                   charts used in this README
├── requirements.txt
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook Marketing_Funnel_Analysis.ipynb
```

To view the dashboard locally, open `docs/index.html` in any browser.

## Tools

Python (pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn) in Jupyter, an HTML/SVG dashboard, and GitHub Pages.

## Data source

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306. Licensed under CC BY 4.0.
