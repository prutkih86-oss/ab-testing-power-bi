
# A/B Testing Analysis

**E-commerce Experiment Evaluation & Conversion Performance Analytics**

An end-to-end data analytics project focused on evaluating the effectiveness of four A/B experiments, identifying statistically significant changes in conversion performance, and exploring segment-level opportunities.

The project combines Python-based statistical analysis with an interactive Power BI dashboard built using Deneb and Vega, transforming experimental data into actionable business insights.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Deneb](https://img.shields.io/badge/Deneb-334155?style=flat-square)
![Statistics](https://img.shields.io/badge/Statistical%20Analysis-475569?style=flat-square)

## Dashboard Preview

[![A/B Testing Dashboard](docs/images/test1.png)](docs/images/test1.png)

*Interactive experiment evaluation dashboard — Test 1.*

### Additional Experiment Views

| Test 2 | Test 3 | Test 4 |
|:---:|:---:|:---:|
| [![Test 2](docs/images/test2.png)](docs/images/test2.png) | [![Test 3](docs/images/test3.png)](docs/images/test3.png) | [![Test 4](docs/images/test4.png)](docs/images/test4.png) |
| Inconclusive | Decline | Decline |

*Click any screenshot to view the full-resolution dashboard.*

## Key Business Insights

| Experiment | Average Lift | Significant Metrics | Verdict |
|---|---:|---:|---|
| Test 1 | +5.60% | 3 / 4 | Winner |
| Test 2 | +2.12% | 0 / 4 | Inconclusive |
| Test 3 | −1.41% | 1 / 4 | Decline |
| Test 4 | −3.17% | 2 / 4 | Decline |

### Test 1 — Strongest Experiment

- Highest overall average conversion lift of +5.60%.
- Three out of four conversion metrics show statistically significant improvements.
- Add payment info records a +12.54% relative conversion lift.
- New account conversion declines by 3.35%, although the result is not statistically significant.

### Test 2 — Insufficient Statistical Evidence

- Positive average conversion lift of +2.12%.
- None of the four conversion metrics reaches statistical significance.
- Positive observed performance alone does not provide sufficient evidence for a rollout decision.

### Test 3 and Test 4 — Negative Performance

- Both experiments demonstrate negative average conversion lift.
- Test 4 records the largest overall decline at −3.17%.
- Further investigation is recommended before considering implementation.

### Segment-Level Opportunities

- Ireland leads the Test 1 country ranking with a +109.06% observed lift.
- Mexico leads the Test 4 country ranking with a +68.18% observed lift, despite negative overall experiment performance.
- These differences highlight the importance of examining heterogeneous responses across audience segments.

Segment-level lift is exploratory and should not be interpreted as evidence of statistical significance.

## Business Objectives

- Evaluate the effectiveness of experimental changes.
- Compare control and variant conversion performance.
- Distinguish statistically significant results from random variation.
- Identify underperforming experiments and potential improvement opportunities.
- Explore conversion performance across geographic, device, and acquisition segments.
- Support evidence-based product and business decisions.

## Project Scope

| Component | Coverage |
|---|---|
| Source records | 800,996 |
| Source columns | 9 |
| A/B experiments | 4 |
| Experimental groups | Control and Variant |
| Event types | 19 |
| Conversion metrics | 4 |
| Segmentation dimensions | 4 |
| Statistical significance level | 5% |
| Confidence level | 95% |

## Data Sources

The project uses an e-commerce event dataset structured around Google Analytics 4-style events.

The dataset contains experiment identifiers, group assignments, dates, event counts, and audience segmentation attributes.

### Conversion Metrics

- Begin checkout
- Add shipping info
- Add payment info
- New account

### Segmentation Dimensions

- Country
- Device
- Channel
- Continent

## Data Preparation

Data preparation and statistical processing were performed in Python using Pandas, NumPy, and Statsmodels.

The analytical workflow includes:

1. Loading and inspecting the source dataset.
2. Checking missing values and categorical attributes.
3. Validating aggregate event-to-session ratios.
4. Aggregating events by experiment, group, and segment.
5. Transforming event data into a structured analytical table.
6. Calculating conversion rates and relative lift.
7. Performing statistical hypothesis testing.
8. Calculating confidence intervals.
9. Exporting analytical results for Power BI.

Reusable Python functions automate calculations across experiments, metrics, and segmentation dimensions.

## Statistical Methodology

### Conversion Rate

Conversion rate is calculated as the number of metric events divided by the number of sessions in the corresponding experimental group.

$$
CR = \frac{Events}{Sessions}
$$

### Relative Conversion Lift

Relative lift measures the percentage change in conversion rate between Variant B and Control A.

$$
Lift = \frac{CR_B - CR_A}{CR_A} \times 100\%
$$

### Hypothesis Testing

A two-sided two-proportion z-test evaluates differences in conversion rates between experimental groups.

- **Null hypothesis:** Control and variant conversion rates are equal.
- **Alternative hypothesis:** Control and variant conversion rates differ.
- **Significance level:** α = 0.05.

Results are classified as:

| Classification | Condition |
|---|---|
| Significant increase | p-value < 0.05 and positive lift |
| Significant decrease | p-value < 0.05 and negative lift |
| Not significant | p-value ≥ 0.05 |

### Confidence Intervals

Wilson score intervals are calculated at the 95% confidence level for the conversion rate of each experimental group.

### Average Experiment Lift

The dashboard summarizes experiment performance using the arithmetic mean of the relative lifts across the four conversion metrics.

This is a descriptive composite indicator rather than an independently tested statistical measure.

## Segment-Level Analysis

Segment performance is evaluated using the relative change in average conversion rates across the four conversion metrics.

$$
Segment\ Lift =
\frac{\overline{CR_B}-\overline{CR_A}}
{\overline{CR_A}}
\times 100\%
$$

This differs from the arithmetic mean of individual metric lifts.

### Segment Eligibility and Ranking

To reduce the influence of extremely small samples, the dashboard applies the following rules:

- At least 250 sessions in the control group.
- At least 250 sessions in the variant group.
- A valid, non-zero average control conversion rate.
- Ranking by observed segment lift.
- Display of up to 15 eligible segments.

The minimum sample threshold is applied before ranking.

Missing geographic values represented by `(not set)` are excluded from country rankings but retained in overall experiment calculations.

The `Undefined` acquisition channel is retained to represent unattributed traffic.

The sample threshold is a descriptive filtering rule and does not guarantee statistical significance or sufficient statistical power.

## Data Model & Architecture

The project separates statistical computation from interactive business reporting.

```text
E-commerce Event Data
          |
          v
Python / Pandas / NumPy
          |
          v
Statistical Hypothesis Testing
          |
          v
Structured Analytical CSV
          |
          v
Power BI Analytical Model
          |
          v
Deneb / Vega Dashboard
```

Python handles statistical calculations, while Power BI and Deneb provide the interactive reporting and visualization layer.

This architecture separates analytical logic from dashboard presentation.

## Dashboard Features

### Experiment Overview

Four interactive KPI cards display:

- Average conversion lift.
- Experiment verdict.
- Sample size.
- Number of statistically significant metrics.

### Results A vs B

A detailed comparison of control and variant performance includes:

- Control conversion rate.
- Variant conversion rate.
- Relative conversion lift.
- p-value.
- Statistical significance classification.

### Lift by Segment

Interactive segment analysis supports:

- Country.
- Device.
- Channel.
- Continent.
- Top 15 eligible segments.
- Control and variant sample sizes in tooltips.
- Positive and negative lift visualization.

### Key Insights

A dedicated insights section highlights important experiment results, performance differences, and segment-level observations.

### Methodology Tooltip

An integrated information tooltip explains statistical definitions, conversion lift calculations, and segment eligibility criteria.

## Interactive Visualization

The dashboard uses Deneb and Vega to implement custom visual layouts and interactive controls within Power BI.

Key implementation features include:

- Interactive experiment selection.
- Dynamic segment dimension selection.
- Conditional formatting.
- Custom KPI cards.
- Dynamic ranking.
- Contextual tooltips.
- Consistent visual hierarchy.
- Custom comparison and diverging bar charts.

## Analytical Quality Assurance

Quality assurance includes:

- Source data completeness checks.
- Event-to-session ratio validation.
- Independent recalculation of conversion rates.
- Verification of segment eligibility thresholds.
- Validation of segment rankings.
- Handling of zero denominators.
- Exclusion of missing geographic categories from country rankings.
- Consistency checks between statistical outputs and dashboard values.

Conversion rates used in dashboard calculations are derived from original event and session counts to minimize rounding-related discrepancies.

## Analytical Limitations

- Conversion rates are session-based rather than verified unique-user conversion rates.
- The statistical methodology assumes observations are sufficiently independent.
- Aggregate event validation does not establish that every conversion event represents a unique converted session.
- No multiple-comparison correction is applied to the individual hypothesis tests.
- Average experiment lift is a descriptive composite metric.
- Segment rankings are exploratory and do not establish statistical significance.
- The minimum segment sample threshold does not replace formal statistical power analysis.
- Experiment verdicts should be interpreted alongside business context and individual metric results.

## Dashboard Design

The dashboard follows a clean, business-oriented visual design focused on readability and efficient interpretation.

Design principles include:

- Clear visual hierarchy.
- Consistent typography.
- Neutral backgrounds.
- Restrained use of semantic colors.
- Compact KPI presentation.
- Aligned comparative metrics.
- Accessible methodology explanations.
- Minimal visual clutter.

## Tools & Technologies

| Technology | Application |
|---|---|
| Python | Statistical analysis and automation |
| Pandas | Data preparation and aggregation |
| NumPy | Numerical calculations |
| Statsmodels | Hypothesis testing and confidence intervals |
| Google Colab | Analytical notebook environment |
| CSV | Analytical data exchange |
| Power BI | Business intelligence and reporting |
| Deneb | Custom Power BI visualization |
| Vega | Declarative visualization and interaction |
| GitHub | Project documentation and version control |

## Repository Structure

```text
ab-testing-power-bi/
├── README.md
├── notebooks/
│   └── A_B_Testing_Statistical_Analysis.ipynb
├── data/
│   └── ab_test_significance_results.csv
└── docs/
    └── images/
        ├── test1.png
        ├── test2.png
        ├── test3.png
        └── test4.png
```

## Analytical Notebook & Data

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prutkih86-oss/ab-testing-power-bi/blob/main/notebooks/A_B_Testing_Statistical_Analysis.ipynb)

- [Statistical analysis notebook](notebooks/A_B_Testing_Statistical_Analysis.ipynb)
- [Statistical analysis results (CSV)](data/ab_test_significance_results.csv)

The CSV contains processed analytical results, not the original event dataset. Re-running the complete notebook requires access to the original input data.

## Power BI Project Availability

The repository provides dashboard screenshots, project documentation, the analytical notebook, and processed statistical results.

The original Power BI project is not included in the public repository. An interactive demonstration can be provided upon request.

## Skills Demonstrated

- A/B Testing
- Statistical Hypothesis Testing
- Conversion Analysis
- Product Analytics
- Exploratory Data Analysis
- Data Quality Assurance
- Python Programming
- Data Transformation
- Business Intelligence
- Power BI
- Deneb and Vega Visualization
- Dashboard Design
- Business Insight Communication

## Author

**Ihor Prudkyi**

Data Analyst | Business Intelligence | Statistical Analysis

[GitHub Profile](https://github.com/prutkih86-oss)

## Disclaimer

This project was developed for analytical portfolio and educational purposes.

The findings illustrate statistical analysis and business intelligence methodologies and should not be interpreted as verified commercial outcomes or production rollout recommendations.
