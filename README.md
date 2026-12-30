# Ignite Hub — Website Analytics

An exploratory analysis of Google Analytics data using Python and Microsoft Power BI.

**Author:** Preethi Rajasekaran  
**Institution:** Montgomery College  
**Course:** Data Analytics Practitioner  
**Year:** 2026

## Project overview

This project investigates patterns in website traffic, user engagement and content performance using Google Analytics data provided by Ignite Hub.

The analysis was developed as the final project for the Data Analytics Practitioner course at Montgomery College.

The objectives were to understand how website content, URL structure and temporal patterns relate to audience reach and engagement, while accounting for limitations in the available data.

## Project highlights

- Consolidated five years of Google Analytics exports (2022–2026).
- Reviewed 2,945 page-year records and retained 2,353 records following data cleaning.
- Recalculated derived metrics and developed weighted engagement summaries.
- Engineered a URL nestedness variable to examine website information architecture.
- Investigated relationships among traffic, engagement and content categories.
- Developed interactive Power BI visualizations.
- Presented analytical findings and their implications for website performance.

Received recognition for **Best Overall Course Performance**.

## Data cleaning and feature engineering

The raw data were reviewed to identify irrelevant, invalid and potentially misleading observations.

Data preparation included:

- Consolidating annual Excel datasets.
- Reviewing URL paths.
- Excluding dead links, password-protected pages, test pages and invalid URLs.
- Recalculating views per active user.
- Calculating weighted engagement metrics.
- Classifying pages by content type.
- Deriving URL nestedness from page paths.
- Applying logarithmic transformations to skewed variables.

| Data preparation metric | Records |
|---|---:|
| Original dataset | 2,945 |
| Excluded records | 592 |
| Retained records | 2,353 |

## Analytical approach

The analysis examined several dimensions of website performance:

- Temporal variation in website traffic and engagement.
- Relationships between audience reach and engagement.
- Differences among content categories.
- Associations between URL nestedness and page performance.
- Unusual observations and potential sources of measurement bias.

Python was used for data preparation, exploratory analysis and feature engineering. Power BI was used for visual exploration and communication of findings.

## Selected findings

Audience reach and average engagement time exhibited a weak positive association overall, suggesting that attracting more users does not necessarily correspond to greater engagement.

The strength of this association varied across content categories.

| Content category | Pearson correlation |
|---|---:|
| All pages | 0.173 |
| Events | 0.107 |
| Programs | 0.263 |
| Other | 0.408 |

These correlations describe associations between log-transformed active users and average engagement time and do not establish causality.

Additional findings and their interpretation are presented in the notebook, dashboard and final presentation.

## Project deliverables

| Deliverable | Description |
|---|---|
| [Python notebook](analysis/ignitehub_analysis.ipynb) | Data preparation, feature engineering and exploratory analysis |
| [Rendered notebook](analysis/ignitehub_analysis.html) | HTML version of the notebook |
| [Power BI dashboard](dashboard/ignitehub_dashboard.pdf) | Exported report containing analytical visualizations |
| [Final presentation](presentation/ignitehub_presentation.pptx) | Findings, interpretation and analytical limitations |
| [Processed dataset](data/processed/ignite_hub_cleaned_data.csv) | Cleaned data prepared for visualization |

## Technical stack

- Python 3.14.7
- pandas
- NumPy
- Regular expressions
- Jupyter Notebook
- Microsoft Power BI
- Microsoft Excel
- Git

## Repository structure

```text
ignitehub-web-analytics/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   └── processed/
├── analysis/
│   ├── ignitehub_analysis.ipynb
│   └── ignitehub_analysis.html
├── dashboard/
│   └── ignitehub_dashboard.pdf
└── presentation/
    └── ignitehub_presentation.pptx
```

## Reproducing the analysis

Clone the repository:

```bash
git clone https://github.com/preethirajasekaran/ignitehub-web-analytics.git
cd ignitehub-web-analytics
```

Create and activate a Python virtual environment using your preferred environment manager.

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Open `analysis/ignitehub_analysis.ipynb` in a Jupyter-compatible notebook editor, select the configured Python environment and execute all cells.

The notebook reads the annual Excel files from `data/raw/` and exports the cleaned dataset to `data/processed/`.

The notebook was subsequently updated to use relative file paths for portability. Re-execution was verified to produce a byte-for-byte identical cleaned dataset.

The analysis was successfully re-executed using Python 3.14.7 and the package versions specified in requirements.txt

## Limitations

- Page-level active user counts cannot be summed to obtain unique website visitors.
- Engagement metrics represent aggregate behaviour rather than individual user journeys.
- Correlations do not establish causal relationships.
- Unusual traffic patterns may indicate automated activity, but bot traffic cannot