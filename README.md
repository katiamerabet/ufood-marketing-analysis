# UFood — Customer Segmentation & Marketing Campaign Analysis

A Python data analytics portfolio project exploring **customer behavior, spending patterns, sales channels and marketing campaign engagement** to propose more effective targeting strategies.

**Author:** Katia Merabet  
**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Business problem

UFood's case study asks how a retail food company can improve customer engagement and make better use of its marketing budget. This project uses customer-level sample data to identify promising segments and translate exploratory data analysis into actionable marketing recommendations.

## Project highlights

| Metric | Result |
| :--- | ---: |
| Original customer records | 2,205 |
| Exact duplicate copies removed | 184 |
| Records used in analysis | 2,021 |
| Customers accepting at least one observed campaign | 27.9% |
| Latest campaign acceptance rate | 15.4% |

## Key findings

- **Core audience:** customers aged 31–70 comprise 92.6% of the customer base.
- **Growth opportunities:** customers aged 23–30 and 71–80 are small segments but have the highest historical campaign acceptance (38.2% and 42.6%) and average recorded spending (781 and 906 dataset units, respectively).
- **Purchasing channels:** physical stores lead across all age groups, with 11,737 purchases in the cleaned sample.
- **Income and spending:** the Pearson correlation is 0.82; high-income customers are more responsive historically than low-income customers.
- **Campaign targeting:** customers who accepted a previous campaign responded to the latest campaign at 40.8% versus 8.6% for customers who had not accepted a previous campaign.

![Age segmentation: customer share, campaign acceptance and spending](figures/age_segments.png)

### Behavioral segmentation

Customers were assigned to four mutually exclusive, rule-based segments using recency, purchase frequency and recorded spending.

| Segment | Customers | Suggested campaign |
| :--- | ---: | :--- |
| Engaged high-value | 488 | Loyalty rewards and exclusive offers |
| High-spend, less recent | 518 | Win-back campaigns and targeted reminders |
| Low-frequency | 951 | Next-purchase incentives and bundles |
| Other active/mixed | 64 | Test relevant product promotions |

![Behavioral customer segments and latest campaign response](figures/behavioral_segments.png)

## Methodology

1. Inspect and clean the dataset, keeping one copy of each exact duplicate record.
2. Engineer readable customer categories, age bands, income groups and campaign engagement measures.
3. Explore correlations and compare customer spending, sales channels and product preferences.
4. Analyze campaign acceptance by age, income and household composition.
5. Compare previous campaign history with the latest response.
6. Build transparent behavior-based segments and propose marketing tests.

The analysis is descriptive, not a causal study. Recommendations should be validated with A/B testing, incremental revenue, retention and campaign cost/ROI measures.

## Repository structure

```text
ufood-marketing-analysis/
├── README.md
├── ufood_analysis.ipynb
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
└── figures/
    ├── age_segments.png
    ├── age_total_spending.png
    ├── behavioral_segments.png
    ├── correlations.png
    ├── income_household.png
    ├── income_spending.png
    ├── latest_campaign.png
    ├── product_preferences.png
    └── sales_channels.png
```

## Run locally

The notebook includes executed outputs so the analysis can be viewed directly on GitHub.

1. Clone or download the repository.
2. Place the original `u_food_marketing.csv` file in the `data/` directory.
3. Create a Python environment (Python 3.12 recommended; the analysis was tested with Python 3.12).

```bash
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open [ufood_analysis.ipynb](ufood_analysis.ipynb) and run all cells from top to bottom.

## Data & limitations

This project uses the supplied UFood marketing case-study CSV. The source URL and redistribution license were not provided, so the raw dataset is not included in this repository. See [data/README.md](data/README.md) for local setup.

The dataset contains no unique customer ID, so removing exact duplicate records is an assumption. `MntTotal` excludes gold spending in the supplied file; all reported total/average recorded spending uses that field. Monetary units are unspecified. Historical campaign acceptance includes all six observed campaigns, whereas prior campaign history excludes the latest response to avoid outcome leakage. Small segments have greater uncertainty, and observed associations do not establish causality.
